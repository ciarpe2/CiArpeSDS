## CiArpeSDS 1.0.26

**English below** · Prova gratuita di 14 giorni, poi licenza 39 EUR · 14-day free trial, then a 39 EUR license

### Novità
- **Menu «Vista» e «Apri»:** in «Vista» scegli quali riquadri vedere, e «Mostra tutto» li rimette. «Apri» porta a mappa
  aerei a tutta finestra, pagina DMR, pannello SDS200 grande, waterfall, editor delle liste e ascolto dal telefono. Se non
  li usi, tutto resta visibile e al suo posto.
- **Finestra a metà schermo:** nascondendo una colonna, per esempio la mappa, il programma sta in 960 punti senza barra di
  scorrimento. I testi dei pulsanti si rimpiccioliscono invece di essere tagliati.
- **Pagina ISS:** passaggi dei prossimi due giorni, avviso 10 minuti prima, sintonia su 145.800 e 145.825 MHz NFM con ritorno
  alla scansione, planisfero che segue la stazione.
- **Aeroporto più vicino:** sulla banda aerea (118-137 MHz AM) compaiono aeroporto, servizio, distanza e direzione. È
  un'indicazione basata sulla vicinanza a casa tua.
- **Importa lista:** l'editor legge frequenze da CSV, CHIRP, RadioReference, SDR#, SDR++ e Sentinel, con anteprima e copia
  di sicurezza. Prima di scrivere nello scanner una lista importata, controllala.
- **Decoder ACARS incluso:** messaggi degli aerei su 131.725 MHz AM e altri canali ACARS, senza programmi aggiuntivi.
- **Distanza e direzione da casa** sulla mappa DMR per ponti, radioamatori e stazioni APRS («~» = posizione indicativa), con
  etichette «tutte» o «solo attive».
- **Mappa aerei ⛶:** ora occupa tutta la finestra. Esc per tornare.
- **Altre scelte:** pulsanti dorati (Impostazioni), ingrandimento della forma d'onda, pulsante CHANNEL più evidente.

### Miglioramenti e correzioni
- **Voce nella scansione:** il riconoscimento della voce è più preciso: meno soste su fruscio e portanti, meno voci saltate.
- **Canali sempre aggiornati:** quando lo scanner torna dopo un'interruzione, i canali vengono riletti. Prima, dopo una
  modifica fatta da fuori, un canale poteva aprirsi con il modo sbagliato.
- **RIPRENDI** ora funziona anche dopo una sintonia rapida.
- **Trascrizione aerei (sperimentale, solo inglese, può sbagliare):** riconosciuti i nomi radio di circa 60 compagnie in più, con
  quelle di Stati Uniti e Canada (Southwest, JetBlue, Alaska, SkyWest, Delta…), i numeri detti a gruppi («american twelve thirty
  four» = AAL1234) e le marche private come N345AB. Il modello vocale è quello di prima: il
  pacchetto «Trascrizione aerei» non cambia e non va riscaricato.
- **Inglese:** tradotti i messaggi della mappa aerei e del riconoscimento dei voli.
- **Modalità USB** per la scrittura della lista: dura 90 secondi.
- **Condizioni d'uso** aggiunte in LEGGIMI.txt, con l'elenco di ciò che il programma scrive sul PC per contare i giorni di prova.
- Il programma ora è compilato in codice macchina. Il primo avvio dopo l'installazione può essere più lento (nelle prove fino
  a mezzo minuto, di più su un PC carico): aspetta senza riaprirlo. Dal secondo avvio la velocità è quella di prima.

### Non ancora provato dal vivo
Con lo scanner vero: menu «Vista» e «Apri», nuovo riconoscimento della voce, sintonia della ISS e scrittura di una lista
importata. Il decoder ACARS è stato provato su registrazioni e segnali costruiti, non ancora in ascolto diretto. Compagnie americane, numeri a
gruppi e marche N sono stati provati su frasi scritte da noi, non su traffico americano vero. Se qualcosa
non va, scrivici.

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
- **«View» and «Open» menus:** in «View» you choose which panels to see, and «Show everything» brings them back. «Open» takes you
  to the full-window aircraft map, DMR page, large SDS200 panel, waterfall, list editor and listening on your phone. If you
  don't use them, everything stays visible and in its place.
- **Half-screen window:** hide a column, for example the map, and the program fits in 960 points with no scroll bar. Button
  texts get smaller instead of being cut off.
- **ISS page:** passes for the next two days, a notice 10 minutes before, tuning to 145.800 and 145.825 MHz NFM with return to
  scanning, and a world map that follows the station.
- **Nearest airport:** on the airband (118-137 MHz AM) you see airport, service, distance and direction. It is an indication
  based on how close it is to your home.
- **Import a list:** the editor reads frequencies from CSV, CHIRP, RadioReference, SDR#, SDR++ and Sentinel, with a preview and a
  backup copy. Check an imported list before writing it to the scanner.
- **ACARS decoder included:** aircraft messages on 131.725 MHz AM and other ACARS channels, with no extra programs.
- **Distance and direction from home** on the DMR map for repeaters, amateur stations and APRS stations («~» = approximate
  position), with «all» or «active only» labels.
- **Aircraft map ⛶:** it now fills the whole window. Press Esc to go back.
- **More choices:** golden buttons (Settings), waveform zoom, clearer CHANNEL button.

### Improvements and fixes
- **Voice while scanning:** voice recognition is more accurate: fewer stops on noise and carriers, fewer voices skipped.
- **Channels always up to date:** when the scanner comes back after an interruption, the channels are read again. Before, after a
  change made outside the program, a channel could open in the wrong mode.
- **RESUME** now also works after quick tuning.
- **Aircraft transcription (experimental, English only, can be wrong):** the radio names of about 60 more airlines are recognised,
  including the US and Canada (Southwest, JetBlue, Alaska, SkyWest, Delta…), numbers said in groups («american twelve thirty
  four» = AAL1234) and private registrations such as N345AB. The voice model is the same as before: the
  «Trascrizione aerei» package has not changed and need not be downloaded again.
- **English:** the messages of the aircraft map and of flight recognition are translated.
- **USB mode** for writing the list lasts 90 seconds.
- **Terms of use** added to LEGGIMI.txt, with a list of what the program writes on the PC to count the trial days.
- The program is now compiled to machine code. The first start after installing can be slower (up to half a minute in our
  tests, longer on a busy PC): wait, don't open it again. From the second start the speed is the same as before.

### Not yet tested live
With the real scanner: the «View» and «Open» menus, the new voice recognition, ISS tuning and writing an imported list. The
ACARS decoder was tested on recordings and built signals, not yet on live reception. US airlines, grouped numbers and N
registrations were tested on sentences we wrote, not on real US traffic. If something is wrong, write to us.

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
