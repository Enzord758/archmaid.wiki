# Updaters

Since 1.1.0 archmaid no longer uses topgrade; 1.2.0 added the language, JavaScript, tmux and editor updaters, and 1.3.0 Lensfun, GitHub CLI skills and Go tools. **Update system** (and Full Cleanup) updates the system itself, and then runs your **updaters**: the user-level tools on your machine that have something to update. This page is what they are, how to choose which run, and the one file that holds the choice.

## What runs, in what order

1. **The system update** (as root, through `sudo`): `yay -Syu --noconfirm …` or `paru -Syu --noconfirm …`, which update the repositories and the AUR together, or `sudo pacman -Syu --noconfirm` when neither is installed. See [Actions](Actions#update-system).
2. In Full Cleanup, the rest of its root steps and hyprpm, as before.
3. **Root is dropped** (`sudo -k`; in the GUI the kept password is wiped too).
4. **Your updaters**, one after the other, as you, grouped by kind: the system ones (Flatpak, Oh My Zsh, DMS plugins, git repositories, GitHub CLI extensions), then Languages, then the JavaScript, terminal and editor ones.

If the system update fails, is declined (the AUR warning) or is skipped, no updater runs. A failed or hung updater fails its own row and the next one still runs.

## The built-in updaters

| Updater | What it runs | Shown when |
| --- | --- | --- |
| `flatpak-user` | `flatpak update --user -y` | `flatpak` is installed and has an app or runtime for you |
| `flatpak-system` | `flatpak update --system -y` | `flatpak` is installed and has a system app or runtime. Flatpak asks polkit itself (an update in your own desktop session needs no password; installing a new runtime may show your desktop's dialog). In the TUI it runs only while archmaid holds the terminal, so a password prompt can never land on it |
| `oh-my-zsh` | `zsh ~/.oh-my-zsh/tools/upgrade.sh` (the folder in `$ZSH` if it is set) | `zsh` is installed and Oh My Zsh's folder exists |
| `dms-plugins` | `dms plugins update <id>`, once for each plugin that is a git checkout or came from the plugin registry (since 1.2.0; `--all` stopped at the first plugin you made yourself). A plugin that is a plain folder is one skipped row, "a local plugin (not a git checkout), left alone", never a failure | `dms` is installed, its version has `dms plugins update [plugin-id]`, and at least one plugin is a git checkout |
| `git-repos` | `git -C <repository> pull --ff-only --recurse-submodules`, once per repository you list; git never asks for credentials | `git` is installed and `git_repos` has at least one repository |
| `gh-extensions` | `gh extension upgrade --all` | `gh` (GitHub CLI) is installed, has an extensions folder and answers `gh extension list` |
| `rustup` | `rustup update`: the toolchains under `~/.rustup`. A rustup from pacman is fine: it never touches `/usr` | `rustup` is on your `PATH` |
| `pipx` | `pipx upgrade-all --include-injected` | `pipx` is on your `PATH` |
| `uv-tools` | `uv tool upgrade --all` (uv itself is updated by pacman) | `uv` is on your `PATH` and has at least one tool installed (`$UV_TOOL_DIR`, or `~/.local/share/uv/tools`) |
| `cargo-update` | `cargo install-update -a`. **Off until you switch it on**: it recompiles every crate that has a new version, so it can take up to an hour, and can break a tool | `cargo` and the `cargo-install-update` plugin are on your `PATH` |
| `mise` | `mise upgrade --yes`: every tool in every config mise loads, within the version prefixes written there; it may compile. **Off until you switch it on**, high risk. It never updates mise itself and never prunes | `mise` is on your `PATH` |
| `npm-global` | `npm update --location=global`, only when the global npm folder (`npm root -g`) is yours and not under `/usr`. On Arch it is `/usr` by default, so the row is skipped with the fix: `npm config set prefix ~/.local` and `~/.local/bin` on your `PATH`. archmaid never uses sudo for it | `npm` is on your `PATH` |
| `pnpm-global` | `pnpm update --global`, with the same rule for `pnpm root --global`. With no global folder yet, the skipped row shows pnpm's own message; run `pnpm setup` | `pnpm` is on your `PATH` |
| `tmux-tpm` | `<tpm>/bin/update_plugins all`; tmux doesn't have to be running | `tmux` is installed, tpm is in `$TMUX_PLUGIN_MANAGER_PATH/tpm`, `~/.config/tmux/plugins/tpm` or `~/.tmux/plugins/tpm`, and a `~/.tmux.conf`, `$XDG_CONFIG_HOME/tmux/tmux.conf` or `~/.config/tmux/tmux.conf` loads it |
| `vscode`, `vscode-insiders`, `vscodium`, `vscodium-insiders` | `code`, `code-insiders`, `codium` or `codium-insiders` with `--update-extensions`. No window opens. The extensions take effect the next time the editor starts | the editor is on your `PATH`, version 1.86 or newer |
| `gh-skills` | `gh skill update --all`, always in your home folder (gh also rewrites the skills of the git project it is started in; archmaid never lets it). Skills without GitHub metadata are left alone | `gh` 2.90 or newer (older ones have no `skill` command and the row is skipped with a reason) |
| `lensfun` | `lensfun-update-data` as you: the new lens database goes to `~/.local/share/lensfun/updates`, never `/var/lib`, and no password. "No newer database" is success | `lensfun-update-data` is on your `PATH` |
| `go-tools` | `gup update`: rebuilds every binary `go install` put in `$GOBIN` (or `~/go/bin`). **Off until you switch it on** (up to 30 minutes) | `gup` is on your `PATH` (`go` alone has no updater) |

**Tools that live in `~/.cargo/bin` or `~/.local/bin`** are found when archmaid was started with that folder on its `PATH`. A launcher that starts the GUI with a shorter `PATH` shows them as "Not installed"; so can pnpm, whose global folder needs `PNPM_HOME` from your shell.

archmaid looks for these by checking that files exist, which starts nothing and takes a few milliseconds. It looks again at every run and every time you open the list, so a tool you installed a minute ago is found. Each updater has a time limit (10 minutes unless a custom entry says more); one that hangs is stopped and shown as failed.

Each one has a risk tag in the list: Flatpak, GitHub CLI, rustup, uv tools, tmux plugins, the editor extensions, GitHub CLI skills and Lensfun are low; Oh My Zsh, DMS plugins, git repositories, pipx, cargo-update, npm, pnpm and Go tools change code in your home folder and are medium; mise is high.

npm and pnpm packages can run install scripts; they run as you, as they would with your own `npm update -g`, and can't reach root. `ignore-scripts=true` in `~/.npmrc` turns them off.

## Choosing which run

- **TUI:** the **Updaters** menu entry. One row per found updater with a switch (space), its risk, "asks polkit" where it applies and "custom" for your own entries; the tools that aren't installed are in a collapsed "Not installed" group with the reason. Git repositories are added (`a`, then type the path) and removed (`x`) there. `r` rescans, `s` saves, `Esc` goes back.
- **GUI:** Settings → Updaters, the same list; a switch saves at once. A malformed file shows a banner with the error, and nothing is written over it.

Both save to `~/.config/archmaid/updaters.json`. You can also write it by hand.

## updaters.json

`~/.config/archmaid/updaters.json` (`$XDG_CONFIG_HOME/archmaid/updaters.json` if that is set; mode 0600). The file is optional and every key is optional:

```json
{
  "aur_helper": "paru",
  "disabled": ["dms-plugins"],
  "enabled": [],
  "git_repos": ["~/dotfiles", "/home/me/src/tools"],
  "custom": [
    {
      "id": "go-tools",
      "title": "Go tools",
      "argv": ["gup", "update"],
      "timeout": "20m"
    },
    {
      "id": "tldr-pages",
      "title": "tldr pages",
      "argv": ["tldr", "--update"]
    }
  ]
}
```

| Key | Meaning |
| --- | --- |
| `aur_helper` | `"paru"` or `"yay"`. Left out, archmaid picks the first one installed (paru first). It also decides the helper for Full Cleanup's AUR cache step, the run report and the update check behind the [widget](DMS-Widget). |
| `disabled` | Updater ids that never run (any id in the table above, or a custom id). |
| `enabled` | Ids to switch on, for updaters that ship switched off: `cargo-update`, `mise` and `go-tools`. |
| `git_repos` | The repositories `git-repos` pulls: absolute paths or paths that start with `~/`. |
| `custom` | Your own updaters (below). |

**Custom updaters.** Each entry has:

- `id`: lower-case words joined by `-` (`go-tools`), not used twice. It may be a built-in's id: then your entry **replaces** that built-in (it runs instead of it, once, in its place, shown as "custom · replaces built-in", and `disabled`/`enabled` apply to it). So a custom `rustup` written for 1.1.0 keeps working in 1.2.0;
- `argv`: the program and its arguments as a list, never one shell string. `sh -c "…"` is refused, and so are `sudo`, `su`, `pkexec`, `doas` and `run0` (an updater runs without root);
- `title` (optional): what the run shows; the id by default;
- `detect_bin` (optional): a program name, not a path, that must be on your `PATH` for the entry to show up; the first word of `argv` by default;
- `timeout` (optional): a duration such as `"90s"` or `"20m"`, at most 24 hours; 10 minutes by default.

The TUI and GUI list custom entries but don't edit them: change them in the file.

**A file that can't be used is never trimmed or guessed at.** An unknown key, a repository path that isn't absolute or `~/…`, an `aur_helper` other than paru or yay, a bad custom entry: the whole file is refused. The system update still runs; the updaters are replaced by one skipped row, "updaters.json is invalid: …", with the reason. Fix the file (or delete it) and the next run uses it.

## What an updater can and can't do

Updaters are code you chose to run as yourself, so they get no root at all: root access is dropped before the first one starts, they get no password prompt, and `sudo`, `su`, `doas`, `pkexec` and `run0` started by name inside them fail at once with a message. See [Security Model](Security-Model#the-updaters-never-get-root-since-110).

## Moving from topgrade

- archmaid ignores `~/.config/topgrade.toml`. It is not read, changed or removed. If nothing else uses topgrade, uninstall the package and delete the file.
- What topgrade did on Arch is now the system update plus the updaters above (since 1.2.0 also rustup, pipx, uv, cargo, mise, npm, pnpm, tmux plugins and VS Code extensions). Anything else you had it run (vim plugins, your own commands) isn't run any more unless you add it as a `custom` entry.
- The settings of `topgrade.toml` have no effect any more. Your repositories go in `git_repos`, the AUR helper in `aur_helper`, anything you disabled in `disabled`.
- Your old runs are still in the Logs, under "Topgrade (old runs)". New runs are "Update".
- topgrade's Retry prompt and Breaking Changes notice are gone with it, and so is the "Edit topgrade config" entry (TUI menu and GUI Settings card).

See also [Troubleshooting](Troubleshooting#an-updater-didnt-run).
