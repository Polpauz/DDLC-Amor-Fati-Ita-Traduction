<p align="center">
  <img src="banner.svg" alt="Doki Doki Amor Fati — Traduzione italiana" width="900">
</p>

<p align="center">
  <img alt="Stato: completa" src="https://img.shields.io/badge/STATO-COMPLETA-2ea44f?style=flat-square">
  <img alt="Lingua: italiano" src="https://img.shields.io/badge/LINGUA-ITALIANO-1f6feb?style=flat-square">
  <img alt="Versione del mod: 2.2.4" src="https://img.shields.io/badge/MOD-v2.2.4-8957e5?style=flat-square">
</p>

<h1 align="center">Doki Doki Amor Fati</h1>

<p align="center">
  <b>Traduzione italiana completa</b><br>
  <i>«Voglio imparare a vedere bello ciò che è necessario.»</i>
</p>

<p align="center">
  <a href="../../releases/latest">
    <img alt="Scarica il pacchetto completo" src="https://img.shields.io/badge/SCARICA-PACCHETTO_COMPLETO-ff69b4?style=for-the-badge">
  </a>
</p>

---

> [!WARNING]
> **Contenuti sensibili — leggi prima di giocare**
>
> *Doki Doki Amor Fati* è un mod psicologico e horror. Contiene rappresentazioni esplicite o disturbanti di **morte, suicidio, autolesionismo, malattia mentale e violenza, anche sessuale**, oltre a **effetti visivi glitch e lampeggianti**.
>
> Non è adatto a bambini né a persone facilmente impressionabili. Se questi temi possono farti stare male, non giocarlo.
>
> Se stai attraversando un momento difficile, parlane con qualcuno di cui ti fidi. In Italia puoi chiamare **Telefono Amico** al **02 2327 2327**.

## Che cos'è *Amor Fati*?

*Amor fati* è una locuzione latina che significa **amore per il destino**. Non è rassegnazione: è l'atteggiamento di chi accoglie tutto ciò che la vita porta con sé — la gioia e il dolore, la vittoria e la perdita — come parte necessaria della propria storia.

Il concetto è legato soprattutto a **Friedrich Nietzsche**, che ne fece il centro della sua filosofia. In *La gaia scienza* (aforisma 276) scrive:

> Voglio imparare sempre di più a vedere bello ciò che è necessario nelle cose; allora sarò uno di quelli che rendono belle le cose. *Amor fati*: sia questo il mio amore d'ora in poi! Non voglio fare la guerra a ciò che è brutto. Non voglio accusare; non voglio nemmeno accusare chi accusa. Il guardare altrove sarà la mia unica negazione. E, tutto sommato, un giorno voglio essere soltanto uno che dice sì.

Il mod prende sul serio questa idea e la intreccia con la storia del Literature Club: il protagonista porta con sé i ricordi di vite già vissute e deve imparare che cosa significa amare un destino che sembra già scritto.

