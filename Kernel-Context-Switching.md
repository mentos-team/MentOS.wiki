# Kernel Context Switching and Resumable System Calls

This page describes the context-switching mechanism implemented in the current MentOS tree.
It is intentionally separate from [[Scheduling]]: scheduling policy answers **which task** should
run next; context switching answers **how the CPU stops one task and resumes another**.

## The two switch boundaries

MentOS has two valid ways to reach the scheduler:

| Boundary | Entry point | What is saved | How the next task resumes |
|---|---|---|---|
| Trap boundary | `scheduler_reschedule_from_trap(pt_regs_t *f)` | The userspace register frame supplied by the syscall, IRQ, or exception stub | The common `iret` return path restores the selected task's userspace frame |
| Voluntary kernel boundary | `schedule(void)` | The live C call chain and callee-saved registers on the current task's private kernel stack | `switch_to()` returns directly into the blocked kernel call site |

These are not two competing schedulers. Both paths use the same runqueue and scheduling policy;
they differ only in the kind of execution context that must be resumed.

## Trap-boundary scheduling

The common interrupt and syscall stubs build a `pt_regs_t` frame. At that boundary
`scheduler_reschedule_from_trap()`:

1. publishes the interrupted userspace frame with `scheduler_store_context()`;
2. handles pending state changes and selects a runnable task;
3. activates the selected task's address space and TSS `esp0`;
4. either restores the selected userspace frame or switches to a task that owns a live kernel continuation.

An ordinary timer preemption therefore returns through the normal interrupt epilogue. The scheduler
does not manufacture a second copy of the userspace frame in the current task.

## Voluntary kernel scheduling

Blocking operations call `schedule()` after putting the current task on a wait queue. Examples include:

- blocking pipe reads and writes (`kernel/src/fs/pipe.c`);
- `waitpid()` (`kernel/src/process/scheduler.c`);
- `nanosleep()` and timer waits (`kernel/src/hardware/timer.c`);
- keyboard input waits (`kernel/src/drivers/keyboard/keyboard.c`).

`schedule()` is a process-context primitive: callers must not invoke it from hard-IRQ context, and
the scheduler disables interrupts while selecting and switching continuations. Interrupt handlers
may wake tasks, but the actual continuation switch happens at a safe scheduling boundary.

The sequence is:

```text
syscall enters kernel
        │
        ├─ prepare_to_wait(wait_queue, entry, state)
        ├─ schedule()
        │    ├─ save ESP and callee-saved registers in current->thread.kernel_esp
        │    ├─ choose another runnable task
        │    └─ switch_to()
        │
        │   ... another task or an IRQ wakes the waiter ...
        │
        └─ switch_to() returns here, after schedule(), in the original syscall
           finish_wait(); re-check the condition; return to userspace
```

The blocked syscall keeps its original C call chain. It is not restarted from userspace and does not
need a polling retry. The wait loop still re-checks the condition after wakeup, because wakeups can
be spurious or another task can consume the resource first.

## Private kernel stacks

Each task owns a private kernel continuation stack allocated by
`task_kernel_stack_alloc()` and released by `task_kernel_stack_free()`. The TSS `esp0` points to
the top of the selected task's stack whenever a future ring-3 trap enters the kernel.

The stack contains both ordinary syscall locals and the saved continuation used by `switch_to()`.
MentOS checks canaries and records a high-water mark with:

- `task_kernel_stack_check()`;
- `task_kernel_stack_watermark()`;
- `ENABLE_KCTX_TEST_HOOKS` diagnostics where enabled.

The current stack size is `TASK_KERNEL_STACK_SIZE` = **128 KiB** in
`kernel/inc/process/process.h`, allocated as 32 pages. Sixteen bytes at the low end hold a canary;
the remaining area is fill-patterned for high-water measurements. This is a bounded kernel
implementation resource, not a promise that arbitrary kernel code may allocate large arrays.
Large temporary data belongs in bounded heap or caller-owned buffers.

## Assembly primitive

`kernel/src/process/switch.S` implements the minimal `switch_to(prev_esp, next_esp)` primitive.
It saves only callee-saved integer registers (`ebx`, `esi`, `edi`, `ebp`) and the current ESP,
loads the next ESP, restores those registers, and executes `ret`.

It deliberately does **not** save the complete userspace register frame or floating-point state:

- userspace state is already in the trap frame used by the common return path;
- FPU state is managed by the task/thread FPU contract and covered by the FPU context test;
- the continuation switch is performed with interrupts disabled and outside hard-IRQ context.

## Wait-queue ownership rules

The caller owns stack-resident wait entries used across `schedule()`. A wakeup removes the entry
from the queue and wakes the task, but must not free the entry while the sleeping syscall still has
to execute `finish_wait()`. Heap-owned legacy entries have a separate ownership contract and must
not be mixed with continuation waiters.

The safe pattern is to publish the entry again after every wakeup. MentOS removes a waiter
when it wakes it, so a spurious wakeup (or a wakeup for another state transition) must not
fall through to a second `schedule()` with an entry that is no longer queued:

```c
wait_queue_entry_t wait_entry;
for (;;) {
    prepare_to_wait(&queue, &wait_entry, TASK_INTERRUPTIBLE);
    if (condition) {
        break;
    }
    schedule();
    finish_wait(&queue, &wait_entry);
}
finish_wait(&queue, &wait_entry);
```

The condition must be checked again after every wakeup; a wakeup is only a notification,
not a guarantee that this waiter now owns the resource. Subsystems should also protect the
condition check and queue publication with the lock appropriate to their state, so a producer
cannot change the state between the check and `prepare_to_wait()`.

For pipes, wakeups also account for endpoint closure: a last reader wakes blocked writers and a
last writer wakes blocked readers so that EOF or `EPIPE` can be observed.

## How to test the mechanism

The focused userspace tests are included in the normal `runtests` suite:

- `t_resumable_context`: blocking pipe read, `waitpid()`, and repeated `nanosleep()` cycles;
- `t_resumable_timer_irq`: timer-driven wakeups, a second timer wait, and pipe wakeups;
- `t_resumable_timer_fanout`: multiple waiters released by one timer event;
- `t_fpu_context`: verifies that context switches do not leak floating-point state;
- `t_resumable_signals`: verifies wakeup and signal delivery interactions.

The kernel assembly round-trip test is `kernel/src/tests/unit/test_switch.S` plus
`test_switch.c`. Run the complete guest suite with `make qemu-test` and inspect the serial/TAP
output; a clean QEMU exit alone is not sufficient evidence of success.

## Terminology guide

- **Ring transition**: user mode to kernel mode through `int 0x80` or an interrupt. This is not a
  process context switch.
- **Trap-boundary reschedule**: switching tasks while handling a syscall, IRQ, or exception frame.
- **Kernel continuation switch**: switching away from a blocked syscall and later returning to its
  `schedule()` call site.
- **Scheduling policy**: the task-selection algorithm in `scheduler_algorithm.c`.
- **Context-switch mechanism**: `scheduler_reschedule_from_trap()`, `schedule()`, task activation,
  and `switch_to()` together.
