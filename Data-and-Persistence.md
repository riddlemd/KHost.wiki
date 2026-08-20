# Data and Persistence

KHost uses two persistence mechanisms:

- **SQLite via EF Core 10** — the song library, users, groups, performances, and tips. File: `cache/khost.db` next to the host binary.
- **JSON file cache** (`ICacheService` → `JsonFileCacheService`, `./cache/*.json`) — queue state, selected venue, theme choice, plugin enable/settings state. Small, frequently-mutated session state that survives restarts and keeps working if the DB is momentarily unavailable.

## Database

`DefaultContext` is registered through `AddDbContextFactory` with global `NoTracking` query behavior; repositories create a context per operation. `DatabaseInitializer` runs migrations at startup and seeds a default admin user, default venue, and default media when absent. The design-time factory used by `dotnet ef` targets a separate `khost_design.db`.

### Entities

| Entity | Key fields | Notes |
|---|---|---|
| `Media` | `FilePath` (unique), `Title`, `Artist`, `Format`, `Status`, `DateAdded`, `FileSize`, `SampledHash`, `ContentHash` | Indexed by FTS5 (below). The size and hashes drive import dedup (see [Import deduplication](#import-deduplication)); `FileSize` and `ContentHash` are indexed, neither uniquely. No navigation properties. |
| `Venue` | `Name` (unique), `Address`, `Phone`, `Enabled` | `Settings` is an owned `VenueSettings` stored as a JSON column (`OwnsOne(...).ToJson()`), including nested `QueueRotation` config. |
| `KHostUser` | `Name` (unique), `PasswordHash`, `CreatedDate` | Many-to-many with groups; one-to-many with tips (cascade delete). |
| `KHostUserGroup` | `Name` (unique), `IsAdmin`, `Permissions` (JSON column) | Two rows seeded with fixed GUIDs: Admin and Regular. |
| `Performance` | `SingerId`, `MediaId`, `VenueId`, `QueuePosition`, `CreatedDate` | One queue/history entry. |
| `Tip` | `UserId` (FK, cascade), `VenueId`, `Amount`, `PaymentMethod`, `CreatedDate` | |
| `UserGroupMembership` | `(GroupId, UserId)` composite PK | Join entity for users ↔ groups; not exposed as a `DbSet` property — use `context.Set<UserGroupMembership>()`. |

Only three foreign keys are enforced: `Tip.UserId` and the two `UserGroupMemberships` FKs (all cascade). `Performance.SingerId/MediaId/VenueId` and `Tip.VenueId` are indexed GUID columns with no FK or navigation, so media, venues, and singers can be deleted without cascading into history — deliberately, so deleting a song does not erase the record that someone sang it.

### Import deduplication

Import decides whether a file is already in the library by its bytes, not its name, so a song that
was renamed, moved, or copied into a second folder is recognised instead of imported twice. Three
tiers, cheapest first:

1. **Size** — `Media.FileSize`. A file whose size matches no row is new, and is never opened during
   filtering.
2. **Sampled hash** — `Media.SampledHash`, a SHA-256 over the length plus the first and last 64 KB.
   Only files whose size collides pay for this. It cannot see a difference confined to the middle
   of a file, which is why it never decides on its own.
3. **Full hash** — `Media.ContentHash`, SHA-256 over the whole file, computed only to confirm a
   sampled match. A false positive would silently drop a song the user wanted, which is worse than
   a duplicate row.

Same-size files are commoner in a karaoke library than elsewhere: CD+G is fixed-rate at 96 bytes per
1/300 s, so `.cdg` sizes land on a coarse grid. The confirm step carries that weight.

Rows imported before fingerprints existed are measured (a stat, no read) at the start of the next
import run; their hashes fill in lazily, only when a size collision actually needs them. Duplicates
*within* one selection are caught too, not just against the stored library.

This catches byte-identical files only — the same song re-encoded is a different file, and
recognising that would need audio fingerprinting, which KHost does not do. The path lookup
(`GetExistingFilePathsAsync`) remains for the media browser, which flags already-imported files
while listing a folder.

### Full-text search (FTS5)

- Virtual table `media_fts` — `fts5(media_id UNINDEXED, title, artist, notes, tokenize = 'trigram')`.
- Kept in sync by three SQLite triggers on `Media` (`media_ai`/`media_au`/`media_ad`); the `AddMediaFts` migration also backfills existing rows. `media_au` fires only on `Title`/`Artist`/`Notes`, so writing a fingerprint back does not re-index the search row.
- `MediaRepository.SearchAsync` sanitizes the query (strips FTS metacharacters, quotes tokens) and joins through `media_fts` ordered by `bm25()`. Supplying a `SortDescriptor` replaces the bm25 relevance ordering entirely.
- The index is trigram, so it cannot hold a term shorter than three characters. A query containing one — or one left empty after the metacharacters are stripped — skips FTS and falls through to the substring search below, which is why typing `so` finds "Plain Song" and typing `***` finds nothing rather than everything.

### Free-text search outside FTS

Repositories that expose free-text search declare `SearchableTextFields`, and `BaseRepository` then matches in .NET with `OrdinalIgnoreCase` instead of in SQL. This is not a preference: the bundled SQLite folds ASCII only, so a stored `ZOË` never matches a typed `zoë` through `lower()` or `NOCASE`, and the miss is silent — the operator concludes the row is not there. The query streams and keeps only matching rows, so peak memory is the size of the result set rather than the table. Media (title, artist, notes), users, user groups, venues, and tip notes all go through it.
- The FTS table and triggers are hand-written raw SQL inside the `AddMediaFts` migration — EF cannot scaffold them. See the migration-reset procedure in [[Development]].

### Repositories

All repositories extend `BaseRepository<T>` (CRUD, paged `ReadAllAsync`, `SearchAsync` with sort/typed-options overloads, `HasAnyAsync`) and implement `SortColumns` and `ApplySearchFilters`. Pagination clamps to a default page size of 50, max 1000. Registered as singletons behind `IMediaRepository`, `IVenuesRepository`, `IUsersRepository`, `IUserGroupsRepository`, `IPerformancesRepository`, `ITipsRepository`.

## JSON cache

`JsonFileCacheService` persists keyed JSON documents under `./cache/`. Known keys: singer queue state, selected venue, `theme`, `Plugins` (enabled plugin ids + per-plugin settings).

## Data locations

Everything lives under the host binary's directory (`AppContext.BaseDirectory`): `cache/khost.db`, `cache/*.json`, `logs/`. When running from source that is `src/KHost.UserInterface/bin/Debug/net10.0/` — deleting `bin/` deletes the library, users, and queue.
