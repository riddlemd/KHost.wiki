# Getting Started

## Install a release

Download the latest release from the [Releases page](https://github.com/riddlemd/KHost/releases/latest):

| | Installer | Portable |
|---|---|---|
| **Windows** (x64) | `KHost.App-win-Setup.exe` — installs for the current user, adds Start menu and desktop shortcuts, uninstalls from Installed apps | `KHost.App-win-Portable.zip` — unzip anywhere and run `KHost.exe` |
| **macOS** (Apple silicon) | `KHost.App-osx-Setup.pkg` — installs `KHost.app` into Applications | `KHost.App-osx-Portable.zip` — unzip and open `KHost.app` |

Neither needs admin rights. The other files on a release (`.nupkg`, `RELEASES`, `releases.*.json`) are what the updater reads. Linux has no download yet; run from source (below). Intel Macs can also run from source.

KHost checks for a new version once, as it starts. With **App Settings → Updates → Update automatically** on (the default) it downloads the update in the background and installs it the next time KHost starts, never mid-show. See [[Updates and Releases]] for the Stable and Test channels.

### FFmpeg

KHost plays every song through FFmpeg and reads each file's length and tags with FFprobe. It does not ship FFmpeg. It looks, per program, in this order and takes the first file that exists:

1. the folder set in **App Settings → Media & system → FFmpeg** (the `FFmpegPath` setting),
2. `bin/` in the data folder (below), where KHost installs its own copy,
3. `PATH`.

On Windows x64 and macOS (Apple silicon and Intel) KHost can download a pinned third-party build for you, from the setup wizard or from App Settings, after checking its size and SHA-256. A download that receives no data for 30 seconds fails with a plain message, and Install can be pressed again. There is no download for Linux: install FFmpeg yourself and put it on `PATH` or point the setting at its folder.

### Hardware

KHost encodes video with a hardware encoder when the machine has one and falls back to the CPU (libx264); App Settings → Video encoder can force either. Minimums from the README: an 8th-gen Core i3 / Ryzen 3 2000 / N100 class CPU, 8 GB RAM, a 128 GB SSD, and a stereo line out or class-compliant USB audio interface. A streamed song is encoded while it plays, so the encode must run faster than real time.

## Run from source

Prerequisites:

- the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) (the exact version is pinned in `global.json`),
- [Node.js](https://nodejs.org/) 22 or later and npm — the build copies vendor scripts out of `node_modules`,
- FFmpeg and FFprobe, as above.

```bash
git clone https://github.com/riddlemd/KHost.git
cd KHost
(cd src/KHost.UserInterface && npm install)
dotnet run --project src/KHost.UserInterface                 # native window
dotnet run --project src/KHost.UserInterface -- --headless   # no window; console at http://localhost:5251
```

SCSS compiles inside `dotnet build`; there is no separate sass step. A build that fails on `copy:vendors` means `node_modules` is missing: run `npm install` in `src/KHost.UserInterface` and retry. Contributor tooling is in [[Development]].

Only one instance runs per data folder (an exclusive `.instance.lock` file there), and the host listens on port 5251, so stop one run before starting another. Use `--headless` for browser-driven testing; the console is an ordinary page at `http://localhost:5251`. Screens are opened from the **Display** flyout in the settings menu's Quick Settings; the host launches the screen process itself and tells it where to connect.

## First run

Until a venue exists, every console page redirects to the setup wizard at `/setup`. Its steps, in order:

1. **Choose Backgrounds** — which shipped visualisation playlist the first venue starts on (Basic or Advanced), with previews.
2. **Choose a Placeholder Image** — optional; the first venue shows it on the screen while nothing plays.
3. **Configure Venue** — the first venue's name (up to 32 characters) and whether to clear the queue when closing.
4. **FFmpeg** — checks for FFmpeg and, if it is missing and a download exists for this computer, downloads it. "Continue without" skips it; songs will not play until FFmpeg is installed.
5. **Import Media Library** — browse for your karaoke folder and import; **Finish Setup** lands on the console.

If a venue already exists (an interrupted earlier run), steps 1–3 are skipped. Steps 1 and 2 only set up that first venue; nothing is kept as an app setting, so closing the wizard partway means it asks again next time. Change them later per venue in Edit Venue → Screen ([[Configuration]]). A venue added afterwards starts on Basic Backgrounds with no placeholder image, unless it is cloned from another venue. There is no account to create: KHost has no sign-in ([[Users and Permissions]]).

## Where the data lives

KHost keeps what it writes in one **data folder**, never inside the app's own folder where an installer owns it:

| OS | Data folder |
|---|---|
| Windows | `%LOCALAPPDATA%\KHost` (the installer owns `%LOCALAPPDATA%\KHost.App`; an update or uninstall never touches the data) |
| macOS | `~/Library/Application Support/KHost` |
| Linux | beside the executable (`src/KHost.UserInterface/bin/Debug/net10.0/` when run from source) |

Set the `KHOST_DATA_ROOT` environment variable to use another folder, for example to keep a test run's data apart. Note that a source run on Windows or macOS uses the same folder as an installed copy unless you set it. A build that kept its data beside the executable copies it into the new folder once, on first start, if the new folder holds no `cache/` yet.

| Path in the data folder | Contents |
|---|---|
| `cache/khost.db` | SQLite library: media, singers, groups, venues, tips, performances. Created on first run. |
| `cache/*.json` | State outside SQL: the queue (it survives restarts), the selected venue and host, the Sound Board, and `settings.json`, the [settings overlay](Configuration#the-settings-overlay-cachesettingsjson) App Settings writes. Subfolders hold screen keys (`screens/`), imported visualiser presets and other per-feature caches; on macOS, plugin secrets (`secrets/`). |
| `logs/` | One log file per host launch (`host-<yyyyMMdd-HHmmss>.log`) and one per screen launch; files not written to for 7 days are deleted. |
| `plugins/<id>/` | Installed plugins, one folder each. See [[Plugins]]. |
| `plugins-staging/` | Plugin payloads waiting to apply on the next start, and pending removals. A sibling of `plugins/`, never a child. |
| `bin/` | `ffmpeg` and `ffprobe` installed by KHost, with `ffmpeg-build.json` naming the build, and any program a plugin keeps there. |
| `browser/` | The console window's own Chromium profile. |
| `.instance.lock` | Held while KHost runs. |

Encoded streams are scratch and live under the system temp folder (`khost-streams`), as do each screen's Chromium profile (on Linux, a private `khost-screen` folder under `$XDG_RUNTIME_DIR` or `~/.cache` instead, [[Screens and Casting]]) and rendered backdrops; they are swept, not kept. At startup a stream or backdrop folder is deleted when the KHost that made it is gone, or when nothing has written to it for a day even if its process number is running again (numbers are reused), or when it names no owner and is an hour old. Deleting the data folder deletes the library, singers, queue and installed plugins; back it up first ([[Data and Persistence]]).
