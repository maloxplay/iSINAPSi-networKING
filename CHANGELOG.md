# Changelog
Tutte le modifiche rilevanti di iSINAPSi™ networKING™. Formato ispirato a [Keep a Changelog](https://keepachangelog.com/it-IT/1.1.0/); versioni secondo [Semantic Versioning](https://semver.org/lang/it/).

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
