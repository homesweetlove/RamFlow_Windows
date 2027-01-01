<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <strong>简体中文</strong> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# RamFlow for Windows

<img src="native/RamFlow.UI/Assets/ramflow.png" width="72" alt="RamFlow 图标" />

RamFlow 会可逆地降低所选后台工作的 CPU 与内存优先级，使当前正在使用的 Windows 应用在资源争用下仍能保持响应。

[![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)](native/RamFlow.Core)
[![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)](native/RamFlow.UI/RamFlow.UI.csproj)
[![Windows](https://img.shields.io/badge/Windows-0078D6?logo=windows&logoColor=white)](https://github.com/homesweetlove/RamFlow_Windows)
[![WPF](https://img.shields.io/badge/WPF-5C2D91)](native/RamFlow.UI/RamFlow.UI.csproj)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Native Windows validation](https://github.com/homesweetlove/RamFlow_Windows/actions/workflows/native.yml/badge.svg)](https://github.com/homesweetlove/RamFlow_Windows/actions/workflows/native.yml)

[技术报告](paper/README.md) · [Chrome 与 VS Code 结果](https://homesweetlove.github.io/work.html#ramflow) · [Linux 版本](https://github.com/homesweetlove/RamFlow_Linux)

当前源码为 C# / .NET 10 / WPF，并配有独立的用户会话引擎和轻量托盘。公开的 [v0.3.4 ZIP](https://github.com/homesweetlove/RamFlow_Windows/releases/tag/v0.3.4)（2026 年 10 月 7 日）是最后一个打包发布版本。显式后台控制、感知内存的作业队列，以及从 WPF 交接到托盘，都是在该 ZIP 之后加入的。为兼容性和回归测试，仍保留 Python/PySide6 v0.2.0。

## 架构

用户会话引擎会采样 Windows 计数器，仅在内存余量允许时接纳排队作业，将原始进程设置写入日志，并在前台、策略或进程身份变化时恢复这些设置。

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

| 阶段 | 实现 |
| --- | --- |
| 工作负载监视器 | RAM、Commit、缓存、Standby、Modified、CPU、磁盘、page-in/out、电池，以及受支持的 GPU/温度计数器。压力判断使用 EMA、迟滞和连续确认。参见 [`Policy.cs`](native/RamFlow.Core/Policy.cs)。 |
| 感知内存的作业队列 | [`BackgroundJobQueue`](native/RamFlow.Core/BackgroundJobs.cs) 仅在可用 RAM 覆盖声明的估计值加上预留量（默认 1024 MiB），且预计 Commit 保持在 Commit 上限的 85% 及以下时，才启动等待中的作业。默认并发数为 1。估计值是准入提示，不是分配上限。 |
| 可逆的优先级调整 | 指定的可执行文件和排队作业可以降至 Memory Priority 3、CPU Below Normal 和 EcoQoS，无需等待 30 分钟空闲。CPU 需求使用 80% 进入 / 60% 解除的迟滞。前台、同名前台、系统、白名单、活动未知以及身份检查仍然适用。 |
| 安全恢复 | 原始 Memory Priority、CPU 优先级、EcoQoS 和 CPU Sets 会在 Win32 调用之前写入 `restore-journal.json`。恢复会检查 PID 创建时间。失败的恢复会重试。强制停止后，下次启动会重放该日志。 |

关闭 WPF 窗口会启动 `RamFlow.Tray.exe`，等待就绪信号，然后退出 WPF。同一引擎和正在运行的作业会继续保留。交接失败时会保留现有 UI。详情见：[原生架构](docs/NATIVE_ARCHITECTURE.md)。

## 配对基准测试结果

以下数字全部是五个块级 p95 值的中位数。它们来自已发布的 CSV，而不是多机样本。测量使用 **v0.3.4 之后的开发构建**，在一台 PC 上，于合成的后台 CPU 与内存争用条件下进行。

### Chrome 与 VS Code 工作流 — 2026 年 11 月 10 日

每个应用都运行了五组配对会话，分别关闭和开启 RamFlow。Chrome 使用生成的本地仪表板；VS Code 使用生成的 TypeScript 文档。每种条件对每项功能收集 30 次操作。Chrome 的主要终点是从客户端派发到观测到的 double-`requestAnimationFrame` 边界。VS Code 的时间来自内置补全和保存 API 的 Promise。

| 复现工作流 | 未启用 | 启用 | p95 降幅 |
| --- | ---: | ---: | ---: |
| Chrome 搜索 → 渲染边界 | 88.15 ms | 48.14 ms | 45.4% |
| Chrome 排序 → 渲染边界 | 88.56 ms | 48.95 ms | 44.7% |
| VS Code 编辑 → 补全 API | 99.36 ms | 50.52 ms | 49.2% |
| VS Code 编辑 → 保存 API | 62.46 ms | 31.60 ms | 49.4% |

四项操作在全部五组配对中都更快。后台吞吐量在 Chrome 中下降了 **60.0%**，在 VS Code 中下降了 **60.3%**。该次运行检查了 20 种条件下的 1,200 次操作，并确认资源设置已恢复。该比较的范围：生产 Core 加打包托盘，八个后台负载进程留在作业队列之外，并关闭 working-set 修剪。

![Chrome 与 VS Code 工作流配对测量](docs/evidence/2026-11-10-real-apps/comparison.png)

[实际应用研究](docs/REAL_APP_STUDY.ko.md) · [按块 CSV](docs/evidence/2026-11-10-real-apps/trials.csv) · [协议与摘要 JSON](docs/evidence/2026-11-10-real-apps/summary.json)

### 合成前台 SHA-256 — 2026 年 11 月 9 日

每种工作负载五个配对块。前台工作是一次 256 MiB 的 SHA-256 请求。后台负载是八个一次性进程。

| 工作负载 | 基线 | 前台 p95 降幅 | 后台吞吐量降幅 |
| --- | --- | ---: | ---: |
| CPU 与内存争用 | RamFlow 关闭 | 43.6% | 59.6% |
| 仅 CPU 争用 | 先前引擎 | 4.8% | 38.4% |

两条基线不同，因此这些延迟降幅之间的差距属于混合比较。Working-set 修剪处于关闭状态。队列串行化不在该延迟窗口之内。

![混合争用下的前台延迟与后台吞吐量](docs/evidence/2026-11-09-background-control/comparison.png)

[后台控制研究](docs/BACKGROUND_CONTROL_STUDY.ko.md) · [按块 CSV](docs/evidence/2026-11-09-background-control/trials.csv) · [协议与摘要 JSON](docs/evidence/2026-11-09-background-control/summary.json)

更早的 [低内存修剪研究](docs/SCARCITY_STUDY.ko.md) 中，前台完成时间基本没有变化。Working-set 缩减仍是最后手段的内存路径，与上述延迟结果分开。

### RamFlow 进程占用 — v0.3.3 → v0.3.4

对 WPF 启动和九页导航进行了三次内部运行。这些数字描述的是 **RamFlow 自身进程**，并不表示节省的系统 RAM 或前台速度。原始重复测量未公开。

| 测量 | v0.3.3 | v0.3.4 |
| --- | ---: | ---: |
| 峰值常驻内存 | 347.6 MiB | 165.0 MiB |
| 专用内存 | 263.5 MiB | 80.6 MiB |

之后一次单独的 UI→托盘交接测量记录到：在同一引擎继续运行的情况下，UI 专用 Commit 从 55.27 MiB 降至 12.57 MiB（[handoff.json](docs/evidence/2026-11-09-background-control/handoff.json)）。

论文：[英文 PDF](paper/en/RamFlow-paper-en.pdf) · [韩文 PDF](paper/ko/RamFlow-paper-ko.pdf) · [源文件与复现](paper/README.md)。论文中的每个数字都根据 `docs/evidence/*/trials.csv` 重新计算。

## 构建与快速开始

没有 `.sln`。原生项目以 `net10.0-windows` 为目标，但 Storage 以 `net10.0` 为目标。GitHub Actions 在 `windows-latest` 上使用 .NET 10 SDK 构建。

### 运行公开的 v0.3.4 软件包

1. 从 [v0.3.4 发布页](https://github.com/homesweetlove/RamFlow_Windows/releases/tag/v0.3.4) 下载 `RamFlow-0.3.4-windows-x64.zip`，并核对已发布的校验和。
2. 解压 ZIP 并运行 `RamFlow-native/RamFlow.exe`。
3. 将随附的 DLL 和 `RamFlow.Service.exe` 保留在同一文件夹中。已包含 .NET 运行时。

该 ZIP 与 2026 年 10 月 7 日的发布说明一致。当前 `main` 在该软件包之上增加了作业队列、显式后台让出列表以及 `RamFlow.Tray.exe`。

### 构建当前源码

需要 Windows、.NET 10 SDK 和 Python 3。Python 仅用于验证脚本。

```powershell
dotnet run --project native/RamFlow.Tests -c Release
dotnet run --project native/RamFlow.Tests -c Release -- --windows --ipc
dotnet run --project native/RamFlow.Storage.Tests -c Release
./scripts/build-native.ps1
```

`build-native.ps1` 会运行原生和存储测试，将 `RamFlow.UI`、`RamFlow.Service` 和 `RamFlow.Tray` 的自包含 `win-x64` 构建发布到 `dist/RamFlow-native`，然后写出 `dist/RamFlow-0.3.4-windows-x64.zip`。源码构建之后，请将 `RamFlow.exe`、`RamFlow.Service.exe`、`RamFlow.Tray.exe` 及其 DLL 放在一起。

默认模式是 **Dry Run**。实际更改需要先在设置中选择 **以管理员身份重新打开**，然后关闭 Dry Run 并确认。托盘 **退出** 会恢复 RamFlow 更改过的设置。当存在 `RamFlow.Tray.exe` 时，窗口关闭按钮会交接到托盘。

便携使用无需安装。在解压后的分发文件夹中（源码构建后为 `dist/RamFlow-native`）：

```powershell
./Install.ps1
./Install.ps1 -DesktopShortcut
./Install.ps1 -Startup
./Install.ps1 -MonitorService
./Uninstall.ps1
```

`-MonitorService` 需要管理员权限，并且只安装 Session 0 观察者。资源更改仍由用户会话引擎负责。卸载前请先从托盘退出。

旧版 Python v0.2.0：[docs/LEGACY_PYTHON.md](docs/LEGACY_PYTHON.md)。内置与外部测量：[docs/BENCHMARK.md](docs/BENCHMARK.md)。

## 安全与可逆性

| 规则 | 行为 |
| --- | --- |
| 默认 | Dry Run。新引擎启动时实际更改处于禁用状态。 |
| 权限 | 实时优化和作业入队需要管理员 UI 令牌。 |
| 先写日志 | 在写入优先级、EcoQoS 或 CPU Sets 之前，先持久化原始进程值。 |
| 身份 | 在应用和恢复之前，重新检查 PID 创建时间、用户、会话、系统路径和 Critical 状态。 |
| 前台 | 当前应用和同名进程保持受保护。大约每 250 ms 重新检查一次恢复。 |
| 未知状态 | 缺少活动数据时视为受保护。 |
| 全屏 | 自动管理和 working-set 修剪会暂停。指定的后台优先级让出仍可运行。 |
| Working set | 修剪要求可用物理 RAM 低于 1 GiB、压力为 High 或更严重、观测到不活动，并满足冷却时间（全局 120 s，每个 PID 900 s）。Windows 会在之后访问时重新加载被修剪的页面；RamFlow 无法立即恢复原先的 working-set 大小。 |
| 队列 | Dry Run 和 Pause 不会启动等待中的作业。取消仅适用于等待中的作业。管理器退出不会终止正在运行的工作。等待中的作业在重启后不会重放。 |
| 范围之外 | 不进行自动进程终止、Realtime Priority、内核挂钩、针对其他进程的未文档化 Nt I/O 优先级写入，也不清空 Standby List。 |
| 崩溃 / 断电 | 无法立即恢复。下次启动会重放 `restore-journal.json`。 |

后台让出可能降低后台吞吐量。在一台 PC 上的测量并不能保证其他硬件上会出现相同的延迟变化。参见 [验证](docs/VALIDATION.md) 和 [工程案例研究](docs/ENGINEERING_CASE_STUDY.md)（[한국어](docs/ENGINEERING_CASE_STUDY.ko.md)）。

## 当前源码中的功能

| 领域 | 实现 |
| --- | --- |
| 监视 | RAM/Commit/缓存/Standby/Modified、CPU、磁盘、page-in/out、电池、受支持的 GPU/温度计数器 |
| 压力 | Memory Pressure EMA、迟滞、连续确认、Commit 危机检测 |
| Foreground First | 当前应用、同名进程和任务组；大约每 250 ms 检查恢复 |
| 显式后台让出 | 设置中的可执行文件完整路径；由 RamFlow 拥有的排队作业 |
| 作业队列 | 可执行文件、JSON 参数数组、估计内存；并发 1–16；预留 256–65536 MiB |
| App Nap | 空闲 30 分钟后：Memory Priority / CPU Below Normal / EcoQoS；仅在 1 GiB 余量规则下进行有限的 working-set 缓解 |
| CPU Sets | 官方拓扑和 EfficiencyClass；混合单组系统；默认 OFF |
| 预测 | 可选的时段和应用切换计数；预测本身不会授权 working-set 修剪 |
| 模型存储 | HOT/WARM/COLD 分析、流式归档、SHA-256、显式回收、先恢复再运行 |
| 云 | 同步文件夹或 HTTPS WebDAV；密码仅保留在内存中 |
| Pagefile | 已文档化的模式、基于 Commit 的建议、首次状态备份、确认后应用/恢复 |
| IPC | 按用户 SID 的 Named Pipe，仅本地，大小/连接/管理员令牌检查 |

模型归档会存储文件。它不会把云存储当作 RAM 或 pagefile 使用。同步文件夹中匹配的哈希只验证本地副本。

## 许可证

项目自行编写的源码采用 [MIT](LICENSE)。捆绑的依赖项保留各自的许可证；参见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
