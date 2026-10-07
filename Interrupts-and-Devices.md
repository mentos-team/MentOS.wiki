# Interrupt, timer e device

Gli interrupt sono ingressi asincroni nel kernel; non sono automaticamente
contesti in cui è sicuro dormire. MentOS separa il lavoro breve dell'handler dal
lavoro che può essere eseguito in process context.

## Percorso generale

L'IDT porta a uno stub ISR, che costruisce il frame dei registri e invoca il
gestore C. Il gestore riconosce la sorgente, aggiorna lo stato minimo e invia
l'EOI al PIC quando necessario. Un errore tipico è inviare EOI due volte: il
contratto va verificato tra dispatcher comune e singolo driver.

Il timer aggiorna il tempo e può rendere runnable un task in attesa. Il cambio di
task avviene nel percorso di scheduling compatibile con il contesto; un hard IRQ
non deve chiamare codice che presume di poter bloccare con un mutex o `schedule()`
arbitrariamente.

## Device e blocking I/O

Keyboard, ATA, console e pipe possono avere un handler che registra dati e una
funzione in process context che attende una wait queue. Il modello è:

1. il processo controlla la condizione;
2. pubblica un entry caller-owned;
3. rilascia il lock e chiama `schedule()`;
4. il producer aggiorna lo stato e sveglia il task;
5. il processo ripubblica l'entry e ricontrolla la condizione.

Vedi [[Kernel Context Switching]] per ownership e wakeup.

## Debug

Quando un device si blocca, controllare in ordine: IRQ ricevuto, EOI corretto,
stato del device aggiornato, wakeup eseguito e task nuovamente runnable. Un log
del solo scheduler non dimostra che l'hardware abbia generato l'evento.

Riferimenti: `kernel/src/interrupts/`, `kernel/src/io/`,
`kernel/src/drivers/`, [[Scheduling]] e [[Debugging]].
