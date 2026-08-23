# Known Limitations & Design Decisions

This page documents intentional design trade-offs and known, currently-unaddressed limitations - so future work doesn't waste time re-discovering or re-litigating the same questions.

---

## The API Token does not identify a specific machine

**This is by design, not a bug.** The API Token (see [Client-Server Communication](Client-Server-Communication)) only answers *"is this sender authorized?"*. It carries no per-machine identity. Workstation identity is established completely separately, via hardware fingerprinting (product serial, motherboard serial, UUID, MAC address) in `identifyWorkstation()`.

**Implication:** the same token can be shared across many workstations without weakening machine identity. A shared token doesn't let one workstation impersonate another's *data*, since identity is derived independently.

**Trade-off:** revoking a shared token cuts off *every* workstation using it simultaneously (they'll show as "Unreachable" after ~121s), not just one. See [Recovery after revoking a token](#recovery-after-revoking-a-shared-token) below.

## Token → workstation tracking is currently minimal (planned improvement)

`api_tokens.tokenable_id` is set once, on the first request that includes a real wsid using that token. It is never updated afterwards. If a token is shared across N workstations, `tokenable_id` will only ever show the first one, not a full list of everyone actually using it. This is intentional for now, not an oversight. See above for why sharing a token across many machines is a deliberate, supported use case (batch deployments).

**Planned improvement:** a per-token, per-device usage tracking mechanism, designed to support both extremes (a token meant for exactly one device, and a token meant for an entire deployment batch) with the same mechanism, rather than forcing a single rigid policy on every token:

- A new `api_token_usages` log table records every distinct `(token, wsid)` pair that has ever used a given token, with first-seen/last-seen timestamps - not just the first one, as today.
- Each token gains an optional `max_devices` value, set by the admin when creating it. A token meant for a single machine would be created with `max_devices = 1`; a token meant for an 80-machine rollout batch would be created with `max_devices = 80`. Leaving it unset preserves today's unlimited behavior.
- When a *new*, previously unseen device starts using a token, the server checks whether the number of distinct devices that have ever used it would exceed `max_devices`. Only then does it raise a warning (e.g. via Telegram, the same channel used by the Notification Center) that a token is being used beyond what it was provisioned for. It does not block the request outright, so a legitimate but unexpected device isn't locked out by mistake.

This isn't implemented yet. The current behavior (unlimited sharing, first-use-only tracking) remains unchanged until it is.

## Recovery after revoking a shared token

Because the Console channel (port 8080) authenticates with a separate per-workstation AES key (`ws_keys`), it is **independent of the API Token**. A workstation whose API Token was revoked can still be reached via Console (if it's on a registered LAN subnet and its Windows Firewall allows inbound 8080), and sent a `Change-Token` command to restore reporting - without re-running the installer.

This only works if the workstation is Console-reachable at the time of recovery. There is currently no way to update a client's token remotely if it's *not* Console-reachable (e.g. different subnet, firewall blocking 8080) other than re-running the installer.

## Console tab visibility depends on a registered subnet

The Console tab on a workstation's page is only shown if `WorkstationsController::isIPInSubnet()` finds a matching entry in the `subnets` table (*IP Table → New Subnet*). If no subnet has been registered at all, the Console tab **never appears for any workstation**, regardless of actual network reachability. This is a manual setup step, not automatic network detection.

## Console channel uses a fixed AES IV

Both the client (`Service1.cs`) and server (`WorkstationsController::command()`) use a **hardcoded, constant IV** (`0x30` repeated 16 times) for AES-256-CBC encryption on the Console channel, instead of a fresh random IV per message. This is a known cryptographic weakness (reused IVs in CBC mode can leak plaintext patterns across messages encrypted with the same key). Not currently fixed. Given this channel carries remote command execution, this is the highest-priority item on this list to address.

## Automatic firewall rule creation is unreliable

The Windows client attempts to create an inbound firewall rule for itself on every service start, via `netsh advfirewall firewall add rule` in `OnStart()`. This is not always reliable. It has been observed to silently fail on some systems, for example Windows 11, leaving no working rule in place. This is a known issue, currently being worked on.

Without a working rule, the Windows Firewall silently drops inbound Console connection attempts instead of actively refusing them. This shows up as a roughly 15 second hang before failing. See [Client-Server Communication](Client-Server-Communication) for the exact symptom.

For mass deployments, it's worth explicitly adding the firewall rule as part of the deployment script or package, for example via Group Policy or the same deployment tool used to push the installer, rather than relying on the client's own, currently unreliable attempt.

## `network_edges` and other per-workstation rows require explicit cleanup on delete

There is no database-level cascading delete (`ON DELETE CASCADE`) between `workstations` and its related tables (`ws_events`, `ws_ips`, `network_edges`, `ws_keys`, etc.). Cleanup is done explicitly, row by row, in `WorkstationsController::archiveWorkstation()`. This means any new per-workstation table added in the future must also be added to that cleanup list manually, or it will silently accumulate orphaned rows.

**Resolved:** `network_edges` previously only had its `target` direction cleaned up on delete, leaving orphaned edges where the deleted workstation was the `source`. Both directions are now explicitly deleted:

```php
NetworkEdges::where("target", "ws".$wsid)->delete();
NetworkEdges::where("source", "ws".$wsid)->delete();
```

As of now, all `ws_*` tables and both directions of `network_edges` are covered.

## Migrations are not always chronologically ordered by filename

Several early migrations (e.g. `create_workstations_table.php`) do not use Laravel's usual timestamp-prefixed filename convention, and instead rely on plain alphabetical ordering. Newer migrations that depend on an older, non-timestamped migration (e.g. adding a column to a table created elsewhere) must be named carefully so that plain alphabetical sort still produces the correct dependency order.  Timestamp-prefixing a new migration does **not** guarantee it runs after a non-timestamped one (digits sort before letters in ASCII). See existing examples: `create_apitokens_table_token_hash.php`, `create_workstations_table_ws_user_accounts_is_admin.php`.

## First admin account creation (resolved)

Earlier versions had public self-registration enabled by default, with the first registered user automatically becoming a fully-privileged, auto-confirmed admin - a "race to register first" window right after installation. This has been fixed: registration is now disabled by default (`enable-registration` global setting), and the first admin account is created interactively during installation via `php artisan biglan:create-admin`, tying admin creation to having terminal access to the server rather than to who reaches the registration page first.