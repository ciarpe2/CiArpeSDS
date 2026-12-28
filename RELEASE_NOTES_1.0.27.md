## CiArpeSDS 1.0.27

**English below** · Prova gratuita di 14 giorni, poi licenza 39 EUR · 14-day free trial, then a 39 EUR license

### Novità
- **Avviso firmware dello scanner:** quando esce un firmware principale nuovo per lo SDS200, una striscia verde lo dice e apre la pagina di
  Uniden. Il programma non installa niente: il firmware si aggiorna con Sentinel. Si spegne con la stessa casella delle nuove
  versioni, in Impostazioni.
- **Pagina Dati, tasto «Svuota…»:** cancella i messaggi, tutti o solo il tipo scelto in «Mostra», dopo una conferma. I messaggi
  cancellati non si recuperano; le registrazioni e l'elenco Attività restano.
- **Avviso per l'ACARS:** se lo squelch taglia l'inizio dei messaggi, la pagina Dati dice di mettere SQL a 0. Compare con il decoder ACARS
  acceso e lo scanner fermo su un canale ACARS. Rialza SQL quando torni alla voce o alla scansione.

### Miglioramenti e correzioni
- **Mappa aerei su Flightradar24:** il doppio clic su un messaggio ACARS e la marca scritta a mano (per esempio F-GZNB) aprono il volo giusto
  invece di una pagina di errore. Se l'aereo non è in volo, la mappa resta com'è e lo dice. Corretto anche per gli aerei leggeri
  riconosciuti dalla voce.
- **Mappa ADSBItalia (Aerei e Sonde), difetto nostro corretto:** scegliendo un aereo il riquadro restava vuoto e il programma poteva chiudersi. Ora l'aereo si
  apre. Se una mappa web si chiude da sola, il programma la riapre.
- **Riga sopra la mappa:** resta sempre di una sola altezza, quindi la mappa non cambia più misura quando cambia il testo.
- **Trascrizione aerei (sperimentale, solo inglese, può sbagliare):** l'inizio delle frasi lunghe si perde molto meno. La
  trascrizione ora parte anche se la accendi con lo squelch già aperto (SQL a 0), e con lo squelch
  sempre aperto non rielabora più volte la fine di ogni frase. Quando è spenta, il riquadro dice come accenderla.
  Se il pacchetto è nella cartella sbagliata, il programma dice da dove a dove spostarlo. Il pacchetto «Trascrizione aerei» non cambia: se lo hai già, non va riscaricato.
- **S-meter:** i pulsanti non ne coprono più il bordo destro quando la finestra è stretta.
- **Inglese:** cambiando lingua ora si traduce anche il testo grigio dei riquadri della trascrizione.

### ACARS
Un utente ha confermato la ricezione dal vivo su 131.725 MHz AM con SQL a 0.

### Non ancora provato dal vivo
L'avviso del firmware: comparirà con il prossimo firmware di Uniden. ACARS, avviso SQL e trascrizione con SQL a 0 sono stati provati
con uno SDS200E vero. Se qualcosa non va, scrivici.

### Requisiti del PC
- Windows 10/11 a 64 bit, 8 GB di RAM, processore a 4 core, 2 GB liberi su disco.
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
- **Scanner firmware notice:** when a new main firmware for the SDS200 is out, a green strip tells you and opens the Uniden page. The program
  does not install anything: you update the firmware with Sentinel. You can turn it off with the same box as new versions, in
  Settings.
- **Data page, «Clear…» button:** deletes the messages, all of them or only the type chosen in «Show», after asking you to confirm.
  Deleted messages cannot be recovered; recordings and the Activity list stay.
- **ACARS notice:** if the squelch cuts the start of the messages, the Data page tells you to set SQL to 0. It appears with the ACARS decoder
  on and the scanner held on an ACARS channel. Raise SQL again when you go back to voice or to scanning.

### Improvements and fixes
- **Aircraft map on Flightradar24:** double-clicking an ACARS message, or typing a registration (for example F-GZNB), opens the right flight
  instead of an error page. If the aircraft is not flying, the map stays as it is and tells you. Also fixed for light aircraft
  recognised from the voice.
- **ADSBItalia map (Aircraft and Sondes), our own fault, now fixed:** choosing an aircraft left the panel empty and the program could close. Now the aircraft
  opens. If a web map closes by itself, the program opens it again.
- **Line above the map:** it always keeps the same height, so the map no longer changes size when the text changes.
- **Aircraft transcription (experimental, English only, can be wrong):** the start of long transmissions is lost much less often.
  Transcription now also starts if you turn it on with the squelch already open (SQL at 0), and with the
  squelch always open it no longer processes the end of each phrase several times. When it is off, the panel says how to turn it on. If the package is in the wrong folder, the program says where to move it from and
  to. The «Trascrizione aerei» package has not changed: if you already have it, you need not download it again.
- **S-meter:** the buttons no longer cover its right edge when the window is narrow.
- **English:** changing the language now also translates the grey text in the transcription panels.

### ACARS
A user has confirmed live reception on 131.725 MHz AM with SQL set to 0.

### Not yet tested live
The firmware notice: it will show up with the next Uniden firmware. ACARS, the squelch notice and the transcription with SQL at 0 were
tested with a real SDS200E. If something is wrong, write to us.

### PC requirements
- Windows 10/11 64-bit, 8 GB RAM, 4-core processor, 2 GB free disk space.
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
