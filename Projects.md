# Projects

The solution uses the `.slnx` (XML) format — open `KHost.slnx`; there is no `.sln`. Application projects live under `src/`, test projects under `tests/`.

## `src/`

| Project | Role |
|---|---|
| `KHost.Abstractions` | All interfaces and shared models. No project references. |
| `KHost.Domain` | Business logic and stateful singleton services: singer queue, playback, screen coordination, HLS transcoding, media import/parsing/search, venues, users, groups, tips, auth (Argon2id), lyrics, JSON file cache, queue-rotation strategies, plugin loading. Uses TagLibSharp and FFMpegCore. |
| `KHost.DataAccess` | EF Core 10 + SQLite persistence for the song library, users, groups, performances, and tips. See [[Data and Persistence]]. |
| `KHost.UserInterface` | Blazor Server app — the host console. Razor components under `Components/`. Hosts the IPC hub at `/ipc/screen` and the HLS endpoint at `/media/{sessionId}/{fileName}`. |
| `KHost.Screen2` | Photino desktop app for karaoke video/audio output. Connects to the host hub as a SignalR client and plays the host's HLS stream. References `Abstractions`, `Telemetry`, and `IPC.SignalR`. |
| `KHost.IPC.SignalR` | SignalR host ⇄ screen IPC: `ScreenHub`, `ScreenServerService` (`IScreenServer`), `ScreenClient` (`IScreenClient`). Registered via `AddSignalRIPCServer()` + `MapIPCServer()` (host) and `CreateScreenClient()` (screen). |
| `KHost.Cast` | Chromecast sender built on Sharpcaster — discovery, connection, and transport for a single receiver at a time. Deliberately separate from the screen abstractions. Registered via `AddCast()`. |
| `KHost.Plugins.Sdk` | Contracts a drop-in plugin compiles against (no project references). Plugins are loaded at runtime from a `plugins/` folder next to the host binary — see [[Plugins]]. |
| `KHost.LrcLib` | Standalone HTTP client for the [LRCLIB.NET](https://lrclib.net) lyrics API. No project references; consumed by Domain via `AddLrcLib()`. |
| `KHost.Telemetry` | OpenTelemetry metrics and trace activities (`KHostMetrics`, `KHostActivitySource`) plus the `IAnalyticsService` implementation. Registered via `AddTelemetry()`. |
| `KHost.AppHost` | .NET Aspire orchestrator. Launches `KHost.UserInterface` as an Aspire resource with the dashboard. |
| `KHost.ServiceDefaults` | Shared Aspire defaults — OpenTelemetry, HTTP resilience, service discovery. Consumed via `builder.AddServiceDefaults()`. |

⚠ `src/Plugins/` exists in the repository but is empty and referenced by nothing — plugins are **not** loaded from it (the runtime `plugins/` folder next to the binary is the load path). The directory is a leftover placeholder.

## `tests/`

| Project | Role |
|---|---|
| `KHost.UnitTests` | xUnit + NSubstitute. Mirrors the `src/` layout; repositories run against real in-memory SQLite. See [[Testing]]. |
| `KHost.IntegrationTests` | Empty skeleton — contains only the `.csproj`, zero tests and no project references. New integration tests belong here. |
