<p align="center"><img src="docs/img/logo-networking.png" alt="iSINAPSi networKING" width="120"></p>

<h1 align="center">iSINAPSi™ networKING™</h1>
<p align="center"><b>Il coltellino svizzero per le reti</b> · per tecnici di rete · Windows e macOS · portable, nessuna installazione</p>

<p align="center">
  <a href="https://github.com/maloxplay/iSINAPSi-networKING/releases/tag/v0.1.0-alpha15"><img alt="Pre-release 0.1.0-alpha15 per Windows" src="https://img.shields.io/badge/pre--release-0.1.0--alpha15%20Windows-orange"></a>
  <a href="https://github.com/maloxplay/iSINAPSi-networKING/releases"><img alt="Ultima versione" src="https://img.shields.io/github/v/release/maloxplay/iSINAPSi-networKING?include_prereleases&label=versione&color=6D28D9"></a>
  <img alt="Windows 10 e 11 x64" src="https://img.shields.io/badge/Windows-10%201607%2B%20%7C%2011%20x64-0EA5E9">
  <img alt="macOS Intel e Apple Silicon" src="https://img.shields.io/badge/macOS-Intel%20%7C%20Apple%20Silicon%20(anteprima)-lightgrey">
  <img alt="Nessuna chiave di licenza" src="https://img.shields.io/badge/chiave%20di%20licenza-nessuna-B0FF00">
  <img alt="Non firmato digitalmente" src="https://img.shields.io/badge/firma%20digitale-no-lightgrey">
</p>

<p align="center"><a href="https://github.com/maloxplay/iSINAPSi-networKING/releases/tag/v0.1.0-alpha15"><b>⬇ Windows: scarica la 0.1.0-alpha15 (pre-release)</b></a> · <a href="https://github.com/maloxplay/iSINAPSi-networKING/releases/tag/v0.1.0-alpha7">macOS: 0.1.0-alpha7 (anteprima)</a></p>

> ## ⚠ Alpha per tecnici: leggi prima di usarla
> **Il programma è fornito «così com'è» (AS IS), senza garanzie di alcun tipo. Lo usi a tuo rischio.**
> È una versione **alpha** distribuita per **test, feedback e critiche migliorative** ed è riservata a **tecnici di rete qualificati**, solo su reti e apparati **propri o per i quali si ha l'autorizzazione** di chi li gestisce (artt. 615-ter, 615-quater, 617-quater c.p.).
> Alcune operazioni possono interrompere la connettività: prima di cambiare la configurazione di una scheda di rete o di un apparato annota quella attuale e assicurati di poterla ripristinare anche senza il programma.
> Nei limiti consentiti dalla legge (art. 1229 del codice civile) l'autore non risponde di danni diretti o indiretti, perdita di connettività, configurazioni errate, perdita di dati, uso improprio o non autorizzato; la limitazione non vale per dolo o colpa grave.
> Al primo avvio il programma chiede una **doppia accettazione**: la licenza d'uso 1.3 e, separatamente, le clausole ai sensi degli artt. 1341-1342 c.c. Testo completo: [LICENSE](LICENSE).

## Cos'è
Un'unica finestra in italiano con gli strumenti che un tecnico di rete usa sul campo: inventario della LAN, accesso agli apparati (SSH, Telnet, console seriale, web, RDP, VNC), cambio rapido della configurazione della scheda di rete con ritorno automatico, diagnostica, DNS e DNSSEC, speed test, calcolatori e report firmati per il cliente.
- **Niente azioni automatiche**: nessuna sonda all'avvio; ogni operazione parte da un clic e quelle che modificano il sistema mostrano prima i comandi esatti e chiedono conferma (UAC visibile su Windows).
- **Riservato**: nessuna telemetria, nessun aggiornamento automatico; le password restano solo in Gestione credenziali di Windows o nel Portachiavi di macOS, mai su file.
- **Sicurezza in sola lettura**: nessun tentativo di accesso con credenziali predefinite, nessun attacco.
- **Export** CSV, HTML e PDF con firma e timbro del tecnico facoltativo, mai aperti in automatico.
- **Portable**: un solo eseguibile .NET 10 per piattaforma (runtime incluso), dati nella cartella `iSINAPSi-networKING-Dati` accanto al programma. Exe normale, senza packer. Su Windows chiede i diritti di amministratore una sola volta all'avvio.
- **Terminatore**: zip portable a parte che trasforma qualsiasi computer Windows nell'altro capo della prova di banda sulla LAN, senza hardware dedicato.

