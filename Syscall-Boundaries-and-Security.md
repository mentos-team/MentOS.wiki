# Confine syscall e modello di sicurezza

Una syscall riceve valori controllati dal processo in `pt_regs`. Il passaggio da
ring 3 a ring 0 non rende automaticamente sicuri i puntatori: il kernel li
dereferenzia con privilegi supervisor e deve validarli esplicitamente.

## Tipi di argomento

- **Buffer di input:** il kernel legge dalla memoria utente.
- **Buffer di output:** il kernel scrive nella memoria utente.
- **Stringa:** deve avere un limite e una terminazione verificabile.
- **Indirizzo:** `mmap`, `brk`, `munmap`, `shmat` e simili descrivono memoria da
  creare o rimuovere; non devono essere trattati come buffer già mappati.
- **Payload opaco:** `ioctl` e `fcntl` dipendono dalla richiesta specifica; solo
  il driver conosce dimensione e direzione.

## Primitive disponibili

`paging_is_user_range()` verifica che tutte le pagine appartengano allo spazio
utente corrente. `paging_is_user_range_writable()` aggiunge il controllo di
scrittura. `strnlen_user()` misura stringhe entro un limite senza attraversare
pagine non accessibili.

Una pagina lazy mappata può essere valida anche se non è ancora presente: il
controllo deve considerare le aree virtuali del processo, non soltanto il bit
`present` della page table.

## Regole pratiche

Non usare mai `strlen`, `strcpy` o `sprintf` direttamente su un puntatore utente.
Validare prima range e direzione, limitare la copia, forzare il NUL e restituire
un errore (`-EFAULT`, `-E2BIG`, `-ENAMETOOLONG`) invece di troncare in silenzio.
Una read deve rispettare `nbyte`; una write deve verificare che la sorgente sia
leggibile.

Le syscall chiamate internamente dal kernel possono ricevere puntatori kernel.
Per questo le entry pubbliche e le funzioni interne devono restare separate,
come già avviene per alcune operazioni di path e cwd.

## Cosa non è ancora automatico

MentOS non possiede un equivalente universale di Linux `copy_from_user()` /
`copy_to_user()`. Ogni nuova syscall deve applicare le primitive nel punto
corretto. `execve()` deve validare anche ogni elemento di `argv` e `envp`; un
controllo del solo primo puntatore non basta.

Per `ioctl`/`fcntl`, il controllo appartiene all'implementazione della richiesta
nel driver. Non è corretto validare genericamente ogni valore come se fosse sempre
un puntatore.

## Checklist per una nuova syscall

1. Classificare ogni argomento.
2. Verificare NULL, overflow di lunghezza e attraversamento dei limiti.
3. Usare il controllo read-only o writable corretto.
4. Copiare in memoria kernel bounded e terminata.
5. Documentare errno e semantica di interruzione.
6. Aggiungere un test per puntatori invalidi e buffer al limite.

Riferimenti: [[System Calls]], `kernel/src/mem/paging.c`,
`kernel/src/system/syscall.c` e `lib/inc/limits.h`.
