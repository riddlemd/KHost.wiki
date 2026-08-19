# Data and Persistence

KHost uses two persistence mechanisms:

- **SQLite via EF Core 10** — the song library, users, groups, performances, and tips. File: `cache/khost.db` next to the host binary.
- **JSON file cache** (`ICacheService` → `JsonFileCacheService`, `./cache/*.json`) — queue state, selected venue, theme choice, plugin enable/settings state. Small, frequently-mutated session state that survives restarts and keeps working if the DB is momentarily unavailable.

## Database

`DefaultContext` is registered through `AddDbContextFactory` with global `NoTracking` query behavior; repositories create a context per operation. `DatabaseInitializer` runs migrations at startup and seeds a default admin user, default venue, and default media when absent. The design-time factory used by `dotnet ef` targets a separate `khost_design.db`.

### Entities

| Entity | Key fields | Notes |
|---|---|---|
| `Media` | `FilePath` (unique), `Title`, `Artist`, `Format`, `Status`, `DateAdded` | Indexed by FTS5 (below). No navigation properties. |
| `Venue` | `Name` (indexed, not unique), `Address`, `Phone`, `Enabled` | `Settings` is an owned `VenueSettings` stored as a JSON column (`OwnsOne(...).ToJson()`), including nested `QueueRotation` config. |
| `KHostUser` | `Name` (unique), `PasswordHash`, `CreatedDate` | Many-to-many with groups; one-to-many with tips (cascade delete). |
| `KHostUserGroup` | `Name` (unique), `IsAdmin`, `Permissions` (JSON column) | Two rows seeded with fixed GUIDs: Admin and Regular. |
| `Performance` | `SingerId`, `MediaId`, `VenueId`, `QueuePosition`, `CreatedDate` | One queue/history entry. |
| `Tip` | `UserId` (FK, cascade), `VenueId`, `Amount`, `PaymentMethod`, `CreatedDate` | |
| `UserGroupMembership` | `(GroupId, UserId)` composite PK | Join entity for users ↔ groups; not exposed as a `DbSet` property — use `context.Set<UserGroupMembership>()`. |

Only three foreign keys are enforced: `Tip.UserId` and the two `UserGroupMemberships` FKs (all cascade). `Performance.SingerId/MediaId/VenueId` and `Tip.VenueId` are indexed GUID columns with no FK or navigation, so media, venues, and singers can be deleted without cascading into history — deliberately, so deleting a song does not erase the record that someone sang it.

### Full-text search (FTS5)

- Virtual table `media_fts` — `fts5(media_id UNINDEXED, title, artist, notes, tokenize = 'trigram')`.
- Kept in sync by three SQLite triggers on `Media` (`media_ai`/`media_au`/`media_ad`); the `AddMediaFts` migration also backfills existing rows.
- `MediaRepository.SearchAsync` sanitizes the query (strips FTS metacharacters, quotes tokens) and joins through `media_fts` ordered by `bm25()`. Supplying a `SortDescriptor` replaces the bm25 relevance ordering entirely. A query with no usable tokens falls back to plain `LIKE`-style filtering.
- The FTS table and triggers are hand-written raw SQL inside the `AddMediaFts` migration — EF cannot scaffold them. See the migration-reset procedure in [[Development]].

### Repositories

All repositories extend `BaseRepository<T>` (CRUD, paged `ReadAllAsync`, `SearchAsync` with sort/typed-options overloads, `HasAnyAsync`) and implement `SortColumns` and `ApplySearchFilters`. Pagination clamps to a default page size of 50, max 1000. Registered as singletons behind `IMediaRepository`, `IVenuesRepository`, `IUsersRepository`, `IUserGroupsRepository`, `IPerformancesRepository`, `ITipsRepository`.

## JSON cache

`JsonFileCacheService` persists keyed JSON documents under `./cache/`. Known keys: singer queue state, selected venue, `theme`, `Plugins` (enabled plugin ids + per-plugin settings).

## Data locations

Everything lives under the host binary's directory (`AppContext.BaseDirectory`): `cache/khost.db`, `cache/*.json`, `logs/`. When running from source that is `src/KHost.UserInterface/bin/Debug/net10.0/` — deleting `bin/` deletes the library, users, and queue.
