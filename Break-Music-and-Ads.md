# Break Music and Ads

Two separate services that feed the same screens: **break music** fills the room between singers, and **ads** take the gap after a performance. Both draw from playlists, and neither ever interrupts a singer. Playlists, venue choices and the host's remembered "tonight" settings are stored as described in [[Data and Persistence]].

## Priority

**Break music < Ad < Karaoke.** A song takes the room from an ad that is still running, an ad takes it from break music, and an ad is refused outright while a performance is loaded (`AdChannels.Accepts`) — it waits for the gap rather than cutting a singer short. An ad is also refused with no screen connected, with a visual or audio that is not `Ready`, or with no duration.

The one exception is silence. An ad that is a still image with no voiceover has no audio of its own (`HasOwnAudio` is false), so break music keeps playing underneath it instead of dropping the room into several seconds of nothing. An ad with a video or an audio spot suspends the bed exactly as a song does.

## Media types

A media row is one of `Karaoke`, `Video`, `Audio`, or `Image` — what the file *is*, not what it is for. There is no "ad" type: an ad is composed in a playlist out of the others.

`Karaoke` is what the queue plays: an mp4, or a cdg+mp3 pair (or a zipped pair). Karaoke tracks are deliberately not offered as break music even though many are audio files — they have no singer on them and are usually not the original recording, so they are not songs to play to a room. The playlist editor offers only `Audio` rows for break music, and `Video`, `Audio` and `Image` rows for ads. An `.mp3` with a `.cdg` beside it is the audio half of a karaoke pair, so import does not file it as break music.

## Playlists

A playlist (`MediaPool`, table `MediaPools`) has a **purpose** — `BreakMusic` or `Ads` — and an optional venue (`VenueId`; null belongs to every venue). Entries (`MediaPoolEntry`) are media rows *or other playlists*, so a venue can keep "80s" and "chill" separately and still run both from one list. An entry is a media row **or** a nested playlist, never both and never neither. Saving is refused when it would let a playlist reach itself (`MediaPoolCycles`); selection also stops at a depth of 16 as a backstop for rows edited outside the app. Deleting a media row removes its playlist lines; deleting a playlist that another one nests is refused, and deleting any playlist clears it from every venue that named it.

**Selection** (`MediaPoolSelector`, pure and seedable):

- `Sequential` — the order the host arranged (`Position`), wrapping at the end. The cursor counts picks per playlist.
- `Shuffle` — an even chance across entries, ignoring weight. The default for a new playlist.
- `Weighted` — chance proportional to an entry's `Weight` (default 1). A weight of zero excludes the entry; if every weight is zero nothing is picked, rather than falling back to an even chance.

**No-repeat window.** `NoRepeatCount` (default 3) keeps the last N picks from coming straight back. It applies in every mode. Entries are ruled out one by one, so a blocked entry makes the playlist try its siblings; if that leaves nothing, selection tries again with the window ignored rather than reporting an empty playlist. Nested playlists are searched the same way. The state (cursors and recent picks) is kept in memory per playlist and is reset whenever the playlist's entries are saved.

**Entry extras for ads.** An ad entry may carry its own audio (`AudioMediaId`) with an `AudioStart` offset (a clip out of a longer file is opened at the offset, not re-encoded) and a `Duration`. Break music uses only the entry's own media; those extras mean nothing there.

## Break music

### Where it plays from

Break music comes from a **provider** (`IBreakMusicProvider`). One provider is active for the whole app — it is chosen in App Settings (`BreakMusic:Provider` in `settings.json`), not per venue. A name that no loaded provider has falls back to the library provider, with a warning. Installs from before the choice moved carry the selected venue's old per-venue mode into App Settings once.

