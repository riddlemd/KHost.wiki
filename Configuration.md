# Configuration

KHost reads configuration from several places, later ones winning:

1. `appsettings.json` beside the host binary (source: [`src/KHost.UserInterface/appsettings.json`](https://github.com/riddlemd/KHost/blob/main/src/KHost.UserInterface/appsettings.json)) — the deployment defaults. `appsettings.Development.json` only sets log levels.
2. Environment variables and command-line arguments, the standard ASP.NET Core way (`Logging__LogLevel__Default=Debug`, or `--Logging:LogLevel:Default=Debug`).
3. The [settings overlay](#the-settings-overlay-cachesettingsjson) in the data folder, which App Settings writes. It is added after the other sources, so it wins over them.

Options-pattern sections bind whether or not they appear in `appsettings.json`; a key that is absent takes the default in the tables below. Most things a host changes in practice are **App Settings** (machine-wide) or **Edit Venue** (per venue), not files.

## What `appsettings.json` holds

| Section / key | Value shipped | Purpose |
|---|---|---|
| `Logging:LogLevel` | `Default` Information, `Microsoft.AspNetCore` Warning | Standard `Microsoft.Extensions.Logging` levels; `Default` sets the host's own level (Serilog writes the files). A screen the host launches inherits it; `LocalScreen:LogLevel` sets the screen's on its own. |
| `AllowedHosts` | `*` | ASP.NET Core host filter. |
| `Urls` | `http://*:5251` | Where Kestrel listens. It binds every interface so a screen or a network display can reach the stream, but only `/media` and `/ipc/screen` are answered off the machine; everything else, including the console, is refused for any other address ([[Architecture]]). |
| `FFmpegPath` | `null` | Folder holding `ffmpeg` and `ffprobe`. Blank falls through to the data folder's `bin/`, then `PATH`. Also set from App Settings → FFmpeg. |
| `Plugins:MediaDirectory` | `null` | Folder plugins download songs into. Blank means a `karaoke` folder in the user's home folder. Also App Settings → Media. |
| `Updates:FeedUrl` | `https://github.com/riddlemd/KHost/releases/latest/download` | The feed an installed copy checks at startup; empty turns update checks off. See [[Updates and Releases]]. |
| `PluginCatalog:Url` | `https://raw.githubusercontent.com/riddlemd/KHost.Releases/main/plugins.json` | The catalog the Plugins page's Available tab reads. Blank disables browsing, leaving manual installs. See [[Plugins]]. |
| `PluginCatalog:CacheLifetime` | `06:00:00` | How long a fetched catalog is reused; the cached copy is kept and shown when a fetch fails. |
| `MediaFileParsingService` | see file | Filename-to-metadata parsing for imports: `Format` (`ArtistFirst` or `TitleFirst`), `Separators`, `PrefixStripPatterns`, `TitleNoisePatterns`, `FeaturingPattern`, `FeaturingHandling` (`Ignore`, `AppendToArtist`, `MoveToNotes`, `StripFromTitle`; the shipped file sets `MoveToNotes`, the built-in default is `AppendToArtist`), `FallbackArtistName` (`Unknown Artist`). |

### Keys that are bound but not in the file

| Key | Default | Purpose |
|---|---|---|
| `Playback:PitchSettleDelay` | 600 ms | Collapses a burst of key, tempo, mix or lyric-setting changes into one stream rebuild. |
| `Playback:LeadInGraceSeconds`, `DynamicLeadIns`, `DynamicLeadInPauseSeconds` | 0, off, 3 | Lead-ins before a song's first words; written by App Settings → Lyrics. |
| `Playback:StreamRetireGrace`, `DisplayStartTimeout`, `RenderTimeout` | 8 s, 15 s, 1 min | How long a replaced encode lingers; how long the playhead waits for a display to say it is playing; the longest a song may take to be made ready. |
| `MediaStream:BaseAddress` | the host's live address | Base URL in the stream URLs handed to displays. Overwritten at startup with the address the host is actually bound on. |
| `MediaStream:WorkingDirectory` | `<temp>/khost-streams` | Scratch for per-song HLS output. |
| `MediaStream:SegmentSeconds` | `2` | HLS segment length; App Settings offers 1–10. |
| `MediaStream:GraphicsScaleHeight` | `0` (off, native size) | Frame height a CD+G is scaled into: 0, 720, 1080 or 2160 (App Settings → CD+G scaling). |
| `MediaStream:Encoder` | `Auto` | `Auto`, `Hardware` or `Software` video encoder (App Settings → Video encoder). |
| `Ads:DefaultDuration` | `00:00:10` | How long a still ad with no voiceover runs when neither its entry nor its media says. App Settings offers 5–30 s. |
| `BreakMusic:Provider` | none | The break music source every venue plays from (App Settings → Break music → Plays from). |
| `Beta:MixerHelp`, `Beta:ShortMode` | off | Features still being tried out (App Settings → Beta). |
| `LocalScreen:ExePath` | resolved per OS | The screen executable. Blank resolves beside the host: `KHost.Screen.exe` on a Windows publish (else `KHost.LocalScreen.exe`), `KHost.LocalScreen.app/Contents/MacOS/KHost.LocalScreen` inside the bundle on macOS, `KHost.LocalScreen` elsewhere. |
| `LocalScreen:ServerUri` | the host's live address | SignalR hub the launched screen connects to. Overwritten at startup with the live address. |
| `LocalScreen:LogLevel` | the host's level | The launched screen's minimum log level. |
| `ScreenServer:MaxConcurrentConnections` | `20` | Caps hub connections that have not registered yet; a connection from this machine is admitted past it. |
| `LrcLibClient:BaseAddress`, `UserAgent` | `https://lrclib.net/`, blank | The lyrics lookup service. |
| `Secrets:Store` | blank | `Keychain` puts macOS back on the keychain; by default macOS keeps secrets in owner-only files (a keychain item is lost on every update of an unsigned build). Windows uses Credential Manager, Linux the Secret Service. |
| `PluginSettings:<plugin id>` | manifest defaults | Each plugin's own settings, written from the Plugins page. |

Two environment variables sit outside configuration: `KHOST_DATA_ROOT` moves the data folder ([[Getting Started]]), and OpenTelemetry exports only when `OTEL_EXPORTER_OTLP_ENDPOINT` is set.

## The settings overlay (`cache/settings.json`)

**App Settings** (settings menu → App Settings) never rewrites `appsettings.json`. It writes a config-shaped overlay, `cache/settings.json` in the data folder, registered as the last configuration source with reload-on-change, so most values apply the next time they are read. The overlay also keeps keys put there by hand (a log level, `Secrets:Store`). Settings are in four areas, each with panels, and a search box in the page header:

| Area → panel | Overlay keys | Applies |
|---|---|---|
| Console → Interface | `Interface:CloseDialogsOnOutsideClick`, `PromptBeforeRemovingSinger`, `PromptBeforeRemovingPerformance` (both default on) | on save |
| Console → Lyrics | `Playback:LeadInGraceSeconds`, `DynamicLeadIns`, `DynamicLeadInPauseSeconds`; `Console:ShowLyricsOffsetControl` | next song / on save |
| Console → Pagination | `Pagination:Media`, `Users`, `UserGroups`, `Tips`, `Venues` (25 each, 1–500), `PerformanceHistory` (10) | next list load |
| Screen & playback → Screens | `LocalScreen:LaunchOnStartup` — open a screen when KHost starts | next start |
| Screen & playback → Video | `MediaStream:Encoder`, `GraphicsScaleHeight`, `SegmentSeconds` | next song / on save |
| Screen & playback → Break music, Ads | `BreakMusic:Provider`, `Ads:DefaultDuration` | on save |
| Media & system → Media | `Plugins:MediaDirectory` | on save, next download |
| Media & system → FFmpeg | `FFmpegPath`; status and an Install FFmpeg button (Windows x64, macOS) | on save; the status is re-checked |
| Media & system → Updates | `Updates:Automatic` (default on), `Updates:Channel` (`Stable` default, or `Test`), a Check for updates button | next start / next check |
| Beta | `Beta:MixerHelp`, `Beta:ShortMode` | on save |

`LaunchOnStartup` and `Updates:Automatic` are read once at launch, so saving them shows a "Changes take effect after restarting KHost" notice. Switching the channel from Test back to Stable also writes `Updates:DowngradeToStable`, a request to the next update check ([[Updates and Releases]]).

A refused save writes nothing; the page puts back only the one setting that was refused and keeps everything else as typed.

There is no "New venues" area any more (removed after 2.5.0). **Add Venue** starts a venue on Basic Backgrounds with no placeholder image; to start one from another venue's settings, use **Clone this venue** in the Venues Manager. The setup wizard's Backgrounds and Placeholder Image choices go straight to the first venue it makes. Old `Venues:NewVenue*` keys left in `settings.json` are ignored.

## Per-venue settings (Edit Venue)

Per-venue settings live on the venue (`Venue.Settings`, a JSON column), not in configuration. **Edit Venue** has areas down the left, one shown at a time, each holding sections:

| Area | Sections |
|---|---|
| Venue | **night ends at**, notes (the name and enabled flag are in the dialog's header and the Venues Manager) |
| Screen | Theme, Colors, Layout, Backgrounds, Marquee, Lyric progress, QR codes, "Up next" card |
| Songs & music | Playback, Lyrics, Break music, Ads |
| Queue & singers | Rotation, Limits, Duplicate songs, Showing the queue, Closing, Singers & guests |
| Hosting dashboard | the shortcuts shown on the console |

Many settings moved here from App Settings in 2.5.0 (night ends at, lyrics offset, removal prompts and others); a value an older copy kept in App Settings is carried over once, at startup. Selected settings and their defaults:

| Setting | Default | Meaning |
|---|---|---|
| `NightEndsAt` | 4:00 am | The time of day one show night ends and the next begins. "Tonight" for tips, songs sung tonight and the first-time boost counts from here, never from midnight. |
| `StopFadeSeconds` | 5 s | How long a stop fades the song out (Stop, stop after the last lyric, the singer-break crossfade). Zero stops at once. |
| `OutroStopSeconds` | off | Stop the song this many seconds (up to 10) after its last sung word. Songs without timed words are never cut short. |
| `DefaultBackingVolume` | full | Where the backing voices start on a multi-track song nobody has mixed at this venue (0–100). |
| `LyricsOffsetMilliseconds` | 0 | Moves the words against the music, up to ±2 s; positive shows them later. |
| `ColorBlindFriendlyLyrics` | off | Moves apart timed-lyric colors a color-blind viewer would confuse. |
| `LyricWordFilterEnabled` | off | **Word filter** (Songs & music): replaces listed words in timed lyrics, on the screen and in burned-in words alike. See [Word filter](#word-filter). |
| `BreakMusicFadeSeconds` | 1.5 s | Fade for break music going down and coming back. |
| `BreakMusicDuringSong` | same track | What a singer's song does to break music: stop and carry on with the same track, stop and play a new one, or keep it playing silent. |
| `CrossfadeIntoBreakMusic` | off | Bring break music in under a singer's song as it fades out. |
| `ShowEstimatedWaitTime` | on | Show each singer's estimated wait. `EstimatedWaitRounding` and `EstimatedWaitGapSeconds` (changeover per singer ahead) shape it. |
| `TippingEnabled` | on | Offer tipping at this venue. |
| `WarnOnDuplicateSong` | off | Ask before queueing a song someone has queued or sung within `DuplicateSongWindowHours` (4). |
| `RefuseSongQueuedForAnotherSinger` | off | Refuse a song another singer already has queued. |
| `RemoteSongLimit` | 0 (no limit) | Songs a singer may have queued for a remote sign-up to be taken. |
| `RemoveIdleSingersAfterMinutes` | 0 (off) | Take a singer out of the queue after this long with no songs queued. |
| `ClearQueueOnClose` | on | Empty the queue when the venue's show is closed. `ClearQueuedSongsOnClose` and `RemoveUnsungSingersOnClose` (off) refine it. |
| `QueueRotation` | FIFO, drop to end | The rotation mode and its parameters; plugins add modes. |
| `AllowAliases` | off | Show a queued alias. |
| `AdPoolId`, `BreakMusicPoolId`, `VisualisationPlaylistId` | none | The ad playlist, break music pool and visualisation playlist the venue uses. |
| `QrCodeSource` | none | Which plugin's QR code the screen draws. |
| `ScreenLayout`, `Marquee*`, theme and lyric colors | unset | How the screen looks; unset colors fall back to the screen's own. |

### Word filter

Edit Venue → Songs & music → **Word filter** has a **Replace words in the lyrics** switch (off by default) and a **Word → Shown instead** table (`LyricWordReplacements`).

- **Starting list.** The table starts as a built-in list of slurs, taken from [dsojevic/profanity-list](https://github.com/dsojevic/profanity-list) (MIT, credited in `THIRD-PARTY-NOTICES.md`). A venue that never edits it keeps following the built-in list, so a later version's additions reach it. Once edited or emptied, the list is the venue's own.
- **Matching.** Whole words only, whatever the case or accents. It also catches stretched letters, look-alike characters (`daaamn`, `d4mn`), punctuation inside the word, plurals and possessives. It never matches part of another word and allows no misspellings. A leading or trailing `*` takes any start or ending (`damn*` finds `damned`).
- **Replacement.** A blank replacement masks the word with `*`, one per letter. A replacement takes the sung word's case.
- **Timing.** A word sung over several syllables is replaced across them, so the chase still runs and no timing moves.
- **When it applies.** The filter runs first in `TimedLyricsService`, the one path both the screen and the burn-in read through, so every lyrics source is filtered the same way. A change reaches the song already up.

"Ask before removing a singer / a queued song" and the screen-launch settings are App Settings, one answer for every venue; the `PromptBeforeRemoving*` fields remain on the venue only for old data.

### Hosts override venue settings

A **host** is a user in the built-in **Hosts** group ([[Users and Permissions]]). Pick one in the settings menu's Quick Settings (**Host**, beside **Venue**); the pick needs no password and is remembered between launches. A host who left the group, or was deleted, falls back to no host.

A host's overrides are a sparse set of venue settings that apply at **every** venue: anything the host has not overridden still comes from the venue. One rule says where a change goes: **with a host picked, a change is theirs, unless Edit Venue's "Save to <venue>" is pressed.**

- With a host picked, Edit Venue shows tonight's values (venue with the host's on top) and a split Save: **Save for <host>** stores the changed and kept rows as the host's; **Save to <venue>** stores the changed rows on the venue and drops the host's value from each. Name, enabled and notes only ever go to the venue.
- Rows the host overrides carry a marker, and areas show how many of the host's own settings they hold. The Quick Settings **Host** row shows the host's name alone; hovering it tells how many of their own settings win over the venue's.
- The shortcuts on the console (stop after the last lyric, the break music bar's choices, the color-blind toggle, the lyrics offset stepper) save the same way: to the picked host from the first click, else to the venue.
- A grouped setting, such as the screen layout or the rotation, overrides as a whole.
- With no host picked, everything edits the venue.

## Command-line flags

**Host (`KHost.UserInterface`)** — any configuration key can also be given as `--Section:Key=value`.

| Flag | Effect |
|---|---|
| `--headless` | No native window: the console is served to a browser at `http://localhost:5251`. A headless host never checks for updates, and its settings menu has an Exit item the window does not. |
| `--start-page <route>` | Open that route on first load instead of the console, e.g. `--start-page /settings/app-settings`. A new install still goes to `/setup`. |

Velopack's installer and updater start `KHost.exe` with hook arguments and expect it to exit; the host handles them before anything else. There is no password-reset flag: KHost has no accounts to recover.

**Screen (`KHost.LocalScreen`)** — normally launched by the host, which passes all four.

| Flag | Default | Effect |
|---|---|---|
| `--server-uri` | `http://localhost:5000/ipc/screen` | The host's SignalR hub. The host passes its live address. |
| `--screen-id` | the machine name | Identity reported to the host; also names the screen's log files and its remembered window placement. The host names screens `Screen 1`, and so on. |
| `--key-file` | none | File holding the key the host wrote for this screen; the screen signs its messages with it, so a hand-started screen needs the key file the host created. |
| `--log-level` | `Information` | A `Microsoft.Extensions.Logging` level name. |

The host accepts one screen at a time; a second is refused.

## Runtime files

See [[Getting Started]] for the data folder layout (`cache/`, `logs/`, `plugins/`, `bin/` and the SQLite file).
