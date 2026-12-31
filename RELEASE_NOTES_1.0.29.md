## CiArpeSDS 1.0.29

**English below** · Prova gratuita di 14 giorni, poi licenza 39 EUR · 14-day free trial, then a 39 EUR license

### Novità
- **Cascata RF più uniforme:** la cascata grande ora ha l'aspetto di quella nel display dello scanner, con il fondo scuro e il fruscio appena
  visibile. È l'AUTO, acceso di partenza: il GAIN rinforza solo i segnali, non il fondo.
  - I segnali deboli si distinguono ancora dal fruscio, ma con AUTO sono meno luminosi di prima. Per vederli di più alza il GAIN, oppure regola a mano.
  - Un segnale che riempie quasi tutta la banda con AUTO resta scuro: per vederlo regola a mano.
  - Se muovi REF o FLOOR passi alla regolazione a mano. Premi di nuovo AUTO per tornare all'aspetto normale.
- **Colori di partenza: blu, azzurro e bianco.** Anche lo spettro sopra la cascata e la forma d'onda della voce seguono i colori scelti. Il rosso nella
  forma d'onda indica sempre che l'audio è vicino al massimo.
- **Più liste nello scanner:** leggendo le liste, se sono più di una il programma chiede quale aprire nell'editor e quali vedere nella schermata
  principale, anche più di una insieme. Puoi cambiare scelta ogni volta che le rileggi. Salva una copia sul PC: lo scanner non viene toccato.

### Se aggiorni da una versione precedente
- **Usavi la scala ambra?** Al primo avvio passa al blu, una volta sola. Per riaverla: Impostazioni, «Colori della cascata», «Ambra». Poi resta.
  Se avevi scelto un'altra scala non cambia.
- **AUTO della cascata RF** si accende una volta sola. I tuoi REF e FLOOR tornano spegnendolo.
- **Ascolti dal telefono con il PIN?** Dopo l'aggiornamento il telefono lo chiede ancora una volta, poi lo ricorda.

### Miglioramenti e correzioni
- **REF e FLOOR persi con AUTO, difetto nostro corretto:** accendendo AUTO i valori scelti a mano andavano persi. Ora si ritrovano, anche dopo aver
  chiuso il programma.
- **Alto contrasto e daltonici:** con AUTO i segnali deboli risaltano di più.
- **Display dello scanner:** il riempimento dello spettro ora segue la sua traccia.
- **Comandi a voce (sperimentale):** più modi per dire di fermarsi, per esempio «ferma la frequenza», «blocca il canale», «resta su questa frequenza».
  Le domande sono più corte e si risponde con sì, no o con la frase. Il programma cerca prima una voce femminile di Windows nella tua lingua.
  Resta una funzione sperimentale e può capire male.
- **Risposte a voce:** la voce di Windows ora si ascolta con lo stesso sistema dell'audio dello scanner, non più con quello usato prima, che in qualche
  caso poteva chiudere il programma. Alla chiusura del programma la voce viene fermata per prima.
- **AVOID a tempo e permanente:** l'AVOID a tempo del programma poteva togliere quello permanente messo sullo scanner. Ora il programma rilegge lo stato
  del canale prima di metterlo e prima di toglierlo. Se lo scanner rifiuta il comando, il segno di escluso sparisce subito.
- **«Ultimo» e «Ascolti»:** si aggiornano anche per i siti dei sistemi trunk e per le frequenze che lo scanner arrotonda al suo passo.
- **Editor della lista:** alla chiusura il programma chiede se salvare le modifiche. «Modalità USB» non le cancella più. La rotellina del mouse non
  cambia più le celle. Un solo Annulla rimette tutte le righe eliminate insieme.
