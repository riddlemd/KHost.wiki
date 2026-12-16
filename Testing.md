# Testing

```bash
# The unit tests — hermetic, no skips: green means everything ran
dotnet test tests/KHost.UnitTests

# The integration tests — drive real external tools (see below)
dotnet test tests/KHost.IntegrationTests

# The screen page's scripts (Node 22+, no packages to install)
cd src/KHost.LocalScreen/screen-ui-tests && npm test

# Narrow to one class/test
dotnet test tests/KHost.UnitTests --filter "FullyQualifiedName~Name"

# Everything in the solution
dotnet test KHost.slnx
```

The .NET suites run on **xunit v3** through the `xunit.v3.mtp-off` package, not plain `xunit.v3`: it stays on VSTest, so `dotnet test` with `--filter`, `--blame-hang-timeout` and `--logger trx` works as written here and in CI. Plain `xunit.v3` runs on Microsoft.Testing.Platform, which the .NET 10 SDK's `dotnet test` won't start. Both test projects are executables (`OutputType Exe`, as xunit v3 requires) and turn off analyzer rule xUnit1051 (pass `TestContext.Current.CancellationToken`) on purpose.

Build first with `(cd src/KHost.UserInterface && npm install)` — the UI build runs `copy:vendors` and fails without `node_modules`. When the IDE holds `bin/`, add `"-p:BaseOutputPath=./obj/_build"` as the build does (see [[Development]]).

There are three suites:

| Suite | Runs with | Needs |
|---|---|---|
| `KHost.UnitTests` | `dotnet test` | .NET SDK only — no ffmpeg, no network, no OS keychain |
| `KHost.IntegrationTests` | `dotnet test` | ffmpeg and ffprobe; some tests also need a platform feature, see below |
| Screen UI scripts | `npm test` in `src/KHost.LocalScreen/screen-ui-tests` | Node.js 22 or later |

The line between the first two: a test that needs anything outside the process — an external binary, a live network device — is an integration test. In-process I/O (temp files, in-memory SQLite) stays in the unit suite.

The CI workflow (run by hand from the Actions tab) builds and runs the screen scripts and the unit tests on Ubuntu, Windows and macOS. The release workflow runs the same gate before it packs anything (see [[Updates and Releases]]); neither runs the integration suite.

## KHost.UnitTests

xunit v3 + NSubstitute, with bUnit for components. The suite is deliberately skip-free.

- **Layout:** a test file mirrors its subject's path (`Domain/Services/Foo.cs` → `Domain/Services/FooTests.cs`); split by aspect (`Foo<Aspect>Tests.cs`) once a file passes about 600 lines. A test spanning several services lives in the owning layer's folder, named for the behaviour.
- **Naming:** the name states the observable behaviour and reads as a sentence, with underscores for spaces — `Member_Scenario_Outcome` when one member is under test, `Scenario_Outcome` when the subject is a class or a flow. Never name the implementation (`_CallsRepository`).
- Substitutes live in field initializers. An announcement is tested by subscribing a counter to the real broker the service was built with, or by substituting `IMessageBroker` and asserting `Received(1).Announce(...)`.
- Times are stored in UTC, so arrange test data in UTC; a test using local time can cancel the offset and pass by accident.
- **Component tests** render with `BunitContext`, register a broker (components inject one), set `JSInterop.Mode = JSRuntimeMode.Loose`, and dispatch a real event rather than calling a handler directly.

Notable infrastructure:

