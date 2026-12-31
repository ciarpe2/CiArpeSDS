# CiArpeSDS

Lo scanner **Uniden SDS200** comandato dal PC sulla rete di casa: audio in rete, cascata RF dello scanner,
ricerca DA–A, lista dei canali con lettura/scrittura USB, registrazioni, avvisi e ascolto dal telefono.
Windows 10/11 a 64 bit; PC con almeno 8 GB di RAM, 4 core e 3 GB liberi (16 GB consigliati con la trascrizione aerei attiva).

## Versione attuale: 1.0.29 – prova gratuita 14 giorni, licenza 39 €

- Sito: https://www.criservizi.it/ciarpesds/ (anche https://ciarpe2.github.io/CiArpeSDS/)
- Download: https://github.com/ciarpe2/CiArpeSDS/releases/latest

Estrai lo ZIP e avvia `CiArpeSDS.exe`; al primo avvio scrivi l'indirizzo IP dello scanner. Guida completa:
tasto INFO nel programma. Windows può mostrare "Editore sconosciuto": *Ulteriori informazioni* → *Esegui
comunque*. La prova dura 14 giorni dal primo avvio; poi la licenza (39 € una tantum, PayPal) si attiva con il
pulsante ATTIVA (nella nota del pagamento scrivi «CiArpeSDS» e l'email che userai per attivare: il codice arriva
lì). Condizioni: https://ciarpe2.github.io/CiArpeSDS/condizioni.html

Video: https://youtu.be/bs3rdbW4-YA

Novità: [1.0.29](RELEASE_NOTES_1.0.29.md) · [1.0.28](RELEASE_NOTES_1.0.28.md) · [1.0.27](RELEASE_NOTES_1.0.27.md) · [1.0.26](RELEASE_NOTES_1.0.26.md) · [1.0.25](RELEASE_NOTES_1.0.25.md) · [1.0.24](RELEASE_NOTES_1.0.24.md) · [1.0.23](RELEASE_NOTES_1.0.23.md) · [1.0.22](RELEASE_NOTES_1.0.22.md) · [1.0.21](RELEASE_NOTES_1.0.21.md) · [1.0.20](RELEASE_NOTES_1.0.20.md) · [1.0.19](RELEASE_NOTES_1.0.19.md) · [1.0.18](RELEASE_NOTES_1.0.18.md) · [1.0.17](RELEASE_NOTES_1.0.17.md) · [1.0.16](RELEASE_NOTES_1.0.16.md) · [1.0.15](RELEASE_NOTES_1.0.15.md) · [1.0.14](RELEASE_NOTES_1.0.14.md) · [1.0.13](RELEASE_NOTES_1.0.13.md) · [1.0.12](RELEASE_NOTES_1.0.12.md) · [1.0.11](RELEASE_NOTES_1.0.11.md) · [1.0.10](RELEASE_NOTES_1.0.10.md) · [1.0.9](RELEASE_NOTES_1.0.9.md) · [1.0.8](RELEASE_NOTES_1.0.8.md) · [1.0.6](RELEASE_NOTES_1.0.6.md) · [1.0.5](RELEASE_NOTES_1.0.5.md) · [1.0.4](RELEASE_NOTES_1.0.4.md) · [1.0.1](RELEASE_NOTES_1.0.1.md) · [1.0.0](RELEASE_NOTES_1.0.0.md)

Contatti: ciarpeservizio@gmail.com

---

CiArpeSDS controls the Uniden SDS200 scanner from a Windows PC over the home network: network audio,
scanner RF waterfall, search, channel list editor (USB), recordings and phone listening. Free 14-day trial,
then a 39 € one-time licence.

**Current version: 1.0.29** ([release notes, English below the Italian](RELEASE_NOTES_1.0.29.md)): smoother RF waterfall in blue and white, choice among several lists stored in the scanner, timed AVOID no longer removes the permanent one, many fixes. From 1.0.28: voice commands in English and Italian (experimental, recognition runs on your PC), four waterfall color scales, AVOID no longer skips the wrong channel, automatic skipping can be turned off; larger download, 3 GB of free disk space needed;
1.0.27 brought: ADSBItalia map fixed (choosing an aircraft could close the program), ACARS double click opens the right flight, ACARS squelch notice, «Clear…» button for received messages, scanner firmware notice, transcription improvements (experimental);
1.0.26 brought: «View» and «Open» menus, ISS page, nearest airport on the airband, list import (CSV, CHIRP, RadioReference, SDR#, SDR++, Sentinel), ACARS decoder included, improved voice recognition while scanning, about 60 more airline callsigns including US and Canada (experimental);
1.0.25 brought: clear message if the program is in a folder where Windows does not allow writing (e.g. Program Files), more reliable new version notice;
1.0.24 brought: recordings, transcripts and scanner list backups are now copied when you update (if an old version is in the Recycle Bin, restore it before updating), APRS decoder confirmed with real stations;
1.0.23 brought: updating also copies the aircraft transcription package, window title in English, activation window accepts trial codes provided by the author;
1.0.22 brought: APRS stations on the map, clickable DMR callsigns, update notice every 6 hours, remaining Italian error messages translated;
1.0.21 brought: light MENU bar on the phone page, and the remaining Italian texts of the English version translated;
1.0.20 brought: audio now plays on iPad and iPhone in «Listen on your phone»;
1.0.19 brought: no more window freezing for a few seconds with many DMR radios;
1.0.18 brought fixes – no more «home» in Pescara on the map, window choices kept on closing, «blocchi.log» written if the window freezes;
1.0.17 brought the «🌐 Listen on your phone» button, also away from home, with Home screen icon; MENU selection bar and Close Call band bars in the SDS200 panel; the scanner is found by itself on the network; channel rename with one click; Discovery search hits with «Only new»; DMR list of the last 24 hours and clearer repeater map;
1.0.16 brought the «Data» button with marine DSC and APRS messages, longer stay on data channels, built-in APRS decoder (to be verified live), smoother window, tooltips on the right monitor;
1.0.15 brought a new drawn SDS200 front panel with every control working, audio graph that always scrolls, steady frequency and display while scanning, desktop shortcut that follows the new version;
1.0.14 brought a smooth audio waveform, an easy-to-see update notice, a DMR map that stays still while scanning and a Decoder tab fully in English;
1.0.13 brought a rebuilt noise reduction, an Adjustments window with automatic notch, Hold on DMR/P25 talkgroups, phone remote with PIN, smooth RF waterfall;
1.0.12 added the new version notice and one-click update. Extract the ZIP and run `CiArpeSDS.exe`; at first start type the scanner's IP address. Windows may show
"Unknown publisher": *More info* → *Run anyway*. To buy, write «CiArpeSDS» and your email in the PayPal note: the
activation code is sent there.
Website: https://www.criservizi.it/ciarpesds/en/ · Download: https://github.com/ciarpe2/CiArpeSDS/releases/latest
Video: https://youtu.be/bs3rdbW4-YA
Not affiliated with Uniden.
