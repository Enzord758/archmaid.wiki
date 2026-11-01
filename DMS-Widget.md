# DMS Widget

archmaid ships a bar widget for [DankMaterialShell](https://github.com/duxlabs-dev/dux-shell) (DMS, a Quickshell desktop shell). It shows the pending update count and the state of the last run at a glance, and starts archmaid for you. The widget is **read-only**: it never runs `sudo`, `pkexec` or polkit, never writes archmaid's state, has no network access of its own, and starts programs from argument lists, never shell strings. All authentication happens in archmaid itself.

Install and enable it under [Installation](Installation#add-the-dms-widget); the updates count also needs the [timer](Installation#enable-the-updates-timer).

## The pill

An icon (`cleaning_services`) plus the number of pending updates (repo plus AUR, past the AUR cooldown). The number is hidden at 0 or when unknown. The icon's tint says how things stand:

| Tint | When |
| --- | --- |
| red | an unacknowledged **high AUR finding**, or the last run **failed** |
| orange | the last run was **incomplete** (root steps refused), **aborted** or **cancelled**, or the last run is **older than 14 days** |
| dimmed | no state file is readable |

The pill re-reads the state files every 60 seconds. It is bar-only (no control-center tile).

## The popout

Click the pill.

- **LAST RUN**: the action's name, an outcome tag (OK, FAILED, INCOMPLETE, ABORTED, CANCELLED), the time ("Mon 5 Oct, 00:45 · 17 h ago") and a note for a failed, refused or stale run. From the [run summary](Run-Summary), a line such as "47 upgraded · 3.1 GiB freed" and, only when something needs you, a warning line such as "⚠ Restart recommended · 1 new .pacnew". An older record without a summary shows neither line.
- **UPDATES**: the count, then "9 repo · 3 AUR (2 held, <72h) · checked 5 min ago". AUR updates younger than 72 hours are *held* and not counted (they match a yay cooldown hook, if you use one; archmaid only counts them); "AUR unknown" when yay is missing or its check failed. A count older than 3 days is shown as unknown.
- **AUR**: how many packages were audited and up to 5 unacknowledged high findings ("+N more").
- Two buttons: **Run Full Cleanup** and **Log folder**.

**Run Full Cleanup** opens `archmaid-gui --confirm fullcleanup` if it is on `PATH` (the GUI opens on Full Cleanup's confirm; nothing runs before you proceed). Otherwise it runs `$TERMINAL -e archmaid`; with `$TERMINAL` empty, `xdg-terminal-exec archmaid`; if that is missing too, the popout says to set `$TERMINAL` and nothing starts. DMS only sees `$TERMINAL` if it is in the session environment (for example `~/.config/environment.d/`), not only in a shell rc.

## The timer

`archmaid-updates-check.timer` is a systemd **user** timer (no root, no sudo). It starts 3 minutes after your session and then runs every 30 minutes (with up to 5 minutes' random delay, low CPU and I/O priority). Each run executes `checkupdates` (pacman-contrib, with its own temporary database) and, when yay is installed, `yay -Qua` (a query as you, 120 s timeout), and writes `updates-cache.json` in the state folder. If `checkupdates` fails (you are offline), the old file stays.

After a real Full Cleanup or Run topgrade that got as far as topgrade, archmaid starts the check once more, so the count updates within seconds instead of up to 30 minutes.

Enable: `systemctl --user enable --now archmaid-updates-check.timer`. Disable: `systemctl --user disable --now archmaid-updates-check.timer`.

## What the widget reads

Only files in `~/.local/state/archmaid/`: `last-run.json`, `audit-state.json` and `updates-cache.json` ([Configuration and State](Configuration-and-State)). A missing, empty, torn or wrongly typed file means "no data", never an error; unknown fields are ignored. A dry run never changes what it shows. It does not parse logs.

## Updating or trying a change

After the first DMS restart, a new widget version is picked up with `dms ipc call plugins reload archmaid`. A plugin with the same id in `~/.config/DankMaterialShell/plugins/` shadows the packaged one in `/etc/xdg/quickshell/dms-plugins/`.

More detail, including the data contract: [`docs/dms-widget.md`](https://github.com/Enzord758/archmaid/blob/main/docs/dms-widget.md). Problems: [Troubleshooting](Troubleshooting#the-widget-doesnt-update).
