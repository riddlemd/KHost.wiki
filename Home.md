# KHost

Source-available karaoke hosting software built on **.NET 10**. KHost pairs a host console for running the night (singers, songs, playback) with a local screen app that shows the song to the room. Installers are published for Windows (x64) and macOS (Apple silicon); Linux runs from source.

KHost is two programs:

1. **The host** (`KHost.UserInterface`) — the console the host (KJ) works in: queue up singers, search the library, edit singers and venues, and control playback in real time. The console is Blazor, rendered in its own native window on **Riftway**, a .NET desktop shell on Chromium (CEF), through Riftway.Blazor. With `--headless` there is no window and the same console is served to a browser at `http://localhost:5251`. The host also runs Kestrel, which serves the stream, media and the screen's connection.
2. **The screen** (`KHost.LocalScreen`) — a Riftway window in its own process that shows the karaoke output. It plays what the host sends and draws the words, marquee, QR codes and the rest of the screen layout itself.

When a song starts, a renderer answers what the connected display gets: stems the display mixes itself, a stream the host encodes with FFmpeg into HLS at play time (one FFmpeg per song, nothing pre-rendered), or both. **One display is connected at a time**: the local screen, or a device a plugin supplies, such as a Chromecast through the Chromecast plugin. The connected display reports the song's position, and the host trusts only that report.

![The KHost console during a show](images/01-dashboard-during-a-show.png)

More pictures of the console and the room screen: [[Screenshots]].

## Documentation

| Page | Contents |
|---|---|
| [[Screenshots]] | The console and the room screen during a show |
| [[Getting Started]] | Installing a release, running from source, the first-run wizard, where data lives |
| [[Configuration]] | `appsettings.json` keys, the settings overlay, App Settings, Edit Venue and host overrides, command-line flags |
| [[Users and Permissions]] | Users, groups and hosts; why there is no sign-in |
| [[Updates and Releases]] | Velopack updates, the Stable and Test channels, downgrading, the release process |
| [[Architecture]] | Layering, runtime data flow, startup, network access policy |
| [[Projects]] | Every project in the solution and its role |
| [[Screens and Casting]] | The screen app, display providers, IPC, casting |
| [[Break Music and Ads]] | Playlists, selection, ad triggers, volume |
| [[Messaging]] | The in-process message broker services and components talk through |
| [[Data and Persistence]] | Database schema, text folding, full-text search, JSON cache, migrations |
| [[Plugins]] | Plugin contracts, manifest format, loading, extension points, the plugin catalog |
| [[Development]] | Contributor workflow, conventions, hot reload, SCSS |
| [[Testing]] | Test projects, infrastructure, external-tool requirements |

## Features

- **Singer queue and rotation** — add, remove and reorder singers; each venue chooses its rotation mode (FIFO with drop-to-end by default; plugins add more). Each singer's wait is estimated, with optional rounding and a changeover gap per singer ahead. A toggle closes or reopens remote sign-ups mid-show.
- **Song search** — SQLite FTS5 (trigram) search over the local library, forgiving about spelling: `bjork` finds Björk and `kesha` finds Ke$ha, because stored text and query are folded the same way. A plain search reads the local library only; plugin media providers are searched when asked for.
- **Now Playing** — play, pause, stop (with a fade) and seek; per-song key (±6 semitones), tempo (±50%) and, where a song has stems, the level of each voice.
- **Venues, and hosts who override them** — each venue keeps its own rules and the look of its screen. Several people can host; a host keeps their own versions of venue settings, which apply at every venue ([[Configuration]]).
- **The screen** — laid out per venue in Edit Venue → Screen: marquee, QR codes, song and singer badges, a lyric progress bar and the "Up next" card around the words, with a live preview. The local screen can play a library video or a visualisation under the words.
- **Lyrics** — a provider's timed lyrics are drawn on the screen, or burned into the video for a display that cannot draw them. Plugins add lyrics files beside a song (LRC, ASS, TTML, WebVTT), and a per-venue word filter can replace listed words. Plain-text lyrics come from [LRCLIB.NET](https://lrclib.net).
- **Break music and ads** — between singers KHost fills the room from break music; a venue can choose an ad playlist that plays in the gap after a performance, never over one ([[Break Music and Ads]]).
- **Sound Board** — pads of short sounds to play over the room from the console, with a volume per pad. Plugins can ship sound packs.
- **Tips and history** — tips are recorded, in whole cents, against the singer and the venue they were taken at; performance history shows each singer's songs with tonight's and all-time totals. "Tonight" ends at a per-venue time (4:00 am unless the venue sets one), not at midnight.
- **Plugins** — media providers, break music providers, queue-rotation modes, display providers (casting), media formats, QR codes, themes and sound packs. Install them from the catalog in the `riddlemd/KHost.Releases` repository or by hand ([[Plugins]]).
- **Updates** — an installed copy updates itself through Velopack, on a Stable or Test channel ([[Updates and Releases]]).
- **Settings search** — App Settings and Edit Venue each have a search box. The setup wizard can download FFmpeg for you on Windows x64 and macOS.
- **Themes** — switchable console themes, custom themes you edit yourself, and themes that plugins ship; laid out for 1440px and usable down to about 700px.
- **An appliance, not a browser** — in its own window a Release build has no page context menu outside text fields, no developer tools, and no reload or back shortcuts ([[Architecture]]).
- **Observability** — Serilog logs to files in the data folder; OpenTelemetry exports (OTLP) only when `OTEL_EXPORTER_OTLP_ENDPOINT` is set.

There is no sign-in: the console answers only on the machine it runs on ([[Users and Permissions]]).

## Tech stack

| Layer | Technology |
|---|---|
| Runtime | .NET 10 (SDK pinned in [`global.json`](https://github.com/riddlemd/KHost/blob/main/global.json)) |
| Desktop shell | Riftway (Chromium Embedded Framework) — the console window through Riftway.Blazor, and the screen window |
| Host server | ASP.NET Core / Kestrel (stream, media, the screen's connection) |
| Host ⇄ screen IPC | SignalR |
| Encoding | FFmpeg and FFprobe, one process per song, served as HLS. Never shipped with KHost: found on `PATH`, in a configured folder, or installed from a pinned third-party build |
| Burned-in lyrics | SkiaSharp and HarfBuzz paint the words into the encode |
| Database | SQLite via Entity Framework Core 10 |
| Installs and updates | [Velopack](https://velopack.io) |
| Plugin contracts | `KHost.Abstractions` and `KHost.Common` (MIT, NuGet packages; `ContractsVersion` 1.6.0) |
| Secrets | `KHost.Secrets`: Credential Manager on Windows, the Secret Service on Linux, owner-only files on macOS |
| Observability | Serilog, OpenTelemetry (OTLP) |
| Styling | Sass (SCSS), BEM naming with a `kh-` prefix, Bootstrap Icons |

Exact package versions live in [`Directory.Packages.props`](https://github.com/riddlemd/KHost/blob/main/Directory.Packages.props).

## License

KHost is licensed under the [PolyForm Shield License 1.0.0](https://github.com/riddlemd/KHost/blob/main/LICENSE), **except** `KHost.Abstractions` and `KHost.Common`, the two projects a plugin builds against, which are MIT. Self-hosting for any purpose, including commercial karaoke events, is permitted; offering KHost or a derivative as a competing product or hosted service requires a separate license. See the [README](https://github.com/riddlemd/KHost#license) for details and contact.
