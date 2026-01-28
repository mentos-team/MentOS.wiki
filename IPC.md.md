# Inter-Process Communication (IPC)

This page covers IPC mechanisms implemented in MentOS for process synchronization and communication.

## Overview

MentOS provides three classical System V IPC mechanisms:

1. **Semaphores** - Synchronization primitives
2. **Message Queues** - Asynchronous communication
3. **Shared Memory** - High-speed direct memory access

**Key Files:**

- `kernel/inc/ipc/ipc.h` - Common IPC structures
- `kernel/src/ipc/ipc.c` - IPC permission checking
- `kernel/src/ipc/sem.c` - Semaphore implementation
- `kernel/src/ipc/msg.c` - Message queue implementation
- `kernel/src/ipc/shm.c` - Shared memory implementation

## IPC Structures

### IPC Permission Structure

All IPC objects share permission model:

```c
struct ipc_perm {
    key_t key;          // IPC key used to create object
    uid_t uid;          // Creator UID
    gid_t gid;          // Creator GID
    uid_t cuid;         // Current owner UID
    gid_t cgid;         // Current owner GID
    mode_t mode;        // Permission bits (0777)
    unsigned short seq; // Sequence number
};
```

**Permission Bits:**

- 0700 (user rwx) - Owner access
- 0070 (group rwx) - Group access
- 0007 (other rwx) - Public access
- Similar to file permissions

**Access Checks:**

```c
// Superuser (uid=0) always has access
// Owner (uid == cuid) uses 0700 permissions
// Group member (gid == cgid) uses 0070 permissions
// Others use 0007 permissions
```

### Key Generation

```c
key_t key = ftok("/some/file", 'A');  // Generate key from path + char
```

Or use predefined keys:

```c
#define IPC_PRIVATE 0  // Private resource, only accessible by related processes
```

## Semaphores

Semaphores are counters used for process synchronization and mutual exclusion.

**Key Files:**

- `kernel/inc/sys/sem.h` - Semaphore definitions
- `kernel/src/ipc/sem.c` - Semaphore implementation

### Creating/Opening Semaphore Sets

```c
#include <sys/sem.h>

int semid = semget(key_t key, int nsems, int semflg);
```

**Parameters:**

- `key`: IPC key (or IPC_PRIVATE)
- `nsems`: Number of semaphores in set
- `semflg`: Flags
  - `IPC_CREAT` - Create if doesn't exist
  - `IPC_EXCL` - Fail if exists (used with IPC_CREAT)
  - Permission bits (e.g., 0666)

**Returns:**

- Semaphore set ID on success
- -1 on error

**Example:**

```c
int semid = semget(IPC_PRIVATE, 3, IPC_CREAT | 0666);
if (semid < 0) {
    perror("semget");
    exit(1);
}
```

### Semaphore Operations

```c
struct sembuf {
    unsigned short sem_num;  // Semaphore number in set
    short sem_op;            // Operation (-1, 0, or positive)
    short sem_flg;           // IPC_NOWAIT, SEM_UNDO
};

int result = semop(int semid, struct sembuf *sops, unsigned nsops);
```

**Semaphore Operations:**

- `sem_op > 0` - V operation (unlock/signal) - Increase counter
- `sem_op < 0` - P operation (lock/wait) - Decrease counter, block if would go negative
- `sem_op == 0` - Wait for zero

**Flags:**

- `IPC_NOWAIT` - Non-blocking (return EAGAIN instead of blocking)
- `SEM_UNDO` - Undo on process exit (automatic unlocking)

#### Example: Mutual Exclusion (Mutex)

```c
// Create binary semaphore (0 or 1) initialized to 1
int semid = semget(key, 1, IPC_CREAT | 0666);
semctl(semid, 0, SETVAL, 1);

// Lock (P operation)
struct sembuf lock_op = {0, -1, 0};
semop(semid, &lock_op, 1);

// Critical section
printf("In critical section\n");

// Unlock (V operation)
struct sembuf unlock_op = {0, 1, 0};
semop(semid, &unlock_op, 1);
```

#### Example: Barrier/Synchronization

```c
int nprocs = 5;
int semid = semget(key, 1, IPC_CREAT | 0666);
semctl(semid, 0, SETVAL, 0);  // Initialize to 0

// Each process
printf("Before barrier\n");

// Signal
struct sembuf signal_op = {0, 1, 0};
semop(semid, &signal_op, 1);

// Wait for all to signal (5 signals)
struct sembuf wait_op = {0, -5, SEM_UNDO};
semop(semid, &wait_op, 1);

printf("After barrier\n");
```

### Semaphore Control

