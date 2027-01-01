<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <strong>日本語</strong> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# RamFlow for Windows

<img src="native/RamFlow.UI/Assets/ramflow.png" width="72" alt="RamFlow アイコン" />

RamFlow は、選択したバックグラウンド処理の CPU およびメモリ優先度を可逆的に譲ることで、競合下でもアクティブな Windows アプリケーションが応答し続けるようにします。

[![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)](native/RamFlow.Core)
[![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)](native/RamFlow.UI/RamFlow.UI.csproj)
[![Windows](https://img.shields.io/badge/Windows-0078D6?logo=windows&logoColor=white)](https://github.com/homesweetlove/RamFlow_Windows)
[![WPF](https://img.shields.io/badge/WPF-5C2D91)](native/RamFlow.UI/RamFlow.UI.csproj)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Native Windows validation](https://github.com/homesweetlove/RamFlow_Windows/actions/workflows/native.yml/badge.svg)](https://github.com/homesweetlove/RamFlow_Windows/actions/workflows/native.yml)

[技術レポート](paper/README.md) · [Chrome と VS Code の結果](https://homesweetlove.github.io/work.html#ramflow) · [Linux 版](https://github.com/homesweetlove/RamFlow_Linux)

現行ソースは C# / .NET 10 / WPF で、独立したユーザーセッションエンジンと軽量トレイを備えます。公開されている [v0.3.4 ZIP](https://github.com/homesweetlove/RamFlow_Windows/releases/tag/v0.3.4)（2026年10月7日）が最後にパッケージ化されたリリースです。明示的なバックグラウンド制御、メモリを考慮したジョブキュー、WPF からトレイへの引き継ぎは、その ZIP の後に入りました。互換性と回帰テストのため、Python/PySide6 v0.2.0 を残しています。

## アーキテクチャ

ユーザーセッションエンジンは Windows カウンターをサンプリングし、メモリ余裕があるときだけキュー内のジョブを受け入れ、元のプロセス設定をジャーナルに記録し、フォアグラウンド、ポリシー、またはプロセス同一性が変わったときにそれらの設定を復元します。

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

| 段階 | 実装 |
| --- | --- |
| ワークロードモニター | RAM、Commit、キャッシュ、Standby、Modified、CPU、ディスク、page-in/out、バッテリー、および対応する GPU/温度カウンター。圧力判定は EMA、ヒステリシス、連続確認を使います。[`Policy.cs`](native/RamFlow.Core/Policy.cs) を参照してください。 |
| メモリを考慮したジョブキュー | [`BackgroundJobQueue`](native/RamFlow.Core/BackgroundJobs.cs) は、利用可能 RAM が宣言された見積もりと予約分（既定 1024 MiB）の合計を満たし、予測 Commit が Commit 上限の 85% 以下に収まるときだけ待機ジョブを開始します。既定の同時実行数は 1 です。見積もりは受け入れ判断のヒントであり、割り当て上限ではありません。 |
| 可逆的な優先度調整 | 指定した実行ファイルとキュー内ジョブは、30 分のアイドル待ちなしで Memory Priority 3、CPU Below Normal、EcoQoS に下げられます。CPU 需要は 80% で入り / 60% で解除するヒステリシスを使います。フォアグラウンド、同名フォアグラウンド、システム、ホワイトリスト、活動不明、同一性の確認は引き続き適用されます。 |
| 安全な復元 | 元の Memory Priority、CPU 優先度、EcoQoS、CPU Sets は、Win32 呼び出しの前に `restore-journal.json` へ書き込まれます。復元は PID の作成時刻を確認します。失敗した復元は再試行します。強制停止のあと、次回起動時にジャーナルを再処理します。 |

WPF ウィンドウを閉じると `RamFlow.Tray.exe` を起動し、準備完了信号を待ってから WPF を終了します。同じエンジンと実行中のジョブは維持されます。引き継ぎに失敗した場合は既存の UI を残します。詳細: [ネイティブアーキテクチャ](docs/NATIVE_ARCHITECTURE.md)。

## 対応ベンチマーク結果

以下の数値はすべて、ブロック単位の p95 値 5 つの中央値です。複数マシンの標本ではなく、公開された CSV から得た値です。測定は **v0.3.4 以降の開発ビルド** で、1 台の PC 上、合成のバックグラウンド CPU およびメモリ競合のもとで行いました。

### Chrome と VS Code のワークフロー — 2026年11月10日

各アプリは、RamFlow をオフにした条件とオンにした条件で、対応するセッションを 5 回実行しました。Chrome は生成したローカルダッシュボードを、VS Code は生成した TypeScript ドキュメントを使いました。各条件で機能ごとに 30 回の操作を収集しました。Chrome の主要エンドポイントは、クライアントのディスパッチから観測された double-`requestAnimationFrame` 境界までです。VS Code の時間は、組み込みの補完および保存 API の Promise です。

| 再現ワークフロー | なし | あり | p95 削減 |
| --- | ---: | ---: | ---: |
| Chrome 検索 → 描画境界 | 88.15 ms | 48.14 ms | 45.4% |
| Chrome 並べ替え → 描画境界 | 88.56 ms | 48.95 ms | 44.7% |
| VS Code 編集 → 補完 API | 99.36 ms | 50.52 ms | 49.2% |
| VS Code 編集 → 保存 API | 62.46 ms | 31.60 ms | 49.4% |

4 つの操作はすべて、5 組すべてでより速くなりました。バックグラウンドスループットは Chrome で **60.0%**、VS Code で **60.3%** 低下しました。この実行は 20 条件にわたる 1,200 回の操作を確認し、リソース設定が復元されたことを確認しました。その比較の範囲: 本番 Core とパッケージ済みトレイ、8 つのバックグラウンド負荷プロセスはジョブキューの外に置き、working-set のトリムはオフ。

![Chrome と VS Code ワークフローの対応測定](docs/evidence/2026-11-10-real-apps/comparison.png)

[実アプリ研究](docs/REAL_APP_STUDY.ko.md) · [ブロック別 CSV](docs/evidence/2026-11-10-real-apps/trials.csv) · [プロトコルと要約 JSON](docs/evidence/2026-11-10-real-apps/summary.json)

### 合成フォアグラウンド SHA-256 — 2026年11月9日

ワークロードごとに対応ブロック 5 つ。フォアグラウンド処理は 256 MiB の SHA-256 リクエストでした。バックグラウンド負荷は 8 つの使い捨てプロセスでした。

| ワークロード | ベースライン | フォアグラウンド p95 削減 | バックグラウンドスループット低下 |
| --- | --- | ---: | ---: |
| CPU とメモリの競合 | RamFlow オフ | 43.6% | 59.6% |
| CPU 競合のみ | 以前のエンジン | 4.8% | 38.4% |

2 つのベースラインが異なるため、それらの遅延削減率の差は混合比較です。Working-set のトリムはオフでした。キューの直列化は、この遅延測定区間の外にありました。

![混合競合下のフォアグラウンド遅延とバックグラウンドスループット](docs/evidence/2026-11-09-background-control/comparison.png)

[バックグラウンド制御研究](docs/BACKGROUND_CONTROL_STUDY.ko.md) · [ブロック別 CSV](docs/evidence/2026-11-09-background-control/trials.csv) · [プロトコルと要約 JSON](docs/evidence/2026-11-09-background-control/summary.json)

以前の [低メモリトリム研究](docs/SCARCITY_STUDY.ko.md) では、フォアグラウンドの完了時間は実質的に変わりませんでした。Working-set の縮小は、上記の遅延結果とは別の、最終手段のメモリ経路として残っています。

### RamFlow プロセスのフットプリント — v0.3.3 → v0.3.4

WPF の起動と 9 ページの遷移を内部で 3 回実行しました。これらの数値は **RamFlow 自身のプロセス** を表しており、節約されたシステム RAM やフォアグラウンド速度を意味しません。繰り返し測定の生データは公開されていません。

| 測定 | v0.3.3 | v0.3.4 |
| --- | ---: | ---: |
| ピーク常駐メモリ | 347.6 MiB | 165.0 MiB |
| プライベートメモリ | 263.5 MiB | 80.6 MiB |

その後の単一の UI→トレイ引き継ぎ測定では、同じエンジンが動き続けているあいだに、UI のプライベート Commit が 55.27 MiB から 12.57 MiB に低下しました（[handoff.json](docs/evidence/2026-11-09-background-control/handoff.json)）。

論文: [英語 PDF](paper/en/RamFlow-paper-en.pdf) · [韓国語 PDF](paper/ko/RamFlow-paper-ko.pdf) · [ソースと再現](paper/README.md)。論文中のすべての数値は `docs/evidence/*/trials.csv` から再計算しています。

## ビルドとクイックスタート

`.sln` はありません。ネイティブプロジェクトは Storage を除き `net10.0-windows` を対象とし、Storage は `net10.0` を対象とします。GitHub Actions は `windows-latest` 上で .NET 10 SDK を使ってビルドします。

### 公開 v0.3.4 パッケージを実行する

1. [v0.3.4 リリース](https://github.com/homesweetlove/RamFlow_Windows/releases/tag/v0.3.4) から `RamFlow-0.3.4-windows-x64.zip` をダウンロードし、公開されたチェックサムを確認します。
2. ZIP を展開し、`RamFlow-native/RamFlow.exe` を実行します。
3. 同梱の DLL と `RamFlow.Service.exe` を同じフォルダーに置いたままにします。.NET ランタイムは含まれています。

その ZIP は 2026年10月7日のリリースノートと一致します。現行の `main` は、そのパッケージにジョブキュー、明示的なバックグラウンド譲歩リスト、`RamFlow.Tray.exe` を追加しています。

### 現行ソースをビルドする

Windows、.NET 10 SDK、Python 3 が必要です。Python は検証スクリプトでのみ使います。

```powershell
dotnet run --project native/RamFlow.Tests -c Release
dotnet run --project native/RamFlow.Tests -c Release -- --windows --ipc
dotnet run --project native/RamFlow.Storage.Tests -c Release
./scripts/build-native.ps1
```

`build-native.ps1` はネイティブおよびストレージのテストを実行し、`RamFlow.UI`、`RamFlow.Service`、`RamFlow.Tray` の自己完結型 `win-x64` ビルドを `dist/RamFlow-native` に発行したあと、`dist/RamFlow-0.3.4-windows-x64.zip` を書き出します。ソースビルドのあとは、`RamFlow.exe`、`RamFlow.Service.exe`、`RamFlow.Tray.exe` とそれらの DLL を一緒に置いてください。

既定モードは **Dry Run** です。実際の変更には、設定の **管理者として再度開く** を選び、Dry Run を無効にして確認する必要があります。トレイの **終了** は、RamFlow が変更した設定を復元します。`RamFlow.Tray.exe` がある場合、ウィンドウの閉じるボタンはトレイへ引き継ぎます。

ポータブル利用にインストールは不要です。展開した配布フォルダー（ソースビルド後は `dist/RamFlow-native`）から:

```powershell
./Install.ps1
./Install.ps1 -DesktopShortcut
./Install.ps1 -Startup
./Install.ps1 -MonitorService
./Uninstall.ps1
```

`-MonitorService` には管理者権限が必要で、Session 0 のオブザーバーだけをインストールします。リソース変更はユーザーセッションエンジンに残ります。アンインストールの前にトレイから終了してください。

レガシー Python v0.2.0: [docs/LEGACY_PYTHON.md](docs/LEGACY_PYTHON.md)。組み込みおよび外部の測定: [docs/BENCHMARK.md](docs/BENCHMARK.md)。

## 安全性と可逆性

| 規則 | 動作 |
| --- | --- |
| 既定 | Dry Run。新しいエンジンは実際の変更を無効にした状態で起動します。 |
| 権限 | ライブ最適化とジョブ登録には管理者 UI トークンが必要です。 |
| ジャーナル優先 | 優先度、EcoQoS、CPU Sets を書き込む前に、元のプロセス値を永続化します。 |
| 同一性 | 適用と復元の前に、PID の作成時刻、ユーザー、セッション、システムパス、Critical 状態を再確認します。 |
| フォアグラウンド | アクティブなアプリと同名プロセスは保護されたままです。復元は約 250 ms ごとに再確認します。 |
| 不明な状態 | 活動データがない場合は保護対象として扱います。 |
| 全画面 | 自動管理と working-set トリムは一時停止します。指定したバックグラウンド優先度の譲歩は引き続き実行できます。 |
| Working set | トリムには、利用可能な物理 RAM が 1 GiB 未満であること、圧力が High 以上であること、非活動が観測されていること、クールダウン（全体 120 s、PID ごと 900 s）が必要です。Windows は後のアクセス時にトリムされたページを再読み込みし、RamFlow は以前の working-set サイズを即座に復元できません。 |
| キュー | Dry Run と Pause は待機ジョブを開始しません。キャンセルは待機ジョブにのみ適用されます。マネージャーの終了は実行中の処理を殺しません。待機ジョブは再起動後に再実行されません。 |
| 対象外 | 自動プロセス終了、Realtime Priority、カーネルフック、他プロセスに対する文書化されていない Nt I/O 優先度の書き込み、Standby List のクリアは行いません。 |
| クラッシュ / 電源喪失 | 即時復元はできません。次回起動時に `restore-journal.json` を再処理します。 |

バックグラウンドの譲歩は、バックグラウンドスループットを下げることがあります。1 台の PC での測定は、他のハードウェアでも同じ遅延変化になることを保証しません。[検証](docs/VALIDATION.md) と [エンジニアリングケーススタディ](docs/ENGINEERING_CASE_STUDY.md)（[한국어](docs/ENGINEERING_CASE_STUDY.ko.md)）を参照してください。

## 現行ソースの機能

| 領域 | 実装 |
| --- | --- |
| モニタリング | RAM/Commit/キャッシュ/Standby/Modified、CPU、ディスク、page-in/out、バッテリー、対応する GPU/温度カウンター |
| 圧力 | Memory Pressure EMA、ヒステリシス、連続確認、Commit 危機検出 |
| Foreground First | アクティブなアプリ、同名プロセス、タスクグループ。約 250 ms ごとの復元確認 |
| 明示的なバックグラウンド譲歩 | 設定内の実行ファイルの完全パス。RamFlow が所有するキュー内ジョブ |
| ジョブキュー | 実行ファイル、JSON 引数配列、推定メモリ。同時実行 1–16。予約 256–65536 MiB |
| App Nap | 30 分アイドル後: Memory Priority / CPU Below Normal / EcoQoS。1 GiB 余裕ルールのもとでのみ限定的な working-set 緩和 |
| CPU Sets | 公式トポロジと EfficiencyClass。ハイブリッド単一グループシステム。既定は OFF |
| 予測 | 任意の時間帯およびアプリ切り替え回数。予測だけでは working-set トリムを許可しない |
| モデルストレージ | HOT/WARM/COLD 分析、ストリームアーカイブ、SHA-256、明示的な回収、復元してから実行 |
| クラウド | 同期フォルダーまたは HTTPS WebDAV。パスワードはメモリ内にのみ保持 |
| Pagefile | 文書化されたモード、Commit に基づく推奨、初回状態のバックアップ、確認後の適用/復元 |
| IPC | ユーザー SID ごとの Named Pipe、ローカル専用、サイズ/接続/管理者トークンの検査 |

モデルのアーカイブはファイルを保存します。クラウドストレージを RAM や pagefile としては使いません。同期フォルダーでハッシュが一致しても、検証されるのはローカルコピーだけです。

## ライセンス

プロジェクトが作成したソースは [MIT](LICENSE) です。同梱の依存関係はそれぞれのライセンスを維持します。[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) を参照してください。