- **Library** (`LibraryBreakMusicProvider`, source name `LibraryBreakMusicProvider`) — the built-in provider. It plays the venue's **break music playlist** (`VenueSettings.BreakMusicPoolId`, Edit Venue → Break music). Its audio rides the display's second ("background") channel; on the local screen that is a separate media element fed by hls.js, the same way songs are, so it needs a screen connected. A display with no second channel counts as playing (the card would otherwise be hidden by a television that simply can't carry the bed) but is silent. With no playlist chosen, or nothing playable in it, nothing starts.
- **Plugin providers** — a plugin implements `IBreakMusicProvider` and appears under "Break music" on the Plugins page; the usual examples drive another app on the same machine (Spotify, YouTube Music). Their sound comes out of that app's own output, where the host cannot route, mix or fade it itself. A provider that drives another app should override `ReadPlaybackAsync`, because that app can be started, paused or stopped behind the host's back; the host adopts what it reports at startup, before each song, and whenever a track-changed message arrives. See [[Plugins]].

A provider raises no events. It publishes `BreakMusicTrackChanged` on the broker, carrying its own `SourceName`, whenever it moves to another track on its own; a message from any provider other than the active one is ignored. See [[Messaging]].

### States and who decides when

`IBreakMusicService` alone decides when break music plays; providers are told what to do and are called one at a time. The state is `Stopped`, `Playing`, `Paused` or `Suspended`.

- It starts when the host presses play on the break music bar. Nothing starts it on its own at launch or when the queue empties; after a song, an ad or the like it only comes **back** if it was playing when the room was taken.
- **Suspended** is the host's own state, never reported by a provider: break music that was `Playing` when a song or an ad with its own audio took the room. A bed the host had paused or stopped is left where they put it, and is not brought back.
- While the room is taken, start, resume and skip are refused. Switching providers stops the outgoing one first.
- The console shows what is *playing*, not what is cued: a host's pause or the hand-off to a singer takes the **break music card** down. The card is the venue's (`BreakMusicCardEnabled`, corner and colours in Edit Venue); no title means no card, no artist means no second line.

### During a singer's song

What a song does to the bed is one venue choice, **During a singer's song** (`VenueSettings.BreakMusicDuringSong`; no venue behaves as the default). It is read when a song loads and again when it ends, so a venue switch or save applies at the next song.

| Choice | While the song plays | After it |
|---|---|---|
| **Stop it, then carry on with the same track** (`SameTrack`, the default) | The provider is stopped over the fade. | Started again. The library provider moves on to the next pick of its playlist; a provider driving another app picks up where that app was. |
| **Stop it, then play a new track** (`NewTrack`) | Stopped over the fade. | Skipped to the next track and left playing. If the provider is not plainly playing afterwards (or the skip throws), it is started as usual instead. |
| **Keep it playing, silent** (`KeepPlayingSilent`) | Faded to silence and kept playing. | Faded back up from wherever the track has got to. |

The silent choice asks the provider's optional `MuteAsync`/`UnmuteAsync`. A provider that answers false, throws, or does not implement them (the default body returns false) is simply stopped for the song as before. For the library provider, muting needs a connected display that can mute its background channel (the local screen can); with nothing playing it answers false. A track that ends while silent moves on to the next one, still silent. If the bed has nothing left to bring up (a playlist that ran out under the singer), or the unmute fails, the provider is stopped, which puts its level back, and started afresh. `StopAsync` while muted must restore the provider's level, and KHost stops a silenced bed as it closes so another app is never left turned down to nothing. Anything else playing is left alone on close: break music may outlive KHost on purpose.

**Break music never blocks a song.** A provider that throws when asked to stop (or to mute, which falls back to stopping) is logged, shown as Stopped — not Suspended, so the song's end does not start it again — and the host gets a warning flash naming the provider. A venue that cannot be read counts as no venue.

The same rules apply for an ad with its own audio, since it suspends and restores the bed the same way.

### Singer break crossfade

**Singer break crossfade** (`VenueSettings.CrossfadeIntoBreakMusic`, off when unset) brings break music in under a singer's song as it ends, instead of waiting for the song to finish. When the playhead is within one **stop fade** of the end of the song (`StopFadeSeconds`, default 5 s; the same length the Stop button and "Stop after the last lyric" fade over), or when the song is stopped, playback asks the bed back (`RestoreAsync`), and it rises while the song fades out. On a song with timed lyrics, the ending also waits for the last sung word: the bed comes in at whichever is later, one fade before the end or the end of the last word, so a song sung right up to its end (AJR's "Karma") never has break music over its last line. The words are read for this whenever the crossfade is on (again after a lyrics offset change, or when it is switched on mid-song). A song with no timed words (MP3+G, video) goes by the fade alone, and Stop brings the bed in at once. It happens once per ending, and never into an ad's gap: playback asks the ad service (`AdGapForecast`) whether an ad will take the gap after this song, and if so break music waits for the ad. If the song carries on after all (played again, paused, scrubbed back), the bed that came in goes back down. A song loaded while a bed is still coming in settles that first, so the new song's suspend does not find the bed not yet playing.

### Fades

The **fade** is a venue setting, not a provider's and not the computer's: **Fade** in Edit Venue → Break music (`VenueSettings.BreakMusicFadeSeconds`, rules in `BreakMusicFade`). Offered choices: 0, 0.5, 1, 1.5, 2, 3, 4 and 5 seconds, 0 meaning cut at once. A venue that never chose one fades over 1.5 s; whatever a hand-edited value says is held between 0 and 60 s, and a value that is not a number reads as the default. It is the length a bed fades down when a singer takes the room (the stop or mute), and when a silenced bed comes back up, and the library bed's start rises from silence over it (a track following another, or a skip, needs no rise).

Every provider is handed it: it arrives as the `fadeDuration` hint of `StopAsync`, `MuteAsync` and `UnmuteAsync`, and as `IBreakMusicSettings.FadeDuration` for a provider that wants a plain property (kept for the selected venue, re-read when the selected venue changes). A provider may ignore the hint but should not keep a fade setting of its own. A `StopAsync` with no hint means the host stopped the music or switched provider.

