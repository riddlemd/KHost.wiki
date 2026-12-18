# Development

## Prerequisites

Everything in [[Getting Started]] — plus, for building:

- The **.NET 10 SDK**, at the version pinned in [`global.json`](https://github.com/riddlemd/KHost/blob/main/global.json) (a later feature band is accepted).
- **Node.js 22 or later** with npm. The build needs `node_modules` (`npm install` in `src/KHost.UserInterface/`) for its `copy:vendors` step, and the screen page's tests run on Node's own test runner.
- **FFmpeg** (`ffmpeg` and `ffprobe`) to play anything and to run the integration tests: on `PATH`, in the folder named in App Settings, or installed by KHost itself from a pinned third-party build on Windows x64 and macOS. KHost never ships it.
- Riftway (the window shell and CEF runtime) comes from nuget.org; no extra install.

Solution file: `KHost.slnx` (there is no `.sln`).

## Running for development

```bash
# The app, in its native window
dotnet run --project src/KHost.UserInterface

# Headless: no window; the console is served at http://localhost:5251
dotnet run --project src/KHost.UserInterface -- --headless
```

- **Develop and test with `--headless`.** The console is an ordinary web page at `http://localhost:5251`: drive it with browser tooling and read the DOM. Use the windowed run only for the window itself (native chrome, sizing, the appliance lockdown).
- Port 5251 is held by an exclusive `.instance.lock`, so stop one run before starting the other.
- KHost keeps its data (`cache/`, `plugins/`, `logs/`, `bin/`) in a data folder — `%LocalAppData%\KHost` on Windows, `~/Library/Application Support/KHost` on macOS, beside the executable on Linux. Set `KHOST_DATA_ROOT` to point a run somewhere else and keep it apart from your own library.

The screen (`KHost.LocalScreen`, its own process and Riftway window) is normally launched from the host's Screens dialog, which passes the host's live address as `--server-uri`. To run one by hand:

```bash
# --screen-id defaults to the machine name
dotnet run --project src/KHost.LocalScreen -- --server-uri http://localhost:5251/ipc/screen --screen-id main

# --log-level debug adds the state the page reports each tick
dotnet run --project src/KHost.LocalScreen -- --server-uri http://localhost:5251/ipc/screen --log-level debug
```

Screen logs land in the data folder's `logs/`.

### Verifying changes in the running app

The repository carries two project skills for driving the app: [`run-khost`](https://github.com/riddlemd/KHost/blob/main/.claude/skills/run-khost/SKILL.md) (launching, readiness checks, shutdown) and [`test-khost`](https://github.com/riddlemd/KHost/blob/main/.claude/skills/test-khost/SKILL.md) (a fixed walkthrough with measurable proof). They read as checklists for humans too.

The rule that matters to anyone testing by hand: **every graceful exit clears the singer queue and queued performances** (the venue's `ClearQueueOnClose` defaults on and runs on shutdown). Back up the data folder's `cache/` before a test run that will stop the app, and restore it after, or use a throwaway `KHOST_DATA_ROOT`.

### Hot reload

```bash
cd src/KHost.UserInterface
npm run dev           # runs dotnet watch
```

### Building alongside Visual Studio

Redirect the output so the IDE's `bin/` isn't locked:

```bash
dotnet build KHost.slnx "-p:BaseOutputPath=./obj/_build"
```

### Packing the contracts locally

`KHost.Abstractions` and `KHost.Common` are the NuGet packages plugins build against, published to nuget.org with each KHost release that changes them ([[Updates and Releases]]). To try a change in a plugin before it is released:

```bash
dotnet nuget add source ~/.nuget/khost-local -n khost-local   # once per machine
./build/pack-contracts.sh
```

See [[Plugins]] for the versioning rules (`<ContractsVersion>` in `Directory.Build.props`).

## SCSS and CSS

SCSS compiles inside `dotnet build` (AspNetCore.SassCompiler) — there is no separate sass step.

- Component styles live beside their component (`Foo.razor.scss` → scoped `Foo.razor.css`; the generated `.css` is gitignored — never edit or commit it).
- Shared blocks live under `wwwroot/scss` and are pulled in via `app.scss`. Only `app.scss` and `themes/*` may lack a `_` prefix — any other file without one compiles to its own stylesheet.
- Class names are prefixed `kh-`, with [BEM](https://getbem.com/introduction/) naming (`kh-button--danger`), and use SCSS nesting. No `<style>` elements and no literal inline properties; inline `style` is allowed only to set a CSS custom property for a value computed at runtime (`style="--kh-fill: @(pct)%"`). Bootstrap Icons only — no Bootstrap CSS/JS; its utility classes (`d-flex`, `mb-3`) resolve to nothing.
- A boolean is a checkbox (`<input type="checkbox" class="kh-form-check-input">` inside `label.kh-form-check`); a `<select>` takes `kh-form-select`, not `kh-form-control`.
- A `.kh-note` explains **one control and sits directly under it**, never after a run of rows.

### Narrow layouts

The console is laid out for roughly 1440px and holds together down to about 700px. Two different widths decide what shrinks, and picking the wrong one is the usual mistake:

- **Panels answer to `@container`.** `panel-resize.js` writes a pixel width onto the queue column, so a panel can be 180px wide in a 1440px window. Anything inside a panel keys off a named container (`kh-queue`, `kh-singer-info`, `kh-media-search`), never the viewport.
- **The header answers to `@media`.** It spans the window, with no splitter between it and the viewport, so window width is the only width it has.

Set thresholds against a panel's *measured* width at 1440, not a round number.

A flex item needs `min-width: 0` as well as `white-space: nowrap` to truncate: without it, it cannot go below its longest word and pushes its neighbours off the row. And `max-width` with `margin-inline: auto` on a flex item kills its stretch; add `width: 100%`.

The console owns the viewport and never scrolls; every other route scrolls as a document.

### Scoped CSS across a component boundary

A scoped rule only matches elements the component itself renders. A class handed to another component — `<Icon Class="…" />`, `<InputNumber class="…" />`, anything inside a `RenderFragment` passed as a parameter — lands on markup that carries a different scope id or none at all, and the rule silently matches nothing. Reach it with `::deep` from an ancestor the component does render:

```scss
.kh-thing__row {
    ::deep .kh-thing__field { width: 120px; }
}
```

Never lead with `::deep &__x` — the `&` expands to the parent and swallows it, leaving a selector the browser drops.

`.kh-card__body` pads a direct `<form>` child and nothing else, so a card body without a form needs its own padding.

## Code conventions

The authoritative list is [`AGENTS.md`](https://github.com/riddlemd/KHost/blob/main/AGENTS.md) in the repository; the code is the final word. The ones that come up most:

- **Where code goes.** `KHost.Abstractions` holds only what a plugin may reach (`Services/`, `Models/`): data and contracts, no behaviour. An interface a plugin must *not* reach sits beside its implementation (`KHost.Domain`, `KHost.DataAccess`). A helper both host and plugin would want goes in `KHost.Common`, grouped by area (`Media/`, `Plugins/`, `Discovery/`), never at its root. Those two projects are MIT and may reference only MIT projects (`LicenceBoundaryTests`); everything else is PolyForm Shield.
- Concrete types are registered in their project's `ProjectExtensions` (`AddDomain()` / `AddDataAccess()` / `AddPlugins()`); UI-only services in `Startup/ServiceCollectionExtensions.cs`.
- Domain services are singletons — guard mutable state with `SemaphoreSlim`.
- Repositories extend `BaseRepository<T>` (and `BaseSearchableRepository<T>` when searchable); services extend `BaseService`. Repositories open `await ContextFactory.CreateDbContextAsync()` per operation and never keep a context. Contexts default to no tracking.
- Services announce changes on `IMessageBroker` rather than raising events — there is no `StateChanged` and no `IKHostService`. A service takes `IMessageBroker` in its own constructor and calls `Broker.Announce(new ThingChanged())`; components subscribe in `OnInitialized`, hold the subscriptions in a `SubscriptionSet`, and dispose it in `Dispose`. See [[Messaging]].
- No "gate" services: a guard lives on the service that owns the call.
- Every `Task`/`ValueTask`-returning method ends in `Async` — enforced by reflection in `AsyncNamingConventionTests`; a new project must be a `ProjectReference` of `KHost.UnitTests` to be covered.
- Component logic lives in a code-behind partial (`Foo.razor.cs`), never an inline `@code` block, and the partial never names a base class. Code-behind needs its own `using` directives.
- Member order: fields → events → properties → public → protected → private → nested types.
- Names that cross a string boundary (`[JSInvokable]` called from JS, SignalR hub methods invoked by name) are passed as `nameof(...)` from C# and taken as a parameter on the JS side, so a rename cannot break silently.
- Times are stored in UTC. "Tonight" is the show night (`IShowNightClock`), never `DateTime.Today`.
- Spell it **"color"** (US) everywhere: labels, code, CSS, scripts, docs, the plugin contract and the database. Only past EF migrations still say "Colour".
- A button that starts async work ignores a second press while the first runs.

## Schema changes

`Venue.Settings` is a JSON column — adding or removing properties on `VenueSettings` is **not** a schema change and needs no migration at all. But EF reads keys missing from stored rows as `default`, ignoring property initializers, so a new setting that must default to true needs a data-only `json_set` backfill migration.

For a real schema change (any `DbSet<T>` model), add a migration:

```bash
dotnet ef migrations add <Name> --project src/KHost.DataAccess
```

Additive changes such as an index apply in place and leave the hand-written `AddMediaFts` migration alone.

Regenerating the chain from scratch is a separate, deliberate act rather than a step in adding a column. It destroys the local library, users and queue, and it drops the FTS5 setup on the floor:

1. Delete `src/KHost.DataAccess/Migrations/` and the runtime database.
2. `dotnet ef migrations add InitialSchema --project src/KHost.DataAccess`
3. Recreate `AddMediaFts` by hand — the FTS5 table and its triggers are raw SQL EF will not regenerate, and search throws `no such table: media_fts` without it. Copy the `Up`/`Down` SQL from a prior `AddMediaFts.cs`.

## Contributing

See [`CONTRIBUTING.md`](https://github.com/riddlemd/KHost/blob/main/CONTRIBUTING.md) for the workflow, license grant and DCO sign-off requirements. In short: open an issue first for anything non-trivial, branch from `main`, keep changes focused, sign off each commit (`git commit -s`), and build and test before opening a pull request:

```bash
(cd src/KHost.UserInterface && npm install)
dotnet build KHost.slnx "-p:BaseOutputPath=./obj/_build"
dotnet test tests/KHost.UnitTests
```

Work happens on topic branches (`feature/…`, `fix/…`) merged into `main`; releases are cut from `main` by tag (see [[Updates and Releases]]). See [[Testing]] for the rest of the test commands.

## Learn more

Starting points for the technologies KHost uses:

- **.NET / C#** — [.NET docs](https://learn.microsoft.com/dotnet/), [C# guide](https://learn.microsoft.com/dotnet/csharp/)
- **Blazor** — [docs](https://learn.microsoft.com/aspnet/core/blazor/), [component lifecycle](https://learn.microsoft.com/aspnet/core/blazor/components/lifecycle), [render modes](https://learn.microsoft.com/aspnet/core/blazor/components/render-modes)
- **Riftway** — the Electron-style window shell on .NET and CEF that hosts the console and the screen; packages on [nuget.org](https://www.nuget.org/packages/Riftway)
- **Velopack** — [docs](https://docs.velopack.io/), the installer and updater (see [[Updates and Releases]])
- **EF Core + SQLite** — [EF Core docs](https://learn.microsoft.com/ef/core/), [SQLite provider](https://learn.microsoft.com/ef/core/providers/sqlite/), [SQLite docs](https://www.sqlite.org/docs.html)
- **Media** — [FFmpeg docs](https://ffmpeg.org/documentation.html), [FFMpegCore](https://github.com/rosenbjerg/FFMpegCore), [HLS spec (RFC 8216)](https://datatracker.ietf.org/doc/html/rfc8216)
- **Observability** — [Serilog](https://serilog.net/), [OpenTelemetry for .NET](https://opentelemetry.io/docs/languages/net/), [HTTP resilience](https://learn.microsoft.com/dotnet/core/resilience/http-resilience)
- **Testing** — [xUnit](https://xunit.net/), [NSubstitute](https://nsubstitute.github.io/), [bUnit](https://bunit.dev/), [coverlet](https://github.com/coverlet-coverage/coverlet)
- **Styling** — [Sass guide](https://sass-lang.com/guide/), [BEM](https://getbem.com/introduction/), [Bootstrap Icons](https://icons.getbootstrap.com/)
