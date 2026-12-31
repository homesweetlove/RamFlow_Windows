<p align="center">
  <strong>English</strong> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# RamFlow for Windows

<img src="native/RamFlow.UI/Assets/ramflow.png" width="72" alt="RamFlow icon" />

RamFlow yields reversible CPU and memory priority from selected background work so the active Windows application keeps responding under contention.

[![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)](native/RamFlow.Core)
[![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)](native/RamFlow.UI/RamFlow.UI.csproj)
[![Windows](https://img.shields.io/badge/Windows-0078D6?logo=windows&logoColor=white)](https://github.com/homesweetlove/RamFlow_Windows)
[![WPF](https://img.shields.io/badge/WPF-5C2D91)](native/RamFlow.UI/RamFlow.UI.csproj)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Native Windows validation](https://github.com/homesweetlove/RamFlow_Windows/actions/workflows/native.yml/badge.svg)](https://github.com/homesweetlove/RamFlow_Windows/actions/workflows/native.yml)

[Technical report](paper/README.md) · [Chrome and VS Code results](https://homesweetlove.github.io/work.html#ramflow) · [Linux version](https://github.com/homesweetlove/RamFlow_Linux)

Current source is C# / .NET 10 / WPF, with a separate user-session engine and a lightweight tray. The public [v0.3.4 ZIP](https://github.com/homesweetlove/RamFlow_Windows/releases/tag/v0.3.4) (7 October 2026) is the last packaged release. Explicit background control, the memory-aware job queue, and WPF-to-tray handoff landed after that ZIP. Python/PySide6 v0.2.0 remains for compatibility and regression tests.

## Architecture

The user-session engine samples Windows counters, admits queued jobs only when memory headroom allows, journals original process settings, then restores those settings when the foreground, policy, or process identity changes.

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

| Stage | Implementation |
| --- | --- |
| Workload monitor | RAM, Commit, cache, Standby, Modified, CPU, disk, page-in/out, battery, and supported GPU/temperature counters. Pressure uses an EMA, hysteresis, and consecutive confirmation. See [`Policy.cs`](native/RamFlow.Core/Policy.cs). |
| Memory-aware job queue | [`BackgroundJobQueue`](native/RamFlow.Core/BackgroundJobs.cs) starts a waiting job only when available RAM covers the declared estimate plus the reserve (default 1024 MiB) and projected Commit stays at or below 85% of the Commit limit. Default concurrency is 1. Estimates are admission hints, not allocation caps. |
| Reversible priority adjustment | Designated executables and queued jobs can drop to Memory Priority 3, CPU Below Normal, and EcoQoS without the 30-minute idle wait. CPU demand uses 80% entry / 60% release hysteresis. Foreground, same-name foreground, system, whitelist, unknown-activity, and identity checks still apply. |
| Safe restoration | Original Memory Priority, CPU priority, EcoQoS, and CPU Sets are written to `restore-journal.json` before the Win32 calls. Restore checks PID creation time. Failed restores retry. The journal is replayed on the next launch after a forced stop. |

Closing the WPF window starts `RamFlow.Tray.exe`, waits for a ready signal, then exits WPF. The same engine and running jobs stay up. A failed handoff keeps the existing UI. Details: [native architecture](docs/NATIVE_ARCHITECTURE.md).

## Paired benchmark results

All figures below are medians of five block-level p95 values. They come from the published CSVs, not from a multi-machine sample. Measurements used a **development build after v0.3.4**, on one PC, under synthetic background CPU and memory contention.

### Chrome and VS Code workflows — 10 November 2026

Each app ran five paired sessions with RamFlow off and on. Chrome used a generated local dashboard; VS Code used a generated TypeScript document. Each condition collected 30 operations per feature. The primary Chrome endpoint is client dispatch to the observed double-`requestAnimationFrame` boundary. VS Code times are built-in completion and save API promises.

| Reproduced workflow | Without | With | p95 reduction |
| --- | ---: | ---: | ---: |
| Chrome search → rendering boundary | 88.15 ms | 48.14 ms | 45.4% |
| Chrome sort → rendering boundary | 88.56 ms | 48.95 ms | 44.7% |
| VS Code edit → completion API | 99.36 ms | 50.52 ms | 49.2% |
| VS Code edit → save API | 62.46 ms | 31.60 ms | 49.4% |

All four operations were faster in all five pairs. Background throughput fell **60.0%** with Chrome and **60.3%** with VS Code. The run checked 1,200 operations across 20 conditions and confirmed that resource settings were restored. Scope of that comparison: production Core plus the packaged tray, with the eight background load processes left outside the job queue and with working-set trimming off.

![Paired Chrome and VS Code workflow measurements](docs/evidence/2026-11-10-real-apps/comparison.png)

[Actual-app study](docs/REAL_APP_STUDY.ko.md) · [Per-block CSV](docs/evidence/2026-11-10-real-apps/trials.csv) · [Protocol and summary JSON](docs/evidence/2026-11-10-real-apps/summary.json)

### Synthetic foreground SHA-256 — 9 November 2026

Five paired blocks per workload. Foreground work was a 256 MiB SHA-256 request. Background load was eight disposable processes.

| Workload | Baseline | Foreground p95 reduction | Background throughput reduction |
| --- | --- | ---: | ---: |
| CPU and memory contention | RamFlow off | 43.6% | 59.6% |
| CPU contention alone | Previous engine | 4.8% | 38.4% |

The two baselines differ, so the gap between those latency reductions is a mixed comparison. Working-set trimming was off. Queue serialization was outside this latency window.

![Foreground latency and background throughput under mixed contention](docs/evidence/2026-11-09-background-control/comparison.png)

[Background-control study](docs/BACKGROUND_CONTROL_STUDY.ko.md) · [Per-block CSV](docs/evidence/2026-11-09-background-control/trials.csv) · [Protocol and summary JSON](docs/evidence/2026-11-09-background-control/summary.json)

An earlier [low-memory trimming study](docs/SCARCITY_STUDY.ko.md) left foreground completion time essentially unchanged. Working-set reduction remains a last-resort memory path, separate from the latency results above.

### RamFlow process footprint — v0.3.3 → v0.3.4

Three internal runs of WPF startup and nine-page navigation. These numbers describe **RamFlow's own process**, not system RAM saved or foreground speed. Raw repetitions are not published.

| Measurement | v0.3.3 | v0.3.4 |
| --- | ---: | ---: |
| Peak resident memory | 347.6 MiB | 165.0 MiB |
| Private memory | 263.5 MiB | 80.6 MiB |

A later single UI→tray handoff measurement recorded UI private Commit falling from 55.27 MiB to 12.57 MiB while the same engine kept running ([handoff.json](docs/evidence/2026-11-09-background-control/handoff.json)).

Paper: [English PDF](paper/en/RamFlow-paper-en.pdf) · [Korean PDF](paper/ko/RamFlow-paper-ko.pdf) · [sources and reproduction](paper/README.md). Every paper number is recomputed from `docs/evidence/*/trials.csv`.

## Build and quickstart

There is no `.sln`. Native projects target `net10.0-windows` except Storage, which targets `net10.0`. GitHub Actions builds on `windows-latest` with the .NET 10 SDK.

### Run the public v0.3.4 package

1. Download `RamFlow-0.3.4-windows-x64.zip` from the [v0.3.4 release](https://github.com/homesweetlove/RamFlow_Windows/releases/tag/v0.3.4) and verify the published checksums.
2. Extract the ZIP and run `RamFlow-native/RamFlow.exe`.
3. Keep the bundled DLLs and `RamFlow.Service.exe` in the same folder. The .NET runtime is included.

That ZIP matches the 7 October 2026 release notes. Current `main` adds the job queue, explicit background-yield list, and `RamFlow.Tray.exe` on top of that package.

### Build current source

Windows, the .NET 10 SDK, and Python 3 are required. Python is used by validation scripts only.

```powershell
dotnet run --project native/RamFlow.Tests -c Release
dotnet run --project native/RamFlow.Tests -c Release -- --windows --ipc
dotnet run --project native/RamFlow.Storage.Tests -c Release
./scripts/build-native.ps1
```

`build-native.ps1` runs the native and storage tests, publishes self-contained `win-x64` builds of `RamFlow.UI`, `RamFlow.Service`, and `RamFlow.Tray` into `dist/RamFlow-native`, then writes `dist/RamFlow-0.3.4-windows-x64.zip`. After a source build, keep `RamFlow.exe`, `RamFlow.Service.exe`, `RamFlow.Tray.exe`, and their DLLs together.

Default mode is **Dry Run**. Real changes require **Reopen as administrator** in Settings, then disabling Dry Run and confirming. Tray **Exit** restores settings RamFlow changed. The window close button hands off to the tray when `RamFlow.Tray.exe` is present.

Portable use needs no install. From the extracted distribution folder (`dist/RamFlow-native` after a source build):

```powershell
./Install.ps1
./Install.ps1 -DesktopShortcut
./Install.ps1 -Startup
./Install.ps1 -MonitorService
./Uninstall.ps1
```

`-MonitorService` needs administrator rights and installs a Session 0 observer only. Resource changes stay in the user-session engine. Exit from the tray before uninstalling.

Legacy Python v0.2.0: [docs/LEGACY_PYTHON.md](docs/LEGACY_PYTHON.md). Built-in and external measurement: [docs/BENCHMARK.md](docs/BENCHMARK.md).

## Safety and reversibility

| Rule | Behavior |
| --- | --- |
| Default | Dry Run. A new engine starts with real changes disabled. |
| Privilege | Live optimization and job enqueue require an administrator UI token. |
| Journal first | Original process values are persisted before priority, EcoQoS, or CPU Sets writes. |
| Identity | PID creation time, user, session, system path, and Critical status are rechecked before apply and restore. |
| Foreground | The active app and same-name processes stay protected. Restore is rechecked about every 250 ms. |
| Unknown state | Missing activity data is treated as protected. |
| Fullscreen | Automatic management and working-set trim pause. Designated background priority yield can still run. |
| Working set | Trim requires available physical RAM below 1 GiB, High or worse pressure, observed inactivity, and cooldowns (120 s global, 900 s per PID). Windows reloads trimmed pages on later access; RamFlow cannot instantly restore the old working-set size. |
| Queue | Dry Run and Pause do not start waiting jobs. Cancel applies to waiting jobs only. Manager exit does not kill running work. Waiting jobs are not replayed after restart. |
| Out of scope | No automatic process termination, Realtime Priority, kernel hooks, undocumented Nt I/O priority writes against other processes, or Standby List clearing. |
| Crash / power loss | Immediate restore is impossible. The next launch replays `restore-journal.json`. |

Background yield can reduce background throughput. Measurements on one PC do not guarantee the same latency change on other hardware. See [validation](docs/VALIDATION.md) and the [engineering case study](docs/ENGINEERING_CASE_STUDY.md) ([한국어](docs/ENGINEERING_CASE_STUDY.ko.md)).

## Features in current source

| Area | Implementation |
| --- | --- |
| Monitoring | RAM/Commit/cache/Standby/Modified, CPU, disk, page-in/out, battery, supported GPU/temperature counters |
| Pressure | Memory Pressure EMA, hysteresis, consecutive confirmation, Commit crisis detection |
| Foreground First | Active app, same-name processes, and task groups; about 250 ms restore checks |
| Explicit background yield | Full executable paths in Settings; queued jobs owned by RamFlow |
| Job queue | Executable, JSON argument array, estimated memory; concurrency 1–16; reserve 256–65536 MiB |
| App Nap | After 30 minutes idle: Memory Priority / CPU Below Normal / EcoQoS; limited working-set relief only under the 1 GiB headroom rule |
| CPU Sets | Official topology and EfficiencyClass; hybrid single-group systems; OFF by default |
| Prediction | Optional time-of-day and app-switch counts; prediction never authorizes a working-set trim |
| Model storage | HOT/WARM/COLD analysis, streamed archive, SHA-256, explicit reclaim, restore-then-run |
| Cloud | Sync folders or HTTPS WebDAV; passwords stay in memory |
| Pagefile | Documented modes, Commit-based recommendation, first-state backup, confirmed apply/restore |
| IPC | Per-user-SID Named Pipe, local only, size/connection/admin-token checks |

Model archiving stores files. It does not use cloud storage as RAM or a pagefile. A matching hash in a sync folder verifies the local copy only.

## License

Project-authored source is [MIT](LICENSE). Bundled dependencies keep their own licenses; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
