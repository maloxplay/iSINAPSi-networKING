# Sicurezza

## Versioni supportate
| Versione | Supportata |
|---|---|
| 0.1.0-alpha7 (Windows x64, macOS Intel e Apple Silicon in anteprima) | ✅ solo per test e feedback |
| precedenti | ❌ (mai pubblicate) |

## Segnalare una vulnerabilità
**Non aprire una issue pubblica.** Usa la segnalazione privata di GitHub (scheda *Security* › *Report a vulnerability*) oppure scrivi a: **isinapsicloud@gmail.com**.
Indica versione, sistema, passi per riprodurre il problema ed effetto. Rispondiamo appena possibile; non ci sono tempi di risposta garantiti.

## Superfici rilevanti
- L'app gira **senza privilegi** (`asInvoker`). Solo le operazioni che modificano il sistema (scheda di rete, manutenzione della rete) chiedono l'elevazione, su conferma e con UAC visibile; il cambio della configurazione della scheda usa un'istanza elevata separata che accetta esclusivamente un profilo validato.
- Le credenziali (password SSH, passphrase delle chiavi) non sono mai salvate su file: solo in Gestione credenziali di Windows o nel Portachiavi di macOS, e solo se lo chiedi.
- Verifica delle chiavi SSH con TOFU rigido: al cambio della chiave dell'host la connessione resta bloccata finché non ribatti l'host.
- Lo speed test LAN apre un server temporaneo protetto da token; la regola del firewall di Windows viene creata solo su richiesta e rimossa a fine prova o alla chiusura.
- Nessuna telemetria e nessun aggiornamento automatico; le connessioni in uscita partono solo da un'azione esplicita.
- I file pubblicati **non sono firmati digitalmente**: verifica sempre le impronte in `SHA256SUMS-<versione>.txt`.
