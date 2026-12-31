<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <strong>Español</strong> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# RamFlow for Windows

<img src="native/RamFlow.UI/Assets/ramflow.png" width="72" alt="Icono de RamFlow" />

RamFlow cede de forma reversible la prioridad de CPU y memoria del trabajo en segundo plano seleccionado para que la aplicación activa de Windows siga respondiendo bajo contención.

[![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)](native/RamFlow.Core)
[![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)](native/RamFlow.UI/RamFlow.UI.csproj)
[![Windows](https://img.shields.io/badge/Windows-0078D6?logo=windows&logoColor=white)](https://github.com/homesweetlove/RamFlow_Windows)
[![WPF](https://img.shields.io/badge/WPF-5C2D91)](native/RamFlow.UI/RamFlow.UI.csproj)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Native Windows validation](https://github.com/homesweetlove/RamFlow_Windows/actions/workflows/native.yml/badge.svg)](https://github.com/homesweetlove/RamFlow_Windows/actions/workflows/native.yml)

[Informe técnico](paper/README.md) · [Resultados de Chrome y VS Code](https://homesweetlove.github.io/work.html#ramflow) · [Versión para Linux](https://github.com/homesweetlove/RamFlow_Linux)

El código actual es C# / .NET 10 / WPF, con un motor de sesión de usuario independiente y una bandeja ligera. El [ZIP público v0.3.4](https://github.com/homesweetlove/RamFlow_Windows/releases/tag/v0.3.4) (7 de octubre de 2026) es la última versión empaquetada. El control explícito en segundo plano, la cola de trabajos consciente de la memoria y el traspaso de WPF a la bandeja llegaron después de ese ZIP. Python/PySide6 v0.2.0 se conserva para compatibilidad y pruebas de regresión.

## Arquitectura

El motor de sesión de usuario muestrea contadores de Windows, admite trabajos en cola solo cuando el margen de memoria lo permite, registra en un diario la configuración original de los procesos y restaura esa configuración cuando cambian el primer plano, la política o la identidad del proceso.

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

| Etapa | Implementación |
| --- | --- |
| Monitor de carga | RAM, Commit, caché, Standby, Modified, CPU, disco, page-in/out, batería y contadores de GPU/temperatura admitidos. La presión usa una EMA, histéresis y confirmación consecutiva. Véase [`Policy.cs`](native/RamFlow.Core/Policy.cs). |
| Cola de trabajos consciente de la memoria | [`BackgroundJobQueue`](native/RamFlow.Core/BackgroundJobs.cs) inicia un trabajo en espera solo cuando la RAM disponible cubre la estimación declarada más la reserva (1024 MiB por defecto) y el Commit proyectado se mantiene en o por debajo del 85% del límite de Commit. La concurrencia predeterminada es 1. Las estimaciones son indicios de admisión, no topes de asignación. |
| Ajuste reversible de prioridad | Los ejecutables designados y los trabajos en cola pueden bajar a Memory Priority 3, CPU Below Normal y EcoQoS sin la espera de inactividad de 30 minutos. La demanda de CPU usa histéresis de entrada al 80% / liberación al 60%. Siguen aplicándose las comprobaciones de primer plano, primer plano con el mismo nombre, sistema, lista blanca, actividad desconocida e identidad. |
| Restauración segura | La Memory Priority, la prioridad de CPU, EcoQoS y los CPU Sets originales se escriben en `restore-journal.json` antes de las llamadas Win32. La restauración comprueba la hora de creación del PID. Las restauraciones fallidas se reintentan. El diario se reproduce en el siguiente inicio tras una detención forzada. |

Al cerrar la ventana WPF se inicia `RamFlow.Tray.exe`, se espera una señal de listo y luego se sale de WPF. El mismo motor y los trabajos en ejecución permanecen activos. Un traspaso fallido conserva la UI existente. Detalles: [arquitectura nativa](docs/NATIVE_ARCHITECTURE.md).

## Resultados de referencia emparejados

Todas las cifras siguientes son medianas de cinco valores p95 a nivel de bloque. Proceden de los CSV publicados, no de una muestra de varias máquinas. Las mediciones usaron una **compilación de desarrollo posterior a v0.3.4**, en un solo PC, bajo contención sintética de CPU y memoria en segundo plano.

### Flujos de Chrome y VS Code — 10 de noviembre de 2026

Cada aplicación ejecutó cinco sesiones emparejadas con RamFlow apagado y encendido. Chrome usó un panel local generado; VS Code usó un documento TypeScript generado. Cada condición recogió 30 operaciones por función. El punto final principal de Chrome es el despacho del cliente hasta el límite observado de double-`requestAnimationFrame`. Los tiempos de VS Code son las promesas de las API integradas de finalización y guardado.

| Flujo reproducido | Sin | Con | Reducción de p95 |
| --- | ---: | ---: | ---: |
| Búsqueda de Chrome → límite de renderizado | 88.15 ms | 48.14 ms | 45.4% |
| Ordenación de Chrome → límite de renderizado | 88.56 ms | 48.95 ms | 44.7% |
| Edición de VS Code → API de finalización | 99.36 ms | 50.52 ms | 49.2% |
| Edición de VS Code → API de guardado | 62.46 ms | 31.60 ms | 49.4% |

Las cuatro operaciones fueron más rápidas en los cinco pares. El rendimiento en segundo plano bajó un **60.0%** con Chrome y un **60.3%** con VS Code. La ejecución comprobó 1,200 operaciones en 20 condiciones y confirmó que se restauró la configuración de recursos. Alcance de esa comparación: Core de producción más la bandeja empaquetada, con los ocho procesos de carga en segundo plano fuera de la cola de trabajos y con el recorte del working set desactivado.

![Mediciones emparejadas de flujos de Chrome y VS Code](docs/evidence/2026-11-10-real-apps/comparison.png)

[Estudio de aplicaciones reales](docs/REAL_APP_STUDY.ko.md) · [CSV por bloque](docs/evidence/2026-11-10-real-apps/trials.csv) · [Protocolo y JSON de resumen](docs/evidence/2026-11-10-real-apps/summary.json)

### SHA-256 sintético en primer plano — 9 de noviembre de 2026

Cinco bloques emparejados por carga. El trabajo en primer plano fue una solicitud SHA-256 de 256 MiB. La carga en segundo plano fueron ocho procesos desechables.

| Carga | Línea base | Reducción de p95 en primer plano | Reducción del rendimiento en segundo plano |
| --- | --- | ---: | ---: |
| Contención de CPU y memoria | RamFlow apagado | 43.6% | 59.6% |
| Solo contención de CPU | Motor anterior | 4.8% | 38.4% |

Las dos líneas base difieren, por lo que la diferencia entre esas reducciones de latencia es una comparación mixta. El recorte del working set estaba desactivado. La serialización de la cola quedó fuera de esta ventana de latencia.

![Latencia en primer plano y rendimiento en segundo plano bajo contención mixta](docs/evidence/2026-11-09-background-control/comparison.png)

[Estudio de control en segundo plano](docs/BACKGROUND_CONTROL_STUDY.ko.md) · [CSV por bloque](docs/evidence/2026-11-09-background-control/trials.csv) · [Protocolo y JSON de resumen](docs/evidence/2026-11-09-background-control/summary.json)

Un [estudio anterior de recorte con poca memoria](docs/SCARCITY_STUDY.ko.md) dejó el tiempo de finalización en primer plano prácticamente sin cambios. La reducción del working set sigue siendo una vía de memoria de último recurso, independiente de los resultados de latencia anteriores.

### Huella del proceso de RamFlow — v0.3.3 → v0.3.4

Tres ejecuciones internas del inicio de WPF y de la navegación por nueve páginas. Estas cifras describen **el propio proceso de RamFlow**, no la RAM del sistema ahorrada ni la velocidad en primer plano. Las repeticiones en bruto no están publicadas.

| Medición | v0.3.3 | v0.3.4 |
| --- | ---: | ---: |
| Memoria residente máxima | 347.6 MiB | 165.0 MiB |
| Memoria privada | 263.5 MiB | 80.6 MiB |

Una medición posterior de un único traspaso UI→bandeja registró que el Commit privado de la UI bajó de 55.27 MiB a 12.57 MiB mientras el mismo motor seguía en ejecución ([handoff.json](docs/evidence/2026-11-09-background-control/handoff.json)).

Artículo: [PDF en inglés](paper/en/RamFlow-paper-en.pdf) · [PDF en coreano](paper/ko/RamFlow-paper-ko.pdf) · [fuentes y reproducción](paper/README.md). Cada cifra del artículo se recalcula a partir de `docs/evidence/*/trials.csv`.

## Compilación e inicio rápido

No hay `.sln`. Los proyectos nativos apuntan a `net10.0-windows`, salvo Storage, que apunta a `net10.0`. GitHub Actions compila en `windows-latest` con el SDK de .NET 10.

### Ejecutar el paquete público v0.3.4

1. Descargue `RamFlow-0.3.4-windows-x64.zip` desde la [versión v0.3.4](https://github.com/homesweetlove/RamFlow_Windows/releases/tag/v0.3.4) y verifique las sumas de comprobación publicadas.
2. Extraiga el ZIP y ejecute `RamFlow-native/RamFlow.exe`.
3. Mantenga las DLL incluidas y `RamFlow.Service.exe` en la misma carpeta. El runtime de .NET está incluido.

Ese ZIP coincide con las notas de la versión del 7 de octubre de 2026. El `main` actual añade la cola de trabajos, la lista explícita de cesión en segundo plano y `RamFlow.Tray.exe` sobre ese paquete.

### Compilar el código actual

Se requieren Windows, el SDK de .NET 10 y Python 3. Python se usa solo en los scripts de validación.

```powershell
dotnet run --project native/RamFlow.Tests -c Release
dotnet run --project native/RamFlow.Tests -c Release -- --windows --ipc
dotnet run --project native/RamFlow.Storage.Tests -c Release
./scripts/build-native.ps1
```

`build-native.ps1` ejecuta las pruebas nativas y de almacenamiento, publica compilaciones `win-x64` autocontenidas de `RamFlow.UI`, `RamFlow.Service` y `RamFlow.Tray` en `dist/RamFlow-native`, y luego escribe `dist/RamFlow-0.3.4-windows-x64.zip`. Tras una compilación desde el código, mantenga juntos `RamFlow.exe`, `RamFlow.Service.exe`, `RamFlow.Tray.exe` y sus DLL.

El modo predeterminado es **Dry Run**. Los cambios reales requieren **Volver a abrir como administrador** en Configuración, luego desactivar Dry Run y confirmar. **Salir** en la bandeja restaura la configuración que RamFlow cambió. El botón de cerrar la ventana traspasa a la bandeja cuando `RamFlow.Tray.exe` está presente.

El uso portable no requiere instalación. Desde la carpeta de distribución extraída (`dist/RamFlow-native` tras una compilación desde el código):

```powershell
./Install.ps1
./Install.ps1 -DesktopShortcut
./Install.ps1 -Startup
./Install.ps1 -MonitorService
./Uninstall.ps1
```

`-MonitorService` necesita derechos de administrador e instala solo un observador de Session 0. Los cambios de recursos permanecen en el motor de sesión de usuario. Salga desde la bandeja antes de desinstalar.

Python heredado v0.2.0: [docs/LEGACY_PYTHON.md](docs/LEGACY_PYTHON.md). Medición integrada y externa: [docs/BENCHMARK.md](docs/BENCHMARK.md).

## Seguridad y reversibilidad

| Regla | Comportamiento |
| --- | --- |
| Predeterminado | Dry Run. Un motor nuevo arranca con los cambios reales desactivados. |
| Privilegio | La optimización en vivo y el encolado de trabajos requieren un token de UI de administrador. |
| Diario primero | Los valores originales del proceso se persisten antes de escribir prioridad, EcoQoS o CPU Sets. |
| Identidad | La hora de creación del PID, el usuario, la sesión, la ruta del sistema y el estado Critical se vuelven a comprobar antes de aplicar y restaurar. |
| Primer plano | La aplicación activa y los procesos con el mismo nombre permanecen protegidos. La restauración se vuelve a comprobar aproximadamente cada 250 ms. |
| Estado desconocido | La falta de datos de actividad se trata como protegida. |
| Pantalla completa | La gestión automática y el recorte del working set se pausan. La cesión de prioridad en segundo plano designada puede seguir ejecutándose. |
| Working set | El recorte requiere RAM física disponible por debajo de 1 GiB, presión High o peor, inactividad observada y periodos de espera (120 s globales, 900 s por PID). Windows recarga las páginas recortadas en un acceso posterior; RamFlow no puede restaurar al instante el tamaño anterior del working set. |
| Cola | Dry Run y Pause no inician trabajos en espera. Cancelar se aplica solo a trabajos en espera. La salida del administrador no mata el trabajo en ejecución. Los trabajos en espera no se reproducen tras un reinicio. |
| Fuera de alcance | No hay terminación automática de procesos, Realtime Priority, ganchos del kernel, escrituras no documentadas de prioridad Nt I/O contra otros procesos, ni vaciado de la Standby List. |
| Fallo / pérdida de energía | La restauración inmediata es imposible. El siguiente inicio reproduce `restore-journal.json`. |

La cesión en segundo plano puede reducir el rendimiento en segundo plano. Las mediciones en un solo PC no garantizan el mismo cambio de latencia en otro hardware. Véase [validación](docs/VALIDATION.md) y el [estudio de caso de ingeniería](docs/ENGINEERING_CASE_STUDY.md) ([한국어](docs/ENGINEERING_CASE_STUDY.ko.md)).

## Funciones del código actual

| Área | Implementación |
| --- | --- |
| Supervisión | RAM/Commit/caché/Standby/Modified, CPU, disco, page-in/out, batería, contadores de GPU/temperatura admitidos |
| Presión | EMA de Memory Pressure, histéresis, confirmación consecutiva, detección de crisis de Commit |
| Foreground First | Aplicación activa, procesos con el mismo nombre y grupos de tareas; comprobaciones de restauración de unos 250 ms |
| Cesión explícita en segundo plano | Rutas completas de ejecutables en Configuración; trabajos en cola propiedad de RamFlow |
| Cola de trabajos | Ejecutable, arreglo JSON de argumentos, memoria estimada; concurrencia 1–16; reserva 256–65536 MiB |
| App Nap | Tras 30 minutos de inactividad: Memory Priority / CPU Below Normal / EcoQoS; alivio limitado del working set solo bajo la regla de margen de 1 GiB |
| CPU Sets | Topología oficial y EfficiencyClass; sistemas híbridos de un solo grupo; OFF por defecto |
| Predicción | Recuentos opcionales de hora del día y de cambios de aplicación; la predicción nunca autoriza un recorte del working set |
| Almacenamiento de modelos | Análisis HOT/WARM/COLD, archivo en flujo, SHA-256, recuperación explícita, restaurar y luego ejecutar |
| Nube | Carpetas de sincronización o HTTPS WebDAV; las contraseñas permanecen en memoria |
| Pagefile | Modos documentados, recomendación basada en Commit, copia de seguridad del primer estado, aplicación/restauración confirmada |
| IPC | Named Pipe por SID de usuario, solo local, comprobaciones de tamaño/conexión/token de administrador |

El archivo de modelos almacena archivos. No usa el almacenamiento en la nube como RAM ni como pagefile. Un hash coincidente en una carpeta de sincronización verifica solo la copia local.

## Licencia

El código escrito por el proyecto es [MIT](LICENSE). Las dependencias incluidas conservan sus propias licencias; véase [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
