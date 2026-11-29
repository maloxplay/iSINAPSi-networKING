# Componenti e servizi di terze parti

iSINAPSi™ networKING™ 0.1.0-alpha7 include i componenti elencati sotto, **non modificati**, ciascuno con la propria licenza; per questi componenti prevalgono le rispettive licenze sul contratto d'uso del Software. Ogni zip della release contiene `TERZE-PARTI.txt` (elenco) e `LICENZE-TERZE-PARTI-COMPLETE.txt` (testi completi delle licenze e delle note di terze parti, incluse quelle del runtime .NET e di SkiaSharp/Skia). Lo stesso elenco è nella pagina Informazioni del programma.

Tutti i componenti hanno licenze permissive (MIT, BSD, Apache-2.0 e simili). **Nessun componente GPL, LGPL, AGPL o proprietario è incluso.** Il file delle note di terze parti di SkiaSharp, riprodotto integralmente così come pubblicato da Microsoft, elenca per completezza anche componenti del progetto Skia che non fanno parte della libreria distribuita. Licenze verificate sulla versione esatta dei pacchetti NuGet (comprese le dipendenze transitive, `dotnet list package --include-transitive`).

## Inclusi negli eseguibili
| Componente | Versione | Licenza | Titolare | Piattaforme |
|---|---|---|---|---|
| .NET runtime (Microsoft.NETCore.App) | 10.0.15 | MIT (+ THIRD-PARTY-NOTICES di Microsoft) | .NET Foundation and Contributors / Microsoft | tutte |
| Avalonia (Base, Controls, Desktop, Skia, HarfBuzz, Themes.Fluent, Markup, Win32, Native, FreeDesktop, X11) | 12.2.0 | MIT | The AvaloniaUI Project | tutte (Win32 su Windows, Native su macOS) |
| Avalonia.Controls.DataGrid | 12.1.2 | MIT | The AvaloniaUI Project | tutte |
| Avalonia.Angle.Windows.Natives (ANGLE) | 2.1.27548.20260419 | BSD-3-Clause | The ANGLE Project Authors | Windows |
| SkiaSharp + NativeAssets (Skia) | 3.119.4 | MIT (Skia: BSD-3-Clause; altre note nel file completo) | Microsoft Corporation (Skia: Google Inc.) | tutte |
| HarfBuzzSharp + NativeAssets (HarfBuzz) | 8.3.1.3 | MIT (HarfBuzz: "Old MIT") | Microsoft Corporation (HarfBuzz authors) | tutte |
| MicroCom.Runtime | 0.11.7 | MIT | Nikita Tsukanov | tutte |
| Tmds.DBus.Protocol | 0.94.1 | MIT | Tom Deseyn | dipendenza di Avalonia, usata solo su Linux |
| SSH.NET | 2026.0.1 | MIT | Renci e contributori SSH.NET | tutte |
| BouncyCastle.Cryptography | 2.7.0 | MIT | Legion of the Bouncy Castle Inc. | tutte |
| Microsoft.Extensions.Logging.Abstractions | 8.0.3 | MIT | Microsoft Corporation | tutte |
| Microsoft.Extensions.DependencyInjection.Abstractions | 8.0.2 | MIT | Microsoft Corporation | tutte |
| System.IO.Ports | 10.0.15 | MIT | Microsoft Corporation | tutte |
| System.Management, System.CodeDom | 10.0.15 | MIT | Microsoft Corporation | Windows (letture WMI) |
| PDFsharp + MigraDoc (PDFsharp-MigraDoc) | 6.2.4 (versione bloccata) | MIT | empira Software GmbH | tutte |
| System.Security.Cryptography.Pkcs | 10.0.15 | MIT | Microsoft Corporation | tutte |
| Caratteri DejaVu Sans, Sans Bold, Sans Mono | 2.37 | Bitstream Vera Fonts (permissiva) + pubblico dominio | Bitstream / DejaVu | report PDF |
| Registro IEEE MA-L (OUI) | 25/11/2026 | dati pubblici IEEE Registration Authority | IEEE | produttore dal MAC |

Nota sulla libreria PDF: PDFsharp-MigraDoc 6.2.4 è l'ultima versione con licenza MIT; dalla 6.5.0 la licenza è AGPL-3.0, per questo la versione è bloccata a `[6.2.4]`. QuestPDF non è usata (licenza Community con limiti di fatturato).

## Non inclusi (rilevati o usati solo se già presenti)
| Programma / servizio | Uso | Condizioni |
|---|---|---|
| Npcap | non incluso né installato (cattura pacchetti prevista in versioni future, solo se già presente) | licenza proprietaria di Nmap Software LLC |
| Wireshark | non incluso; il programma può solo rilevarlo e avviarlo | GPLv2, dei rispettivi autori |
| iperf3 | non incluso né usato; lo speed test LAN usa un protocollo proprio non compatibile | BSD-3-Clause (ESnet) |
| Client RDP di Windows (mstsc), viewer VNC (RealVNC, TightVNC, UltraVNC, TigerVNC) | avviati se presenti | licenze dei rispettivi produttori |
| Speed test Cloudflare (speed.cloudflare.com) | misura della velocità, solo su richiesta; nessun codice di Cloudflare incluso | condizioni di Cloudflare, Inc. |
| Server pubblici LibreSpeed | misura della velocità, solo su richiesta; codice LibreSpeed (LGPL-3.0) **non** incluso, usata solo l'interfaccia HTTP pubblica | condizioni dei gestori dei server |
| Ookla Speedtest | **non usato** | — |

## Strumenti di compilazione (non distribuiti)
.NET SDK 10.0.404 (MIT), trimmer ILLink (MIT), Avalonia.Headless 12.2.0 (MIT, solo test).

Tutti i marchi citati appartengono ai rispettivi titolari; l'uso dei nomi è solo descrittivo (per indicare compatibilità o il servizio usato). Il progetto non è affiliato ad alcuno dei titolari citati.

<p align="center"><sub>iSINAPSi · powered by Manuele overnext</sub></p>
