# Client Applications

BigLan has (or is planned to have) a client for three platforms. This page tracks what actually exists today, and what each client does and doesn't implement - see [Client-Server Communication](Client-Server-Communication) for the protocol itself.

## Status overview

| Platform | Status | Source on GitHub |
|---|---|---|
| Windows (.NET Framework 4.7+, `BigLanService`) | Feature-complete, in production use | [Published](https://github.com/atlantisguru/biglan-client-windows) |
| Linux (.NET 8, `BigLanService`) | Feature-complete for its current (lightweight) feature set | Not yet published |
| macOS | Does not exist | - |

**Windows client source is now published**, at [biglan-client-windows](https://github.com/atlantisguru/biglan-client-windows). **The Linux client is feature-complete for its current, intentionally lighter-weight scope** (see the comparison below). It's finished and has been tested against a live server, but its source hasn't been pushed to its own repository yet.

## Feature comparison

Based on the events each client actually sends (see [Client-Server Communication](Client-Server-Communication) for what each event does server-side):

| Feature | Windows | Linux |
|---|---|---|
| Identification (hardware fingerprint) | Yes | Yes |
| Heartbeat | Yes | Yes |
| Boot / shutdown reporting | Yes | Yes (boot, shutdown) |
| Full hardware/OS inventory (`basic`/`external`) | Yes | Partial (`basic` only) |
| Idle/lock/logon/logoff tracking | Yes | No |
| USB storage device detection | Yes | No |
| AnyDesk / TeamViewer / VNC detection | Yes | No |
| Print job monitoring | Yes | No |
| API Token authentication | Yes (DPAPI-protected, registry) | Yes (AES-256, machine-id-derived key, `config.json`) |
| Key exchange / Console (remote command, port 8080) | Yes | No |
| Auto-update channels (a/b) | Yes | No |

The Linux client currently sends exactly these events: `identification`, `boot`, `basic`, `heartbeat`, `shutdown`.

**The biggest functional gap on Linux is the Console feature** - there is no TCP listener on port 8080 and no `"key exchange"` event, so remote PowerShell/cmd-equivalent command execution (see [Client-Server Communication](Client-Server-Communication#console--remote-command-execution-port-8080-per-workstation-aes-key)) simply isn't available for Linux-monitored machines yet. This would need its own equivalent (e.g. running arbitrary shell commands) designed and implemented from scratch, matching the same AES key-exchange scheme.

## Linux client - platform support

Published as a self-contained `linux-x64` build (bundles its own .NET 8 runtime, so nothing needs to be pre-installed on the target machine):

| Distro family | Minimum version |
|---|---|
| Ubuntu | 20.04+ |
| Debian | 11 (Bullseye)+ |
| RHEL / Rocky / AlmaLinux | 8+ |
| Fedora | 34+ |
| openSUSE Leap / SLES | 15.3+ |

Not supported without a separate build: **Alpine Linux** (musl libc, not glibc - would need a `linux-musl-x64` publish) and **non-x86-64 architectures** (ARM servers, Raspberry Pi, etc. would need a `linux-arm64` publish).

Runs as a `systemd` service; typically needs to run as `root` since hardware identification reads from `/sys/class/dmi/id/*`, which is usually root-only readable.

## macOS

Not started. No design decisions have been made yet about whether it would follow the Windows model (Console/port 8080 remote execution) or the current, lighter-weight Linux model.