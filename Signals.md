# Signals

I segnali sono notifiche asincrone consegnate a un processo. MentOS mantiene
azioni, maschera e segnali pending nel `task_struct`; le syscall principali sono
`signal`, `sigaction`, `sigprocmask`, `kill` e `sigreturn`.

## Percorso di consegna

Il kernel registra il segnale nel set pending. Quando il processo sta per
rientrare in userspace, il percorso di scheduling/trap controlla i segnali non
bloccati e, se necessario, prepara il frame per il signal handler. Il ritorno
passa da `sigreturn`, che ripristina il frame utente salvato.

Un handler non è una normale chiamata C del kernel: esegue in userspace e il
kernel deve trattare con cautela indirizzi, maschere e registri salvati.

## Default, blocco e terminazione

`SIGKILL` e i segnali non catturati seguono le azioni predefinite. Un segnale
bloccato resta pending fino a quando la maschera lo consente. `SIGCHLD` collega
la terminazione del figlio a `waitpid`; `SIGSEGV` viene usato per fault utente
non recuperabili.

## Segnali e sleep

Una wait `TASK_INTERRUPTIBLE` può essere interrotta da un segnale. Il chiamante
deve distinguere una wakeup normale da `-EINTR`, ripristinare l'entry della wait
queue e non assumere che la condizione sia soddisfatta. Le attese
`TASK_UNINTERRUPTIBLE` non elaborano segnali durante quello sleep.

Modificare il frame di rientro o `sigreturn` richiede test separati per registri,
stack, maschera e segnali annidati.

Riferimenti: [[Kernel Context Switching]], [[Process Management]],
`kernel/src/process/process.c`, `kernel/src/system/syscall.c` e `lib/inc/signal.h`.
