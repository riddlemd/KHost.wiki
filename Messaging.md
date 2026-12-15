# Messaging

Services and components in the host talk through `IMessageBroker` rather than through C# events. The contract lives in `KHost.Abstractions/Messaging/` (so a plugin can subscribe to what the show is doing); the implementation is `MessageBroker` in `KHost.Domain`.

There is no `StateChanged` event and no `IKHostService`. A service with something to report takes `IMessageBroker` in its own constructor (never through `BaseService`, which carries only a logger) and announces a message. Services that never report anything take nothing.

## Publishing

```csharp
_broker.Announce(new PlaybackChanged());               // fire and forget
await _broker.PublishAsync(new SomethingHappened());   // wait for every handler
```

`Announce` is for a message that only means "this moved, redraw": a publisher that waited for every component to finish rendering would stall the show to do it. `PublishAsync` is for the case where the publisher's next decision depends on what the handlers did; for example the next-singer card is published with `PublishAsync`, and a break music provider publishes `BreakMusicTrackChanged` the same way. (`Announce` is `_ = PublishAsync(message)`.)

## Subscribing

```csharp
[Inject] private IMessageBroker Broker { get; set; } = default!;
private readonly SubscriptionSet _subscriptions = new();

protected override void OnInitialized()
    => _subscriptions.Add(Broker.Subscribe<PlaybackChanged>(_ => InvokeAsync(StateHasChanged)));

public void Dispose() => _subscriptions.Dispose();
```

`Subscribe` has a synchronous `Action<TMessage>` overload and an async `Func<TMessage, CancellationToken, Task>` one, and returns an `IDisposable`. A missed unsubscribe keeps the subscriber alive on the broker, which for a Blazor component means holding its whole circuit; `SubscriptionSet` exists so one `Dispose` drops all of them. Work a handler starts and cannot await (`InvokeAsync(async () => ...)` from a broker or timer handler) ends in `.LogFailures(Logger)`, since a discarded task's failure otherwise reaches nobody.

## Guarantees

- Handlers run **one at a time, in subscription order**. What one handler does can decide what the next is allowed to do, and a show where an ad and break music race for the room cannot be reproduced.
- A handler that throws is **logged and skipped** (an error naming the message type). A broken subscriber must not stop the queue reaching the next singer. A cancellation requested by the publisher's own token still propagates.
- Routing is on the message's **runtime type**, and exact: a handler for a base type is not called for a derived message.
- Handlers are copied on write and **never invoked under a lock**. Do not take a lock around a publish either: `ScreenServerService` raises `ScreenConnected` / `ScreenDisconnected` only after releasing its lock, and its handlers detach with `_ = Task.Run(...)` because the event is a plain `EventHandler` on the hub's thread.

## The messages

Messages are empty records, one per service, named for the fact. Those a plugin may subscribe to are in `KHost.Abstractions.Messaging.Messages`:

- **Show state:** `PlaybackChanged`, `SingerQueueChanged`, `PerformancesChanged`, `UpNextChanged`, `NextSingerAnnounced` (carries the card), `NextSingerWithdrawn`, `TimedLyricsSettingsChanged`, `QrCodeOfferChanged`.
- **Break music and ads:** `BreakMusicChanged`, `BreakMusicTrackChanged` (names the provider), `AdsChanged`.
- **Library and media:** `MediaLibraryChanged`, `MediaImportChanged`, `MediaPoolsChanged`, `DownloadsChanged`, `VisualisationPlaylistsChanged`, `VisualiserPresetsChanged`, `FFmpegChanged`.
- **People and venues:** `VenuesChanged`, `SelectedVenueChanged`, `UsersChanged`, `UserGroupsChanged`, `TipsChanged`.
- **Host and plugins:** `DisplaysChanged` (the connected display, or what it can do, changed), `PluginsChanged`, `PluginCatalogChanged`, `PluginInstallsChanged`, `PluginTableChanged`, `FlashChanged`.

Others are host-internal and live beside the service that announces them, so they are not plugin contracts: `SelectedHostChanged`, `SingerMovedUpByHost` and `TipEntered` (paired into the "moved up for a tip" mark), `ScreenLayoutDraftChanged`, `MixerHelpChanged`, `ShortPlansChanged`, `ShortPlaybackChanged`, `SingerPinsChanged`, `TipMovesChanged`. Two more live in the UI project because what the console looks like is nobody else's business: `ThemeChanged` (a different theme was picked) and `ThemesChanged` (the set of themes moved).

**`VenuesChanged` and `SelectedVenueChanged` are not interchangeable.** The first says some venue was added, edited or removed: the list moved, and it is for the UI. The second says the settings in effect tonight may be different: a different venue was selected, the selected venue was edited, or the host picked changed (a host's overrides lay on top of the venue). Anything that pushes venue settings to a display or re-reads them must take `SelectedVenueChanged`; subscribing to `VenuesChanged` means editing an unrelated venue's phone number re-pushes settings to the screen mid-song.

## What is still an event, and why

- **LocalScreen's `StreamMediaPlayer` and `IScreenClient`**: the screen is a separate process. The broker is in-process; SignalR is the transport, and pretending otherwise would hide the network.
- **`IDialogService.ShowRequested`**: a request with a payload and one legitimate subscriber, not a notification.
- **`IPlaybackService.PositionChanged`**: twice a second all night, and it says only that `Position` moved. Take it to redraw a playhead and nothing else.
- **`IPlaybackService.PerformanceEnded`**: a request whose payload the subscriber fills (an ad registers through it, and playback waits).
