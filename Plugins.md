# Plugins

KHost loads drop-in plugins at startup. A plugin is a folder containing a `manifest.json` and a .NET assembly compiled against `KHost.Plugins.Sdk` (which has no other project references — plugin authors compile against that assembly alone).

## Location and lifecycle

- **Load path:** `plugins/<plugin-folder>/` next to the host binary (`AppContext.BaseDirectory/plugins`). It is not part of the source tree — it is created wherever a plugin is installed, so a fresh build has no such folder.
- Discovery and loading happen once, in `AddPlugins()` before the DI container is built. Each enabled plugin gets its own non-collectible `AssemblyLoadContext` with SDK/host assemblies resolved from the default context to preserve type identity. Enabling, disabling, or changing a plugin therefore requires an app restart (`PluginsService` tracks `RestartRequired`).
- Enable/disable state and per-plugin settings persist in the JSON cache (`cache/plugins.json`, key `Plugins`).
- Per-plugin failures never crash startup: a plugin ends up `Disabled`, `Enabled`, `Loaded`, `Incompatible` (API version mismatch), or `Errored`, shown in the Plugins manager at `/settings/plugins-manager`.

## Manifest

`manifest.json`, validated against the SDK's `manifest.schema.json` (draft-07, `additionalProperties: false`):

| Field | Required | Notes |
|---|---|---|
| `id` | yes | GUID; must be unique across installed plugins. |
| `name`, `version` | yes | |
| `entryAssembly` | yes | Must end in `.dll` and exist in the plugin folder. |
| `apiVersion` | yes | Must equal `PluginApi.CurrentVersion` (currently `1`; bumped only on breaking SDK changes). |
| `author`, `description` | no | |
| `settings[]` | no | Each: `key`, `type` (`string`/`int`/`bool`), `label`, optional `secret`, `default`. Rendered in the Plugins manager; values reach the plugin via `IPlugin.GetSetting<T>()` / `BindSettings<TSettings>()` and are fixed for the process lifetime. |

## Extension points

The loader registers exported types implementing:

- **`IMediaProvider`** — an external media search source (`SearchAsync` returning `MediaSearchEntity` results with `MediaProviderAction`s). The host's own library search is the built-in `LocalMediaProvider`. Every registered provider appears automatically in the media search split button. The main button searches the local library only — remote providers cost a round trip each to a metered or rate-limited service, so reaching them is always explicit: the dropdown lists each provider by `DisplayName` for a search scoped to that source (`IMediaSearchService.SearchAsync(query, source)`), plus an **All providers** entry (`SearchAllAsync`) once more than one is registered. A provider that throws is logged and skipped, never fatal to the search.
- **`IQueueRotationMode`** — a queue-rotation strategy with `Id`/`Name`/`Description`, selectable per venue. Ids already taken by the host or an earlier-loaded plugin win.

## Built-in queue rotation

`QueueRotationStrategyFactory` resolves a venue's `QueueRotationConfig` (strategy id, drop-position mode, VIP group, first-time boost, cool-down, weights) to a strategy. Built-in modes: FIFO (default), Round Robin, Reverse, Longest Wait First, Fewest Songs First, Weighted Fair, Weighted Lottery, Pure Lottery, Shuffle Bucket — plus modifiers (cool-down, VIP tier, first-time boost) applied via the config.
