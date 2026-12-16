# Projects

The solution uses the `.slnx` (XML) format — open `KHost.slnx`; there is no `.sln`. Application projects live under `src/`, test projects under `tests/`, developer CLIs under `tools/`, and build-time helpers under `build/`. The layering and why it is shaped this way are on [[Architecture]].

## `src/`

| Project | Role | References |
|---|---|---|
| `KHost.Abstractions` | Every plugin-facing interface and shared model: what a plugin builds against. Published as a NuGet package; **MIT**. No static methods (analyzer `KH0001`) and explicit enum values (`KH0002`). Includes the message broker contract and the `Messages/` records ([[Messaging]]). | none (the build-time analyzer only) |
| `KHost.Common` | Helpers *over* those contracts that a host and a plugin both want: media rules, plugin version checks, discovery (including a macOS Bonjour browser), display layout rules, show-night and orthography helpers, queue-rotation helpers, storage paths (`AppPaths`). Published as a NuGet package; **MIT**. | `Abstractions` |
| `KHost.DataAccess` | EF Core 10 + SQLite: the contexts, migrations, repositories and the database initializer. See [[Data and Persistence]]. | `Common`, `Abstractions`, `Telemetry` |
| `KHost.Domain` | The business logic, as singleton services: singer queue, performances, playback, venues, hosts, users and groups, tips, media import/search/probing, the HLS encode (`HlsMediaStreamService`, ffmpeg arguments, video-encoder selection, burned-in lyrics painted with SkiaSharp + HarfBuzz), break music and ads ([[Break Music and Ads]]), lyrics, the message broker implementation, the local-screen providers (`Displays/LocalScreen`), QR codes, FFmpeg discovery and install, and plugin discovery, loading and installing ([[Plugins]]). | `Common`, `Abstractions`, `DataAccess`, `Secrets`, `LrcLib`, `Telemetry`, `IPC.SignalR` |
| `KHost.UserInterface` | The executable. The console (Blazor components) rendered in a Riftway window through `Riftway.Blazor`, or served to a browser tab under `--headless`. Kestrel stays up in both modes: it hosts the screen hub at `/ipc/screen`, the HLS stream at `/media/...` and the other host endpoints. Also startup, the single-instance lock, the app-update service (`Riftway.AutoUpdater` / Velopack, see [[Updates and Releases]]) and the interaction handlers. Copies the built screen app into its own output. | `Common`, `DataAccess`, `ServiceDefaults`, `Abstractions`, `Domain`, `Telemetry`, `IPC.SignalR`, `LocalScreen` |
| `KHost.LocalScreen` | The video output: a separate Riftway window process (`KHost.LocalScreen`; published as `KHost.Screen.exe` on Windows, in a `.app` bundle on macOS). Plays the host's HLS stream with hls.js, mixes stems with WebAudio, and draws lyrics, the venue's layout components and visualisers. The page lives in `screen-ui/` and is built into the executable. Does not reference `Domain`. See [[Screens and Casting]]. | `Abstractions`, `Common`, `Telemetry`, `IPC.SignalR` |
| `KHost.IPC.SignalR` | The host ⇄ screen link: `ScreenHub`, `ScreenServerService` (`IScreenServer`), `ScreenClient` (`IScreenClient`), the signed-envelope authentication, and the command/state types in `Contracts/`. Registered with `AddSignalRIPCServer()` + `MapIPCServer()` (host) and `CreateScreenClient()` (screen). Not a plugin contract. | `Abstractions` |
| `KHost.Secrets` | The per-OS secret store behind `ISecretStore`: Credential Manager on Windows, the Secret Service on Linux, owner-only files under `cache/secrets/` on macOS (a keychain item answers only the build that wrote it, so it would be lost on every update; `Secrets:Store` = `Keychain` opts back in). `Interop/` is ported from Git Credential Manager and kept textually close to upstream. | none |
| `KHost.LrcLib` | Standalone HTTP client for the [LRCLIB](https://lrclib.net) lyrics API, registered with `AddLrcLib()`. | none |
| `KHost.Telemetry` | OpenTelemetry metrics and activities (`KHostMetrics`, `KHostActivitySource`), the `IAnalyticsService` implementation, and the log-file naming and retention (`KHostLogFiles`). Registered with `AddTelemetry()`. | `Abstractions` |
| `KHost.ServiceDefaults` | Shared defaults: HTTP client decompression and standard resilience, OpenTelemetry that exports only when `OTEL_EXPORTER_OTLP_ENDPOINT` is set, and health checks (mapped only in Development). Consumed with `builder.AddServiceDefaults()`. | `Telemetry` |

The Chromecast display provider and the media providers are not projects in this repository; they are plugins, built against the `Abstractions` and `Common` NuGet packages ([[Plugins]]). There is no Aspire AppHost and no separate plugin SDK project: `Abstractions` is the SDK.

## `tools/`

| Project | Role |
|---|---|
| `KHost.CatalogSync` | CLI that adds a plugin's GitHub release to the plugin catalog (`plugins.json` in the `KHost.Releases` repository). References `Domain` so it enforces the host's own payload rules rather than a copy that can drift. See [[Plugins]]. |

## `build/`

| Project | Role |
|---|---|
| `KHost.Analyzers` | A netstandard2.0 Roslyn analyzer (`KH0001`, `KH0002`), referenced by `Abstractions` at build time only, so no Roslyn assembly ships to plugins. Beside it: `pack-contracts.sh` (packs `Abstractions` + `Common` to a local NuGet feed) and `check-secrets-drift.sh` (diffs `Secrets/Interop` against the pinned upstream commit; needs network), plus packaging scripts. |

## `tests/`

| Project | Role |
|---|---|
| `KHost.UnitTests` | xunit v3 + NSubstitute + bUnit. Hermetic, no skips; mirrors the `src/` layout, and repositories run against real in-memory SQLite. Also holds the repository-wide rules (licence boundary, async method naming, the analyzer checks); a new project must be a `ProjectReference` of it to be covered. See [[Testing]]. |
| `KHost.IntegrationTests` | xunit v3 tests that drive real external tools: ffmpeg encodes, hardware video encoders, the OS secret store. Needs ffmpeg/ffprobe; tests for another OS's secret store, or an encoder the machine cannot run, skip. See [[Testing]]. |

## Licences

`KHost.Abstractions` and `KHost.Common` are MIT so a plugin can build against them without taking PolyForm code; everything else is PolyForm Shield. A unit test enforces that an MIT project references only MIT projects.
