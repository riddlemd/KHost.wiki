# Users and Permissions

KHost has **no sign-in and no permission system**. Host login, the admin wizard step, the Lock menu item, every authorization gate and the per-group permission matrix were removed (the `RemoveLogin` migration drops `Users.PasswordHash` and `UserGroups.IsAdmin` / `Permissions`). What remains is people and groups: *who sings*, *who is hosting*, and tags the queue's rotation can read.

## Why there is no login

Sign-in was off by default and was only ever checked in the console's UI, never in the domain layer. The console is already limited to the machine it runs on:

- Kestrel listens on every interface (`Urls`), so screens and network displays can reach the stream, but a request from any other address is answered `404` unless its path starts with `/media` or `/ipc/screen`. The console, its assets and its error pages are never reachable off the machine.
- A request is treated as local only when its remote address is loopback **and** its `Host` header is `localhost`, `127.0.0.1` or `::1` (a DNS-rebinding guard). The native window talks to the host in-process.
- Each screen is registered with its own key and a signed connection; only one screen registers at a time.

See [[Architecture]] for the network policy. Whoever can sit at the machine can use the console, and whoever can read the data folder owns the library; there is nothing to recover. Upgrading from a version with sign-in: `Auth:RequireLogin` is no longer read, `--reset-password` no longer exists, and existing users and groups are kept.

## Users

A **user** is a person known to KHost, usually a singer (`KHostUser`): a name, free-text notes (not shown to the room), the groups they belong to, their tips, and the identities outside providers know them by, so a returning guest is matched instead of added again. Manage them in **Users Manager** in the settings menu; the singer queue's name field suggests existing people as you type, grouped by the venue each last sang at. A name is unique on its folded form, so one differing only in case is taken.

## Groups

A **group** is a named set of users: name, description, members, and a **Not A Singer** flag that keeps its members out of the singer queue's suggestions. Groups are edited in **User Groups Manager**. Rotation modes can read membership; a VIP rotation favours the members of a group.

Three groups are built in and found by id, never by name:

| Group | Id | Purpose |
|---|---|---|
| Admins | `00000000-0000-0000-0000-000000000001` | Staff left out of the singer queue (it has Not A Singer set). Carries no permissions any more; it is only a tag. |
| Regulars | `00000000-0000-0000-0000-000000000002` | Frequent singers; the Regular toggle on the selected singer's panel adds or removes a user. |
| Hosts | `00000000-0000-0000-0000-000000000003` | Users who can be picked as tonight's host (below). Members still sing. |

Hosts may rename the built-in groups; only deleting them is refused.

## Hosts

A **host** is a member of the Hosts group. Pick one in the settings menu's Quick Settings (**Host**, beside **Venue**). The pick needs no password, is remembered between launches, and falls back to *no host* if that person leaves the group or is deleted.

A host keeps their own versions of venue settings. They apply at every venue, on top of the venue's own, and a change made with a host picked is theirs unless you save it to the venue. The rules, and which settings can be overridden, are in [[Configuration]] under *Hosts override venue settings*.

## Related

- [[Configuration]] — App Settings, Edit Venue and host overrides.
- [[Data and Persistence]] — where users and groups are stored.
- [[Plugins]] — a plugin that needs credentials of its own keeps them through the plugin context's secret store, with the host's password hasher available to hash what it must keep.
