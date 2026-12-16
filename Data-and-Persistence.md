# Data and Persistence

KHost keeps its state in three places, all under one per-user **data root** (see [Where the data lives](#where-the-data-lives)):

- **SQLite via EF Core 10** — the song library, users and groups, venues (with their settings as JSON), playlists, performances, tips, host overrides and per-file volumes. File: `cache/khost.db`.
- **JSON cache files** (`ICacheService` → `JsonFileCacheService`, `cache/*.json`) — small, frequently-mutated session state: the singer queue, the selected venue and host, theme, plugin state, the sound board.
- **`cache/settings.json`** — the overlay the App Settings page writes, read back as the last configuration source.

## Where the data lives

`KHost.Common.Storage.AppPaths.DataRoot` decides, per OS, and is created on first use:

| OS | Data root |
|---|---|
| Windows | `%LocalAppData%\KHost` |
| macOS | `~/Library/Application Support/KHost` |
| Linux | beside the executable |
| Any | the value of the `KHOST_DATA_ROOT` environment variable, when set (for example to keep a test run's data apart) |

The Windows installer owns `%LocalAppData%\KHost.App`, replaces it on every update and deletes it on uninstall, which is why the data is not kept there; the macOS executable sits inside a signed `KHost.app`. Older builds kept everything beside the executable: on startup `AppPaths.AdoptLegacyData` copies that `plugins/` and `cache/` into the data root once, and only while the data root has no `cache/` yet, so a later run never overwrites the library with an old copy. A second KHost on the same data root is refused by an instance lock (`.instance.lock`) taken before anything is touched.

Under the data root:

| Path | What |
|---|---|
| `cache/khost.db` | The database. |
| `cache/settings.json` | App Settings overlay. |
| `cache/*.json` | The JSON cache (below). |
| `cache/secrets/` | Owner-only secret files, used on macOS (the Keychain only when `Secrets:Store` asks for it). Windows keeps secrets in Credential Manager and Linux in the Secret Service, so nothing is written here. |
| `cache/screens/` | The local screen's keys and window placement. |
| `cache/visualiser-presets/` | Imported visualiser presets. |
| `cache/short-mode/`, `cache/mixer-help/` | Per-song work done once and kept, one JSON file per media id (`<id>.json`), written like the cache files below. |
| `logs/` | Host and screen logs. |
| `plugins/`, `plugins-staging/` | Installed plugins and their staging area — see [[Plugins]]. |
| `bin/` | FFmpeg installs. |
| `browser/` | The window's Chromium profile. |

Deleting the data root deletes the library, users and queue. A dev run from source uses the same location as an installed build unless `KHOST_DATA_ROOT` points elsewhere.

## Database

`DefaultContext` is registered through `AddDbContextFactory` with global `NoTracking` query behaviour; repositories create a context per operation. An entity whose JSON settings hold a list (a venue's screen layout) cannot be saved by `Update` on a detached copy, so `VenuesRepository.UpdateAsync` loads the row tracked, copies the fields on and swaps `Settings` whole. The design-time factory used by `dotnet ef` targets a separate `khost_design.db` beside the DataAccess assembly, never the live database. Failed saves are logged by `RefusedSaveLogging`: a unique-index refusal a repository turns into a message for the host logs one line, every other failure (foreign key, NOT NULL) still logs at Error.

### What startup does

`DatabaseInitializer` creates the folder, runs `MigrateAsync`, then five repairs:

1. **Fold the sort columns** — media rows that predate `TitleFolded`/`ArtistFolded` have them filled in (Unidecode cannot run in SQL, so the migration leaves them empty).
2. **Fold the file paths** — media rows that predate `FilePathFolded` have it filled in (`FoldUnfoldedMediaPathsAsync`). The migration cannot do it with SQLite's `upper()`, which folds ASCII only and would store `SöNG` for `Söng`, a row that would then never be found by its path. A filled row is never empty again, so later starts find nothing to do.
3. **Sweep stalled downloads** — rows left in an *acquiring* status by an unclean shutdown become `Broken`, or `NotDownloaded` when their provider asked the host to keep the file only for a while (ephemeral or single-use) and the file is gone.
4. **Reconcile file lifetime** — for ephemeral or single-use rows, `Ready` with a missing file becomes `NotDownloaded`, and `NotDownloaded` with the file back becomes `Ready`.
5. **Ensure the shipped visualisation playlists** — "Basic Backgrounds" and "Advanced Backgrounds" (fixed ids, built-in so they cannot be deleted) are recreated if a row is somehow gone.

It does **not** seed a user, venue or media. The built-in user groups (Admins `…0001`, Regulars `…0002`, Hosts `…0003`) and the shipped playlists come from migrations; the first venue is created by the setup wizard.

### Entities

| Entity (table) | Notes |
|---|---|
| `Media` (`Media`) | A library row: path, `Type` (`Karaoke`, `Video`, `Audio`, `Image`), `Status`, `Duration`, title/artist, `Source`/`SourceKey` (the providing plugin and its own id for the file), `IsEphemeral`/`IsSingleUse` (the host deletes the file later and keeps the row as `NotDownloaded`), `ImageScaling` (for stills), size and the two hashes. Search runs on the folded columns. No navigation properties. |
| `Venue` (`Venues`) | Name (unique), address, phone, `Enabled`, plus `Settings`, an owned `VenueSettings` stored as one JSON column (`OwnsOne(...).ToJson()`) with nested `QueueRotation` and `ScreenLayout` (with its `Items`). Break music, ads, marquee, QR code, theme colours, fades, volumes and most other per-venue choices live in it — see [Venue settings](#venue-settings). |
| `KHostUser` (`Users`) | Name, `NameFolded` (unique), notes. Many-to-many with groups; one-to-many with tips and with foreign keys (both cascade). There is no password or permission column: KHost has no login. |
| `KHostUserForeignKey` (`UserForeignKeys`) | A provider's id for a singer: `(Source, Key)` unique, `IsEphemeral`, cascade from the user. How a plugin recognises the same person next time. |
| `KHostUserGroup` (`UserGroups`) | Name (unique), description, `ExcludeFromSingerQueue`. Three rows seeded with fixed GUIDs. Built-in groups are found by id, never by name, so a host may rename them. See [[Users and Permissions]]. |
| `HostSettings` (`HostSettings`) | One row per host user: `Overrides`, a sparse JSON object of top-level `VenueSettings` keys that host changes. Cascade from the user. Not in `Abstractions`, so plugins' user model gains no column. |
| `Performance` (`Performances`) | One queue/history entry: singer, media, venue, `QueuePosition` (null once sung), and how that turn is sung — `Pitch`, `Tempo`, `Short`, `LeadVolume`, `BackingVolume`, `VoiceVolumes` (JSON), `Background` (JSON, a per-performance visualiser override), `SungAs`, `SingerNotes`. |
| `Tip` (`Tips`) | `AmountInCents`, `PaymentMethod`, notes, user (cascade) and venue. |
| `MediaPool` / `MediaPoolEntry` (`MediaPools`, `MediaPoolEntries`) | Playlists for break music and ads — see [[Break Music and Ads]]. |
| `VisualisationPlaylist` / `VisualisationEntry` | The playlists of backgrounds behind the words; an entry names a built-in or imported preset, or a video from the library, plus its `Color`/`ColorScheme`, `BarCount`, `Brightness`, `Saturation`, `Sensitivity` and `RespectsVenueTheme`. |
| `MediaSongVolume` (`MediaSongVolumes`) | The remembered *Output Volume* of one library file (percent, rest = 100, so a file at 100 has no row). Keyed by the media id, cascade from the media row; reached through its own repository, not `BaseRepository`. |
| `UserGroupMembership` (`UserGroupMemberships`) | `(GroupId, UserId)` join entity, not a `DbSet`; use `context.Set<UserGroupMembership>()`. |

**Foreign keys.** Enforced: `Tip.UserId`, `UserForeignKey.UserId`, `HostSettings.UserId`, both membership keys, `MediaSongVolume.MediaId`, `VisualisationEntry.VisualisationPlaylistId` (all cascade), `MediaPoolEntry.MediaPoolId` and `MediaPoolEntry.MediaId` (cascade — a media row deleted from the library takes its playlist lines with it) and `MediaPoolEntry.ChildPoolId` (**restrict** — deleting a playlist another playlist nests fails rather than quietly emptying the parent). Deliberately not enforced: `Performance.SingerId/MediaId/VenueId`, `Tip.VenueId`, `MediaPool.VenueId` and `VisualisationEntry.VideoMediaId` are indexed or plain GUID columns, so deleting a song, singer or venue does not erase the record that someone sang it. Deleting a playlist through `MediaPoolService` also clears it from every venue that named it.

### Venue settings

`Venues.Settings` is JSON, so adding or removing a property on `VenueSettings` is not a schema change. Two consequences:

- EF reads a key missing from a stored row as `default(T)` and ignores the property initialiser. A setting that must default to something else is either declared nullable (`BreakMusicFadeSeconds`, `StopFadeSeconds`, `DefaultBackingVolume`, `OutroStopSeconds`, …) or backfilled by a data-only migration using `json_set` (`BackfillQrCodeEnabled`, `BackfillGuestRemoteSettings`). Settings that default to off (for example `BreakMusicDuringSong`, `CrossfadeIntoBreakMusic`) need nothing.
- The model snapshot lists every JSON key, so the migration chain contains many migrations with empty `Up`/`Down` (`VenueBreakMusicDuringSong`, `VenueSingerBreakCrossfade`, `VenueBreakMusicFade`, …) that exist only to move the snapshot.

A key the model no longer maps is simply dropped the next time EF saves the venue. One startup step reads a retired key by raw SQL first: `IRetiredVenueSettingsReader` hands the old per-venue break music mode to `VenueBreakMusicModeMigration`, which copies it into App Settings (`BreakMusic:Provider`) once, only when App Settings names none yet. `AllowGuestRemote` is ignored by the mapping on purpose: the guest lock is open at every launch and is reported on the venue, never stored there.

Hosts: with a host picked, a change to a setting goes to that host's `HostSettings.Overrides` rather than the venue, and the selected venue is read with the overrides laid on top. See [[Configuration]].

### Import deduplication

Import decides whether a file is already in the library by its bytes, not its name, so a song that was renamed, moved or copied into a second folder is recognised instead of imported twice. Three tiers, cheapest first:

1. **Size** — `Media.FileSize`. A file whose size matches no row is new, and is never opened during filtering.
2. **Sampled hash** — `Media.SampledHash`, a SHA-256 over the length plus the first and last 64 KB. Only files whose size collides pay for this. It cannot see a difference confined to the middle of a file, which is why it never decides on its own.
3. **Full hash** — `Media.ContentHash`, SHA-256 over the whole file, computed only to confirm a sampled match. A false positive would silently drop a song the user wanted, which is worse than a duplicate row.

Same-size files are commoner in a karaoke library than elsewhere: CD+G is fixed-rate at 96 bytes per 1/300 s, so `.cdg` sizes land on a coarse grid. The confirm step carries that weight.

Rows imported before fingerprints existed are measured (a stat, no read) at the start of the next import run; their hashes fill in lazily, only when a size collision actually needs them. Duplicates *within* one selection are caught too, not just against the stored library.

This catches byte-identical files only — the same song re-encoded is a different file, and recognising that would need audio fingerprinting, which KHost does not do. The path lookup (`GetExistingFilePathsAsync`) remains for the media browser, which flags already-imported files while listing a folder; it compares paths case-sensitively on Linux and case-insensitively elsewhere. On macOS and Windows it, and `FindByFilePathAsync`, match on the indexed `FilePathFolded` column (see [Text folding](#text-folding)); on Linux they match `FilePath` exactly.

### Tables as SQLite has them

Generated from the current EF model snapshot (`DefaultContextModelSnapshot`), so this is the shape on disk. SQLite has only five storage classes, so `TEXT` covers a lot of ground: GUIDs, `DateTime`, `TimeSpan` and `TimeOnly` are all stored as text, and booleans and enums as `INTEGER`. Columns are listed in the snapshot's (alphabetical) order after the key.

#### `HostSettings`

| Column | Type | Null | Key / index |
|---|---|---|---|
| `UserId` | TEXT | no | **PK**, FK → `Users.Id` (cascade) |
| `Overrides` | TEXT | no | — |

#### `Media`

| Column | Type | Null | Key / index |
|---|---|---|---|
| `Id` | TEXT | no | **PK** |
| `Artist` | TEXT | no | — |
| `ArtistFolded` | TEXT | no | — |
| `ContentHash` | TEXT | yes | indexed |
| `DateAdded` | TEXT | no | indexed |
| `Duration` | TEXT | yes | — |
| `FilePath` | TEXT | no | unique |
| `FilePathFolded` | TEXT | no | indexed |
| `FileSize` | INTEGER | yes | indexed |
| `Format` | TEXT | no | — |
| `ImageScaling` | INTEGER | no | — |
| `IsEphemeral` | INTEGER | no | — |
| `IsSingleUse` | INTEGER | no | — |
| `Notes` | TEXT | no | — |
| `SampledHash` | TEXT | yes | — |
| `SearchFolded` | TEXT | no | — |
| `Source` | TEXT | no | — |
| `SourceKey` | TEXT | no | — |
| `Status` | INTEGER | no | indexed |
| `Title` | TEXT | no | — |
| `TitleFolded` | TEXT | no | — |
| `Type` | INTEGER | no | — |

Composite index: `Type, ArtistFolded`.

Composite index: `Type, TitleFolded`.

#### `MediaPoolEntries`

| Column | Type | Null | Key / index |
|---|---|---|---|
| `Id` | TEXT | no | **PK** |
| `AudioMediaId` | TEXT | yes | — |
| `AudioStart` | TEXT | yes | — |
| `ChildPoolId` | TEXT | yes | indexed, FK → `MediaPools.Id` (restrict) |
| `Duration` | TEXT | yes | — |
| `MediaId` | TEXT | yes | indexed, FK → `Media.Id` (cascade) |
| `MediaPoolId` | TEXT | no | indexed, FK → `MediaPools.Id` (cascade) |
| `Position` | INTEGER | no | — |
| `Weight` | INTEGER | no | — |

#### `MediaPools`

| Column | Type | Null | Key / index |
|---|---|---|---|
| `Id` | TEXT | no | **PK** |
| `AdTrigger` | INTEGER | no | — |
| `AdTriggerInterval` | INTEGER | no | — |
| `Name` | TEXT | no | — |
| `NameFolded` | TEXT | no | — |
| `NoRepeatCount` | INTEGER | no | — |
| `Purpose` | INTEGER | no | indexed |
| `SelectionMode` | INTEGER | no | — |
| `VenueId` | TEXT | yes | indexed |

#### `MediaSongVolumes`

| Column | Type | Null | Key / index |
|---|---|---|---|
| `MediaId` | TEXT | no | **PK**, FK → `Media.Id` (cascade) |
| `Volume` | INTEGER | no | — |

#### `Performances`

| Column | Type | Null | Key / index |
|---|---|---|---|
| `Id` | TEXT | no | **PK** |
| `Background` | TEXT | yes | — |
| `BackingVolume` | INTEGER | yes | — |
| `CreatedDate` | TEXT | no | indexed |
| `LeadVolume` | INTEGER | no | — |
| `MediaId` | TEXT | no | indexed |
| `Pitch` | INTEGER | no | — |
| `QueuePosition` | INTEGER | yes | indexed (partial: not null) |
| `Short` | INTEGER | no | — |
| `SingerId` | TEXT | no | indexed |
| `SingerNotes` | TEXT | yes | — |
| `SungAs` | TEXT | yes | — |
| `Tempo` | INTEGER | no | — |
| `VenueId` | TEXT | yes | indexed |
| `VoiceVolumes` | TEXT | yes | — |

#### `Tips`

| Column | Type | Null | Key / index |
|---|---|---|---|
| `Id` | TEXT | no | **PK** |
| `AmountInCents` | INTEGER | no | — |
| `CreatedDate` | TEXT | no | indexed |
| `Notes` | TEXT | no | — |
| `NotesFolded` | TEXT | no | — |
| `PaymentMethod` | INTEGER | no | — |
| `UserId` | TEXT | no | indexed, FK → `Users.Id` (cascade) |
| `VenueId` | TEXT | yes | indexed |

#### `UserForeignKeys`

| Column | Type | Null | Key / index |
|---|---|---|---|
| `Id` | TEXT | no | **PK** |
| `IsEphemeral` | INTEGER | no | indexed |
| `Key` | TEXT | no | — |
| `Source` | TEXT | no | — |
| `UserId` | TEXT | no | indexed, FK → `Users.Id` (cascade) |

Composite index (unique): `Source, Key`.

#### `UserGroupMemberships`

| Column | Type | Null | Key / index |
|---|---|---|---|
| `GroupId` | TEXT | no | **PK**, FK → `UserGroups.Id` (cascade) |
| `UserId` | TEXT | no | **PK**, indexed, FK → `Users.Id` (cascade) |

Composite primary key: `GroupId, UserId`.

#### `UserGroups`

| Column | Type | Null | Key / index |
|---|---|---|---|
| `Id` | TEXT | no | **PK** |
| `Description` | TEXT | no | — |
| `ExcludeFromSingerQueue` | INTEGER | no | — |
| `Name` | TEXT | no | unique |
| `NameFolded` | TEXT | no | — |

#### `Users`

| Column | Type | Null | Key / index |
|---|---|---|---|
| `Id` | TEXT | no | **PK** |
| `CreatedDate` | TEXT | no | indexed |
| `Name` | TEXT | no | — |
| `NameFolded` | TEXT | no | unique |
| `Notes` | TEXT | no | — |

#### `Venues`

| Column | Type | Null | Key / index |
|---|---|---|---|
| `Id` | TEXT | no | **PK** |
| `Address` | TEXT | no | — |
| `Enabled` | INTEGER | no | — |
| `Name` | TEXT | no | unique |
| `NameFolded` | TEXT | no | — |
| `Notes` | TEXT | no | — |
| `Phone` | TEXT | no | — |
| `Settings` | TEXT (JSON) | no | — |

#### `VisualisationEntries`

| Column | Type | Null | Key / index |
|---|---|---|---|
| `Id` | TEXT | no | **PK** |
| `BarCount` | INTEGER | no | — |
| `Brightness` | INTEGER | no | — |
| `Color` | TEXT | no | — |
| `ColorScheme` | INTEGER | no | — |
| `Position` | INTEGER | no | — |
| `PresetName` | TEXT | no | — |
| `PresetSource` | INTEGER | no | — |
| `RespectsVenueTheme` | INTEGER | no | — |
| `Saturation` | INTEGER | no | — |
| `Sensitivity` | INTEGER | no | — |
| `VideoMediaId` | TEXT | yes | — |
| `VisualisationPlaylistId` | TEXT | no | indexed, FK → `VisualisationPlaylists.Id` (cascade) |

#### `VisualisationPlaylists`

| Column | Type | Null | Key / index |
|---|---|---|---|
| `Id` | TEXT | no | **PK** |
| `Name` | TEXT | no | — |
| `NameFolded` | TEXT | no | — |
| `Shuffle` | INTEGER | no | — |

`media_fts` and its shadow tables (`media_fts_data`, `media_fts_idx`, `media_fts_docsize`, `media_fts_config`) are omitted — they belong to FTS5 and are described below.

#### Money

Tips are stored as whole cents in an `INTEGER`, not as a decimal. SQLite has no decimal type, so EF Core stores one as `TEXT` — which sorts lexicographically (`"9.00"` above `"10.00"`) and makes `SUM` coerce through a float. Presentation and entry are `$00.00`; nothing between the two ever holds a fraction.

### Text folding

Every searched column has a folded companion — `Media.SearchFolded` (title and artist together), `Media.TitleFolded`, `Media.ArtistFolded`, `KHostUser.NameFolded`, `Venue.NameFolded`, `KHostUserGroup.NameFolded`, `Tip.NotesFolded`, `MediaPool.NameFolded`, `VisualisationPlaylist.NameFolded` — holding the text as comparisons see it. Folding transliterates to ASCII with [Unidecode.NET](https://www.nuget.org/packages/Unidecode.NET) (the `Complete` algorithm, named explicitly because the library's default is process-wide mutable state) and lowercases, so accents and non-Latin scripts both reduce to something a host on a US keyboard can type: `Björk` folds to `bjork`, `Ελλάδα` to `ellada`. Both sides of every comparison are folded the same way.

The folded value is stored rather than computed at query time because the bundled SQLite folds ASCII only: `lower()` and `COLLATE NOCASE` never match a stored `ZOË` against a typed `zoë`, and the miss is silent. Folding in .NET and indexing the result keeps matching in SQL and correct. It is also why `Media` has no index on `Title` or `Artist`: every sort and search reads the folded columns, and the indexes `(Type, TitleFolded)` and `(Type, ArtistFolded)` serve the listings (which always filter on type first).

`Media.FilePathFolded` is the one folded column that is not for search. It holds the path upper-cased exactly as .NET's `OrdinalIgnoreCase` compares (`EntityFolding.FoldPath`; no transliteration), so two paths fold alike exactly when that comparison calls them equal. It is written on every platform, so the column means the same wherever the database goes, but only macOS and Windows look paths up by it (an equality on its index, `IX_Media_FilePathFolded`); Linux paths are case-sensitive and match `FilePath` exactly. The index is not unique: a library built on Linux may hold `Song.mp4` and `song.mp4` as two files. Never fold a path in SQL with `lower()`/`upper()`, and anything that writes `Media.FilePath` around EF writes `FilePathFolded` too.

`KHost.Common.Orthography.StylisedSpelling` resolves the spellings artists use where a symbol stands in for a letter (`$`→`s`, `!`→`i`, `@`→`a`), so `Ke$ha` is found by typing `kesha`. It is kept separate from transliteration because those characters are already ASCII — Unidecode has no reason to touch them, and which symbol reads as which letter is knowledge about names, not about Unicode. It applies to **media only** (`EntityFolding.FoldMedia`): a singer on the roster called `P!nk` is a different person from `Pink`. Digits are deliberately left alone — the rule that turns `Deadmau5` into `deadmaus` also ruins `Blink-182` and `50 Cent`, which needs a per-artist alias list instead.

Folding happens on the write path, not in the models: `DefaultContext.SaveChanges` (both overloads) runs `EntityFolding.Apply` over every added or modified entity. Models stay plain data, nothing that writes through EF can forget, and the stored value stays observable. A modified entity is refolded only when the text it mirrors is itself being written, so a partial update (fingerprints on a row loaded minutes ago) cannot undo a rename made in between.

Because the values are derived, a migration can only seed them with SQLite's own `lower()`; the repairs that run at startup are the title/artist and file path fills described under [What startup does](#what-startup-does). `UsersRepository.FindByNameAsync` tries the exact spelling before the folded one, so a pre-upgrade database holding two names the fold now treats as equal can still find the one that could not be refolded.

### Full-text search (FTS5)

- Virtual table `media_fts` — `fts5(media_id UNINDEXED, text, tokenize = 'trigram')`. The single indexed column holds `Media.SearchFolded`, so the index and the fallback below agree about what a song is findable by, and a query folded the same way matches either.
- Notes are **not** indexed. They describe media the host has already found; a word buried in one should not pull up a song whose title and artist have nothing to do with the query.
- Kept in sync by three triggers on `Media` (`media_ai`/`media_au`/`media_ad`). `media_au` fires on `AFTER UPDATE OF "SearchFolded"`, so writing a fingerprint, a status or a note does not re-index the row.
- `MediaRepository.SearchAsync` folds the query (stylised spellings included), splits it on whitespace and turns each token into a quoted FTS5 phrase (an embedded quote is doubled), so punctuation the host typed is matched literally rather than read as syntax. It joins through `media_fts`, applies the type/status filter (default: karaoke only) and orders by `bm25()`. Supplying a `SortDescriptor` replaces the bm25 ordering entirely.
- The index is trigram, so it cannot hold a term shorter than three characters. A query containing one — or one that folds to nothing — skips FTS and falls through to the substring search below. That is why typing `so` finds "Plain Song".
- The FTS table and triggers are hand-written raw SQL in the `AddMediaFts` migration — EF cannot scaffold them. An FTS5 table's columns cannot be altered either, so changing them means rebuilding the table and reinstating the triggers.
- Seeding or inspecting a database from the `sqlite3` command line does not work: the system binary lacks FTS5 and dies on the `media_fts` triggers, and the folded columns are written by `EntityFolding` on save. Seed through the repositories.

### Free-text search outside FTS

Everything that is not media search — users, user groups, venues, tip notes, playlists — and the media short-query fallback run a `LIKE` over the folded column, in SQL. `BaseRepository` folds the query with the same rule the column was written with and escapes `LIKE`'s own wildcards, so a venue called "The 50% Bar" searches for itself rather than matching the whole table. `MediaRepository` overrides the folder so media queries also resolve stylised spellings.

Sorting a `TimeSpan` column (media duration) goes through `SqliteSortKeys.TimeSpanText`, because the SQLite provider refuses to `ORDER BY` a `TimeSpan`; the stored text sorts correctly in duration order below a day.

### Repositories

Repositories extend `BaseRepository<T>` (CRUD, paged `ReadAllAsync`) and implement `SortColumns`; those with text to search extend `BaseSearchableRepository<T>` (or `<T, TOptions>` for a filter) and implement `ApplySearchFilters`. Pagination defaults to a page size of 50, max 1000. Registered as singletons behind `IMediaRepository`, `IMediaPoolRepository`, `IVisualisationPlaylistRepository`, `IUsersRepository`, `IUserGroupsRepository`, `IVenuesRepository`, `IPerformancesRepository`, `ITipsRepository`, `IHostSettingsRepository` and `IMediaSongVolumeRepository` (the last is keyed by file and is not a `BaseRepository`).

## Migrations

Migrations live in `src/KHost.DataAccess/Migrations`, named `yyyyMMddHHmmss_<Name>` with a PascalCase description (`AddHosts`, `VenueBreakMusicFade`, `RenameColourColumnsToColor`). The chain starts at `InitialSchema` and `AddMediaFts`, both dated 2026-08-24, when the chain was last collapsed; every migration since is additive and applies in place to an existing library. `DatabaseInitializer` applies them at startup with `MigrateAsync`.

- **Add one** with the repo's local `dotnet-ef` tool (`dotnet tool restore`, then `dotnet ef migrations add <Name> --project src/KHost.DataAccess`); a schema change to any `DbSet<T>` model needs one, and the pull request template asks for it. Check the generated `Up` and `Down`, and keep `DefaultContextModelSnapshot` committed with it.
- **Renames of past things stay in history.** Code and the database spell it "color"; old migrations still say "Colour", and `RenameColourColumnsToColor` renamed `VisualisationEntries.Colour`/`ColourScheme` to `Color`/`ColorScheme` in 2.5.0.
- **A folded column is added empty and filled at startup.** SQL cannot fold the way .NET does, so `AddMediaTitleArtistFolded` and `MediaFilePathFolded` (which also adds the non-unique `IX_Media_FilePathFolded`) add their columns with an empty default, and `DatabaseInitializer` fills old rows on the next start ([What startup does](#what-startup-does)).
- **Hand-write what EF cannot see**: the FTS table and triggers, data backfills (`json_set` on `Venues.Settings`), and renames of seeded rows. `PluralUserGroupNames` renames the built-in groups only while they still have their original names and skips a name another group already holds.
- **Never collapse the chain as a step in adding a column.** Regenerating it destroys the runtime library, users and queue, and the FTS migration has to be re-authored by hand or search throws `no such table: media_fts`. The procedure for deliberately collapsing it is in [[Development]].
- **KHost only migrates forward.** Nothing runs `Down` at startup, so a newer build may leave the database in a shape an older release does not expect — which is what the backup below is for.

### Backups

KHost writes exactly one kind of backup. Before an installed test build goes back to the latest stable release, it copies the database and settings into `cache/` next to the originals:

- `khost.db.bak-pre-downgrade-<from>-to-<to>-<yyyyMMdd-HHmm>` — made with SQLite's own backup API, not a file copy, because KHost still has the database open.
- `settings.json.bak-pre-downgrade-<from>-to-<to>-<yyyyMMdd-HHmm>` — a plain copy.

Only files that exist are copied (`<from>` reads `unknown` when the installed version is not known). If the backup fails, the downgrade does not happen and the build stays in place. Nothing prunes these copies, and nothing restores them: to go back, close KHost and put the copy over the original. See [[Updates and Releases]].

## JSON cache

`JsonFileCacheService` persists keyed JSON documents under `cache/`. A key becomes a kebab-case file name (`PluginCatalog` → `plugin-catalog.json`), and values are serialised with `JsonSerializerOptions.Web`. A save writes `<file>.tmp`, flushes it to disk and renames it over the original, so a crash leaves the last whole copy rather than a truncated file (the queue is saved on every move). Reads and writes share one lock. A failed read or write is logged, never thrown.

`LoadEntryAsync` tells a missing file from an unreadable one (`CacheEntryStatus.Missing` / `Unreadable`). A caller that reads, changes and saves back (plugin state, the sound board) saves nothing on `Unreadable`, so a damaged file stays on disk for repair — the Plugins page refuses with `KH-PLUGINS-STATE-UNREADABLE`.

Known keys:

| Key | File | Holds |
|---|---|---|
| `singer-queue` | `singer-queue.json` | The singer queue state. |
| `selected-venue` | `selected-venue.json` | The selected venue's id. A deleted venue's id is cleared at startup. |
| `selected-host` | `selected-host.json` | The selected host's user id; a host who left the Hosts group or was deleted falls back to none. |
| `theme`, `themes` | `theme.json`, `themes.json` | The chosen theme and the stored custom themes. |
| `Plugins` | `plugins.json` | Enabled plugin ids and per-plugin settings. Read at startup, before the cache service exists, through `JsonFileCacheService.PathFor`. |
| `PluginCatalog` | `plugin-catalog.json` | The last downloaded plugin catalog. |
| `sound-board` | `sound-board.json` | The host's sound board: one per machine, played only in the console's own page. |
| `search-mode-last-used` | `search-mode-last-used.json` | The console's last Song Search mode. |

`ICacheService` is reachable by plugins, but its keys share one namespace with the host's own, so a plugin should keep settings on `IPluginContext` instead.

## settings.json

`cache/settings.json` is the overlay the App Settings page edits. `HostConfigurationExtensions` adds it as the **last** configuration source (optional, `reloadOnChange`), so it wins over the deployment's defaults and options bound through `IOptionsMonitor` apply live; a startup-only setting flips "restart required" instead. `AppSettingsService` owns the file: every save reads, changes and rewrites it under a lock, writing only the settings the page edits (playback lead-ins, streaming segment length and video encoder, ad default duration, list page sizes, interface prompts, `BreakMusic:Provider`, new-venue background defaults, local screen launch, update channel, mixer help, short mode, the FFmpeg path, the media directory). The break music provider is chosen here for every venue, not per venue — see [[Break Music and Ads]]. A downgrade copies this file too (above). See [[Configuration]] for the individual settings.
