<p align="center">
  <a href="./README.md">English</a> |
  <strong>한국어</strong> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# RamFlow for Windows

<img src="native/RamFlow.UI/Assets/ramflow.png" width="72" alt="RamFlow 아이콘" />

RamFlow는 선택한 백그라운드 작업의 CPU·메모리 우선순위를 되돌릴 수 있게 낮춰, 자원 경쟁 중에도 현재 사용 중인 Windows 앱이 계속 응답하도록 합니다.

[![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)](native/RamFlow.Core)
[![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)](native/RamFlow.UI/RamFlow.UI.csproj)
[![Windows](https://img.shields.io/badge/Windows-0078D6?logo=windows&logoColor=white)](https://github.com/homesweetlove/RamFlow_Windows)
[![WPF](https://img.shields.io/badge/WPF-5C2D91)](native/RamFlow.UI/RamFlow.UI.csproj)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Native Windows validation](https://github.com/homesweetlove/RamFlow_Windows/actions/workflows/native.yml/badge.svg)](https://github.com/homesweetlove/RamFlow_Windows/actions/workflows/native.yml)

[기술 보고서](paper/README.md) · [Chrome 및 VS Code 결과](https://homesweetlove.github.io/work.html#ramflow) · [Linux 버전](https://github.com/homesweetlove/RamFlow_Linux)

현재 소스는 C# / .NET 10 / WPF이며, 별도의 사용자 세션 엔진과 가벼운 트레이를 사용합니다. 공개된 [v0.3.4 ZIP](https://github.com/homesweetlove/RamFlow_Windows/releases/tag/v0.3.4)(2026년 10월 7일)이 마지막으로 패키징된 릴리스입니다. 명시적 백그라운드 제어, 메모리 인식 작업 대기열, WPF에서 트레이로의 전환은 그 ZIP 이후에 들어갔습니다. 호환성과 회귀 테스트를 위해 Python/PySide6 v0.2.0을 남겨 두었습니다.

## 아키텍처

사용자 세션 엔진은 Windows 카운터를 샘플링하고, 메모리 여유가 있을 때만 대기 중인 작업을 허용하며, 원래 프로세스 설정을 저널에 기록한 뒤, 포그라운드·정책·프로세스 신원이 바뀌면 그 설정을 복원합니다.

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

| 단계 | 구현 |
| --- | --- |
| 워크로드 모니터 | RAM, Commit, 캐시, Standby, Modified, CPU, 디스크, page-in/out, 배터리, 지원되는 GPU/온도 카운터. 압박은 EMA, 히스테리시스, 연속 확인을 사용합니다. [`Policy.cs`](native/RamFlow.Core/Policy.cs)를 참고하세요. |
| 메모리 인식 작업 대기열 | [`BackgroundJobQueue`](native/RamFlow.Core/BackgroundJobs.cs)는 사용 가능한 RAM이 선언된 예상량과 예약분(기본 1024 MiB)을 합친 값 이상이고, 예상 Commit이 Commit 한도의 85% 이하로 유지될 때만 대기 작업을 시작합니다. 기본 동시 실행 수는 1입니다. 예상량은 허용 판단용 힌트이며 할당 한도가 아닙니다. |
| 되돌릴 수 있는 우선순위 조정 | 지정한 실행 파일과 대기열 작업은 30분 유휴 대기 없이 Memory Priority 3, CPU Below Normal, EcoQoS로 낮출 수 있습니다. CPU 수요는 80% 진입 / 60% 해제 히스테리시스를 사용합니다. 포그라운드, 동일 이름 포그라운드, 시스템, 화이트리스트, 활동 미확인, 신원 검사는 그대로 적용됩니다. |
| 안전한 복원 | 원래 Memory Priority, CPU 우선순위, EcoQoS, CPU Sets는 Win32 호출 전에 `restore-journal.json`에 기록됩니다. 복원은 PID 생성 시각을 확인합니다. 실패한 복원은 재시도합니다. 강제 종료 뒤 다음 실행에서 저널을 다시 처리합니다. |

WPF 창을 닫으면 `RamFlow.Tray.exe`를 시작하고, 준비 신호를 기다린 뒤 WPF를 종료합니다. 같은 엔진과 실행 중인 작업은 유지됩니다. 전환에 실패하면 기존 UI를 유지합니다. 자세한 내용: [네이티브 아키텍처](docs/NATIVE_ARCHITECTURE.md).

## 대응 벤치마크 결과

아래 수치는 모두 블록 단위 p95 값 다섯 개의 중앙값입니다. 여러 대의 머신 표본이 아니라 공개된 CSV에서 나온 값입니다. 측정은 **v0.3.4 이후 개발 빌드**로, PC 한 대에서, 합성 백그라운드 CPU·메모리 경쟁 하에 수행했습니다.

### Chrome 및 VS Code 워크플로 — 2026년 11월 10일

각 앱은 RamFlow를 끈 경우와 켠 경우로 다섯 개의 대응 세션을 실행했습니다. Chrome은 생성한 로컬 대시보드를, VS Code는 생성한 TypeScript 문서를 사용했습니다. 각 조건에서 기능별로 30회 연산을 수집했습니다. Chrome의 주요 종료점은 클라이언트 디스패치부터 관측된 double-`requestAnimationFrame` 경계까지입니다. VS Code 시간은 내장 코드 완성 및 저장 API Promise입니다.

| 재현 워크플로 | 미사용 | 사용 | p95 감소 |
| --- | ---: | ---: | ---: |
| Chrome 검색 → 렌더링 경계 | 88.15 ms | 48.14 ms | 45.4% |
| Chrome 정렬 → 렌더링 경계 | 88.56 ms | 48.95 ms | 44.7% |
| VS Code 편집 → 코드 완성 API | 99.36 ms | 50.52 ms | 49.2% |
| VS Code 편집 → 저장 API | 62.46 ms | 31.60 ms | 49.4% |

네 연산 모두 다섯 쌍에서 더 빨랐습니다. 백그라운드 처리량은 Chrome에서 **60.0%**, VS Code에서 **60.3%** 감소했습니다. 이 실행은 20개 조건에서 1,200개 연산을 확인했고, 자원 설정이 복원되었음을 확인했습니다. 그 비교의 범위: 프로덕션 Core와 패키징된 트레이, 여덟 개의 백그라운드 부하 프로세스는 작업 대기열 밖에 두고, working-set 정리는 끈 상태.

![Chrome 및 VS Code 워크플로 대응 측정](docs/evidence/2026-11-10-real-apps/comparison.png)

[실제 앱 연구](docs/REAL_APP_STUDY.ko.md) · [블록별 CSV](docs/evidence/2026-11-10-real-apps/trials.csv) · [프로토콜 및 요약 JSON](docs/evidence/2026-11-10-real-apps/summary.json)

### 합성 포그라운드 SHA-256 — 2026년 11월 9일

워크로드별로 다섯 개의 대응 블록. 포그라운드 작업은 256 MiB SHA-256 요청이었습니다. 백그라운드 부하는 여덟 개의 일회용 프로세스였습니다.

| 워크로드 | 기준선 | 포그라운드 p95 감소 | 백그라운드 처리량 감소 |
| --- | --- | ---: | ---: |
| CPU 및 메모리 경쟁 | RamFlow 꺼짐 | 43.6% | 59.6% |
| CPU만 경쟁 | 이전 엔진 | 4.8% | 38.4% |

두 기준선이 다르므로, 그 지연 감소율 사이의 차이는 혼합 비교입니다. Working-set 정리는 꺼져 있었습니다. 대기열 직렬화는 이 지연 측정 구간 밖에 있었습니다.

![혼합 경쟁 하의 포그라운드 지연과 백그라운드 처리량](docs/evidence/2026-11-09-background-control/comparison.png)

[백그라운드 제어 연구](docs/BACKGROUND_CONTROL_STUDY.ko.md) · [블록별 CSV](docs/evidence/2026-11-09-background-control/trials.csv) · [프로토콜 및 요약 JSON](docs/evidence/2026-11-09-background-control/summary.json)

이전의 [저메모리 정리 연구](docs/SCARCITY_STUDY.ko.md)에서는 포그라운드 완료 시간이 사실상 변하지 않았습니다. Working-set 축소는 위의 지연 결과와 별개인, 최후 수단의 메모리 경로로 남아 있습니다.

### RamFlow 프로세스 사용량 — v0.3.3 → v0.3.4

WPF 시작과 아홉 페이지 탐색을 내부에서 세 번 실행했습니다. 이 수치는 **RamFlow 자체 프로세스**를 설명하며, 절약된 시스템 RAM이나 포그라운드 속도를 뜻하지 않습니다. 반복 측정 원본은 공개되지 않았습니다.

| 측정 | v0.3.3 | v0.3.4 |
| --- | ---: | ---: |
| 최대 상주 메모리 | 347.6 MiB | 165.0 MiB |
| 전용 메모리 | 263.5 MiB | 80.6 MiB |

이후의 단일 UI→트레이 전환 측정에서는, 같은 엔진이 계속 실행되는 동안 UI 전용 Commit이 55.27 MiB에서 12.57 MiB로 감소했습니다([handoff.json](docs/evidence/2026-11-09-background-control/handoff.json)).

논문: [영어 PDF](paper/en/RamFlow-paper-en.pdf) · [한국어 PDF](paper/ko/RamFlow-paper-ko.pdf) · [원본 및 재현](paper/README.md). 논문의 모든 수치는 `docs/evidence/*/trials.csv`에서 다시 계산합니다.

## 빌드 및 빠른 시작

`.sln`은 없습니다. 네이티브 프로젝트는 Storage를 제외하고 `net10.0-windows`를 대상으로 하며, Storage는 `net10.0`을 대상으로 합니다. GitHub Actions는 `windows-latest`에서 .NET 10 SDK로 빌드합니다.

### 공개 v0.3.4 패키지 실행

1. [v0.3.4 릴리스](https://github.com/homesweetlove/RamFlow_Windows/releases/tag/v0.3.4)에서 `RamFlow-0.3.4-windows-x64.zip`을 다운로드하고 공개된 체크섬을 확인합니다.
2. ZIP을 풀고 `RamFlow-native/RamFlow.exe`를 실행합니다.
3. 함께 들어 있는 DLL과 `RamFlow.Service.exe`를 같은 폴더에 유지합니다. .NET 런타임이 포함되어 있습니다.

그 ZIP은 2026년 10월 7일 릴리스 노트와 일치합니다. 현재 `main`은 그 패키지 위에 작업 대기열, 명시적 백그라운드 양보 목록, `RamFlow.Tray.exe`를 추가합니다.

### 현재 소스 빌드

Windows, .NET 10 SDK, Python 3가 필요합니다. Python은 검증 스크립트에만 사용합니다.

```powershell
dotnet run --project native/RamFlow.Tests -c Release
dotnet run --project native/RamFlow.Tests -c Release -- --windows --ipc
dotnet run --project native/RamFlow.Storage.Tests -c Release
./scripts/build-native.ps1
```

`build-native.ps1`은 네이티브 및 스토리지 테스트를 실행하고, `RamFlow.UI`, `RamFlow.Service`, `RamFlow.Tray`의 자체 포함 `win-x64` 빌드를 `dist/RamFlow-native`에 게시한 뒤 `dist/RamFlow-0.3.4-windows-x64.zip`을 작성합니다. 소스 빌드 후에는 `RamFlow.exe`, `RamFlow.Service.exe`, `RamFlow.Tray.exe`와 해당 DLL을 함께 유지하세요.

기본 모드는 **Dry Run**입니다. 실제 변경은 설정의 **관리자로 다시 열기**를 선택한 뒤 Dry Run을 해제하고 확인해야 합니다. 트레이 **종료**는 RamFlow가 변경한 설정을 복원합니다. `RamFlow.Tray.exe`가 있으면 창 닫기 버튼이 트레이로 전환합니다.

포터블 사용에는 설치가 필요 없습니다. 압축을 푼 배포 폴더(소스 빌드 후에는 `dist/RamFlow-native`)에서:

```powershell
./Install.ps1
./Install.ps1 -DesktopShortcut
./Install.ps1 -Startup
./Install.ps1 -MonitorService
./Uninstall.ps1
```

`-MonitorService`는 관리자 권한이 필요하며 Session 0 관측자만 설치합니다. 자원 변경은 사용자 세션 엔진에 남습니다. 제거하기 전에 트레이에서 종료하세요.

레거시 Python v0.2.0: [docs/LEGACY_PYTHON.md](docs/LEGACY_PYTHON.md). 내장 및 외부 측정: [docs/BENCHMARK.md](docs/BENCHMARK.md).

## 안전과 가역성

| 규칙 | 동작 |
| --- | --- |
| 기본값 | Dry Run. 새 엔진은 실제 변경이 비활성화된 상태로 시작합니다. |
| 권한 | 실제 최적화와 작업 등록에는 관리자 UI 토큰이 필요합니다. |
| 저널 우선 | 우선순위, EcoQoS, CPU Sets를 쓰기 전에 원래 프로세스 값을 저장합니다. |
| 신원 | 적용과 복원 전에 PID 생성 시각, 사용자, 세션, 시스템 경로, Critical 상태를 다시 확인합니다. |
| 포그라운드 | 활성 앱과 동일 이름 프로세스는 보호됩니다. 복원은 약 250 ms마다 다시 확인합니다. |
| 알 수 없는 상태 | 활동 데이터가 없으면 보호 대상으로 취급합니다. |
| 전체화면 | 자동 관리와 working-set 정리가 일시 중지됩니다. 지정한 백그라운드 우선순위 양보는 계속 실행될 수 있습니다. |
| Working set | 정리는 사용 가능한 물리 RAM이 1 GiB 미만이고, 압박이 High 이상이며, 비활성이 관측되고, 쿨다운(전역 120 s, PID당 900 s)을 만족해야 합니다. Windows는 이후 접근 시 정리된 페이지를 다시 로드하며, RamFlow는 이전 working-set 크기를 즉시 복원할 수 없습니다. |
| 대기열 | Dry Run과 Pause는 대기 작업을 시작하지 않습니다. 취소는 대기 작업에만 적용됩니다. 관리자 종료는 실행 중인 작업을 종료하지 않습니다. 대기 작업은 재시작 후 다시 실행되지 않습니다. |
| 범위 밖 | 자동 프로세스 종료, Realtime Priority, 커널 후킹, 다른 프로세스에 대한 문서화되지 않은 Nt I/O 우선순위 쓰기, Standby List 비우기를 하지 않습니다. |
| 충돌 / 전원 손실 | 즉시 복원은 불가능합니다. 다음 실행이 `restore-journal.json`을 다시 처리합니다. |

백그라운드 양보는 백그라운드 처리량을 줄일 수 있습니다. PC 한 대에서의 측정이 다른 하드웨어에서도 같은 지연 변화를 보장하지는 않습니다. [검증](docs/VALIDATION.md)과 [엔지니어링 사례 연구](docs/ENGINEERING_CASE_STUDY.md)([한국어](docs/ENGINEERING_CASE_STUDY.ko.md))를 참고하세요.

## 현재 소스의 기능

| 영역 | 구현 |
| --- | --- |
| 모니터링 | RAM/Commit/캐시/Standby/Modified, CPU, 디스크, page-in/out, 배터리, 지원되는 GPU/온도 카운터 |
| 압박 | Memory Pressure EMA, 히스테리시스, 연속 확인, Commit 위기 감지 |
| Foreground First | 활성 앱, 동일 이름 프로세스, 작업 그룹; 약 250 ms 복원 확인 |
| 명시적 백그라운드 양보 | 설정의 실행 파일 전체 경로; RamFlow가 소유한 대기열 작업 |
| 작업 대기열 | 실행 파일, JSON 인수 배열, 예상 메모리; 동시 실행 1–16; 예약 256–65536 MiB |
| App Nap | 30분 유휴 후: Memory Priority / CPU Below Normal / EcoQoS; 1 GiB 여유 규칙 하에서만 제한적 working-set 완화 |
| CPU Sets | 공식 토폴로지와 EfficiencyClass; 하이브리드 단일 그룹 시스템; 기본 OFF |
| 예측 | 선택적 시간대 및 앱 전환 횟수; 예측만으로 working-set 정리를 허용하지 않음 |
| 모델 저장소 | HOT/WARM/COLD 분석, 스트리밍 보관, SHA-256, 명시적 회수, 복원 후 실행 |
| 클라우드 | 동기화 폴더 또는 HTTPS WebDAV; 암호는 메모리에만 유지 |
| Pagefile | 문서화된 모드, Commit 기반 권장, 최초 상태 백업, 확인 후 적용/복원 |
| IPC | 사용자 SID별 Named Pipe, 로컬 전용, 크기/연결/관리자 토큰 검사 |

모델 보관은 파일을 저장합니다. 클라우드 저장소를 RAM이나 pagefile로 사용하지 않습니다. 동기화 폴더의 일치하는 해시는 로컬 복사본만 검증합니다.

## 라이선스

프로젝트가 작성한 소스는 [MIT](LICENSE)입니다. 동봉된 의존성은 각자의 라이선스를 유지합니다. [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)를 참고하세요.
