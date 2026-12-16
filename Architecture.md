# Architecture

KHost is a .NET 10 desktop app: a Blazor console rendered in a [Riftway](https://www.nuget.org/packages/Riftway) window (Riftway is an Electron-style .NET shell on Chromium/CEF), a Kestrel web server running in the same process, and a separate **screen** process (also Riftway) that plays the show on the room's display. Per-project detail is on [[Projects]].

## Layering

Dependencies point downward. `Abstractions` is the bottom layer and references no project.

```
UserInterface   (console window, Kestrel endpoints, startup)
     │  └────────────────────────────► LocalScreen   (screen app; referenced for its page builder only)
     ▼                                       │
   Domain ───────────► DataAccess            │
     │  │                 │                  │
     │  ├──► Secrets, LrcLib (leaves)        │
     │  └──► IPC.SignalR ◄───────────────────┘
     ▼            │
   Common ──► Abstractions ◄── Telemetry
```

- **`KHost.Abstractions`** (MIT) holds every plugin-facing interface and shared model: what a plugin builds against. It references no project (only a build-time analyzer) and no code that computes: a static method there is a build error (`KH0001`). Host-only contracts live beside their implementation, so a plugin cannot reach them.
- **`KHost.Common`** (MIT) holds helpers *over* those contracts that both host and plugins want (formatting, media rules, discovery, display layout rules). It references only `Abstractions`.
- **`KHost.DataAccess`** is EF Core 10 + SQLite persistence and the repositories ([[Data and Persistence]]).
- **`KHost.Domain`** is the business logic: stateful services registered as singletons (queue, playback, venues, users, tips, media import, the HLS encode, the local-screen display provider, plugin loading). A service with something to report announces a message on `IMessageBroker`; components subscribe and redraw. See [[Messaging]].
- **`KHost.IPC.SignalR`** is the wire between the host and its screen. Its contracts (`IScreenServer`, `IScreenClient`, `IScreenProvider`, `IScreenKeyStore`, and every command/state type) are *not* plugin contracts. Both `Domain` and `LocalScreen` reference it.
- **`KHost.LocalScreen`** is the screen app. It does not reference `Domain`; it knows only the IPC contracts.
- **`KHost.UserInterface`** is the executable: the console's Razor components, the web endpoints, startup and the window. It references everything above, including `LocalScreen` (for `ScreenPage`, which serves the venue dialog's layout preview; the screen itself runs as its own process from a copy placed in the host's output).
- **Leaves:** `KHost.Secrets` (per-OS secret store), `KHost.LrcLib` (lyrics API client), `KHost.Telemetry`, `KHost.ServiceDefaults`.

Several `Abstractions` interfaces are implemented outside `Domain` by design: the repositories and `IDatabaseInitializer` (DataAccess), `IAnalyticsService` (Telemetry), and `IInteractionDispatcher` / `IInteractionHandler<>` (UserInterface). The Chromecast display provider is not in this repository at all; it is a plugin ([[Screens and Casting]]).

## Runtime data flow

```
  Riftway console window (Blazor, in-process)      browser tab (--headless only)
        │                                                    │
        └────────────── KHost.UserInterface ─────────────────┘
                              │
        Domain services ──► EF Core / SQLite            (library, users, venues, history)
              │         └─► JSON cache (cache/*.json)    (queue, selected venue, plugin state, ...)
              │
              ├─ IDisplayProvider.LoadAsync(...) ── local screen: SignalR  /ipc/screen ──► KHost.Screen (Riftway)
              │                                                                              ▲
              └─ HlsMediaStreamService: one ffmpeg per song ── HLS at /media/{session}/{file} ┘
```

**Host ⇄ screen.** Kestrel hosts a SignalR hub (`ScreenHub`) at `/ipc/screen`. The screen app connects as a client with `--server-uri`, `--screen-id` and `--key-file`, receives commands, and reports state back. `LocalScreenProvider` (an `IScreenProvider`) launches the screen process; `LocalScreenDisplayProvider` (an `IDisplayProvider`) turns what the room should show into screen commands. Protocol details: [[Screens and Casting]].

**Why the host encodes.** For a song the screen cannot mix itself, the host runs one ffmpeg per song (`HlsMediaStreamService`, Domain) and serves the result as HLS at `GET /media/{sessionId}/{fileName}`. A display fetches that stream instead of opening library files, so the same URL works for the local screen and for a network receiver that cannot reach the library. Key and tempo changes, per-voice mixing, burned-in lyrics and video encoder choice are all applied host-side at encode time; a change of key or tempo reopens the stream at the playhead. The encode follows the connected display: a screen that decodes only open codecs gets VP9 + Opus in fMP4 segments, otherwise H.264 + AAC in MPEG-TS. The local screen can mix a format's stems itself (WebAudio), in which case no ffmpeg runs at all. The `/media` endpoint pins playlists to song start (`#EXT-X-START:TIME-OFFSET=0,PRECISE=YES`), serves segments with range support, sends `Access-Control-Allow-Origin: *`, and answers 503 with `Retry-After` while a live playlist is not yet readable. Break music and ad beds travel the same way (see [[Break Music and Ads]]). Every encode passes `-nostdin`, so an ffmpeg started from a terminal never reads the keyboard (a `q` would end the encode).

**Loading a song.** Before a song plays, `PlaybackService` runs its pre-load steps: the plugin's play check, the audio tracks check, the timed lyrics, the short version plan and the screen's load. They share **one 30-second budget** per load (`PlaybackService.PreLoadTimeout`): each step gets what the ones before it left. The step that runs it out fails the load with a dialog naming the song and that step (`KH-LOAD-TIMEOUT`), and the next Play works as usual; a song never plays without what a step was asked for (no lyrics because their read hung, for example). A step that answers "nothing" is not a failure: a song with no timed lyrics plays normally. The encode itself is not counted (it has `Playback:RenderTimeout`, [[Configuration]]), and an ad's load has its own budget.

**Network access policy.** Kestrel binds every interface (`Urls` in `appsettings.json`, default `http://*:5251`) so a screen or receiver on the LAN can fetch media. `LanAccessPolicy` is the first middleware: a request is allowed if it comes from loopback *with* a loopback `Host` header (so DNS rebinding cannot pose as local) or if its path is under `/media` or `/ipc/screen`. Everything else from off-box gets a bare 404 before it can reach the console, static assets or error pages. There is no login: the console is reachable only from the host machine, and the off-box surface is the media stream and the hub. The hub authenticates each screen on its own: a screen proves it holds a per-screen key, and every message is HMAC-signed ([[Screens and Casting]]). The `/health` and `/alive` endpoints exist only in the Development environment.

**Two persistence strategies.** The library, users, venues and performance history are relational data in SQLite. The queue, selected venue, plugin state and similar small, frequently changing state are JSON files under `cache/` via `ICacheService`. Details: [[Data and Persistence]].

## Startup sequence

`KHost.UserInterface/Program.cs`, in order:

1. **Velopack hooks.** `VelopackApp.Build()...Run()` runs first: the installer/updater starts the app with hook arguments and expects it to act and exit. An update downloaded last run is installed here, unless automatic updates are off. See [[Updates and Releases]].
2. **Parent console** attached (Windows), so an already-running message has somewhere to print.
3. **Single-instance lock.** An exclusive lock on `.instance.lock` in the data folder (`FileShare.None`; the OS drops it even on a kill). A second launch shows a native message box, or writes to stderr under `--headless`, and exits with code 1. If the file cannot be opened at all (left by another account) the message says to delete it or fix access.
4. **Legacy data adoption:** data kept beside an older build's executable is copied once into the data folder.
5. **Window shell.** Unless `--headless`, `RiftwayApp.Create("KHost")` is made before anything touches Chromium, with its profile under `<data>/browser`.
6. **Configuration and logging.** `AddKHostConfiguration` adds a `NativeShell` flag and the `cache/settings.json` overlay (written by App Settings, registered last so it wins, reloaded on change). `AddKHostLogging` sets up Serilog (console + a per-launch file in `logs/`, 10 MB roll, stale-log sweep, periodic retention). `LimitShutdownWait` caps the host's graceful exit (see Shutdown).
7. **Service registration:** `AddServiceDefaults`, `AddTelemetry`, `AddDomain`, `AddPlugins` (discovery and loading, which must precede the container build), `AddDataAccess`, `AddSignalRIPCServer`. Then one renderer: Blazor Server circuits (`AddRazorComponents().AddInteractiveServerComponents()`) when headless, or `AddRiftwayBlazor()` for the window (the two use different JS runtimes and navigation managers). Then the UI-only services, `AppUpdateService` (window only), and the interaction handlers.
8. **`InitializeHost`** (before endpoints are mapped, so a screen cannot connect to services that do not exist yet). Each step either exits the process on failure (**fatal**) or logs and carries on (**warn**): log what the plugin loader found; database initialization/migrations (fatal); venues (fatal); hosts (warn); the show-night and settings migrations (warn); singer queue (fatal); themes (fatal); plugin entry points (`IPluginInitializer`, never fatal: a plugin that throws is marked); then every `IStartsWithTheHost` service is resolved so it can subscribe to the broker before the first screen arrives (fatal); background ffmpeg/ffprobe check and video-encoder probe (not awaited); remaining migrations; break music and ad scheduling (warn).
9. **Endpoints:** `MapDefaultEndpoints` (health, Development only), the screen hub at `/ipc/screen`, the media stream and the other host endpoints below.
10. **Lifetime hooks** are registered, then **`UseKHostPipeline`**.
11. **Run.** Headless: `app.Run()`. Otherwise `RunWithNativeShell`: start Kestrel, resolve the live listening address (wildcard hosts normalised to `localhost`), open the window, and run Riftway's loop on this thread until the last window closes, then stop the host. On `ApplicationStarted` the resolved address is back-filled into `LocalScreen:ServerUri` and `MediaStream:BaseAddress` (when not set explicitly), and a screen is launched if App Settings says to launch one on startup.

**Middleware order** (`UseKHostPipeline`): the `LanAccessPolicy` gate, always first; then, only when the console is served to browsers (headless): exception handler to `/Error` (outside Development), status-code re-execute to `/not-found`, antiforgery, startup redirect (the first-run `/setup` wizard, or `--start-page`; machine-facing paths are exempt), static assets, interactive-server Razor components. In window mode the pipeline is the gate and the mapped endpoints only; the window renders the console itself.

**Host endpoints:** `/ipc/screen` (hub); `/media/{sessionId}/{fileName}` (HLS); `/media/image/{mediaId}`; song levels, video backdrops and visualiser presets under `/media/...`; `/plugins/{pluginId}/icon.png`, `/plugins/{pluginId}/themes/{themeId}.css`, `/plugins/{pluginId}/sounds/{soundId}`; `/css/themes/custom/{themeId}.css`; `/sound-board/{mediaId}`; and `/screen-preview` (the screen's own page in preview mode, for the venue dialog).

## The console window

The window is Blazor Hybrid: the console's components render in-process into a 1440×900 Riftway `BrowserWindow` (`LoadBlazor<Routes>`, host page `native.html`), on the `app://` origin. The window never goes through Kestrel for its own pages. Requests for the host's own endpoints (`/media/`, `/plugins/`, `/css/themes/custom/`, `/sound-board/`) are forwarded from the `app://` origin to Kestrel by `NativeShellRequests`; the page title is held at "KHost"; and a link the page opens in a new window goes to the OS browser, but only `http(s)` links. Anything else is refused and logged.

### The window is an appliance

A Release build's window stops behaving like a browser. The gate is the **build configuration** (`Program.IsDebugBuild`), not the environment: an unpublished run has to stay in Development to serve its static assets at all, so the environment cannot decide. In a Release build `WebPreferences.DevTools` is off, which closes the inspector and its shortcuts natively, and the host serves `/_khost/shell.js` to add `js/shell-lockdown.js`: it suppresses the page context menu except in a text field (so cut/copy/paste/spelling stay), blocks the mouse thumb buttons, and keeps swipe-to-navigate from leaving the console; the reload/back/view-source keys are handled by the shared `browser-keys.js`. A Debug build keeps its tools. The JavaScript stops casual attempts, not a determined operator. A headless browser tab gets none of this.

## Shutdown

Every graceful exit (window closed, Exit, Ctrl+C when headless, update restart) runs the `ApplicationStopping` hooks, then ends within a **5-second cap** (`HostConfigurationExtensions.ShutdownTimeout`). The default is 30 seconds, and the web server spends all of it waiting on a browser that keeps its connection open; the process, and its single-instance lock, would outlive the exit and starting KHost again would be refused as already running. So everything that matters runs in the hooks, before that wait. Nothing runs on a force kill.

`ApplicationStopping` callbacks run last-registered-first, so the registration order in `Program.cs` (lifetime hooks, then the native shell) fixes this order of execution:

1. **The native shell's hook** (registered last, so it fires first): if the host is stopping on its own (an update restart, say), it tells Riftway to quit so the window goes with it. When the window's own close started the shutdown there is nothing left to quit.
2. **Cleanup, in one hook with an explicit order**, each step guarded so a failure is logged and the rest still run: clear the singer queue (a venue's *clear queue on close*); cancel in-progress plugin installs; cancel in-progress downloads (so a provider's helper process does not outlive the host); stop break music that was kept silent under a song (so the provider restores its level); sweep the HLS sessions (`IMediaStreamService.CloseAllAsync()` kills ffmpeg and deletes the temp directories); finally remove ephemeral and single-use media files, last so no encode still holds a file open and so a queue a venue keeps still has its files.
3. **Screens the host launched are closed.** Each local display provider is told a disconnect is coming, then every `IScreenProvider.CloseSpawnedScreens()` kills the screen processes it started and revokes their keys. A screen started by hand is left alone and falls back to its lost-host behaviour. This is a kill of the host's own children, not a message on the hub (which would reach every screen).

The screen hub also drops any connection that arrives once the host is stopping, so a reconnecting screen cannot hold the exit open.

## Interaction dispatch (Domain → UI dialogs)

Domain code never references UI types. It sends a typed request through `IInteractionDispatcher` (`Abstractions`), which resolves the matching `IInteractionHandler<TRequest[, TResponse]>` from DI; handlers bridge dialogs into awaitable calls with `TaskCompletionSource`. Registered requests: edit media, show lyrics, show a plugin table, confirm a duplicate song, and a text prompt (the way a plugin asks the host for a value). Handlers are registered in `Startup/ServiceCollectionExtensions.cs`.

## Console routes and themes

Routable pages: `/` (hosting dashboard: now playing, singer queue, search), `/setup` (first-run wizard), `/Error`, `/not-found`, and under `/settings/`: `about`, `ads-manager`, `app-settings`, `break-music-manager`, `downloads-manager`, `media-importer`, `media-manager`, `plugins-manager`, `theme-manager`, `tips-manager`, `user-groups-manager`, `users-manager`, `venues-manager`, `visualisations-manager`.

Themes are CSS files: the built-ins in `wwwroot/css/themes/` (Inkwell is the default and the fallback), plugin-supplied themes served from `/plugins/{id}/themes/{themeId}.css` while the plugin is loaded, and custom themes edited in the Theme Manager, served from `/css/themes/custom/{themeId}.css`. The choice persists through `ICacheService`, and switching is an in-process service call (`ThemeService`) announced as `ThemeChanged`; there is no HTTP API for it. Plugin themes are covered on [[Plugins]].
