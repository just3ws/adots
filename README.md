# adots

- **Applies to version:** `0909026.M3`
- **Last verified:** `2026-11-28`
- **Reconfirm by:** `2027-02-26`

The alpha layer for home directory configurations.

`adots` is a bare Git repository at `~/.homegit` with `$HOME` as its work tree.
Use the `adots` / `adots-git` wrapper instead of plain `git` when working with it:

```bash
adots-git status    # wraps: git --git-dir=$HOME/.homegit --work-tree=$HOME
```

This keeps Git metadata out of the home directory while letting tracked files
live at their normal paths and actively service the system.

## Architecture: The Modular Ecosystem

See the build-time [Platform Ecosystem diagram](https://github.com/just3ws/zdots/blob/main/docs/diagrams/README.md) and [System Atlas](https://github.com/just3ws/zdots/blob/main/docs/system-atlas.md) in `zdots`.

Three core platform repositories (aligned on the shared Astronomicon epoch):
- **zdots** (`~/.config/zsh`): The observable Zsh control plane — native OTel → Jaeger v2, local AI, service lifecycle, Knowledge Layer, and build-time D2 diagrams. Drives the full bootstrap — start here on a new machine.
- **adots** (`~/.homegit` → `$HOME`): Root-level dotfiles (`.zshenv`, `.gitconfig`, `.ackrc`, `.tmux.conf`, etc.), `~/.config/` XDG curator layer (`ghostty`, `git`, `bat`, `btop`, `lazygit`, `gh-dash`, `mise`, `tmux`), and ADR-0004 deployment profiles (`~/.config/adots/surfaces.conf`).
- **vdots** (`~/.config/nvim`): Native-first Neovim configuration (`vim.pack`, built-in LSP, dynamic Kanagawa Wave/Lotus theme).

Optional decoupled vault:
- **my** (`~/my`): Optional private vault (`my.structure.v1`, ADR-0004), opt-in via `$ZDOTS_VAULT_ROOT` — local-only, never a required core dependency.

## Bootstrap

**Cold start on a new machine:**

```bash
git clone https://github.com/just3ws/zdots.git ~/.config/zsh
~/.config/zsh/bin/bootstrap
```

zdots bootstrap handles everything: Homebrew, this repo (adots), vdots, Ruby, the AI stack, local services, and database init. adots is cloned and restored automatically as part of that process.

adots treats zdots as a closed system. It may check that zdots exists and report
missing pieces, but it does not install Homebrew packages, mutate zdots files, or
replace zdots bootstrap logic.

adots also curates XDG layout. If a tool can live under `~/.config`, that path is
the canonical home. Legacy roots are only acceptable as compatibility aliases
while the doctor migrates state back to the canonical XDG location.
Colima is the concrete example: `~/.config/colima` is the canonical root and
`~/.colima` should be moved out of the way. If the tree cannot be made
unambiguous, `adots-doctor` fails rather than guessing.

Shell entrypoints are zdots-owned symlinks when zdots is present:

- `~/.bash_profile -> ~/.config/zsh/bash_profile`
- `~/.bashrc -> ~/.config/zsh/bashrc`
- `~/.zshenv -> ~/.config/zsh/.zshenv`

**Selective restore on a pre-configured machine:**

```bash
git clone --bare https://github.com/just3ws/adots.git ~/.homegit
git --git-dir=$HOME/.homegit --work-tree=$HOME restore --source=HEAD -- README.md bootstrap.sh bin/adots-doctor .gitconfig .config/git/config .zshenv .bashrc .bash_profile .profile
~/bin/adots-doctor
```

Review the doctor output before restoring the full tracked set. On pre-configured
machines, inspect `.gitconfig`, shell entrypoints, and tool configs before
overwriting existing host-managed files.

## Daily Workflow

Use `adots` / `adots-git` like a normal Git command:

```bash
adots-git status
adots-git diff
adots-git add .psqlrc .config/git/config
adots-git commit -m "Update home config"
adots-git push
```

Pull GitHub changes onto this machine:

```bash
adots-git pull --rebase
```

Restore one tracked file from `HEAD`:

```bash
adots-git restore .psqlrc
```

List everything adots tracks:

```bash
adots-git ls-files
```

Show untracked files when auditing new candidates:

```bash
adots-git status --untracked-files=all
```

The repo is configured with `status.showUntrackedFiles=no`, so normal status
does not flood the terminal with the entire home directory. Add new files
explicitly when they belong in the home blanket.

Commits are signed with the operator's 1Password SSH key. Per-machine signing
settings live in the untracked `~/.config/git/config.signing`, which
`.config/git/config` includes; agents never bypass signing. Setup and agent
rules: zdots `docs/commit-signing.md`.

## Tracked Files

Root-level home files:

```text
.ackrc
.bash_profile
.bashrc
.curlrc
.editorconfig
.gemrc
.gitconfig
.gitignore_global
.hushlogin
.ideavimrc
.inputrc
.mise.toml
.profile
.psqlrc
.ripgreprc
.tmux.conf
.yarnrc
.zshenv
README.md
bootstrap.sh
bin/adots-doctor
```

Tracked `~/.config` files include:

```text
.config/adots/
.config/atuin/config.toml
.config/bat/config
.config/btop/btop.conf
.config/fd/ignore
.config/gh-dash/config.yml
.config/ghostty/config
.config/git/config
.config/lazygit/config.yml
.config/mise/config.toml
.config/tmux/
```

## File Notes

- `.psqlrc` comments must use SQL-style `--` comments. Shell-style `#`
  comments caused psql syntax errors.
- `.config/git/config` is the active Git config for this machine.
- `.config/mise/config.toml` is the canonical user-level mise config owned by
  adots. It may define home-level tool policy and safe postinstall hooks.
- `.mise.toml` is intentionally a guard file with no `[tools]` pins. Do not use
  `latest` there; zdots owns runtime pin automation and keeps concrete versions
  in lockstep.
- `~/.config/*` tool config is part of adots unless it is explicitly owned by
  another repo. That is the home blanket and the XDG curator layer.

## Mise Boundary

zdots owns:

- installing `mise` via Homebrew
- shell activation and mise shims on `PATH`
- repo-local runtime pins in `~/.config/zsh/mise.toml`
- `mise install` during bootstrap/update
- helper scripts that reconcile runtime support packages

adots owns:

- `~/.config/mise/config.toml` as the restored user-level mise policy
- guardrails that prevent home config from overriding zdots with floating
  runtime versions
- safe postinstall hooks that call zdots helpers when they exist

Ruby support gems are installed by `~/.config/zsh/libexec/zdots-ruby-default-gems`
from the zdots-managed list at `~/.config/zsh/etc/mise/default-gems`. This keeps
the package list near the platform that needs it while letting adots ensure new
mise Ruby installs get the expected editor and runtime support.

## Health Checks

Run:

```bash
~/bin/adots-doctor
~/bin/adots-doctor --fix
~/bootstrap.sh --fix
```

The doctor is non-mutating by default. It checks whether adots, zdots, vdots,
key commands, symlinked entrypoints, and mise ownership look sane. Missing or
incorrect zdots-backed paths are reported as work for zdots unless you pass
`--fix`, which repairs only the safe cases and uses backups for replaced files.

## What Not To Track

Do not add secrets, histories, caches, generated files, host auth, or vendored
dependencies. Examples:

```text
.DS_Store
.psql_history
.viminfo
.claude.json
.aider.model.metadata.json
.config/gh/hosts.yml
.config/fabric/.env
.config/aider/caches/
.config/opencode/node_modules/
```
