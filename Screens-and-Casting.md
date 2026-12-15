# Screens and Casting

A **display** is where the show goes: lyrics, the next-singer card, break music and ad pictures, the venue's marquee and QR code. KHost has one built-in display, the **local screen** (a window on the host machine), and a plugin extension point for others. At most **one display is connected at a time**: the local screen *or* a receiver, never both.

## Display providers

`IDisplayProvider` (`KHost.Abstractions`, marked `[PluginExtensionPoint("Display provider")]`) is a *transport*: it finds destinations, connects to one, is handed what to play (`LoadAsync(DisplayLoad)`), and drives play, pause, stop and seek. It draws nothing; presentation belongs to the provider. A provider also has an optional second audio channel (`LoadBackgroundAsync` and friends) for break music and ad beds ([[Break Music and Ads]]).

- **The local screen is core, not a plugin.** `LocalScreenDisplayProvider` ("Local Display") is registered by `AddDomain()`, travels the same path as a plugin display, and the plugin loader never binds it, so it does not appear on the Plugins page. It does not search the network (`SearchesForDevices` is false): its "discovery" is launching a screen.
- **Chromecast is a plugin.** Casting to a Chromecast is supplied by a separate plugin built against the `Abstractions` and `Common` NuGet packages, not by this repository; see [[Plugins]]. The host's part is generic: a provider declares what its device needs (`DescribeTarget()` returns a `RenderTarget`: whether it mixes stems itself, whether it needs lyrics burned into the video, whether it decodes only open codecs), and the host encodes accordingly ([[Architecture]]). A receiver cannot draw lyrics, so it asks for `BurnLyrics`; a provider for a networked device swaps the loopback in a stream URL for a LAN address. The off-box HTTP surface it fetches from (`/media`, range requests, the permissive CORS header, the LAN access policy) is host surface and stays in the host.
- **Picking a display** goes through `IDisplaySwitcher` (UserInterface), the one place that disconnects every other provider first; the menu's Display flyout and the "Launch Screen" confirmation use it. `PlaybackService` and break music find the connected provider with `ConnectedDisplay.Find`. A provider refuses a connection to a different device rather than replacing its own.
- `DisplaysChanged` is announced when the connected display or its capabilities change ([[Messaging]]).
- **No roles and no sync.** There is no primary screen, audio screen or shared timeline. Each provider reports `PlaybackStatusChanged` with its own timestamped position; the host trusts only the connected display's. Nothing is corrected towards anything. (Older versions elected an audio/primary screen and corrected followers with `SetTimelineCommand`; none of that exists now.)
- `SupportsFade` is the one device capability the host acts on: stopping waits out the fade it asks for, and a display that cannot fade (a receiver) stops at once.

## The screen app (`KHost.LocalScreen`)

A separate **Riftway** process (Chromium through CEF). It is its own executable so a crash or a slow song never takes down the console: `KHost.Screen.exe` in a Windows publish, `KHost.LocalScreen.exe` in a dev build, a `KHost.LocalScreen.app` bundle on macOS (Chromium will not start from a bare executable there).

