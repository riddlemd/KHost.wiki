# Plugins

KHost loads drop-in plugins at startup. A plugin is a folder containing a `manifest.json` and, usually, a .NET assembly compiled against the published contracts packages **`KHost.Abstractions`** (interfaces and models) and **`KHost.Common`** (helpers over them). Both are MIT; the rest of KHost is PolyForm Shield. A plugin that ships only themes or sounds needs no assembly at all.

## Contracts

- A plugin takes a `PackageReference` on `KHost.Abstractions` (and `KHost.Common` if it wants the helpers), never a `ProjectReference` into the KHost repo. It references them with `ExcludeAssets="runtime"` and ships neither: the package trims them, and any `Microsoft.Extensions.*` assembly, from its output, and the plugin's load context hands it the host's own copies (an `IOptionsMonitor` from another copy would be a different type). A plugin's *test* project keeps them.
- **On nuget.org from 1.6.0.** Both packages are published by `.github/workflows/publish-contracts.yml` when a `contracts-v<ContractsVersion>` tag is pushed (see [[Updates and Releases]]). The tag goes out with the KHost release that ships that version, never before: a plugin built on it runs only on a host that has it, and a published version can never be changed or deleted.
- **Between releases**, `./build/pack-contracts.sh` packs both into a local folder feed (`dotnet nuget add source ~/.nuget/khost-local -n khost-local`, once per machine), so a plugin can build against unreleased contracts. It clears the matching global-packages entries first, because NuGet never re-reads an extracted version.
- `<ContractsVersion>` in [`Directory.Build.props`](https://github.com/riddlemd/KHost/blob/main/Directory.Build.props) (currently **1.6.0**, shipping with KHost 2.6.0; 2.5.0 shipped 1.5.0) versions both packages as semver, and is the host's runtime gate.
  - **1.6.0** adds `LyricLine.Alignment` (see [Lyrics-file plugins](#lyrics-file-plugins)), Common's lyrics-file helpers, the word filter's `LyricWordReplacements` and the venue fields added after 2.5.0.
  - **Major** — a break: removing or renaming anything, changing a signature a plugin calls or implements (an added optional parameter included), a member without a default body on an extension point, a changed enum value.
  - **Minor** — an addition: a new type, message or appended enum value, a member on a host-implemented interface, a defaulted member on an extension point, an optional model field.
  - **Patch** — a behaviour fix in `KHost.Common` with no change of shape.
  - Contract enums are append-only with explicit values (a plugin compiles them as numbers). Analyzers in the build enforce it: KH0002 rejects an implicit enum value, KH0001 a static method in `Abstractions` (helpers belong in `KHost.Common`).
- A plugin's requirement is **read, not declared**: the host reads the `KHost.Abstractions/x.y.z` library in the plugin's `<EntryAssembly>.deps.json`. A plugin that needs nothing newer keeps an older package and keeps running on older hosts.
- **The host runs, installs and offers a plugin when it has the same major and the plugin's requirement is no newer than the host's** (semver order, prereleases before their release). A host refuses anything else, and the Plugins page says which side needs updating.
- **Legacy:** plugins built before 1.0 reference 0.61.0 and declare manifest `apiVersion: 8`; any 1.x host runs them. With no readable `.deps.json` entry the manifest's `apiVersion` decides (8 → 0.61.0, anything else refused). New plugins omit `apiVersion`.

## Location and lifecycle

- **Load path:** `plugins/<plugin-folder>/` inside KHost's data folder — `%LocalAppData%\KHost` on Windows, `~/Library/Application Support/KHost` on macOS, beside the executable on Linux; the `KHOST_DATA_ROOT` environment variable overrides all three. The installer never owns that folder, so updates and uninstalls leave plugins alone. A plugin installed from the catalog lands in a folder named for its id; one dropped in by hand can be named anything, since the id is read from the manifest.
- At startup, `AddPlugins()` applies any staged installs, then discovers and loads plugins, once, before the DI container is built. Each enabled plugin gets its own non-collectible `AssemblyLoadContext`; anything the host has already loaded (and every `Microsoft.Extensions.*` assembly) resolves from the default context to preserve type identity. Enabling, disabling or changing a plugin therefore requires a restart (`PluginsService` tracks `RestartRequired`).
- Enable/disable state and per-plugin settings persist in the JSON cache (`cache/plugins.json`, key `Plugins`). If that file cannot be read, a save is refused rather than replacing every plugin's settings.
- Per-plugin failures never crash startup: a plugin ends up `Disabled`, `Enabled`, `Loaded`, `Incompatible` (needs contracts this host lacks) or `Errored` (bad manifest, duplicate id, missing assembly, load failure), shown in the Plugins manager at `/settings/plugins-manager`.
- The entry point is built with `ActivatorUtilities.CreateInstance` against the host container, so its constructor takes any `KHost.Abstractions` service interface. `IPluginContext` carries the calls where the host supplies the identity: `GetSecretAsync`/`SetSecretAsync`, `RegisterQrCodeAsync`/`UnregisterQrCodeAsync`, and `AddWarning`/`ClearWarning` for a line on the Plugins page.
- **HTTP goes through `IHttpClientFactory`**, never `new HttpClient()`; the host's clients carry automatic decompression and the standard resilience handler (10 s per attempt, 30 s in all, retrying only safe methods).
- A plugin that runs ffmpeg asks `IFFmpegService.Locate` rather than naming it bare. The host's shared `bin/` folder (`IHostDirectories.BinDirectory`) is where a plugin's own helper program may go, under a distinct name; never write over `ffmpeg` or `ffprobe` there.

## Manifest

`manifest.json`, validated against [`manifest.schema.json`](https://github.com/riddlemd/KHost/blob/main/src/KHost.Abstractions/Models/Plugins/manifest.schema.json) (draft-07, `additionalProperties: false`):

| Field | Required | Notes |
|---|---|---|
| `id` | yes | GUID, generated once and never changed; unique across installed plugins. |
| `name`, `version` | yes | |
| `entryAssembly` | no | Must end in `.dll` and exist in the plugin folder. Omit it for a content-only plugin (themes, sounds). |
| `author`, `description`, `icon` | no | `icon` is a Bootstrap Icons name, or `image` for a `plugin.icon.png` (PNG, at most 128×128) beside the manifest. |
| `homepage`, `repository`, `support`, `license` | no | Shown as the Plugins page's meta line; only `http(s)://` addresses are linked (contracts 1.3.0; older hosts ignore them). |
| `settings[]` | no | Each: `key`, `type` (`string`/`int`/`bool`), `label`; optional `section`, `description`, `optional`, `secret` (masks the field), `default`. |
| `buttons[]` | no | `key`, `label`, optional `style` (`primary`/`secondary`/`danger`) and `icon`; run through `IPluginButtonHandler`. |
| `importFormats[]` | no | Extra file extensions (`".ext"`) the media importer's folder scan recognises; counted for **loaded** plugins only. |
| `qrCode` | no | `{ "label": … }` — a standing QR registration that puts the plugin in the venue's QR source list. |
| `themes[]` | no | `{ name, file }`; `file` is a `.css` inside the plugin folder, under 256 KB; its file name (lowercase letters, digits, dashes) is the theme id. Needs contracts 1.2.0. |
| `sounds[]` | no | `{ name, file }`; Sound Board clips (mp3, m4a, aac, ogg, opus, wav, flac), under 5 MB each. Needs contracts 1.4.0. |
| `apiVersion` | no | Legacy only; omit. |

A content-only plugin has no `.deps.json` to read, so the host takes its requirement from what it ships: 1.2.0 for themes, 1.4.0 when it also ships sounds.

### Settings

A plugin with settings names its class with `IPlugin<TSettings>` on its entry point (`TSettings` is declared in the plugin's own assembly; one per plugin). The loader binds it to `PluginSettings:{id}` — manifest defaults, saved values on top, a saved value of the wrong declared type dropped — and any constructor can take `IOptions`, `IOptionsSnapshot` or `IOptionsMonitor<TSettings>`. A save reloads it, so `CurrentValue` and `OnChange` move at once and **settings never need a restart**. Credentials do not belong in settings: keep them with `IPluginContext.SetSecretAsync`, which writes to the machine's own secret store, filed under the plugin's id so one plugin cannot name another's.

## Extension points

The loader binds every interface marked `[PluginExtensionPoint]` that a plugin type implements, and nothing else, so a plugin implementing a host service is never registered over it. A type implementing several is one singleton behind all of them. The marked interfaces:

- **`IMediaProvider`** — an external media search source (`SearchAsync` returning `MediaSearchEntity` results with `MediaProviderAction`s). The host's own library search is the built-in local provider. The media search split button's main button searches the local library only; the dropdown lists each provider by `DisplayName`, plus **All providers** once more than one is registered. A provider that throws is logged and skipped.
- **`IQueueRotationMode`** — a queue-rotation strategy with `Id`/`Name`/`Description`, selectable per venue. An id already taken by the host or an earlier plugin wins, silently, so prefix ids; a venue whose mode is gone falls back to FIFO.
- **`IBreakMusicProvider`** — a source of between-singer music, selectable per venue. See [[Break Music and Ads]].
- **`IDisplayProvider`** — a transport for the one connected display (discovery, connect, load, play/pause/stop/seek). The local screen provider is core, not a plugin.
- **`IMediaPlaybackGate`** — lets a subscription provider refuse queueing or playing its own content; the host routes the question to the owning plugin.
- **`IMediaProbe`**, **`ITimedLyricsProvider`**, **`IMediaRenderer`**, **`IPlayableMediaSource`**, **`IMediaRefetcher`** — read, describe or render a container the host cannot (probe and lyrics claim a file from its path alone).
- **`IPluginButtonHandler`** — runs the buttons declared in the manifest.

Beyond these, a plugin can contribute QR codes, console themes, Sound Board clips and import formats through the manifest, ask for text with `IInteractionDispatcher`, show a table with `ShowPluginTableRequest`, tell the host something with `IFlashService`, and hand downloads to `IMediaAcquisitionService`. A failure the host can act on is reported with `KHostException`.

### Lyrics-file plugins

A format plugin adds no catalog and no search. It implements `ITimedLyricsProvider`, claims a song that has a lyrics file of the same name beside it (`Song.mp3` + `Song.lrc`), and converts that file to the same `TimedLyrics` every other source gives. The screen, the burned-in words, the word filter, the lyrics offset, lead-ins, the progress bar, duet lanes and "stop after the last lyric" then treat it exactly like a KaraFun song. Short mode needs a beat grid only KaraFun files carry, so it is not offered for these songs.

The official ones, one repository per format, each MIT and needing KHost 2.6.0:

| Plugin | Repository | Reads |
|---|---|---|
| LRC Lyrics | [KHost.Plugins.Lrc](https://github.com/riddlemd/KHost.Plugins.Lrc) | `.lrc`: plain, Enhanced (`<mm:ss>` per word) and ESLyric |
| ASS Karaoke Lyrics | [KHost.Plugins.Ass](https://github.com/riddlemd/KHost.Plugins.Ass) | `.ass` / `.ssa` with `\k` karaoke timing, including Karaoke Mugen templater files |
| TTML Lyrics | [KHost.Plugins.Ttml](https://github.com/riddlemd/KHost.Plugins.Ttml) | `.ttml` / `.dfxp`, including Apple Music-style word timing and background vocals |
| WebVTT Lyrics | [KHost.Plugins.WebVtt](https://github.com/riddlemd/KHost.Plugins.WebVtt) | `.vtt` with inline word timestamps, including YouTube's rolling auto-captions |

Helpers in `KHost.Common/Lyrics` (1.6.0) keep these plugins small and consistent:

- **`LyricSidecar.Find(song, ".ext", ...)`** — the lyrics file beside a song, from `CanProvide`. Only plain audio and video are claimed, never a song with CD+G graphics. The exact file name is tried first, and the CD+G check runs only once a lyrics file is there: the host asks every plugin about every song it reads words for, so a folder listing per ask would scan the KJ's whole library folder. `LyricSidecar.ReadAsync` reads it under a size limit (1 MB by default).
- **`LyricText.Decode(bytes)`** — a byte-order mark first, then strict UTF-8, then Latin-1.
- **`LyricSyllables.SpreadByLength`** — spreads a line timed only as a whole across its words by length, so the chase still sweeps the line.

**Placing a line.** `LyricLine.Alignment` (`LyricAlignment`: `Start`, `Center` or `End`) says where the words sit inside the line's box. It is read in the song's direction, so a right-to-left line at `Start` sits against the box's right edge. The screen and the painter size a line to its box's height, shrink it only to fit the width, then place it. A plugin with no positions of its own gives each line a full-width box with `Center` and never guesses how wide the words draw. `Start` is the default, so older providers draw as they always have, and a host older than 1.6.0 draws every line at `Start`.

**Errors.** A file that cannot be read or makes no sense is logged as a warning naming the song, and the plugin returns no lyrics; the song plays as it would without the plugin. Only a cancellation is passed on.

### Built-in queue rotation

`QueueRotationStrategyFactory` resolves a venue's rotation config to a strategy. Built-in modes: FIFO (default), Round Robin, Reverse, Longest Wait First, Fewest Songs First, Weighted Fair, Weighted Lottery, Pure Lottery, Shuffle Bucket — plus modifiers (cool-down, VIP tier, first-time boost) applied via the config.

## Installing from the catalog

The Plugins manager has two tabs. **Installed** lists what is on disk, and offers an **Update** button on a row (and **Update all**) when the catalog has a newer release this host can run. **Available** browses the catalog and installs from it.

The catalog is `plugins.json` in the public repo [riddlemd/KHost.Releases](https://github.com/riddlemd/KHost.Releases), read raw from `main` (`PluginCatalog:Url`, cached for `PluginCatalog:CacheLifetime`, 6 hours by default). The KHost repo itself holds no catalog. It is fetched when the Plugins manager opens — never at startup, because a console runs on whatever wifi the room has. A failed fetch keeps the last copy and shows the error on the Available tab (the Installed tab just shows no updates); a catalog with an unknown `schemaVersion` is rejected whole.

### What the host checks before installing

A plugin runs in-process with the host's own access, so the catalog is the trust root and a release is only offered when it is served over **https** and carries a **`sha256`**. On install the host:

1. downloads the asset with no credentials, hashing it as it streams (a payload over 64 MB is refused; a download that receives no data for 30 seconds fails, and Install can be pressed again);
2. refuses it unless the hash matches the one the catalog published;
3. checks every zip entry for a path escaping the destination **before writing any of them**, and caps the expanded size;
4. reads the `manifest.json` inside and requires its `id` to match the catalog entry and the contracts it needs to be ones this host has;
5. requires `entryAssembly` to resolve inside the plugin folder.

Any failure leaves the installed plugin untouched.

### Staging and the restart

Nothing installs into a running host: plugins load at startup, and on Windows a loaded assembly is locked. A verified payload is parked in `plugins-staging/` — a **sibling** of `plugins/`, since the loader treats every subdirectory of `plugins/` as a plugin — and applied on the next start, before discovery. Until then the row reads *Restart to install*, with an **Undo** that drops the payload. Applying a payload never stops startup: one that cannot be applied is set aside as `<id>.failed/` with an `error.txt` and is not retried. An update replaces the plugin wherever it sits, including a hand-dropped copy in a differently named folder.

An update never deletes the old copy before the new one is in. Each old copy is moved aside into staging as `.old-<folder>`, the update is moved into `plugins/`, and only then are the old copies deleted; if anything fails first, they are put back. A start that died halfway is finished or undone at the next start: a `.old-*` copy whose plugin is now installed nowhere is put back, otherwise it is deleted. A `plugins/<id>` folder with no readable manifest (left by a failed delete) is treated as leftovers and cleared the same way, so it never blocks an install. Staging runs before there is a logger, so it returns plain-English notes that `PluginInitializer` logs.

Removing a plugin works the same way: it is marked, and the folder is deleted on the next start. Its settings are kept, so reinstalling restores them.

### Which release is offered

Per plugin, the host takes the highest plugin `version` whose requirement it covers, that is installable and matches this platform (platform second: a newer neutral build beats an older one built for this OS, and at the same version the platform build wins). A release's requirement is its `contractsVersion`, else its legacy `apiVersion` (8 → 0.61.0, anything else is not for this host). Releases are never removed from the catalog, so older hosts keep finding the newest build they can run.

| Row reads | Meaning |
|---|---|
| **Not compatible** | Nothing listed will run here — either every release needs contracts this host lacks, or none is built for this platform. The tooltip says which (and whether KHost or the plugin needs the update). |
| **Not verifiable** | A release targets this host but is published without an https URL and a checksum, so the host cannot know it got what the catalog described. Only the publisher can fix it. |
| **Installed** | The newest release the host can use is already installed. |

## Publishing a plugin release

A release is a **zip** holding `manifest.json` at its root (or inside a single wrapping folder), the entry assembly, and its `.deps.json` — `AssemblyDependencyResolver` reads that to find plugin-private dependencies, and the host reads the contracts requirement from it. Do **not** ship `.pdb` files or any contract assembly (`KHost.Abstractions`, `KHost.Common`): a plugin-local copy is never loaded and only adds weight.

Publish a GitHub release on a **public** repository (tag matching the manifest version, zip attached), then add it to the catalog.

### Adding it to the catalog

Entries are written by `tools/KHost.CatalogSync` from a KHost checkout, never by hand:

```bash
dotnet run --project tools/KHost.CatalogSync -- <owner/repo> [--tag v1.2.0] [--asset name.zip] [--rid win|macos|linux] [--capabilities "Media provider"] [--catalog <path>]
```

It finds the `KHost.Releases` checkout beside the KHost one (`--catalog` names it otherwise), reads the GitHub release, downloads the asset **unauthenticated**, hashes what it actually received, unpacks it through the host's own install checks (all but this host's contracts, since the catalog lists builds for every host), and writes the entry from the manifest and `.deps.json` inside. That includes `contractsVersion` and the legacy `apiVersion` (8 for a 0.61.x requirement, 9 otherwise, so hosts that predate `contractsVersion` refuse it cleanly). Run `python3 tools/validate.py plugins.json` in the `KHost.Releases` checkout, then review and commit. A merge to `main` there is live for every host. Never type a hash, size, `contractsVersion` or `apiVersion`.

Two reasons it works this way:

- **Unauthenticated on purpose.** The host sends no credentials, so a release on a private repository reads as `404` to it. Checking with `gh` or any authenticated client passes happily while every host gets nothing.
- **GitHub's digest is cross-checked, never copied.** GitHub recomputes an asset's `sha256` from whatever was uploaded, so it attests to transport and not to what anyone reviewed. The hash that reaches the catalog is the one the sync run computed, and a mismatch aborts.

### Platform-specific builds

A release may name its platform with `rid`: `win`, `macos` or `linux`, optionally with an architecture (`win-x64`). **Leave it blank** for a build that runs anywhere — that is what a plugin should aim for, and blank is the common case. Name a platform only where an OS API forces a separate build.
