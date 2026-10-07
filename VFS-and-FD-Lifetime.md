# VFS, file descriptor e lifetime

Questa pagina spiega la distinzione tra file descriptor di un processo e
`vfs_file_t` condiviso dal kernel. È una distinzione fondamentale per capire
`open`, `dup`, `fork`, pipe e `close`.

## Due livelli diversi

Ogni task possiede `task->fd_list`, una tabella di slot. Ogni slot contiene un
`vfs_file_descriptor_t` con:

- un puntatore a `vfs_file_t`;
- i permessi del descriptor (`flags_mask`).

`vfs_file_t` contiene invece lo stato del file aperto: posizione `f_pos`, inode,
operazioni filesystem, contatori e metadati. In particolare, due descriptor
possono riferirsi allo stesso `vfs_file_t`.

## Invariante di riferimento

Ogni slot non nullo in `fd_list` possiede esattamente una referenza in
`file->count`. Quando uno slot viene rimosso, il percorso corretto passa da
`close_f`; il chiamante non deve decrementare manualmente `count` prima di
chiamarlo.

Questo vale per `close`, `dup`, `fork` e per la distruzione dei descriptor di un
processo zombie. `do_exit()` non chiude direttamente i file: il reaper li chiude
quando esegue `vfs_destroy_task()`.

## Condivisione e `fork`

`dup()` e `fork()` copiano riferimenti, non creano necessariamente un nuovo
oggetto file. Di conseguenza lo stato condiviso, come `f_pos`, può avanzare per
entrambi i descriptor. L'autorizzazione di lettura/scrittura viene invece
conservata nello slot tramite `flags_mask`.

Il backend ext2 può riutilizzare un `vfs_file_t` già associato allo stesso inode.
Non bisogna quindi assumere che ogni `open()` produca sempre una struttura
indipendente.

## Chiusura e cleanup

`close_f` decrementa il proprio contatore e, quando raggiunge zero, esegue il
teardown specifico del filesystem e libera il file. I backend possono avere
ulteriori effetti: `pipe_close()` aggiorna il numero di reader/writer e sveglia
i processi che devono osservare EOF o `EPIPE`.

Il codice che aggiunge una nuova sorgente di descriptor deve bilanciare ogni
referenza presa. Il codice che rimuove uno slot deve usare lo stesso contratto di
chiusura; duplicare il decremento è un double-decrement e può trasformarsi in
use-after-free o aliasing di un nuovo file.

## Checklist per modifiche VFS

1. Chi possiede ogni referenza a `vfs_file_t`?
2. Il percorso d'errore rilascia esattamente le referenze già prese?
3. La chiusura passa da `close_f` senza decrementi preliminari?
4. Il processo può essere zombie senza che i suoi descriptor siano già chiusi?
5. Per pipe e ext2, sono stati considerati wakeup, `f_pos` condiviso e cleanup?

Fonti principali: `kernel/inc/fs/vfs.h`, `kernel/src/fs/vfs.c`,
`kernel/src/fs/open.c`, `kernel/src/fs/pipe.c` e `kernel/src/process/scheduler.c`.
