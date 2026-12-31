<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <strong>Deutsch</strong> |
  <a href="./README.fr.md">Français</a>
</p>

# RamFlow for Windows

<img src="native/RamFlow.UI/Assets/ramflow.png" width="72" alt="RamFlow-Symbol" />

RamFlow gibt CPU- und Speicherpriorität ausgewählter Hintergrundarbeit reversibel ab, damit die aktive Windows-Anwendung unter Konkurrenz weiter reagiert.

[![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)](native/RamFlow.Core)
[![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)](native/RamFlow.UI/RamFlow.UI.csproj)
[![Windows](https://img.shields.io/badge/Windows-0078D6?logo=windows&logoColor=white)](https://github.com/homesweetlove/RamFlow_Windows)
[![WPF](https://img.shields.io/badge/WPF-5C2D91)](native/RamFlow.UI/RamFlow.UI.csproj)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Native Windows validation](https://github.com/homesweetlove/RamFlow_Windows/actions/workflows/native.yml/badge.svg)](https://github.com/homesweetlove/RamFlow_Windows/actions/workflows/native.yml)

[Technischer Bericht](paper/README.md) · [Chrome- und VS-Code-Ergebnisse](https://homesweetlove.github.io/work.html#ramflow) · [Linux-Version](https://github.com/homesweetlove/RamFlow_Linux)

Der aktuelle Quellcode ist C# / .NET 10 / WPF, mit einer getrennten Benutzersitzungs-Engine und einem schlanken Tray. Das öffentliche [v0.3.4-ZIP](https://github.com/homesweetlove/RamFlow_Windows/releases/tag/v0.3.4) (7. Oktober 2026) ist die letzte paketierte Veröffentlichung. Explizite Hintergrundsteuerung, die speicherbewusste Job-Warteschlange und die Übergabe von WPF an das Tray kamen nach diesem ZIP hinzu. Python/PySide6 v0.2.0 bleibt für Kompatibilität und Regressionstests erhalten.

## Architektur

Die Benutzersitzungs-Engine tastet Windows-Zähler ab, nimmt wartende Jobs nur auf, wenn Speicherreserve vorhanden ist, journalisiert die ursprünglichen Prozesseinstellungen und stellt diese Einstellungen wieder her, wenn sich Vordergrund, Richtlinie oder Prozessidentität ändern.

```mermaid
flowchart LR
    UI["WPF UI / RamFlow.Tray"] -->|"per-user Named Pipe"| ENG["User-session engine"]
    ENG --> MON["Workload monitor"]
    MON --> Q["Memory-aware job queue"]
    MON --> POL["Pressure and protection policy"]
    Q --> ADJ["Reversible priority adjustment"]
    POL --> ADJ
    ADJ --> JRN["Original-values journal"]
    JRN --> RST["Safe restoration"]
    RST --> MON
```

| Stufe | Implementierung |
| --- | --- |
| Workload-Monitor | RAM, Commit, Cache, Standby, Modified, CPU, Datenträger, page-in/out, Akku und unterstützte GPU-/Temperaturzähler. Der Druck verwendet eine EMA, Hysterese und aufeinanderfolgende Bestätigung. Siehe [`Policy.cs`](native/RamFlow.Core/Policy.cs). |
| Speicherbewusste Job-Warteschlange | [`BackgroundJobQueue`](native/RamFlow.Core/BackgroundJobs.cs) startet einen wartenden Job nur, wenn der verfügbare RAM die angegebene Schätzung plus die Reserve (Standard 1024 MiB) abdeckt und der prognostizierte Commit bei oder unter 85% des Commit-Limits bleibt. Die Standardparallelität ist 1. Schätzungen sind Aufnahmehinweise, keine Zuweisungsobergrenzen. |
| Reversible Prioritätsanpassung | Bestimmte ausführbare Dateien und wartende Jobs können ohne die 30-minütige Leerlaufwartezeit auf Memory Priority 3, CPU Below Normal und EcoQoS absinken. Die CPU-Nachfrage verwendet 80% Eintritt / 60% Freigabe als Hysterese. Prüfungen für Vordergrund, gleichnamigen Vordergrund, System, Whitelist, unbekannte Aktivität und Identität gelten weiterhin. |
| Sichere Wiederherstellung | Ursprüngliche Memory Priority, CPU-Priorität, EcoQoS und CPU Sets werden vor den Win32-Aufrufen nach `restore-journal.json` geschrieben. Die Wiederherstellung prüft die PID-Erstellungszeit. Fehlgeschlagene Wiederherstellungen werden wiederholt. Das Journal wird beim nächsten Start nach einem erzwungenen Stopp erneut abgespielt. |

Das Schließen des WPF-Fensters startet `RamFlow.Tray.exe`, wartet auf ein Bereitschaftssignal und beendet dann WPF. Dieselbe Engine und laufende Jobs bleiben aktiv. Eine fehlgeschlagene Übergabe behält die vorhandene UI. Details: [native Architektur](docs/NATIVE_ARCHITECTURE.md).

## Gepaarte Benchmark-Ergebnisse

Alle Zahlen unten sind Mediane von fünf p95-Werten auf Blockebene. Sie stammen aus den veröffentlichten CSVs, nicht aus einer Stichprobe über mehrere Rechner. Die Messungen verwendeten einen **Entwicklungsbuild nach v0.3.4**, auf einem PC, unter synthetischer Hintergrund-CPU- und Speicherkonkurrenz.

### Chrome- und VS-Code-Abläufe — 10. November 2026

Jede App lief in fünf gepaarten Sitzungen mit RamFlow aus und ein. Chrome verwendete ein erzeugtes lokales Dashboard; VS Code verwendete ein erzeugtes TypeScript-Dokument. Jede Bedingung erfasste 30 Operationen pro Funktion. Der primäre Chrome-Endpunkt ist die Client-Übergabe bis zur beobachteten double-`requestAnimationFrame`-Grenze. VS-Code-Zeiten sind die Promises der eingebauten Vervollständigungs- und Speicher-APIs.

| Reproduzierter Ablauf | Ohne | Mit | p95-Reduktion |
| --- | ---: | ---: | ---: |
| Chrome-Suche → Rendering-Grenze | 88.15 ms | 48.14 ms | 45.4% |
| Chrome-Sortierung → Rendering-Grenze | 88.56 ms | 48.95 ms | 44.7% |
| VS-Code-Bearbeitung → Vervollständigungs-API | 99.36 ms | 50.52 ms | 49.2% |
| VS-Code-Bearbeitung → Speicher-API | 62.46 ms | 31.60 ms | 49.4% |

Alle vier Operationen waren in allen fünf Paaren schneller. Der Hintergrunddurchsatz sank um **60.0%** mit Chrome und um **60.3%** mit VS Code. Der Lauf prüfte 1,200 Operationen über 20 Bedingungen und bestätigte, dass die Ressourceneinstellungen wiederhergestellt wurden. Umfang dieses Vergleichs: Produktions-Core plus paketiertes Tray, wobei die acht Hintergrundlastprozesse außerhalb der Job-Warteschlange blieben und Working-Set-Trimmen ausgeschaltet war.

![Gepaarte Messungen der Chrome- und VS-Code-Abläufe](docs/evidence/2026-11-10-real-apps/comparison.png)

[Studie mit echten Apps](docs/REAL_APP_STUDY.ko.md) · [CSV je Block](docs/evidence/2026-11-10-real-apps/trials.csv) · [Protokoll und Zusammenfassungs-JSON](docs/evidence/2026-11-10-real-apps/summary.json)

### Synthetisches Vordergrund-SHA-256 — 9. November 2026

Fünf gepaarte Blöcke je Workload. Die Vordergrundarbeit war eine 256 MiB SHA-256-Anfrage. Die Hintergrundlast bestand aus acht Wegwerfprozessen.

| Workload | Basislinie | Vordergrund-p95-Reduktion | Reduktion des Hintergrunddurchsatzes |
| --- | --- | ---: | ---: |
| CPU- und Speicherkonkurrenz | RamFlow aus | 43.6% | 59.6% |
| Nur CPU-Konkurrenz | Vorherige Engine | 4.8% | 38.4% |

Die beiden Basislinien unterscheiden sich, daher ist der Abstand zwischen diesen Latenzreduktionen ein gemischter Vergleich. Working-Set-Trimmen war aus. Die Serialisierung der Warteschlange lag außerhalb dieses Latenzfensters.

![Vordergrundlatenz und Hintergrunddurchsatz unter gemischter Konkurrenz](docs/evidence/2026-11-09-background-control/comparison.png)

[Studie zur Hintergrundsteuerung](docs/BACKGROUND_CONTROL_STUDY.ko.md) · [CSV je Block](docs/evidence/2026-11-09-background-control/trials.csv) · [Protokoll und Zusammenfassungs-JSON](docs/evidence/2026-11-09-background-control/summary.json)

Eine frühere [Studie zum Trimmen bei wenig Speicher](docs/SCARCITY_STUDY.ko.md) ließ die Vordergrund-Abschlusszeit im Wesentlichen unverändert. Die Working-Set-Reduktion bleibt ein letzter Speicherweg, getrennt von den Latenzergebnissen oben.

### Prozessfußabdruck von RamFlow — v0.3.3 → v0.3.4

Drei interne Läufe des WPF-Starts und der Navigation über neun Seiten. Diese Zahlen beschreiben **RamFlows eigenen Prozess**, nicht eingesparten System-RAM oder Vordergrundgeschwindigkeit. Rohwiederholungen sind nicht veröffentlicht.

| Messung | v0.3.3 | v0.3.4 |
| --- | ---: | ---: |
| Spitzenwert des residenten Speichers | 347.6 MiB | 165.0 MiB |
| Privater Speicher | 263.5 MiB | 80.6 MiB |

Eine spätere einzelne Messung der UI→Tray-Übergabe erfasste, dass der private UI-Commit von 55.27 MiB auf 12.57 MiB sank, während dieselbe Engine weiterlief ([handoff.json](docs/evidence/2026-11-09-background-control/handoff.json)).

Paper: [englisches PDF](paper/en/RamFlow-paper-en.pdf) · [koreanisches PDF](paper/ko/RamFlow-paper-ko.pdf) · [Quellen und Reproduktion](paper/README.md). Jede Zahl im Paper wird aus `docs/evidence/*/trials.csv` neu berechnet.

## Build und Schnellstart

Es gibt keine `.sln`. Native Projekte zielen auf `net10.0-windows`, außer Storage, das auf `net10.0` zielt. GitHub Actions baut auf `windows-latest` mit dem .NET-10-SDK.

### Das öffentliche v0.3.4-Paket ausführen

1. Laden Sie `RamFlow-0.3.4-windows-x64.zip` von der [v0.3.4-Veröffentlichung](https://github.com/homesweetlove/RamFlow_Windows/releases/tag/v0.3.4) herunter und prüfen Sie die veröffentlichten Prüfsummen.
2. Entpacken Sie das ZIP und führen Sie `RamFlow-native/RamFlow.exe` aus.
3. Belassen Sie die mitgelieferten DLLs und `RamFlow.Service.exe` im selben Ordner. Die .NET-Laufzeit ist enthalten.

Dieses ZIP entspricht den Versionshinweisen vom 7. Oktober 2026. Das aktuelle `main` ergänzt dieses Paket um die Job-Warteschlange, die explizite Hintergrund-Abgabeliste und `RamFlow.Tray.exe`.

### Aktuellen Quellcode bauen

Windows, das .NET-10-SDK und Python 3 sind erforderlich. Python wird nur von Validierungsskripten verwendet.

```powershell
dotnet run --project native/RamFlow.Tests -c Release
dotnet run --project native/RamFlow.Tests -c Release -- --windows --ipc
dotnet run --project native/RamFlow.Storage.Tests -c Release
./scripts/build-native.ps1
```

`build-native.ps1` führt die nativen und Storage-Tests aus, veröffentlicht eigenständige `win-x64`-Builds von `RamFlow.UI`, `RamFlow.Service` und `RamFlow.Tray` nach `dist/RamFlow-native` und schreibt dann `dist/RamFlow-0.3.4-windows-x64.zip`. Nach einem Quellbuild belassen Sie `RamFlow.exe`, `RamFlow.Service.exe`, `RamFlow.Tray.exe` und ihre DLLs zusammen.

Der Standardmodus ist **Dry Run**. Echte Änderungen erfordern **Als Administrator erneut öffnen** in den Einstellungen, danach das Deaktivieren von Dry Run und eine Bestätigung. Tray-**Beenden** stellt die von RamFlow geänderten Einstellungen wieder her. Die Schließen-Schaltfläche des Fensters übergibt an das Tray, wenn `RamFlow.Tray.exe` vorhanden ist.

Die portable Nutzung benötigt keine Installation. Aus dem entpackten Verteilungsordner (`dist/RamFlow-native` nach einem Quellbuild):

```powershell
./Install.ps1
./Install.ps1 -DesktopShortcut
./Install.ps1 -Startup
./Install.ps1 -MonitorService
./Uninstall.ps1
```

`-MonitorService` benötigt Administratorrechte und installiert nur einen Session-0-Beobachter. Ressourcenänderungen bleiben in der Benutzersitzungs-Engine. Beenden Sie über das Tray, bevor Sie deinstallieren.

Legacy-Python v0.2.0: [docs/LEGACY_PYTHON.md](docs/LEGACY_PYTHON.md). Eingebaute und externe Messung: [docs/BENCHMARK.md](docs/BENCHMARK.md).

## Sicherheit und Reversibilität

| Regel | Verhalten |
| --- | --- |
| Standard | Dry Run. Eine neue Engine startet mit deaktivierten echten Änderungen. |
| Privileg | Live-Optimierung und Job-Einreihung erfordern ein Administrator-UI-Token. |
| Journal zuerst | Ursprüngliche Prozesswerte werden gespeichert, bevor Priorität, EcoQoS oder CPU Sets geschrieben werden. |
| Identität | PID-Erstellungszeit, Benutzer, Sitzung, Systempfad und Critical-Status werden vor Anwenden und Wiederherstellen erneut geprüft. |
| Vordergrund | Die aktive App und gleichnamige Prozesse bleiben geschützt. Die Wiederherstellung wird etwa alle 250 ms erneut geprüft. |
| Unbekannter Zustand | Fehlende Aktivitätsdaten gelten als geschützt. |
| Vollbild | Automatische Verwaltung und Working-Set-Trimmen pausieren. Bestimmte Hintergrund-Prioritätsabgabe kann weiterlaufen. |
| Working set | Trimmen erfordert verfügbaren physischen RAM unter 1 GiB, Druck High oder schlechter, beobachtete Inaktivität und Abkühlzeiten (120 s global, 900 s je PID). Windows lädt getrimmte Seiten bei späterem Zugriff neu; RamFlow kann die alte Working-Set-Größe nicht sofort wiederherstellen. |
| Warteschlange | Dry Run und Pause starten keine wartenden Jobs. Abbrechen gilt nur für wartende Jobs. Das Beenden des Managers beendet laufende Arbeit nicht. Wartende Jobs werden nach einem Neustart nicht erneut abgespielt. |
| Außerhalb des Umfangs | Keine automatische Prozessbeendigung, Realtime Priority, Kernel-Hooks, undokumentierte Nt-I/O-Prioritätsschreibvorgänge gegen andere Prozesse oder Leeren der Standby List. |
| Absturz / Stromausfall | Sofortige Wiederherstellung ist unmöglich. Der nächste Start spielt `restore-journal.json` erneut ab. |

Hintergrundabgabe kann den Hintergrunddurchsatz verringern. Messungen auf einem PC garantieren nicht dieselbe Latenzänderung auf anderer Hardware. Siehe [Validierung](docs/VALIDATION.md) und die [Engineering-Fallstudie](docs/ENGINEERING_CASE_STUDY.md) ([한국어](docs/ENGINEERING_CASE_STUDY.ko.md)).

## Funktionen im aktuellen Quellcode

| Bereich | Implementierung |
| --- | --- |
| Überwachung | RAM/Commit/Cache/Standby/Modified, CPU, Datenträger, page-in/out, Akku, unterstützte GPU-/Temperaturzähler |
| Druck | Memory-Pressure-EMA, Hysterese, aufeinanderfolgende Bestätigung, Commit-Krisenerkennung |
| Foreground First | Aktive App, gleichnamige Prozesse und Aufgabengruppen; Wiederherstellungsprüfungen etwa alle 250 ms |
| Explizite Hintergrundabgabe | Vollständige Pfade ausführbarer Dateien in den Einstellungen; von RamFlow besessene wartende Jobs |
| Job-Warteschlange | Ausführbare Datei, JSON-Argumentarray, geschätzter Speicher; Parallelität 1–16; Reserve 256–65536 MiB |
| App Nap | Nach 30 Minuten Leerlauf: Memory Priority / CPU Below Normal / EcoQoS; begrenzte Working-Set-Entlastung nur unter der 1-GiB-Reserve-Regel |
| CPU Sets | Offizielle Topologie und EfficiencyClass; hybride Systeme mit einer Gruppe; standardmäßig OFF |
| Vorhersage | Optionale Tageszeit- und App-Wechselzählungen; Vorhersage autorisiert niemals ein Working-Set-Trimmen |
| Modellspeicher | HOT/WARM/COLD-Analyse, gestreamtes Archiv, SHA-256, explizite Rückgewinnung, Wiederherstellen und dann Ausführen |
| Cloud | Sync-Ordner oder HTTPS WebDAV; Passwörter bleiben im Speicher |
| Pagefile | Dokumentierte Modi, Commit-basierte Empfehlung, Sicherung des ersten Zustands, bestätigtes Anwenden/Wiederherstellen |
| IPC | Named Pipe je Benutzer-SID, nur lokal, Prüfungen von Größe/Verbindung/Administrator-Token |

Die Modellarchivierung speichert Dateien. Sie verwendet Cloud-Speicher nicht als RAM oder Pagefile. Ein übereinstimmender Hash in einem Sync-Ordner prüft nur die lokale Kopie.

## Lizenz

Vom Projekt verfasster Quellcode steht unter [MIT](LICENSE). Mitgelieferte Abhängigkeiten behalten ihre eigenen Lizenzen; siehe [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