### A bad track does not stop the bed

When the library provider starts a track or the playing one ends, it asks the playlist for the next pick and **skips over** one that is missing, not `Ready`, or whose file will not open (logged as a warning), up to **10 picks in a row**. It stops only when every pick fails. If it had already closed the track that was playing, it then stops the display's bed and clears the current track exactly once, so the card and the console do not go on naming it. When the last track simply ends with nothing after it, the same clean-up runs and the console shows Stopped.

## Ads

### When an ad runs

Only one ad playlist runs per venue at a time: `VenueSettings.AdPoolId`, null meaning the venue runs no ads. That playlist's `AdTrigger` decides when it comes due; it is checked each time a performance ends, in the gap after the song:

| Trigger | Meaning |
|---|---|
| `HostOnly` | Never on its own — the host presses the button |
| `EveryNPerformances` | After every N songs (`AdTriggerInterval`; default 4) |
| `EveryNMinutes` | On a clock, N minutes since the last ad |
| `OnIdle` | **After the last queued song**: one ad as the queue runs dry, not repeated while it stays empty |

`OnIdle` counts songs, not singers: a singer whose last song just ended stays in the queue, so it fires when no song is queued. The console calls it "After the last queued song". An interval below 1 is held at 1, so a hand-edited zero does not fire after every song. The clock starts at launch, so every-N-minutes counts from opening rather than firing into the first gap of the night.

Counters only move on an ad that actually reached the screen — a refusal (no screen connected, a song loaded, a broken file, an entry that cannot be resolved) leaves it due so the next gap tries again rather than skipping the slot. The host's play-ad button plays the next entry now under the same refusals; the button appears only when the venue has an ad playlist that resolves.

Ads run in the gap *before* break music comes back: the song's end raises "performance ended", and playback waits for the ad service to fill the gap before it restores the bed, so an ad never starts underneath break music restored a moment earlier. A silent still then runs over the bed (restored after the ad is on screen); an ad with its own audio is followed by the bed when it ends.

### How long an ad runs

The host clock ends an ad, whatever the underlying files are.

- **A video ad runs to its own end.** Its length is the video's; a separate voiceover longer than the video is cut when the video ends. Edit Playlist disables **Duration** for a video of known length and saves none.
- **Everything else** uses the entry's `Duration` when set: stills, sound-only ads, and a video whose length is unknown (none stored, or zero). Without one, an ad with a voiceover runs the audio's length minus its start offset, and a still with no voiceover runs the default (`Ads:DefaultDuration`, App Settings, 10 s unless changed, read per ad so a change applies on save). A still's own imported duration is deliberately not read.

### An ad that cannot play

An ad line that cannot play is passed over: missing media, not Ready, no length, a voiceover start at or past the clip's end, or a file that won't open. It is logged once and another line is picked, until every distinct line the playlist can return (nested playlists included) has been tried. Only then does the gap go without an ad.

### Stopping and naming an ad

- **Stop.** While an ad is on, Now Playing shows the song's **Stop** button (no Pause or seek). It fades the picture's sound and the voiceover over the venue's Stop fade, then ends the ad the way a finished ad ends: break music comes back, and no singer is dequeued or rotated. Stop is disabled while the ad is still starting and while its fade runs.
- **Now Playing** reads "Ad playing:" followed by the ad's name: the picture's title, else the sound's, so a voiceover-only ad is named too.
- **Taking turns with songs.** An ad asked for while a song is loaded or loading is refused at once, never queued behind it. If the screen goes away during an ad, the ad ends as a finished one does.
- **One ad replacing another.** A still or sound-only ad that replaces a video ad stops the video first. A silent still replacing an ad with sound brings break music back under it.

### Editing ad playlists

- A playlist cannot be deleted while another playlist contains it; the manager names the playlists that do. Otherwise deleting it clears it from every venue and from hosts' overrides.
- Deleting a media row removes the sound-only lines that used it as their voiceover, and clears the voiceover from lines that also have a picture.
- Edit Playlist says when a name is missing, and its number boxes show the value actually saved after a clamp or a refusal.

### Images

How a still fills the screen is per media row (`Media.ImageScaling`): `Fit` (whole picture, bars where the shapes disagree), `Fill` (fills the screen, cropping the overhang), `Stretch` (fills it by distorting), or `Original` (native pixels, centred; crops if larger, bars if smaller). Fit is the default.

## Volume

There is **no venue volume**: the screen plays at full level on each connect and a plugin provider plays at its own level. `IBreakMusicProvider.SetVolumeAsync` stays on the contract so older providers still load, but the host never calls it. What the host does control is the fades above. A song's own level (its remembered *Output Volume*, `MediaSongVolumes`) applies to singer songs, not to break music or ads.
