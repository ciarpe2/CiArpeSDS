## CiArpeSDS 1.0.28

**English below** · Prova gratuita di 14 giorni, poi licenza 39 EUR · 14-day free trial, then a 39 EUR license

### Novità
- **Comandi a voce (sperimentale):** premi il microfono accanto al nome del canale, oppure Ctrl+Spazio, e parla con il programma, in italiano o in inglese:
  ti risponde a voce. Finisci ogni frase con «passo». Per esempio: «cerca aerei», «cerca da 118 a 136», «vai a 131.725», «alza il volume»,
  «che cosa sto ascoltando?», «riascolta l'ultima», «salva la frequenza». Puoi anche scrivere le stesse frasi.
  - È sperimentale e può capire male: per questo a voce chiede conferma prima di usare AVOID, di cambiare modo, di scrivere sullo scanner (anche
    l'intervallo di ricerca), di salvare o cancellare.
  - Il microfono è spento finché non lo accendi tu. Il riconoscimento lavora sul tuo PC, senza internet: la voce non esce dal PC e non viene conservata.
  - Finora l'abbiamo provato con voci sintetiche, non ancora a fondo con persone vere. Con una cuffia va meglio che con le casse.
- **Colori della cascata a scelta:** in Impostazioni ci sono quattro scale: ambra (quella di sempre), blu con segnali bianchi, alto contrasto
  e una pensata per i daltonici. Valgono subito, anche per le righe già disegnate. Nelle tre scale nuove il fruscio della cascata RF resta scuro anche
  alzando il GAIN, così i segnali deboli si distinguono meglio.
- **Salto automatico dei canali senza voce, ora si può spegnere:** quando il programma esclude da solo un canale analogico, una striscia dice
  quale, perché e quando torna, con il collegamento per spegnere questa funzione. La casella è anche in Impostazioni. Se usi già il programma resta accesa
  come prima; in una installazione nuova parte spenta.

### Miglioramenti e correzioni
- **AVOID sul canale sbagliato, difetto nostro corretto:** a volte veniva escluso anche il canale su cui lo scanner era appena arrivato. Ora il
  programma salta solo il canale su cui era fermo.
- **Mappa DMR:** cambiando lingua si traducono anche i pulsanti della mappa già aperta; l'etichetta di chi trasmette sta sempre davanti alle altre.
- **Finestre:** editor lista, cascata RF e le altre finestre separate si aprono a schermo intero. Nell'editor i pulsanti sono su due righe, così ci
  stanno tutti.
- **Inglese:** tradotti il titolo della cascata RF, «GAIN VISIVO» e i nomi delle bande.

### Il pacchetto è più grande
I comandi a voce aggiungono circa 250 MB allo scaricamento e 370 MB su disco. Il riconoscimento è di Whisper (OpenAI), con faster-whisper e CTranslate2: crediti e
licenze sono in TERZE_PARTI.txt.

### Non ancora provato dal vivo
Le novità di questa versione sono state provate con uno scanner simulato, non ancora con uno SDS200 vero. Se qualcosa non va, scrivici.

### Requisiti del PC
- Windows 10/11 a 64 bit, 8 GB di RAM, processore a 4 core, 3 GB liberi su disco.
- I comandi a voce usano circa 600 MB di RAM solo mentre sono accesi. Serve un microfono.
- Con la trascrizione aerei attiva: 16 GB di RAM e 4 core o più. Su un PC più lento tieni spenta la trascrizione
  aerei (casella «Attiva» in alto a destra).

### Aggiornare a questa versione
Tieni la cartella del programma in Documenti o in C:\CiArpeSDS, non in «Programmi». Dalla 1.0.12 in poi il programma avvisa
da solo: un clic su «Scarica e aggiorna», poi rispondi Sì alla domanda sulla copia dei dati. Se hai molte registrazioni la
copia può durare qualche minuto: si vede l'avanzamento e intanto puoi usare il programma.
Se l'avviso di nuova versione non ti è mai comparso, scarica questa versione a mano da questa pagina ed estraila in una
cartella nuova accanto alla vecchia.
Se la cartella di una versione vecchia è nel Cestino, ripristinala prima di aggiornare: così le sue registrazioni vengono
copiate. Se è in un posto diverso dalla cartella del programma, copia a mano le cartelle registrazioni, trascrizioni e
backup_scanner accanto al nuovo CiArpeSDS.exe.
Dalle versioni prima della 1.0.12: estrai la nuova versione in una cartella nuova.

---

### New
- **Voice commands (experimental):** press the microphone next to the channel name, or Ctrl+Space, and talk to the program in English or Italian: it
  answers aloud. Finish each phrase with «over». For example: «search aircraft», «search from 118 to 136», «go to 131.725», «volume up», «what am I
  listening to?», «play the last one again», «save the frequency». You can also type the same phrases.
  - It is experimental and can misunderstand. That is why, by voice, it asks before using AVOID, changing the mode, writing to the scanner (including the
    search range), saving or deleting.
  - The microphone is off until you turn it on. Recognition runs on your PC, without internet: your voice does not leave the PC and is not kept.
  - So far we have tested it with synthetic voices, not yet thoroughly with real people. A headset works better than loudspeakers.
- **Choice of waterfall colors:** Settings now has four color scales: amber (the usual one), blue with white signals, high contrast, and one
  designed for color-blind users. They apply at once, also to the rows already drawn. In the three new scales the noise in the RF waterfall
  stays dark even with a high GAIN, so weak signals stand out better.
- **Automatic skipping of channels without voice can now be turned off:** when the program skips an analog channel by itself, a strip tells
  you which one, why and when it comes back, with a link to turn the feature off. The box is also in Settings. If you already use the program it stays on
  as before; in a new installation it starts turned off.

### Improvements and fixes
- **AVOID on the wrong channel, our own fault, now fixed:** sometimes the channel the scanner had just moved to was skipped too. Now the program
  skips only the channel it was stopped on.
- **DMR map:** changing the language now also translates the buttons of a map that is already open; the label of whoever is transmitting
  always stays in front of the others.
- **Windows:** the list editor, the RF waterfall and the other separate windows open full screen. In the editor the buttons are on two rows,
  so they all fit.
- **English:** the RF waterfall title, «VISUAL GAIN» and the band names are now translated.

### The package is larger
Voice commands add about 250 MB to the download and 370 MB on disk. Recognition uses Whisper (OpenAI) with faster-whisper and CTranslate2: credits and licences are in
TERZE_PARTI.txt.

### Not yet tested live
The changes in this version were tested with a simulated scanner, not yet with a real SDS200. If something is wrong, write to us.

### PC requirements
- Windows 10/11 64-bit, 8 GB RAM, 4-core processor, 3 GB free disk space.
- Voice commands use about 600 MB of RAM only while they are on. A microphone is needed.
- With aircraft transcription on: 16 GB RAM and 4 cores or more. On a slower PC keep aircraft transcription off
  («On» box at the top right).

### Updating to this version
Keep the program folder in Documents or in C:\CiArpeSDS, not in «Program Files». From 1.0.12 on the program tells you: one click
on «Download and update», then answer Yes when it asks to copy your data. With many recordings the copy can take a few
minutes: you see the progress and can use the program meanwhile.
If the new version notice has never appeared for you, download this version by hand from this page and extract it into a new
folder next to the old one.
If the folder of an old version is in the Recycle Bin, restore it before updating, so that its recordings are copied. If
it is somewhere other than next to the program folder, copy the folders registrazioni, trascrizioni and backup_scanner
by hand next to the new CiArpeSDS.exe.
From versions before 1.0.12: extract the new version into a new folder.