- **`SqliteTestDatabase`** — repository tests run against a real in-memory SQLite database (schema from the EF model, not migrations, so the raw FTS5 SQL isn't needed). Repository LINQ only becomes real SQL at the provider, so faking the provider would test expression trees, not behavior.
- **`TempSqliteFile`** — a test that needs a database *file* gets it here (`NewPath`, `ConnectionString`, `Delete`): pooling off, and every SQLite side file (`-wal`, `-shm`) deleted. `TempSqliteFileConventionTests` fails a test that builds its own path. Other loose files go in `TestDataRoot.Folder`, deleted when the run ends.
- **Convention tests** (`Conventions/`) — reflection and source sweeps that keep the rules in [[Development]] true:
  - `AsyncNamingConventionTests` — every `Task`/`ValueTask`-returning method ends in `Async`. A new project needs a `ProjectReference` from `KHost.UnitTests` to be covered.
  - `LicenceBoundaryTests` — an MIT project (`Abstractions`, `Common`) references only MIT projects and ships a `LICENSE`.
  - `NoStaticMethodsInAbstractionsTests` and `ExplicitEnumValuesInAbstractionsTests` — the analyzer rules behind the published contracts.
  - Others cover Razor style, async-void, header button sizes, SQLite pooling, and the release workflow.
- **Plugin tests** (`Domain/Services/Plugins/`) cover discovery failure modes (missing or invalid manifest, duplicate id, contracts the host lacks, missing entry assembly), loading and registration, settings binding, staging and applying installs, the catalog service and the payload checks. `PluginExtensionInterfaceTests` pins which interfaces are marked `[PluginExtensionPoint]`. The `CatalogSync` tests cover the catalog tool; there is no catalog test in this repo, since the catalog lives in `KHost.Releases` and has its own CI.

## KHost.IntegrationTests

Tests that drive real external tools, each guarding its own presence. Most guards are fact attributes (`RequiresFfmpegFact`, `RequiresKeychainFact`, …) that skip before the test starts; a test that can only decide while running skips with xunit v3's `Assert.Skip`, `Assert.SkipUnless` or `Assert.SkipWhen` (there is no `SkippableFact`). Only this suite skips:

- **ffmpeg / ffprobe tests** (the `HlsMediaStreamService…` encode, burn-in and stem tests, `AudioTrackMixTests`, `CdgMediaProbeTests`, `FfprobeMediaProbeTests`, `SongLevelsServiceTests`, `VideoBackdropServiceTests`…) run the real programs, found on `PATH`, and skip when ffmpeg is not installed. The open-codec test also needs a build with `libvpx-vp9` and `libopus`.
- **Hardware encoder tests** (NVENC, AMF, Quick Sync, VideoToolbox, Media Foundation) each skip on a machine that cannot run that encoder.
- **`EnvironmentCoverageTests`** is the counterweight to that skipping: if ffmpeg or ffprobe is missing from `PATH`, it fails the run in plain words rather than letting silently-skipped coverage read as a pass. Set `KHOST_SKIP_ENVIRONMENT_TESTS=1` to accept the gap.
- **`FFmpegInstallTests`** installs this machine's pinned FFmpeg build for real: it downloads the archive named for the platform in [`ffmpeg-builds.json`](https://github.com/riddlemd/KHost/blob/main/src/KHost.Domain/Services/FFmpeg/ffmpeg-builds.json) (URL, `sha256`, size), installs it into a temp folder and runs `-version` on both programs. It needs the network, and skips with `KHOST_SKIP_ENVIRONMENT_TESTS` set or where no build is pinned (Linux has none). The manifest's shape is checked offline in the unit suite.
- **OS secret store tests** (`WindowsSecretStoreTests`, `MacOsSecretStoreTests`) run against the real Credential Manager or keychain and skip on any other platform.
- **`DeepCleanTests`** run the repository's `Directory.Build.targets` Clean against a seeded output folder, checking it keeps runtime state (`cache/`, `plugins/`, `bin/`, …) and deletes only build output.

## Screen UI scripts

The screen page's JavaScript (`src/KHost.LocalScreen/screen-ui/*.js`) is tested under Node's own runner:

```bash
cd src/KHost.LocalScreen/screen-ui-tests
npm test        # node --test
```

Node 22 or later; there are no packages to install. The tests load `screen-ui/*.js` in `index.html`'s tag order into one `vm` context, so they exercise the factories that take injected clocks, canvases and senders (player commands, lyrics overlay, lead-ins, lyric progress, visualiser drawing, console shortcuts and settings search). Drawing is compared against files in `golden/`.

## Where test output goes, and cleaning up

- **Test databases** go in the system temp folder through `TempSqliteFile` (opened unpooled, deleted with their `-wal` and `-shm` files). A convention test refuses any other way of making one, so a full run leaves no `khost-*` files behind.
- **Hang dumps**: `dotnet test --blame-hang-timeout 60s` writes a *mini* dump (tens of MB) into `tests/<project>/TestResults/`, because `Directory.Build.props` sets the dump type. Add `--blame-hang-dump-type full` only when you need the whole heap: a full dump is about 8 GB. Delete `tests/*/TestResults` when you're done with them.
- **macOS signature-check copies (dev builds only)**: macOS copies a dev build's app bundle to `$TMPDIR/../X/<bundle id>.code_sign_clone/` each time it launches (about 300 MB for the screen). A signed, notarized release makes none. The console's own copy goes when it quits normally, but the screen's copy stays, since a dev build runs the screen from inside `KHost.app`, and a nested bundle's copy is kept even after a clean close. Clear them with KHost closed:

```bash
rm -rf "$TMPDIR/../X/dev.riddlemd.khost.code_sign_clone" "$TMPDIR/../X/dev.riddlemd.khost.screen.code_sign_clone"
```

## Habits worth keeping

- **Run the suite under load before trusting green** — a test that races a background task passes on a quiet machine.
- A service that starts work in its constructor races a test that stubs a substitute *after* building it; arrange everything before construction.
- To prove a handler doesn't throw after its first `await`, call it by reflection inside `cut.InvokeAsync` and await its task — bUnit swallows it otherwise. Wait for fire-and-forget work by awaiting a task the service exposes, never a fixed delay.
- A dialog with more than one way to save (Edit Venue's split Save) is tested refused, then saved the other way, both ways round.
