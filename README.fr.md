<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <strong>Français</strong>
</p>

# RamFlow for Windows

<img src="native/RamFlow.UI/Assets/ramflow.png" width="72" alt="Icône RamFlow" />

RamFlow cède de façon réversible la priorité CPU et mémoire du travail d’arrière-plan sélectionné afin que l’application Windows active continue de répondre sous contention.

[![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)](native/RamFlow.Core)
[![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)](native/RamFlow.UI/RamFlow.UI.csproj)
[![Windows](https://img.shields.io/badge/Windows-0078D6?logo=windows&logoColor=white)](https://github.com/homesweetlove/RamFlow_Windows)
[![WPF](https://img.shields.io/badge/WPF-5C2D91)](native/RamFlow.UI/RamFlow.UI.csproj)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Native Windows validation](https://github.com/homesweetlove/RamFlow_Windows/actions/workflows/native.yml/badge.svg)](https://github.com/homesweetlove/RamFlow_Windows/actions/workflows/native.yml)

[Rapport technique](paper/README.md) · [Résultats Chrome et VS Code](https://homesweetlove.github.io/work.html#ramflow) · [Version Linux](https://github.com/homesweetlove/RamFlow_Linux)

Le code source actuel est en C# / .NET 10 / WPF, avec un moteur de session utilisateur distinct et une zone de notification légère. Le [ZIP public v0.3.4](https://github.com/homesweetlove/RamFlow_Windows/releases/tag/v0.3.4) (7 octobre 2026) est la dernière version empaquetée. Le contrôle explicite en arrière-plan, la file de travaux consciente de la mémoire et le passage de WPF à la zone de notification sont arrivés après ce ZIP. Python/PySide6 v0.2.0 est conservé pour la compatibilité et les tests de régression.

## Architecture

Le moteur de session utilisateur échantillonne les compteurs Windows, n’admet les travaux en file que lorsque la marge mémoire le permet, journalise les paramètres de processus d’origine, puis restaure ces paramètres lorsque le premier plan, la politique ou l’identité du processus change.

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

| Étape | Implémentation |
| --- | --- |
| Moniteur de charge | RAM, Commit, cache, Standby, Modified, CPU, disque, page-in/out, batterie, et compteurs GPU/température pris en charge. La pression utilise une EMA, une hystérésis et une confirmation consécutive. Voir [`Policy.cs`](native/RamFlow.Core/Policy.cs). |
| File de travaux consciente de la mémoire | [`BackgroundJobQueue`](native/RamFlow.Core/BackgroundJobs.cs) ne démarre un travail en attente que lorsque la RAM disponible couvre l’estimation déclarée plus la réserve (1024 MiB par défaut) et que le Commit projeté reste inférieur ou égal à 85% de la limite de Commit. La concurrence par défaut est 1. Les estimations sont des indications d’admission, pas des plafonds d’allocation. |
| Ajustement réversible de priorité | Les exécutables désignés et les travaux en file peuvent descendre à Memory Priority 3, CPU Below Normal et EcoQoS sans l’attente d’inactivité de 30 minutes. La demande CPU utilise une hystérésis d’entrée à 80% / de libération à 60%. Les contrôles de premier plan, de premier plan du même nom, système, liste blanche, activité inconnue et identité s’appliquent toujours. |
| Restauration sûre | La Memory Priority, la priorité CPU, EcoQoS et les CPU Sets d’origine sont écrits dans `restore-journal.json` avant les appels Win32. La restauration vérifie l’heure de création du PID. Les restaurations échouées sont réessayées. Le journal est rejoué au prochain lancement après un arrêt forcé. |

La fermeture de la fenêtre WPF démarre `RamFlow.Tray.exe`, attend un signal prêt, puis quitte WPF. Le même moteur et les travaux en cours restent actifs. Un passage échoué conserve l’UI existante. Détails : [architecture native](docs/NATIVE_ARCHITECTURE.md).

## Résultats de banc d’essai appariés

Tous les chiffres ci-dessous sont les médianes de cinq valeurs p95 au niveau du bloc. Ils proviennent des CSV publiés, et non d’un échantillon multi-machines. Les mesures ont utilisé une **build de développement postérieure à v0.3.4**, sur un seul PC, sous une contention CPU et mémoire d’arrière-plan synthétique.

### Flux Chrome et VS Code — 10 novembre 2026

Chaque application a exécuté cinq sessions appariées avec RamFlow désactivé puis activé. Chrome a utilisé un tableau de bord local généré ; VS Code a utilisé un document TypeScript généré. Chaque condition a collecté 30 opérations par fonction. Le point de terminaison principal de Chrome est le dispatch client jusqu’à la limite observée de double-`requestAnimationFrame`. Les temps VS Code sont les promesses des API intégrées de complétion et d’enregistrement.

| Flux reproduit | Sans | Avec | Réduction du p95 |
| --- | ---: | ---: | ---: |
| Recherche Chrome → limite de rendu | 88.15 ms | 48.14 ms | 45.4% |
| Tri Chrome → limite de rendu | 88.56 ms | 48.95 ms | 44.7% |
| Édition VS Code → API de complétion | 99.36 ms | 50.52 ms | 49.2% |
| Édition VS Code → API d’enregistrement | 62.46 ms | 31.60 ms | 49.4% |

Les quatre opérations ont été plus rapides dans les cinq paires. Le débit d’arrière-plan a baissé de **60.0%** avec Chrome et de **60.3%** avec VS Code. L’exécution a vérifié 1,200 opérations sur 20 conditions et a confirmé que les paramètres de ressources avaient été restaurés. Portée de cette comparaison : Core de production plus la zone de notification empaquetée, les huit processus de charge d’arrière-plan laissés hors de la file de travaux et le trimming du working set désactivé.

![Mesures appariées des flux Chrome et VS Code](docs/evidence/2026-11-10-real-apps/comparison.png)

[Étude sur applications réelles](docs/REAL_APP_STUDY.ko.md) · [CSV par bloc](docs/evidence/2026-11-10-real-apps/trials.csv) · [Protocole et JSON de synthèse](docs/evidence/2026-11-10-real-apps/summary.json)

### SHA-256 synthétique au premier plan — 9 novembre 2026

Cinq blocs appariés par charge. Le travail au premier plan était une requête SHA-256 de 256 MiB. La charge d’arrière-plan était constituée de huit processus jetables.

| Charge | Référence | Réduction du p95 au premier plan | Réduction du débit d’arrière-plan |
| --- | --- | ---: | ---: |
| Contention CPU et mémoire | RamFlow désactivé | 43.6% | 59.6% |
| Contention CPU seule | Moteur précédent | 4.8% | 38.4% |

Les deux références diffèrent, donc l’écart entre ces réductions de latence est une comparaison mixte. Le trimming du working set était désactivé. La sérialisation de la file était hors de cette fenêtre de latence.

![Latence au premier plan et débit d’arrière-plan sous contention mixte](docs/evidence/2026-11-09-background-control/comparison.png)

[Étude du contrôle d’arrière-plan](docs/BACKGROUND_CONTROL_STUDY.ko.md) · [CSV par bloc](docs/evidence/2026-11-09-background-control/trials.csv) · [Protocole et JSON de synthèse](docs/evidence/2026-11-09-background-control/summary.json)

Une [étude antérieure de trimming en faible mémoire](docs/SCARCITY_STUDY.ko.md) a laissé le temps d’achèvement au premier plan pratiquement inchangé. La réduction du working set reste un chemin mémoire de dernier recours, distinct des résultats de latence ci-dessus.

### Empreinte du processus RamFlow — v0.3.3 → v0.3.4

Trois exécutions internes du démarrage WPF et de la navigation sur neuf pages. Ces chiffres décrivent **le processus RamFlow lui-même**, et non la RAM système économisée ni la vitesse au premier plan. Les répétitions brutes ne sont pas publiées.

| Mesure | v0.3.3 | v0.3.4 |
| --- | ---: | ---: |
| Mémoire résidente maximale | 347.6 MiB | 165.0 MiB |
| Mémoire privée | 263.5 MiB | 80.6 MiB |

Une mesure ultérieure d’un seul passage UI→zone de notification a enregistré une baisse du Commit privé de l’UI de 55.27 MiB à 12.57 MiB pendant que le même moteur continuait de s’exécuter ([handoff.json](docs/evidence/2026-11-09-background-control/handoff.json)).

Article : [PDF anglais](paper/en/RamFlow-paper-en.pdf) · [PDF coréen](paper/ko/RamFlow-paper-ko.pdf) · [sources et reproduction](paper/README.md). Chaque chiffre de l’article est recalculé à partir de `docs/evidence/*/trials.csv`.

## Compilation et démarrage rapide

Il n’y a pas de `.sln`. Les projets natifs ciblent `net10.0-windows`, sauf Storage, qui cible `net10.0`. GitHub Actions compile sur `windows-latest` avec le SDK .NET 10.

### Exécuter le paquet public v0.3.4

1. Téléchargez `RamFlow-0.3.4-windows-x64.zip` depuis la [version v0.3.4](https://github.com/homesweetlove/RamFlow_Windows/releases/tag/v0.3.4) et vérifiez les sommes de contrôle publiées.
2. Extrayez le ZIP et exécutez `RamFlow-native/RamFlow.exe`.
3. Conservez les DLL fournies et `RamFlow.Service.exe` dans le même dossier. Le runtime .NET est inclus.

Ce ZIP correspond aux notes de version du 7 octobre 2026. Le `main` actuel ajoute la file de travaux, la liste explicite de cession en arrière-plan et `RamFlow.Tray.exe` par-dessus ce paquet.

### Compiler le code source actuel

Windows, le SDK .NET 10 et Python 3 sont requis. Python n’est utilisé que par les scripts de validation.

```powershell
dotnet run --project native/RamFlow.Tests -c Release
dotnet run --project native/RamFlow.Tests -c Release -- --windows --ipc
dotnet run --project native/RamFlow.Storage.Tests -c Release
./scripts/build-native.ps1
```

`build-native.ps1` exécute les tests natifs et de stockage, publie des builds `win-x64` autonomes de `RamFlow.UI`, `RamFlow.Service` et `RamFlow.Tray` dans `dist/RamFlow-native`, puis écrit `dist/RamFlow-0.3.4-windows-x64.zip`. Après une compilation depuis les sources, conservez ensemble `RamFlow.exe`, `RamFlow.Service.exe`, `RamFlow.Tray.exe` et leurs DLL.

Le mode par défaut est **Dry Run**. Les changements réels exigent **Rouvrir en tant qu’administrateur** dans Paramètres, puis la désactivation de Dry Run et une confirmation. **Quitter** dans la zone de notification restaure les paramètres que RamFlow a modifiés. Le bouton de fermeture de la fenêtre passe à la zone de notification lorsque `RamFlow.Tray.exe` est présent.

L’usage portable ne nécessite aucune installation. Depuis le dossier de distribution extrait (`dist/RamFlow-native` après une compilation depuis les sources) :

```powershell
./Install.ps1
./Install.ps1 -DesktopShortcut
./Install.ps1 -Startup
./Install.ps1 -MonitorService
./Uninstall.ps1
```

`-MonitorService` nécessite des droits d’administrateur et n’installe qu’un observateur Session 0. Les changements de ressources restent dans le moteur de session utilisateur. Quittez depuis la zone de notification avant de désinstaller.

Python hérité v0.2.0 : [docs/LEGACY_PYTHON.md](docs/LEGACY_PYTHON.md). Mesure intégrée et externe : [docs/BENCHMARK.md](docs/BENCHMARK.md).

## Sécurité et réversibilité

| Règle | Comportement |
| --- | --- |
| Par défaut | Dry Run. Un nouveau moteur démarre avec les changements réels désactivés. |
| Privilège | L’optimisation en direct et la mise en file des travaux exigent un jeton d’UI administrateur. |
| Journal d’abord | Les valeurs de processus d’origine sont persistées avant l’écriture de la priorité, d’EcoQoS ou des CPU Sets. |
| Identité | L’heure de création du PID, l’utilisateur, la session, le chemin système et l’état Critical sont revérifiés avant application et restauration. |
| Premier plan | L’application active et les processus du même nom restent protégés. La restauration est revérifiée environ toutes les 250 ms. |
| État inconnu | L’absence de données d’activité est traitée comme protégée. |
| Plein écran | La gestion automatique et le trimming du working set se mettent en pause. La cession de priorité d’arrière-plan désignée peut encore s’exécuter. |
| Working set | Le trimming exige une RAM physique disponible inférieure à 1 GiB, une pression High ou pire, une inactivité observée et des temps de recharge (120 s globaux, 900 s par PID). Windows recharge les pages trimmées lors d’un accès ultérieur ; RamFlow ne peut pas restaurer instantanément l’ancienne taille du working set. |
| File | Dry Run et Pause ne démarrent pas les travaux en attente. L’annulation s’applique uniquement aux travaux en attente. La sortie du gestionnaire ne tue pas le travail en cours. Les travaux en attente ne sont pas rejoués après un redémarrage. |
| Hors périmètre | Pas de terminaison automatique de processus, de Realtime Priority, de hooks noyau, d’écritures non documentées de priorité Nt I/O contre d’autres processus, ni de vidage de la Standby List. |
| Plantage / coupure d’alimentation | La restauration immédiate est impossible. Le prochain lancement rejoue `restore-journal.json`. |

La cession en arrière-plan peut réduire le débit d’arrière-plan. Les mesures sur un seul PC ne garantissent pas le même changement de latence sur un autre matériel. Voir [validation](docs/VALIDATION.md) et l’[étude de cas d’ingénierie](docs/ENGINEERING_CASE_STUDY.md) ([한국어](docs/ENGINEERING_CASE_STUDY.ko.md)).

## Fonctionnalités du code source actuel

| Domaine | Implémentation |
| --- | --- |
| Surveillance | RAM/Commit/cache/Standby/Modified, CPU, disque, page-in/out, batterie, compteurs GPU/température pris en charge |
| Pression | EMA de Memory Pressure, hystérésis, confirmation consécutive, détection de crise de Commit |
| Foreground First | Application active, processus du même nom et groupes de tâches ; contrôles de restauration d’environ 250 ms |
| Cession explicite en arrière-plan | Chemins complets d’exécutables dans Paramètres ; travaux en file appartenant à RamFlow |
| File de travaux | Exécutable, tableau JSON d’arguments, mémoire estimée ; concurrence 1–16 ; réserve 256–65536 MiB |
| App Nap | Après 30 minutes d’inactivité : Memory Priority / CPU Below Normal / EcoQoS ; soulagement limité du working set uniquement sous la règle de marge de 1 GiB |
| CPU Sets | Topologie officielle et EfficiencyClass ; systèmes hybrides à un seul groupe ; OFF par défaut |
| Prédiction | Comptages optionnels d’heure de la journée et de changements d’application ; la prédiction n’autorise jamais un trimming du working set |
| Stockage de modèles | Analyse HOT/WARM/COLD, archive en flux, SHA-256, récupération explicite, restaurer puis exécuter |
| Cloud | Dossiers de synchronisation ou HTTPS WebDAV ; les mots de passe restent en mémoire |
| Pagefile | Modes documentés, recommandation fondée sur le Commit, sauvegarde du premier état, application/restauration confirmée |
| IPC | Named Pipe par SID utilisateur, local uniquement, contrôles de taille/connexion/jeton administrateur |

L’archivage de modèles stocke des fichiers. Il n’utilise pas le stockage cloud comme RAM ou comme pagefile. Un hash correspondant dans un dossier de synchronisation ne vérifie que la copie locale.

## Licence

Le code source rédigé par le projet est sous [MIT](LICENSE). Les dépendances fournies conservent leurs propres licences ; voir [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
