# Memory management

MentOS combina paging x86, virtual memory areas e allocator fisici per fornire
memoria a kernel e processi. Conviene separare tre domande: quale indirizzo
virtuale è valido, quale pagina fisica lo sostiene e chi possiede l'oggetto C.

## Spazio virtuale

Ogni processo ha un page directory e un insieme di aree virtuali (`vm_area_t`).
`mmap`, `munmap` e `brk` modificano queste aree; il page fault può materializzare
una pagina lazy quando l'area lo consente. Il kernel e lo userspace hanno range
separati; la validazione dei puntatori syscall è descritta in
[[Syscall Boundaries and Security]].

## Allocator fisici e kernel

Il buddy/zone allocator gestisce pagine fisiche; lo slab allocator raggruppa
oggetti di dimensione e tipo omogenei; `kmalloc`/`kfree` espongono l'allocazione
generica del kernel. Le cache typed (`KMEM_CREATE`) sono preferibili per
`task_struct`, file e oggetti con lifecycle noto.

`kfree()` richiede ownership chiara e una sola liberazione. Un puntatore a un
oggetto slab non diventa valido perché il contenuto è ancora leggibile: dopo il
free può essere riutilizzato per un tipo diverso.

## Stack kernel e continuations

Ogni task ha uno stack supervisor privato per il kernel continuation path. Canary
e fill pattern aiutano a diagnosticare overflow e high-water mark, ma non sono una
guard page hardware. Buffer grandi e array indicizzati da input utente non devono
essere messi nello stack.

## Checklist

- distinguere indirizzo virtuale, pagina fisica e ownership dell'oggetto;
- controllare overflow di dimensione prima di `kmalloc`;
- liberare esattamente una volta ogni oggetto;
- non usare memoria dopo il passaggio di ownership;
- testare page fault, mapping lazy, `munmap` e pressione dell'allocator.

Riferimenti: `kernel/src/mem/`, `kernel/inc/mem/`, [[Kernel Context Switching]]
e [[Syscall Boundaries and Security]].
