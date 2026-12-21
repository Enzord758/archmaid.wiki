# Command Line

Since 1.4.0 every menu action can run straight in the terminal, line by line, with no TUI. `archmaid` with no action flag still opens the TUI (the menu).

```
archmaid [action] [--dryrun] [--pause]
archmaid -dd [--downloads <folder>] [--dryrun] [--pause]
archmaid -l [<category>] [--pause]
archmaid --health-report | --version | --help
```

## Actions

One action per call. Each one is the menu entry of the same name ([Actions](Actions)).

| Flag | Action |
| --- | --- |
| `-fc`, `--full-cleanup` | Full Cleanup: audit, update, caches, orphans, logs, checks |
| `-u`, `--update` | **Only looks**, like `apt update`: lists the pending repository and AUR updates and installs nothing |
| `-ug`, `--upgrade` | **Installs** the updates, like `apt upgrade`: the "Update system" action ([Updaters](Updaters)) |
| `-cc`, `--clear-caches` | Clear caches: pick `~/.cache` and/or the package cache |
| `-rp`, `--repair` | Repair broken packages |
| `-dd`, `--delete-downloads` | Delete old downloads (the folder from `--downloads` or your settings) |
| `-ds`, `--disable-services` | Disable unused services: pick from a list |
| `-aa`, `--aur-audit` | Audit AUR packages |
| `-l`, `--log [<category>]` | Print the newest run's logs, every category with a header, or only one; only reads, may be piped |

Each flag is one token: `-fc` is not `-f -c`.

## Options

| Option | Meaning |
| --- | --- |
| `--dryrun` | Log what each step would run instead of running it. Goes with every action and with the TUI; with `-l` it reads the dry-run log. |
| `--downloads <folder>` | The folder `-dd` (and the TUI's "Delete old downloads") cleans. |
| `-p`, `--pause` | After the action, print "Press Enter to close" and wait: for a terminal opened just for the run. The [DMS widget](DMS-Widget)'s terminal fallback uses it. |

## What a run looks like

1. The plan: every step, the ones that need root marked. It is shown whether or not sudo still remembers your password.
2. The question: `Proceed with full cleanup? [y/N]`. **n** runs nothing and asks for no password ("Nothing was run."). On the command line the question comes *before* the password; the TUI asks for the password first.
3. The password, typed without echo. A sudo prompt in the middle of a step comes through the same prompt, never straight on the terminal: first a line saying which program asks (`/usr/bin/yay (pid N) asks:`), then sudo's own question. Enter alone cancels it.
4. Each step gets a header (`==> Updating system…`) and its output as it comes, then OK, FAILED or skipped. A skipped step says why (`Updating Oh My Zsh: skipped (the update step did not finish OK)`).
5. Questions on the way are `[y/N]`; a list to pick from (services, caches) is numbered: type numbers, `all`, or Enter for none. Anything you typed before a question was shown is discarded, so a stray key can't answer it.
6. The summary and the run's log folder.

Not every action has a "Proceed?" question: `-cc`, `-ds` and `-dd` ask through their list or their own question, and `-rp` asks for the password first, because it needs root to scan. A dry run still asks the orphan question (and then only logs what the removal would do).

**Ctrl+C** asks "Stop the run?" (with the pacman warning while pacman works) and the step goes on meanwhile; **n** carries on, **y** or a second Ctrl+C stops. Ctrl+C never reaches pacman directly. A stopped step's log starts with `ABORT: Run aborted: <step>`, followed by its output up to the stop (`archmaid -l update`). If the stopped step takes more than a second to end, archmaid says it is waiting for it.

Whatever way archmaid ends, it gives the terminal back and drops the sudo ticket it used (`sudo -k`), so the next `sudo` in that terminal asks again.

## `--update` and `--upgrade`

`-u` is the safe look. It runs the same check as the widget: `checkupdates` syncs a **temporary** copy of the package database, and the AUR helper (`yay -Qua` or `paru -Qua`) only queries. The system's own database is not touched, and archmaid never runs `pacman -Sy` on its own: on Arch, syncing the database without upgrading is a partial upgrade waiting to happen (install one package afterwards and it can need newer libraries than the ones on the machine). The widget's count is refreshed too.

AUR updates younger than yay's cooldown are listed as held, with their age. Flatpak, npm and the other [updaters](Updaters) have no read-only check yet, so `-u` covers the repositories and the AUR.

`-ug` is the full update: `yay -Syu` (or `paru`, or `sudo pacman -Syu` with neither), then archmaid's own updaters.

## No terminal, no run

Every action except `-u` and `-l` refuses to start when stdin is not a terminal (a pipe, cron, a service) and exits 2: they ask questions and may need your password. There is no unattended mode.

## Exit codes

| Code | Meaning |
| --- | --- |
| 0 | Done (also: you said no at the first question) |
| 1 | A step failed or was refused (a wrong password three times), or `-u`'s check failed |
| 2 | Bad command line, or no terminal |
| 130 | Stopped by you |