- **The page.** `screen-ui/` (`index.html`, `player.js`, the lyric, layout and visualiser scripts, hls.js, the stem mixer) is built into the executable. Each run writes it as a file under a temp folder and loads it from `file://` (a secure context), so page edits need a rebuild. The page talks to the process over one Riftway IPC channel, `screen`, carrying JSON strings, through a preload script that exposes `window.khostScreen`.
- **Playback.** The song stream is HLS played through **hls.js** (MPEG-TS or fMP4 into Media Source Extensions; there is no native-HLS path). A stems song is mixed in the page with WebAudio, so the host runs no ffmpeg for it. **Break music and ad beds** play on a second background channel, also through hls.js for an `.m3u8` URL (a plain file URL from a plugin uses an element's `src`). If the page's Chromium has no H.264/AAC decoder, the page says so when it reports `ready` and the host encodes VP9 + Opus for it.
- **The window** is frameless and the page draws its own chrome (drag strip, edge resize, window buttons). Double-click the picture or press Escape to toggle full screen. Placement is remembered per screen id; a screen with a second monitor available opens on it, full screen.
- **Isolation.** Each screen process has its own Chromium profile under `<temp>/khost-screen/profiles/<screen id>`, so two screens do not fight over a profile lock. Autoplay is allowed process-wide: songs start on the host's command, never a click.
- **Launched by the host** (`LocalScreenProvider`, an `IScreenProvider`) from the Display flyout or the "Launch Screen" confirmation, or on startup when App Settings says to. It provisions a key, then starts the process with `--server-uri` (the host's live address plus `/ipc/screen`), `--screen-id`, `--key-file` and optionally `--log-level`. Options are under `LocalScreen:` (`ExePath`, `ServerUri`, `LogLevel`); see [[Configuration]]. The screen can also be started by hand with those arguments, but it still needs a key file the host provisioned. A screen the host launched is killed when the host shuts down ([[Architecture]]); one started by hand is left alone.
- **Lost host:** the client reconnects on its own (backoff 1, 2, 4, 8, then 15 seconds). If the host is still gone after a **5-second grace period**, the screen pauses and shows a "Lost the host" overlay, rather than playing on where nobody can stop it. The overlay clears when it re-registers.
- **Logs** go to the shared `logs/` folder, one file per screen id, with stale files swept at startup.

## IPC protocol (`KHost.IPC.SignalR`)

The host maps `ScreenHub` at `/ipc/screen` (`AddSignalRIPCServer()` + `MapIPCServer()`); the screen connects with `ScreenClient`. None of this is a plugin contract: the types live in `KHost.IPC.SignalR.Contracts`, and `LocalScreenDisplayProvider` maps host calls onto them.

**Handshake and authentication.** On connect the hub sends the screen a one-time **session nonce**. The screen registers with a signed envelope (`screen id`, sequence number, payload, MAC): HMAC-SHA256 over `nonce`, `seq` and `payload`, keyed with the per-screen key from `IScreenKeyStore` (owner-only files under `cache/screens/`; the key never crosses the wire). Every later command and state report is signed the same way with an increasing sequence, so a stranger on the LAN, or a replayed message, is refused; a refused registration is sent the reason and the connection is aborted. The key is revoked when the host closes a screen it launched.

**Limits.** At most **one screen is registered at a time**: a second id is refused, and the same id re-registering replaces the first. A connection must register within **10 seconds** or it is aborted. `ScreenServer:MaxConcurrentConnections` (default 20) caps connections, but a loopback connection is always admitted, so a cap filled from the venue network never locks out the screen on this machine. The hub drops any connection once the host is stopping. Loopback stream URLs are rewritten per screen (`StreamUrlRewriter`) to the address the screen actually connected on.

**Commands** are `[JsonPolymorphic]` on `ScreenCommandBase`; adding one needs a `[JsonDerivedType]` on the base. The host sends them with `IScreenServer.BroadcastCommandAsync`; a screen mid-handshake is skipped.

| Group | Commands |
|---|---|
| Song transport | `LoadMediaCommand` (`StreamUrl` for HLS, or `Stems` for the page to mix, `StreamStartOffset`, `Tempo`, `SongVolume`, `Reload`), `PlayCommand`, `PauseCommand`, `StopCommand` (optional `FadeDuration`), `SeekCommand`, `SetVolumeCommand`, `SetStemVolumeCommand`, `SetSongVolumeCommand`, `SetShortPiecesCommand` |
| Background channel | `LoadBackgroundCommand`, `PlayBackgroundCommand`, `PauseBackgroundCommand`, `StopBackgroundCommand`, `MuteBackgroundCommand`, `SetBackgroundVolumeCommand` |
| Pictures | `ShowImageCommand`, `HideImageCommand`, `ShowNextSingerCommand`, `HideNextSingerCommand` |
| Lyrics and backdrop | `SetTimedLyricsCommand` (words, intro card, lead-in, lyric progress), `SetVisualiserCommand` |
| Look | `SetScreenThemeCommand` (the venue's colors), `SetScreenLayoutCommand` (what is placed where), `SetScreenComponentCommand` (a component's content: marquee, QR code, break music card, song title, singer name, up next, venue logo), `SetScreenStateCommand` |

Key and tempo changes are not screen commands: the host applies them when ffmpeg builds the stream, so a transposed song is a new stream, and the screen keeps the old element playing until the new one has sound.

**State** flows back as `ScreenStateBase`: `ScreenPlaybackState` (stream URL, playing, position, a UTC sample stamp, ended, holding) about once a second and on each change, and `ScreenBackgroundState` (the bed ended). The client estimates the host's clock offset with `EchoClock()` over the hub when it connects and every 5 minutes, so report stamps are in host time. An end report the host did not take is kept, with its original stamp, and sent again on every re-registration until it lands. Capabilities are declared at registration; today that is `OpenCodecsOnly`.

The venue's lyrics, layout, theme and visualiser settings are pushed by `LocalScreenDisplayProvider`, which reads only what a plugin display could also read and decides the look itself ([[Break Music and Ads]] for the beds, [[Messaging]] for what moves it).