## Galleria
| | |
|:---:|:---:|
| <img src="docs/img/dispositivi.png" alt="Dispositivi in rete" width="440"><br><sub><b>Dispositivi</b>: scansione rapida o approfondita, produttore dal MAC, porte e servizi, nuovi dispositivi</sub> | <img src="docs/img/scheda-di-rete.png" alt="Scheda di rete" width="440"><br><sub><b>Scheda di rete</b>: IP statico o DHCP, preset rapidi, anteprima dei comandi, ritorno automatico</sub> |
| <img src="docs/img/terminale.png" alt="Terminale" width="440"><br><sub><b>Terminale</b>: SSH con profilo di algoritmi sicuro, TOFU rigido, Telnet e console seriale</sub> | <img src="docs/img/traceroute-mtr.png" alt="Traceroute" width="440"><br><sub><b>Diagnostica</b>: ping continuo con grafico, traceroute in stile MTR, test porte e HTTP/TLS</sub> |
| <img src="docs/img/dns-dnssec.png" alt="DNS e DNSSEC" width="440"><br><sub><b>DNS e DNSSEC</b>: tutti i tipi di record, confronto fra resolver, record di posta</sub> | <img src="docs/img/speedtest-internet.png" alt="Speed test" width="440"><br><sub><b>Speed test</b>: Internet (Cloudflare o LibreSpeed) e LAN fra due PC</sub> |
| <img src="docs/img/primo-avvio-accettazione.png" alt="Primo avvio" width="440"><br><sub><b>Primo avvio</b>: licenza completa e doppia accettazione (artt. 1341-1342 c.c.)</sub> | |

Le schermate usano dati di esempio.