```c
union semun {
    int val;
    struct semid_ds *buf;
    unsigned short *array;
};

int result = semctl(int semid, int semnum, int cmd, union semun arg);
```

**Commands:**

- `GETVAL` - Get semaphore value
- `SETVAL` - Set semaphore value
- `GETPID` - Get PID of process that did last operation
- `GETNCNT` - Get count of processes waiting for increase
- `GETZCNT` - Get count of processes waiting for zero
- `GETALL` - Get all values in set
- `SETALL` - Set all values
- `IPC_STAT` - Get metadata
- `IPC_SET` - Set metadata
- `IPC_RMID` - Remove semaphore set

#### Example: Get and Set

```c
// Get current value
int val = semctl(semid, 0, GETVAL);
printf("Semaphore value: %d\n", val);

// Set new value
union semun arg;
arg.val = 5;
semctl(semid, 0, SETVAL, arg);
```

## Message Queues

Message queues allow asynchronous message passing between processes.

**Key Files:**

- `kernel/inc/sys/msg.h` - Message queue definitions
- `kernel/src/ipc/msg.c` - Message queue implementation

### Creating/Opening Message Queues

```c
#include <sys/msg.h>

int msqid = msgget(key_t key, int msgflg);
```

**Parameters:**

- `key`: IPC key
- `msgflg`: Flags (same as semget - IPC_CREAT, IPC_EXCL, permissions)

**Example:**

```c
int msqid = msgget(1234, IPC_CREAT | 0666);
```

### Message Structure

```c
struct msgbuf {
    long mtype;        // Message type (must be positive)
    char mtext[...];   // Message data
};
```

**Important:**

- First field must be `long mtype`
- Can have arbitrary data after mtype
- Total size in bytes used for limits

### Sending Messages

```c
int result = msgsnd(int msqid, const void *msgp, size_t msgsz, int msgflg);
```

**Parameters:**

- `msqid`: Message queue ID
- `msgp`: Pointer to message structure
- `msgsz`: Size of mtext portion (NOT including mtype)
- `msgflg`: Flags
  - `IPC_NOWAIT` - Non-blocking (return EAGAIN if queue full)

**Returns:**

- 0 on success
- -1 on error

#### Example: Send

```c
struct msgbuf msg = {
    .mtype = 1,
    .mtext = "Hello, World!"
};

int msglen = strlen(msg.mtext) + 1;
if (msgsnd(msqid, &msg, msglen, 0) < 0) {
    perror("msgsnd");
    exit(1);
}
```

### Receiving Messages

```c
ssize_t n = msgrcv(int msqid, void *msgp, size_t msgsz, long msgtyp, int msgflg);
```

**Parameters:**

- `msqid`: Message queue ID
- `msgp`: Buffer to receive message
- `msgsz`: Maximum size of mtext to receive
- `msgtyp`: Message type selection
  - `0`: Receive any message
  - `> 0`: Receive messages with mtype == msgtyp
  - `< 0`: Receive message with lowest mtype <= abs(msgtyp)
- `msgflg`: Flags
  - `IPC_NOWAIT` - Non-blocking
  - `MSG_EXCEPT` - Receive any except type msgtyp

**Returns:**

- Number of bytes in mtext on success
- -1 on error

#### Example: Receive

```c
struct msgbuf msg;
ssize_t n = msgrcv(msqid, &msg, 256, 0, 0);
if (n < 0) {
    perror("msgrcv");
    exit(1);
}
printf("Received from type %ld: %s\n", msg.mtype, msg.mtext);
```

### Message Queue Control

```c
int result = msgctl(int msqid, int cmd, struct msqid_ds *buf);
```

**Commands:**

- `IPC_STAT` - Get queue statistics
- `IPC_SET` - Set queue permissions
- `IPC_RMID` - Remove queue

**Structure:**

```c
struct msqid_ds {
    struct ipc_perm msg_perm;
    time_t msg_stime;      // Last send time
    time_t msg_rtime;      // Last receive time
    time_t msg_ctime;      // Last change time
    unsigned long msg_cbytes;  // Current bytes in queue
    unsigned long msg_qnum;    // Current messages in queue
    unsigned long msg_qbytes;  // Max bytes allowed
    pid_t msg_lspid;       // PID of last sender
    pid_t msg_lrpid;       // PID of last receiver
};
```

#### Example: Get Statistics

```c
struct msqid_ds stats;
if (msgctl(msqid, IPC_STAT, &stats) < 0) {
    perror("msgctl");
    exit(1);
}
printf("Messages in queue: %lu\n", stats.msg_qnum);
printf("Bytes in queue: %lu\n", stats.msg_cbytes);
```

## Shared Memory

Shared memory provides fast inter-process communication by mapping the same physical memory into multiple processes' address spaces.

