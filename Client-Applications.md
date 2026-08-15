# Client Applications

BigLan has (or is planned to have) a client for three platforms. This page tracks what actually exists today, and what each client does and doesn't implement - see [Client-Server Communication](Client-Server-Communication) for the protocol itself.

## Status overview

| Platform | Status | Source on GitHub |
|---|---|---|
| Windows (.NET Framework 4.7+, `BigLanService`) | Feature-complete, in production use | [Published](https://github.com/atlantisguru/biglan-client-windows) |
| Linux (.NET 8, `BigLanService`) | Feature-complete for its current (lightweight) feature set | Not yet published |
| macOS | Does not exist | - |

**Windows client source is now published**, at [biglan-client-windows](https://github.com/atlantisguru/biglan-client-windows). **The Linux client is feature-complete for its current, intentionally lighter-weight scope** (see the comparison below) - it's finished and has been tested against a live server, but its source hasn't been pushed to its own repository yet.

## Feature comparison

Based on the events each client actually sends (see [Client-Server Communication](Client-Server-Communication) for what each event does server-side):

| Feature | Windows | Linux |
|---|---|---|
| Identification (hardware fingerprint) | Yes | Yes |
| Heartbeat | Yes | Yes |
| Boot / shutdown reporting | Yes | Yes |
| Full hardware/OS inventory (`basic`/`external`) | Yes | Yes (see distro-specific notes below) |
| Idle/lock/logon/logoff tracking | Yes | Yes (via `loginctl`/systemd-logind) |
| Remote connections monitored | AnyDesk, TeamViewer, VNC | SSH (via journald) |
| USB storage device detection | Yes | No |
| Print job monitoring | Yes | No |
| API Token authentication | Yes (DPAPI-protected, registry) | Yes (AES-256, machine-id-derived key, `config.json`) |
| Key exchange / Console (remote command, port 8080) | Yes | No |
| Auto-update channels (a/b) | Yes | Not yet |

The Linux client currently sends these events: `identification`, `boot`, `basic`, `heartbeat`, `shutdown`, `service stopped`, `network loss`, `external`, `ssh connected`, `ssh disconnected`, `logon`, `logoff`, `lock`, `unlock`.

### Distro-specific limitations of the Linux `external` event

Unlike the Windows client, several fields in the Linux `external`/`basic` payload are intentionally simplified rather than fully accurate on every distro, to avoid extra dependencies:

- **Last update installed / last checked** - reliable on Debian/Ubuntu (`apt`) and reasonable on RHEL/Fedora (`dnf`). Returns empty on other distros (e.g. openSUSE/`zypper`) - not yet implemented for those package managers.
- **Connected monitors** - read from `/sys/class/drm/*/status`, which works without an active X/Wayland session (unlike `xrandr`), but only exposes the output name and connected state. Manufacturer, serial number, and year are not populated - that would require parsing the binary EDID blob, which isn't implemented.
- **Physical disks** - disk status is always reported as `"0"` (OK). Real SMART health data would require `smartmontools` to be installed, which isn't assumed to be present.
- **Installed printers** - via `lpstat` (CUPS). Returns an empty list if CUPS isn't installed, which is the common case on headless servers.

### Remote connections - platform difference

Windows watches for AnyDesk, TeamViewer, and VNC processes specifically (security-risk-style detection, shown on the Dashboard). The Linux client instead watches `journalctl` for SSH accept/disconnect log lines (filtered by the `sshd` syslog identifier, so it works regardless of whether the systemd unit is named `ssh` or `sshd`) and reports the connecting username. **Note:** these Linux events are logged to the workstation's Event Log like any other event, but do **not** currently feed a dedicated Dashboard security-risk counter the way AnyDesk/TeamViewer/VNC do on Windows - that would need separate server-side work if wanted later.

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