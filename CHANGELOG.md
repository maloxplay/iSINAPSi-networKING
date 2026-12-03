# Changelog
Tutte le modifiche rilevanti di iSINAPSi™ networKING™. Formato ispirato a [Keep a Changelog](https://keepachangelog.com/it-IT/1.1.0/); versioni secondo [Semantic Versioning](https://semver.org/lang/it/).

## [0.1.0-alpha15] – 2026-12-03 · solo Windows

### SETTING REMOTI
- Nuova sezione: cambio di DNS primario, DNS secondario e gateway su più host Windows del dominio, da remoto, con le credenziali dell'utente già connesso (nessuna password salvata). Destinazioni: elenco di IP, intervalli e reti CIDR (fino a 1024 host), importazione dalla scansione, voce nel tasto destro dei dispositivi.
- WMI/CIM remoto (`Win32_NetworkAdapterConfiguration`) via DCOM (predefinito) o WinRM, con Windows PowerShell 5.1. «Prova» (sola lettura e anteprima) → conferma esplicita → prima i DNS, poi il gateway, poi rilettura → registro JSON per il ripristino. Solo la scheda attiva con l'IP indicato; schede in DHCP saltate (opzione esplicita per i soli DNS).
- Caselle globali per scegliere quali parametri cambiare; valori individuali per host con controllo per riga e pulsante «Usa valori globali».
- Elenco «Host da includere» con casella di spunta, comandi Tutti / Nessuno / Inverti / Solo raggiungibili / Solo con porta 135/445, filtro, Maiusc+clic e Ctrl+clic. Solo gli host spuntati entrano in Prova, Applica e Ripristino.
- Pulsante evidenziato «Ripristina configurazione precedente…» accanto ad «Applica…», acceso appena esiste un registro; anteprima, conferma, solo sugli host spuntati.
- Report CSV/HTML/PDF con i parametri effettivi di ogni host e timbro del tecnico.
- **SETTING REMOTI non è ancora stato collaudato su un dominio Windows reale.**

### Mappa di rete: strumenti a scomparsa, collegamenti e file
- **Strumenti a scomparsa**: tutti i comandi sopra la mappa (scheda di rete, rilevamento, esporta CSV/HTML/PDF, vista e layout, selezione, salva/importa/stampa, aiuto, «Elimina tutti i collegamenti» e pannello «Collegamento») stanno in «▸ Strumenti mappa», chiuso all'avvio: resta una sola riga compatta e la mappa usa quasi tutta l'altezza. Si riapre con un clic (e da solo quando parte un rilevamento).
- **Prima anteprima**: tutti i collegamenti sono **grigi tratteggiati**. Il programma non indovina tipo né velocità, nemmeno per la scheda locale, e non scrive commenti come «tipo non rilevato».
- Clic su un **dispositivo**: menu a tendina per il tipo (router/gateway, switch, access point, firewall, server, host/client, smartphone, stampante, telefono/VoIP, centralino (PBX), controller (Wi-Fi/AP), NAS, Starlink, telecamera, sconosciuto), ciascuno con la sua icona in stile Matrix; «Collega a…», «Copia» (IP, MAC, nome) ed «Elimina i collegamenti di questo dispositivo». La scelta è persistente e compare in legenda, tabelle ed export (CSV, HTML, PDF, PNG, SVG).
- Clic su un **collegamento**: menu per il tipo (predefinito grigio tratteggiato / cablato / wireless). **Cablato** = linea continua, blu o del colore della **velocità** scelta (10M / 100M / 1G / 2,5G / 10G; il viola resta al wireless); **wireless** = viola tratteggiato; in ogni caso si può scegliere un colore a mano. «Elimina questo collegamento» funziona su **qualsiasi** linea, anche rilevata: il dispositivo resta senza collegamento a monte e **non** torna al gateway.
- **Modifica a mano**: trascina i dispositivi per spostarli; «Collega dispositivi» (barra) o «Collega a…» (menu) disegnano una linea con due clic; «Cambia apparato a monte…» sposta il collegamento principale. Un dispositivo può **non avere nessun collegamento**. Il **secondo** collegamento disegnato su un dispositivo è un **collegamento aggiuntivo (ridondante)**, con tipo, velocità e colore propri; fra gli stessi due dispositivi non si duplica. «**Elimina tutti i collegamenti**» (con conferma) riparte da zero, i dispositivi restano. Il collegamento principale resta un albero (nessun ciclo); i collegamenti aggiuntivi non hanno questo vincolo. Limite: il layout automatico (Albero/Stella) segue solo i collegamenti principali; i dispositivi senza collegamento vanno in una fila sotto la mappa.
- **Salva mappa** / **Salva come…** in un file `.mappa.json` (formato 3: collegamenti a mano, dispositivi senza collegamento, collegamenti ridondanti, tipo, velocità, colori, sfondo di stampa) e **Importa mappa…**. Le mappe precedenti (formati 1 e 2, anche senza versione) restano valide; i tipi dedotti automaticamente dalle versioni precedenti non vengono più mostrati, quelli impostati a mano restano. Un file vuoto o danneggiato viene rifiutato senza chiudere il programma.
- La legenda e le didascalie mostrano solo i tipi e le velocità realmente presenti, compresi i colori personalizzati.
- **Sfondo stampa** (accanto a Stampa A4/Orizzontale e nell'anteprima di stampa): **Bianco** (predefinito, risparmia inchiostro) o **Nero** (Matrix) per stampa, PDF, PNG e SVG della mappa; la scelta è salvata nelle impostazioni e nel file `.mappa.json`. A schermo la mappa resta scura.
- **Tasto destro → Copia** nelle schede di rete (nome, IP, MAC, gateway, DNS, riga e tabella), nell'elenco dei dispositivi (IP, MAC, nome host, produttore, riga con tabulazioni), nelle tabelle (Wi-Fi, «Collegamenti tra apparati») e nel menu dispositivo della mappa.
- **Schede di rete**: un «gateway» fuori dalla sottorete della scheda (tipico della scheda virtuale ZeroTier) non è più mostrato come gateway predefinito né validato come errore; networKING non riattiva mai da solo una scheda virtuale (se ZeroTier One la riattiva, è il servizio ZeroTier a farlo, e il programma lo segnala).

### Sfondo dei grafici negli export
- In Informazioni si sceglie lo sfondo Bianco (predefinito, adatto alla stampa) o Nero per tutti gli export HTML e PDF che contengono grafici; palette adattata. Impostazione persistente. Il CSV non ha grafici; i grafici a schermo restano sul tema scuro.

### Altre modifiche
- In tutta l'interfaccia e nei report la parola «PC» è sostituita da «host» (restano i nomi propri e le citazioni tecniche).

### Pacchetti
- **Windows x64**: `iSINAPSi-networKING-Portable-0.1.0-alpha15-win-x64.zip` (25.584.805 byte, SHA-256 `d16f94687edd4cd554e9c83089eccc7dfe2d8b9416ad5c278149b91e8bd34ea1`) e `iSINAPSi-networKING-Terminatore-Portable-0.1.0-alpha15-win-x64.zip` (16.219.914 byte, SHA-256 `6a1303eb80b1348e603a914b1edc38951e1d4717954a7347e50bd3655be00d05`), con `SHA256SUMS-0.1.0-alpha15.txt`. Non è prevista una build macOS della 0.1.0-alpha15; per Mac resta la 0.1.0-alpha7 (anteprima).
- I file non sono firmati digitalmente; SmartScreen può chiedere «Ulteriori informazioni» › «Esegui comunque» dopo la verifica dell'impronta.

### Test
- 1.957 controlli automatici del nucleo e 1.466 dell'interfaccia, tutti superati (commit `d6aa4b3b44beafb0412230a4a64f52b8b650e64a` nel repository dei sorgenti).

## [0.1.0-alpha14.2] – 2026-12-01 · solo Windows

### Diagnostica avanzata
- Nuova sezione: diagnostica Starlink locale (solo la richiesta ufficiale sul dispositivo in rete), MTU/MSS, traceroute visuale, lettore SNMP v1/v2c (community chiesta e mai salvata in chiaro), analisi VoIP (SIP/RTP, jitter RFC 3550, MOS con E-model G.107), console interna e qualche easter egg di laboratorio.
- Ogni scheda ha la barra con percentuale reale e tempo, e l'esportazione CSV/HTML/PDF con il timbro del tecnico.

### Interrompi / Esc
- Ogni operazione lunga si ferma con «Ferma»/«Interrompi» o con il tasto Esc (nella pagina visibile). I risultati già raccolti restano visibili ed esportabili.
- LLDP/CDP: durata configurabile (predefinito 65 s). «Interrompi» ferma subito la cattura di sistema, mostra i vicini già ricevuti e permette l'export parziale; i file temporanei vengono puliti anche chiudendo il programma.

### Speed test e qualità della rete
- Latenza presa dal tempo di connessione TCP, non da una richiesta completa; flussi (8–16) e durata adattivi finché la velocità si stabilizza; si ricordano gli ultimi server e si provano prima quelli italiani più vicini.
- Qualità della rete: misura del percorso (ICMP e connessione TCP), jitter secondo RFC 3550; il cronometro della connessione copre solo il collegamento.

### iSINAPSi networKING Terminatore
- Zip portable a parte: trasforma qualsiasi computer Windows in un endpoint/server per la prova di banda e throughput sulla LAN, fra due macchine vere, senza hardware dedicato. Protocollo di iperf3 sulla porta 5201, scritto da zero; regola del firewall proposta all'avvio e tolta all'uscita.

### Correzioni
- Scansione porte: un aggiornamento della barra da un thread di lavoro chiudeva il programma dopo pochi secondi. La barra è ora utilizzabile da qualsiasi thread; la scansione è più robusta e «Ferma» a metà non lascia eccezioni.
- Se un errore non recuperabile chiude comunque il programma, i dettagli finiscono in `Log\Diagnostica\crash-AAAA-MM-GG_HHMMSS.log` (cartella dati); su Windows compare un messaggio con il percorso e al riavvio una notifica lo ricorda.
- Etichette delle porte neutre: 8291/8728/8729 (gestione e API del router) e 9100 «Stampa di rete (RAW)».

### Pacchetti
- **Windows x64**: `iSINAPSi-networKING-Portable-0.1.0-alpha14.2-win-x64.zip` (25.492.688 byte, SHA-256 `af9f141b1e32a250acdc519bbc246b2b3298a8c7cdf1c99fc399a32a0f873eba`) e `iSINAPSi-networKING-Terminatore-Portable-0.1.0-alpha14.2-win-x64.zip` (16.217.279 byte, SHA-256 `a8afdfc14ae5c17209858a0628ac6519b942b27c64834f56874f9df3bbd82b6b`), con `SHA256SUMS-0.1.0-alpha14.2.txt`. La 0.1.0-alpha14.2 per macOS sarà pubblicata dopo i test; per Mac resta la 0.1.0-alpha7 (anteprima).
- Da questa versione il programma chiede i diritti di amministratore **una sola volta all'avvio**.

### Test
- 1.957 controlli automatici del nucleo e 1.466 dell'interfaccia, tutti superati (commit `d6aa4b3b44beafb0412230a4a64f52b8b650e64a` nel repository dei sorgenti).

## [0.1.0-alpha8] – 2026-11-30 · solo Windows

### Scansione più veloce
- **Rilevamento in due fasi** come gli scanner più rapidi: prima tutti gli indirizzi (256 in parallelo, ping con timeout breve), poi nome DNS, NetBIOS, porte e SNMP solo degli host vivi, in parallelo tra loro e appena ciascun host è trovato.
- **Tabella ARP del sistema letta in blocco** (Windows GetIpNetTable2; macOS un solo «arp -an») al posto di una richiesta ARP bloccante (SendARP) per ogni indirizzo, che con 256 indirizzi in parallelo esauriva i thread: nelle prove una /24 passa da 12-30 secondi a circa 1 secondo, con gli stessi dispositivi trovati, compresi quelli che bloccano il ping.
- Fuori dalla subnet locale, chi non risponde al ping viene cercato sulle porte TCP 80, 443, 445, 22, 3389 (aperta o rifiutata = acceso).
- I dispositivi **compaiono subito** in tabella e si completano mentre la scansione prosegue; interfaccia aggiornata a blocchi; avanzamento reale, tempo trascorso e Ferma.
- Nuovo profilo **«✦ Lampo»**: solo rilevamento (ping, tabella ARP, TCP di riserva, produttore dal MAC, nome DNS), niente porte né NetBIOS.

### Correzioni
- Chiusura con la X: con il modulo Terminale mai aperto compariva «⚠ Errore: Object reference not set to an instance of an object.» e la finestra restava aperta. Ora ogni passo della chiusura è protetto, la finestra si chiude sempre e una scansione in corso viene fermata.

### Pacchetti
- Solo **Windows x64** (`iSINAPSi-networKING-Portable-0.1.0-alpha8-win-x64.zip`, `SHA256SUMS-0.1.0-alpha8.txt`). La 0.1.0-alpha8 per macOS sarà pubblicata dopo i test; per Mac resta la 0.1.0-alpha7.

### Test
- 623 test del nucleo, 248 dell'interfaccia (anche chiusura con la X e chiusura durante una scansione) e 17 test SSH live, tutti superati. Misure prima/dopo su una rete di prova con il comportamento ARP di Windows simulato; prova di avvio e chiusura dell'exe sotto Wine.

## [0.1.0-alpha7] – 2026-11-29 · prima versione pubblicata

### Licenza e primo avvio
- **Doppia accettazione obbligatoria al primo avvio**: testo completo della licenza, poi due caselle distinte: 1) licenza d'uso con esclusione di garanzia e limitazione di responsabilità; 2) approvazione specifica delle clausole 4, 5.2, 6, 7, 8.5, 14.2 e 15.2 ai sensi degli artt. 1341-1342 c.c. Senza entrambe il programma si chiude. L'accettazione è registrata in `Accettazione.txt` nella cartella dati e viene richiesta di nuovo quando cambia la versione del testo.
- Licenza d'uso **1.3**: accettazione al primo avvio descritta nel preambolo; §17 con le versioni portable per macOS.

### Pacchetti
- Solo **zip portable**: Windows x64, macOS Intel (osx-x64) e macOS Apple Silicon (osx-arm64), con `SHA256SUMS-0.1.0-alpha7.txt`.
- **Pacchetti più leggeri**: trimmer .NET in modalità `partial` (riduce il runtime e le librerie marcate come riducibili; gli assembly caricati via XAML o riflessione sono preservati), simboli rimossi, zip con compressione massima. Zip Windows da circa 49 MB a circa 25 MB, zip macOS da circa 48-50 MB a circa 25-26 MB. Exe .NET normale, `asInvoker`, senza packer.
- Compilazione automatica dei tre pacchetti con GitHub Actions.

### SSH
- Profilo di algoritmi sicuro di default: niente `ssh-rsa` (SHA-1), Diffie-Hellman group1/group14-sha1/gex-sha1, CBC, 3DES, `hmac-sha1*`; preferenza AEAD poi CTR, MAC EtM SHA-2. Opzione di sessione **«Apparati vecchi»**, chiaramente segnalata.
- Avvisi in sessione se manca lo strict kex (Terrapin, CVE-2023-48795) o se viene negoziato un algoritmo debole.
- **TOFU rigido**: al cambio della chiave (o del tipo di chiave) la connessione resta bloccata finché non si ribatte l'host; chiave pubblica intera salvata; migrazione dei vecchi `known_hosts`.
- Passphrase per le chiavi cifrate (salvabile nell'archivio credenziali), keyboard-interactive con un campo per ogni prompt (OTP/MFA), chiavi PPK v2/v3 di PuTTY oltre a OpenSSH/PEM.

### macOS (anteprima)
- Portable Intel e Apple Silicon: `.app` in zip, non firmato né notarizzato. Letture senza privilegi (interfacce, ARP, `/dev/cu.*`, Wi-Fi associato, Portachiavi); modifiche di sistema disattivate con un messaggio chiaro. Interfaccia non ancora provata su un Mac reale.

### Test
- 602 test automatici del nucleo, 227 dell'interfaccia (Avalonia.Headless) e 17 test SSH live contro OpenSSH locale, tutti superati. Prova di fumo dell'exe Windows ridotto sotto Wine e della build ridotta su Linux (accettazione, tutti i moduli, scansione, report PDF).

## Versioni precedenti (0.1.0-alpha … 0.1.0-alpha6) · non pubblicate
Sviluppo interno: scansione rapida e approfondita, terminale SSH/Telnet/seriale, scheda di rete con ritorno automatico, diagnostica, DNS e DNSSEC, manutenzione rete, speed test Internet e LAN, calcolatori subnet/VLSM/VLAN, timbro del tecnico, esportazioni CSV/HTML/PDF con «Apri file» e «Apri cartella» solo su clic, letture WMI al posto di PowerShell.

<p align="center"><sub>iSINAPSi · powered by Manuele overnext</sub></p>