**Key Files:**

- `kernel/inc/sys/shm.h` - Shared memory definitions
- `kernel/src/ipc/shm.c` - Shared memory implementation

### Creating/Opening Shared Memory

```c
#include <sys/shm.h>

int shmid = shmget(key_t key, size_t size, int shmflg);
```

**Parameters:**

- `key`: IPC key
- `size`: Size in bytes (rounded up to page size)
- `shmflg`: Flags

**Example:**

```c
int shmid = shmget(5678, 4096, IPC_CREAT | 0666);
```

### Attaching Shared Memory

```c
void *addr = shmat(int shmid, const void *shmaddr, int shmflg);
```

**Parameters:**

- `shmid`: Shared memory ID
- `shmaddr`: Preferred address (usually NULL - kernel chooses)
- `shmflg`: Flags
  - `SHM_RDONLY` - Read-only attachment

**Returns:**

- Address of attached segment on success
- (void *)-1 on error

**Example:**

```c
char *shm_addr = shmat(shmid, NULL, 0);
if (shm_addr == (void *)-1) {
    perror("shmat");
    exit(1);
}

// Use like normal memory
strcpy(shm_addr, "Shared data");
```

### Detaching Shared Memory

```c
int result = shmdt(const void *shmaddr);
```

**Parameters:**

- `shmaddr`: Address returned by shmat

**Returns:**

- 0 on success
- -1 on error

**Example:**

```c
if (shmdt(shm_addr) < 0) {
    perror("shmdt");
    exit(1);
}
```

### Shared Memory Control

```c
int result = shmctl(int shmid, int cmd, struct shmid_ds *buf);
```

**Commands:**

- `IPC_STAT` - Get segment information
- `IPC_SET` - Set segment permissions
- `IPC_RMID` - Remove segment (after last detach)
- `SHM_LOCK` - Lock in memory (prevent swapping)
- `SHM_UNLOCK` - Unlock from memory

**Structure:**

```c
struct shmid_ds {
    struct ipc_perm shm_perm;
    size_t shm_segsz;       // Segment size in bytes
    time_t shm_atime;       // Last attach time
    time_t shm_dtime;       // Last detach time
    time_t shm_ctime;       // Last change time
    pid_t shm_cpid;         // Creator PID
    pid_t shm_lpid;         // Last operation PID
    unsigned long shm_nattch;  // Number attached
};
```

**Example:**

```c
struct shmid_ds stats;
if (shmctl(shmid, IPC_STAT, &stats) < 0) {
    perror("shmctl");
    exit(1);
}
printf("Segment size: %zu bytes\n", stats.shm_segsz);
printf("Processes attached: %lu\n", stats.shm_nattach);

// Remove when done
shmctl(shmid, IPC_RMID, NULL);
```

## Complete Example: Producer-Consumer with Message Queue

```c
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <sys/msg.h>
#include <unistd.h>

struct msgbuf {
    long mtype;
    char mtext[256];
};

// Producer
int producer(int msqid) {
    struct msgbuf msg;
    for (int i = 0; i < 5; i++) {
        msg.mtype = 1;
        sprintf(msg.mtext, "Message %d from producer", i);
        msgsnd(msqid, &msg, strlen(msg.mtext) + 1, 0);
        sleep(1);
    }
    return 0;
}

// Consumer
int consumer(int msqid) {
    struct msgbuf msg;
    for (int i = 0; i < 5; i++) {
        msgrcv(msqid, &msg, 256, 1, 0);
        printf("Received: %s\n", msg.mtext);
    }
    return 0;
}

int main() {
    int msqid = msgget(IPC_PRIVATE, IPC_CREAT | 0666);
    
    if (fork() == 0) {
        producer(msqid);
    } else {
        consumer(msqid);
        msgctl(msqid, IPC_RMID, NULL);
    }
    
    return 0;
}
```

## IPC Utilities

MentOS provides userspace utilities for managing IPC:

**ipcs** - List all IPC resources

```bash
ipcs          # Show semaphores, queues, shared memory
ipcs -s       # Show semaphores only
ipcs -q       # Show message queues only
ipcs -m       # Show shared memory only
```

**ipcrm** - Remove IPC resources

```bash
ipcrm -s SEMID    # Remove semaphore set
ipcrm -q MSQID    # Remove message queue
ipcrm -m SHMID    # Remove shared memory
```

## Further Reading

- [System Calls](System-Calls.md) - Syscall details
- [Kernel](Kernel.md) - IPC implementation in kernel
- [Exercise-IPC-Messaging](Exercise-IPC-Messaging.md) - Create your own IPC syscalls
- POSIX Specifications - Standard behavior