- **Nomi delle liste:** virgolette e lettere accentate nei nomi non rovinano più la lista.
- **Aggiornamento:** passano alla versione nuova anche le liste aggiuntive e la lista di esempio che hai modificato.
- **Impostazioni:** si salvano in modo più sicuro. Un file rovinato viene messo da parte, non perso.
- **RIPRENDI:** dopo un ascolto diretto torna alla scansione. I profili trattano bene anche i sistemi con lo stesso nome.
- **Registrazione:** accesa durante una trasmissione, ora parte subito.
- **Mappe:** la posizione di un sito trunk vale per tutte le sue frequenze. Un volo si riapre anche dopo essere tornati alla tua zona.
- **Pagina per il telefono:** più protetta contro chi prova a indovinare il PIN.

### Non ancora provato dal vivo
- I comandi a voce aggiornati non sono ancora stati provati a fondo con persone vere.
- Le correzioni di AVOID e la scelta fra più liste sono state provate con uno scanner simulato, non ancora con uno SDS200 vero.

Se qualcosa non va, scrivici.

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
- **Smoother RF waterfall:** the large waterfall now looks like the one on the scanner display, with a dark background and barely visible noise.
  This is AUTO, on by default: GAIN strengthens the signals only, not the background.
  - Weak signals still stand out from the noise, but with AUTO they are less bright than before. To see them better raise GAIN, or adjust by hand.
  - A signal that fills almost the whole band stays dark with AUTO: to see it, adjust by hand.
  - Moving REF or FLOOR switches to manual. Press AUTO again to go back to the normal look.
- **Default colors: blue, light blue and white.** The spectrum above the waterfall and the voice waveform also follow the colors you choose. Red in the
  waveform always means the audio is close to its maximum.
- **Several lists in the scanner:** when you read the lists and there is more than one, the program asks which one to open in the editor and which ones
  to show on the main screen, even several together. You can choose again each time you read them. It saves a copy on the PC: the scanner is not changed.

### If you update from an earlier version
- **Were you using the amber scale?** At the first start it changes to blue, once only. To get it back: Settings, «Waterfall colors», «Amber». After
  that it stays. If you had chosen another scale, it does not change.
- **AUTO in the RF waterfall** is turned on once only. Your REF and FLOOR come back when you turn it off.
- **Do you listen on your phone with the PIN?** After the update the phone asks for it once more, then remembers it.

### Improvements and fixes
- **REF and FLOOR lost with AUTO, our own fault, now fixed:** turning AUTO on lost the values you had set by hand. Now they come back, even after
  closing the program.
- **High contrast and color-blind scales:** with AUTO, weak signals stand out more.
- **Scanner display:** the spectrum fill now follows its trace.
- **Voice commands (experimental):** more ways to tell it to stop, for example «hold the frequency», «lock the channel», «stay on this frequency».
  Questions are shorter and you answer yes, no or with the phrase. The program first looks for a female Windows voice in your language.
  It is still experimental and can misunderstand.
- **Spoken answers:** the Windows voice now plays through the same system as the scanner audio, no longer through the one used before, which in some
  cases could close the program. When you close the program the voice is stopped first.
- **Timed and permanent AVOID:** the program's timed AVOID could remove the permanent one set on the scanner. Now the program reads the channel state again
  before setting it and before removing it. If the scanner refuses the command, the avoided mark goes away at once.
- **«Last» and «Heard»:** they now also update for the sites of trunked systems and for frequencies the scanner rounds to its own step.
- **List editor:** when you close the program it asks whether to save your changes. «USB mode» no longer deletes them. The mouse wheel no longer
  changes the cells. A single Undo puts back all the rows deleted together.
- **List names:** quotes and accented letters in names no longer damage the list.
- **Updating:** your additional lists and the example list you changed now move to the new version too.
- **Settings:** they are saved more safely. A damaged file is put aside, not lost.
- **RESUME:** after listening directly to a frequency it goes back to scanning. Profiles also handle systems with the same name.
- **Recording:** when turned on during a transmission, it now starts at once.
- **Maps:** the position of a trunked site applies to all its frequencies. A flight opens again even after going back to your area.
- **Phone page:** better protected against people trying to guess the PIN.

### Not yet tested live
- The updated voice commands have not yet been tested thoroughly with real people.
- The AVOID fixes and the choice among several lists were tested with a simulated scanner, not yet with a real SDS200.

If something is wrong, write to us.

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
