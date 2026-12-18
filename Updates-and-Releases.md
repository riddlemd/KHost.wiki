# Updates and Releases

How an installed KHost keeps itself current, and how a release gets made. Installed copies use [Velopack](https://docs.velopack.io/); the update feed is KHost's own GitHub releases.

## How an installed copy updates

- **One check, at startup.** KHost looks for a new version once, as it starts, and never again that run. Only the window does: a `--headless` run, a run from source and a loose publish (anything that is not a Velopack install) never check. The log says why (`Update checks off: …`).
- **The feed** is `Updates:FeedUrl`, `https://github.com/riddlemd/KHost/releases/latest/download` by default. A GitHub address (the repository URL, or that `releases/latest/download` form) is read release by release through `GithubReleasesSource`: it asks GitHub for the newest 100 releases, drops what the channel does not take, and reads the update list of the newest ten. A copy several versions behind therefore finds each small update in between and steps through them rather than downloading the whole package. Any other `http(s)` URL is read as a plain web feed, anything else as a folder. An empty `FeedUrl` turns checks off.
- **Update automatically** (App Settings → Updates; `Updates:Automatic`, on by default; takes effect at the next start):
  - **On:** the update downloads in the background and Velopack installs it the next time KHost starts. It never restarts or asks mid-show.
  - **Off:** KHost only says a new version is available, and downloads nothing.
- **Check for updates** (same panel) checks the feed now and downloads anything newer, with progress; pressed during the startup check, it joins that download. It never restarts KHost: with automatic updates off, what it downloaded installs as KHost closes; with them on, at the next start.
- Windows installs live in `%LocalAppData%\KHost.App`, which Velopack owns and replaces on every update. KHost's data (`cache/`, `plugins/`, `logs/`, `bin/`) lives in `%LocalAppData%\KHost`, so an update, reinstall or uninstall does not touch it. On macOS the data is in `~/Library/Application Support/KHost`.

## Channels

App Settings → Updates → **Update channel** (`Updates:Channel`, read at each check):

| Channel | Gets |
|---|---|
| **Stable** (default) | Releases only — GitHub releases that are not marked prerelease. |
| **Test** | Releases *and* test builds (GitHub prereleases, versions like `2.6.0-beta.1`) before everyone gets them. |

A value the dropdown doesn't offer (a hand edit) reads as Stable.

### Going back from Test to Stable

Switching a test build to Stable returns to the latest stable release, even if it is older than the test build running (`Updates:DowngradeToStable`, set by the switch and acted on only from a test build — a stable copy never downgrades, whatever is left in settings). Velopack installs older versions only on request, so:

- the older release is downloaded by the next check (with automatic updates off, by pressing Check for updates), and installs **as KHost closes**, not at the next start;
- first, `DowngradeBackup` copies the database and settings into the data folder's `cache/` as `khost.db.bak-pre-downgrade-<from>-to-<to>-<yyyyMMdd-HHmm>` and `settings.json.bak-pre-downgrade-…`, because the test build may have changed the database in ways the older release does not expect;
- **no backup, no downgrade:** if the backup fails, the test build stays in place.

## What a release publishes

The Windows build of a release is a GitHub release (tag `vX.Y.Z`) holding what `vpk pack` writes — `KHost.App-win-Setup.exe`, the portable zip, the full package and a delta from the previous release (`.nupkg`), and `releases.win.json`, the feed file the updater reads. The pack id is `KHost.App` (not `KHost`, so Velopack's folder never collides with the data folder). The installer is not code-signed yet, so Windows SmartScreen warns on first run.

`build/pack-windows.ps1 -Version x.y.z` does the packing: a self-contained `win-x64` publish of `KHost.UserInterface`, checked for the expected executables, then `vpk pack`. It needs the `vpk` tool at the Velopack version Riftway.AutoUpdater ships (the workflow pins it) and nuget.org for Riftway.

**macOS assets are not built by this workflow.** The release workflow runs on Windows and publishes the Windows files only. The Apple-silicon installer and portable zip (`KHost.App-osx-Setup.pkg`, `KHost.App-osx-Portable.zip`, signed and notarized) and their `releases.osx.json` feed file are built and uploaded to the same release separately. There is no Linux download; Linux runs from source.

## Publishing the contracts

`KHost.Abstractions` and `KHost.Common`, the packages plugins build against ([[Plugins]]), go to nuget.org from `.github/workflows/publish-contracts.yml`, separately from the app release:

- **Trigger.** Pushing a tag `contracts-v<ContractsVersion>` (for example `contracts-v1.6.0`). The workflow refuses a tag that does not match `<ContractsVersion>` in `Directory.Build.props`.
- **Steps.** It runs the contracts' own tests (Common, Abstractions, the analyzer and naming rules), packs both packages, checks both are there at that version, and pushes `KHost.Abstractions` before `KHost.Common`.
- **No key stored anywhere.** It signs in with nuget.org Trusted Publishing (`NuGet/login`, `id-token: write`). The nuget.org policy "KHost contracts" under the `MiDri` account allows only this repository, this workflow file and those two package ids. The repo secret `NUGET_USER` names the account.
- **Dry run.** Start it by hand from the Actions tab with **push** off: it tests and packs, and pushes nothing.

**When.** Push the tag with the KHost release that ships that contracts version, never before and never for a version an earlier release already shipped (`git show v<x>:Directory.Build.props` tells). A plugin built on a version runs only on a host that has it, and nuget.org never lets a published version change or be deleted (it can only be unlisted). 1.6.0, with KHost 2.6.0, is the first version published.

## Cutting a release or a test build

Releases come from `main` and are made by pushing a tag, handled by [`release.yml`](https://github.com/riddlemd/KHost/blob/main/.github/workflows/release.yml):

| Tag | Result |
|---|---|
| `vX.Y.Z` | A release everyone on Stable gets (and Test). |
| `vX.Y.Z-beta.N` | A GitHub **prerelease**, a test build that only copies on the Test channel read. |

```bash
git tag v2.6.0            # or v2.6.0-beta.1 for a test build
git push origin v2.6.0
```

The workflow can also be run by hand (Actions → Release) with the version, e.g. `2.6.0` or `2.6.0-beta.1`; it tags that commit `v<version>`. Anything that is not `x.y.z` or `x.y.z-beta.n` is refused. Runs are serialised (one release at a time).

What the run does, in order:

1. Installs dependencies (`npm ci` for the UI), then **gates the release** on the screen UI script tests, a full solution build and the unit tests. The integration suite is not run. A red build never ships.
2. Downloads the previous release's packages so `vpk` can build a delta. A test build's delta is from the newest build of either kind (testers step from test build to test build, using `--pre`); a release's is from the previous release, the one every Stable copy has. The first release has none.
3. Packs with `build/pack-windows.ps1`.
4. Uploads and publishes with `vpk upload github`, as a prerelease for a beta tag, named `KHost <version>` (`KHost <version> (test build)` for a beta), then fills in generated release notes.
5. **Checks the flag.** GitHub never makes a prerelease "latest", and a test build published as a release would become what every installed copy reads. A beta that came out as a release is made a prerelease again and the run fails; a release that came out as a prerelease fails the run too.
6. **Keeps the update chain** (releases only, not test builds). `vpk` writes a feed listing only the new release and one delta, so a copy two or more versions behind would have to download the whole package. `build/keep-delta-chain.py` adds the earlier releases' deltas (up to ten, Velopack's limit before it falls back to the full package) back into the new `releases.win.json` and attaches their files, uploading the feed last so no copy reads a feed naming a file that isn't there yet.

Contracts versions are separate: a release does not publish `KHost.Abstractions` / `KHost.Common`, and a plugin's catalog entry is made with `CatalogSync` (see [[Plugins]]).
