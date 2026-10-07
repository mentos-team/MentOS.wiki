# Console e backend video

La console kernel usa un'interfaccia comune (`video_backend_t`) e un backend
concreto. La logica condivisa in `kernel/src/io/video.c` gestisce testo, cursore,
scroll, colori e output; il backend decide come rappresentare i pixel o le celle.

## Backend principali

- VGA text mode: celle testo direttamente nella memoria video;
- VGA graphics: rasterizzazione dei caratteri in framebuffer;
- Bochs VBE linear framebuffer: modalità 1024×768 a 8 bpp in QEMU;
- Virtio GPU: backend promosso solo quando il device è disponibile.

Il backend di boot deve essere disponibile abbastanza presto per panic e log. Un
backend tardivo può essere promosso solo dopo avere verificato mapping, geometria
e operazioni richieste dall'interfaccia.

## Non confondere console e terminale

La console video è output kernel. Il terminale procfs/tty espone invece operazioni
di file e ioctl per i processi. `printf` può finire sulla VGA mentre `syslog()` è
il canale da usare per leggere i log seriali nei test QEMU.

Quando si cambia un backend, verificare panic precoci, scroll, output multilinea,
dimensioni, colori e comportamento prima di `video_init()`.

Riferimenti: `kernel/src/io/video.c`, `kernel/inc/io/video_backend.h`,
`kernel/src/io/video/`, [[Debugging]] e [[Unit Testing]].