Per approfondire: [Amor fati su Wikipedia](https://it.wikipedia.org/wiki/Amor_fati).

## Il mod

**Doki Doki Amor Fati** è un mod narrativo per *Doki Doki Literature Club!* (versione **2.2.4**), creato da **DarkSyner76** e dai suoi collaboratori. Racconta una storia originale ambientata nel club di letteratura, tra romance, mistero e horror psicologico.

È un progetto amatoriale, **non affiliato né approvato da Team Salvato**. Il mod richiede una copia funzionante di *Doki Doki Literature Club!*.

## La traduzione italiana

Questo repository contiene i **sorgenti** della traduzione italiana completa del mod. Il **pacchetto completo** — gioco, mod e traduzione — è disponibile nella sezione **[Releases](../../releases/latest)**.

La traduzione comprende:

- **10.993 battute** di dialogo, per circa **78.000 parole**;
- tutti i **menu di scelta** e le battute dinamiche;
- le **poesie** e i testi speciali;
- l'attivazione automatica della lingua italiana all'avvio.

È, con ogni probabilità, **uno dei primi progetti italiani** interamente dedicati alla traduzione di *Amor Fati*.

> [!NOTE]
> **Qualità della traduzione**
>
> La traduzione è stata prodotta con l'ausilio della traduzione automatica e poi revisionata a mano, ma non è perfetta. Alcune battute possono risultare rigide e, in rari casi, il testo può andare a capo male o uscire dalla finestra di dialogo. Se trovi un errore, [apri una issue](../../issues): ogni segnalazione aiuta.

## Download

Il pacchetto completo è nella sezione **[Releases](../../releases/latest)**:

**`DDLC-Amor-Fati-Ita-v2.2.4.zip`** (circa 430 MB). Contiene il gioco, il mod e la traduzione finale, già pronti da avviare.

> [!IMPORTANT]
> Il pacchetto completo include anche i file originali di DDLC. Se preferisci una distribuzione conforme alle linee guida di Team Salvato, usa il **solo patch di traduzione** descritto qui sotto su una tua installazione di DDLC.

## Installazione

### Pacchetto completo (consigliato)

1. Scarica lo ZIP dalla sezione **[Releases](../../releases/latest)**.
2. Estrai l'archivio.
3. Avvia il gioco:
   - **Windows:** `DDAF.exe` (o `DDLC.exe`)
   - **Linux:** `sh DDAF.sh` (o `sh DDLC.sh`)
   - **macOS:** `DDLC.app`

Non serve installare altro: il pacchetto contiene già il gioco, il mod e la traduzione.

### Solo patch di traduzione

Se hai già *Doki Doki Amor Fati* v2.2.4 installato:

1. Scarica questo repository: **Code → Download ZIP**.
2. Copia la cartella `game/tl/italian` dentro `.../Doki Doki Literature Club/game/tl/`. Se `tl` non esiste, creala.
3. Copia il file `game/zz_tl_activate.rpy` dentro `.../Doki Doki Literature Club/game/`.
4. Avvia il gioco: dialoghi, menu e poesie saranno in italiano.

**Requisiti del solo patch:** *Doki Doki Literature Club!* installato e *Doki Doki Amor Fati* v2.2.4 già installato e funzionante.

### Ripristino

- **Pacchetto completo:** elimina la cartella estratta.
- **Solo patch:** elimina `game/zz_tl_activate.rpy`; per tornare al gioco originale, verifica i file di DDLC su Steam.

## Struttura del repository

```text
game/
├── tl/
│   └── italian/          # sorgenti della traduzione (42 file .rpy)
└── zz_tl_activate.rpy    # attiva la lingua italiana
```

La Release contiene anche tutti i file del mod e del gioco base.

## Segnalare un problema

Apri una **issue** indicando:

- il punto della storia (capitolo o scena);
- la battuta italiana problematica;
- se possibile, una **screenshot** e il testo inglese originale.

Per correzioni più estese puoi aprire una **pull request**.

## Crediti

- **Mod originale**: *Doki Doki Amor Fati* di **DarkSyner76** e dei collaboratori elencati in `Credits.txt`.
- **Gioco base**: *Doki Doki Literature Club!* — [Team Salvato](https://ddlc.moe).
- **Traduzione italiana**: Polpauz.
- **Motore**: [Ren'Py](https://www.renpy.org).
- **Citazione**: Friedrich Nietzsche, *La gaia scienza*, aforisma 276.

## Disclaimer

Questo è un progetto **fan, gratuito e non commerciale**. Non è affiliato a Team Salvato né agli autori di *Doki Doki Amor Fati*. Il repository contiene i sorgenti della traduzione; il pacchetto completo nella Release include anche il gioco base e il mod. Tutti i diritti sul gioco, sul mod e sui relativi contenuti appartengono ai rispettivi proprietari.

Il pacchetto completo include i file originali di DDLC: le linee guida di Team Salvato vietano la ridistribuzione degli asset ufficiali. È fornito gratuitamente a scopo di preservazione e verrà rimosso su richiesta dei titolari. Per una distribuzione pienamente conforme, usa il solo patch di traduzione.

Se sei un titolare dei diritti e ritieni che questo progetto violi qualcosa, apri una issue: il contenuto verrà rimosso.

Crediti: DarkSyner et al. (Autore della mod originale)

---

<p align="center"><i>Fatto con cura per chi vuole giocare Amor Fati in italiano.</i></p>