## Le funzioni della 0.1.0-alpha15
- **Novità 0.1.0-alpha15**: nuova sezione **SETTING REMOTI** per cambiare DNS primario, DNS secondario e gateway su più host Windows del dominio (caselle globali o valori individuali, scelta degli host con spunta, pulsante «Ripristina configurazione precedente…» evidenziato). In Informazioni si sceglie lo sfondo **bianco** o **nero** dei grafici negli export HTML e PDF. Nella mappa i comandi stanno in «▸ Strumenti mappa» (chiuso all'avvio); alla prima anteprima tutti i collegamenti sono grigi tratteggiati, poi si imposta dal menu a tendina il tipo (cablato continuo, blu o del colore della velocità; wireless viola tratteggiato) e un colore a mano, si spostano i dispositivi e si disegnano, cambiano ed eliminano collegamenti a mano (anche quelli rilevati, anche tutti insieme per ripartire da zero), con collegamenti aggiuntivi ridondanti; ci sono i tipi firewall, server, smartphone, centralino e controller con icona propria. Si salva e importa un file .mappa.json (formato 3; i formati 1 e 2 restano validi). Lo sfondo di stampa della mappa è bianco (predefinito) o nero. In interfaccia e report «PC» diventa «host». Solo Windows: non è prevista una build macOS della 0.1.0-alpha15; per Mac resta la 0.1.0-alpha7 (anteprima). **SETTING REMOTI non è ancora stato collaudato su un dominio Windows reale.**
- **Novità 0.1.0-alpha14.2**: diagnostica avanzata (Starlink locale, MTU/MSS, traceroute visuale, SNMP, VoIP, console), Interrompi/Esc su ogni operazione lunga (LLDP/CDP compreso), speed test e qualità della rete più precisi, correzione del crash della scansione porte, etichette delle porte neutre (9100: «Stampa di rete (RAW)»), e iSINAPSi networKING Terminatore per usare qualsiasi computer come altro capo della prova di banda. Solo Windows per ora: la 0.1.0-alpha14.2 per macOS arriverà dopo i test.
- **Dalla 0.1.0-alpha8**: scansione molto più veloce (rilevamento in due fasi, tabella ARP letta in blocco, dispositivi mostrati subito; una /24 in circa 1 secondo nelle prove invece di 12-30), nuovo pulsante «✦ Lampo» (solo rilevamento) e correzione dell'errore alla chiusura con la X.
- **Dispositivi**: scansione lampo (solo rilevamento), rapida (ping/ARP, DNS e NetBIOS, produttore dal MAC, porte principali) o approfondita (circa 1000 porte comuni, banner, titolo web, certificato TLS, SNMP v2c in sola lettura se indichi una community, mDNS, SSDP/UPnP), ritmo regolabile per non saturare le reti dei clienti, storico dei nuovi dispositivi, tasto destro per SSH, Telnet, web, RDP, VNC, ping, traceroute, Wake-on-LAN.
- **Terminale**: SSH con password, keyboard-interactive (anche OTP/MFA), chiavi OpenSSH/PEM e PPK v2/v3; algoritmi moderni di default e opzione «Apparati vecchi» segnalata; avviso se manca lo strict kex (Terrapin, CVE-2023-48795); Telnet e console seriale con predefiniti per produttore e BREAK.
- **Scheda di rete** (Windows): IPv4 statico o DHCP, gateway, DNS, MTU, metrica, VLAN ID se esposto dal driver, IP temporaneo con ritorno automatico, profili e preset.
- **Diagnostica**: ping continuo con jitter, traceroute MTR, DNS e DNSSEC, test porta TCP, test HTTP(S) con scadenza del certificato.
- **Manutenzione rete** (Windows): cache DNS e ARP, reset dello stack con salvataggio preventivo, profili Wi-Fi (senza leggere le chiavi), file hosts con backup.
- **Speed test**: Internet con Cloudflare o LibreSpeed, LAN fra due PC con server temporaneo protetto da token.
- **Calcolatori**: subnet e VLSM, VLAN con configurazioni di esempio, Wake-on-LAN.

Su **macOS** (anteprima, non ancora provata su un Mac reale) sono disponibili le funzioni in sola lettura, il terminale, la diagnostica, lo speed test e i calcolatori; le funzioni che modificano il sistema sono disattivate con un messaggio chiaro.

Elenco completo delle modifiche: [CHANGELOG](CHANGELOG.md).

## Download
| File | Sistema | Versione | Tipo |
|---|---|---|---|
| [`iSINAPSi-networKING-Portable-0.1.0-alpha15-win-x64.zip`](https://github.com/maloxplay/iSINAPSi-networKING/releases/download/v0.1.0-alpha15/iSINAPSi-networKING-Portable-0.1.0-alpha15-win-x64.zip) | Windows 10/11 x64 | [0.1.0-alpha15](https://github.com/maloxplay/iSINAPSi-networKING/releases/tag/v0.1.0-alpha15) | portable (zip) |
| [`iSINAPSi-networKING-Terminatore-Portable-0.1.0-alpha15-win-x64.zip`](https://github.com/maloxplay/iSINAPSi-networKING/releases/download/v0.1.0-alpha15/iSINAPSi-networKING-Terminatore-Portable-0.1.0-alpha15-win-x64.zip) | Windows 10/11 x64 | [0.1.0-alpha15](https://github.com/maloxplay/iSINAPSi-networKING/releases/tag/v0.1.0-alpha15) | portable (Terminatore) |
| [`iSINAPSi-networKING-Portable-0.1.0-alpha7-osx-arm64.zip`](https://github.com/maloxplay/iSINAPSi-networKING/releases/download/v0.1.0-alpha7/iSINAPSi-networKING-Portable-0.1.0-alpha7-osx-arm64.zip) | macOS Apple Silicon | [0.1.0-alpha7](https://github.com/maloxplay/iSINAPSi-networKING/releases/tag/v0.1.0-alpha7) | portable (.app in zip, anteprima) |
| [`iSINAPSi-networKING-Portable-0.1.0-alpha7-osx-x64.zip`](https://github.com/maloxplay/iSINAPSi-networKING/releases/download/v0.1.0-alpha7/iSINAPSi-networKING-Portable-0.1.0-alpha7-osx-x64.zip) | macOS Intel | [0.1.0-alpha7](https://github.com/maloxplay/iSINAPSi-networKING/releases/tag/v0.1.0-alpha7) | portable (.app in zip, anteprima) |

Non è prevista una build macOS della 0.1.0-alpha15; fino ad allora per Mac resta la 0.1.0-alpha7 (anteprima).

I file **non sono firmati digitalmente** (né notarizzati su macOS): verifica le impronte con [SHA256SUMS-0.1.0-alpha15.txt](SHA256SUMS-0.1.0-alpha15.txt) (Windows) e [SHA256SUMS-0.1.0-alpha7.txt](SHA256SUMS-0.1.0-alpha7.txt) (macOS). In PowerShell: `Get-FileHash .\nomefile.zip -Algorithm SHA256`; su macOS: `shasum -a 256 nomefile.zip`.
- **Windows**: estrai lo zip e avvia `iSINAPSi-networKING.exe` (un solo avviso UAC all'avvio). SmartScreen può mostrare «Windows ha protetto il PC»: dopo aver verificato l'impronta, «Ulteriori informazioni» › «Esegui comunque».
- **macOS**: estrai lo zip, poi Control-clic su «iSINAPSi networKING.app» › Apri (oppure `xattr -cr "iSINAPSi networKING.app"`). Istruzioni in `LEGGIMI-macOS.txt` nello zip.

## Requisiti
- Windows 11 x64 (anche ARM64 in emulazione) o Windows 10 x64 1607 o successivo. Runtime .NET 10 incluso. Su Windows 10 22H2 Home/Pro, fuori supporto Microsoft dal 14/10/2025, dovrebbe funzionare ma senza supporto ufficiale del runtime.
- macOS 12 o successivo, Intel o Apple Silicon (anteprima).
- Su Windows: diritti di amministratore chiesti una sola volta all'avvio (servono per le modifiche alla scheda di rete, il lampeggio porta, il firewall, il file hosts e le catture di sistema).

## Feedback e sicurezza
Segnalazioni e proposte: scheda *Issues* (modelli «Segnala un problema» e «Proponi un miglioramento»). Vulnerabilità: **non** aprire una issue pubblica, vedi [SECURITY](SECURITY.md).

## Licenza e marchi
Software distribuito con la licenza d'uso in [LICENSE](LICENSE) (EULA 1.3, legge italiana). Il codice sorgente non è distribuito in questo repository. iSINAPSi™ e networKING™ sono segni distintivi dell'autore, usati sempre insieme come «iSINAPSi networKING»; il progetto non è affiliato né collegato ad altre aziende, corsi o prodotti con nomi simili. I nomi di produttori e servizi citati (per esempio per indicare compatibilità con apparati o il servizio di speed test usato) appartengono ai rispettivi titolari e sono usati solo in modo descrittivo. Componenti di terze parti: [THIRD-PARTY-NOTICES](THIRD-PARTY-NOTICES.md).

<p align="center"><sub>iSINAPSi · powered by Manuele overnext</sub></p>
