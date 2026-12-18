# dotfiles

Personal macOS & agent-VM setup managed declaratively with [`chezmoi`](https://www.chezmoi.io/), Homebrew (`Brewfile`), [`mise`](https://mise.jdx.dev/), [`uv`](https://docs.astral.sh/uv/), and [`rustup`](https://rustup.rs/).

## System Architecture & Boundaries

Each tool has a single, clear area of responsibility so package managers and runtimes don't overlap or drift:

| Piece | Owns | Explicitly does **not** own |
|---|---|---|
| **`chezmoi`** | Dotfiles (`~/.config/*`, `~/.zprofile`, `~/.zshrc`, `~/.ssh/config`), `~/Brewfile`, helper scripts (`~/.local/bin/jj-adopt-worktree`), and per-machine/OS profiles. Keeps secrets & local identity (e.g. git email) out of git via `~/.config/chezmoi/chezmoi.toml`. | Installing binaries, GUI apps, or language runtimes. |
| **Homebrew + `Brewfile`** | macOS GUI apps (`cask`), Mac App Store apps (`mas`), and global rolling-release CLI utilities (`fish`, `jj`, `git`, `delta`, `rg`, `fd`, `fzf`, `helix`, `gh`, `op`, `chezmoi`, `mise`, `uv`, `lima`, etc.). | Language runtimes (Node, Python, Java, Go, Rust) or project-specific build tools. |
| **`mise`** | Non-Python/non-Rust language runtimes (`node`, `pnpm`, per-project `java`/`go`) and per-project build/CLI tools (`cmake`, `ninja`, `protoc`, `kubectl`, `cargo-nextest`). Global defaults live in `~/.config/mise/config.toml`; repo overrides live in `mise.toml` or globally gitignored `mise.local.toml`. | Python (`uv`), Rust (`rustup`), or OS GUI apps (Homebrew). |
| **`uv`** | Standalone Python interpreters, per-project virtualenvs (`pyproject.toml` / `uv.lock`), and isolated Python CLI tools (`uv tool install`). Decoupled from Homebrew so `brew upgrade` never breaks venvs. *(If a repo ever needs `conda-forge` native libs, add `pixi` per-project alongside `uv`.)* | Non-Python runtimes. |
| **`rustup`** | Rust toolchains (`rust-toolchain.toml`), `cargo`, and `rust-analyzer`. | Prebuilt cargo CLI binaries when managed per-project in `mise`. |
| **Shell split (`zsh` vs. `fish`)** | **`zsh`** is the macOS login shell — intentionally minimal (`brew shellenv`, `~/.local/bin`, `~/.cargo/bin`, `mise` shims) so GUI apps, IDEs, and coding agents boot fast and always see standard POSIX `cd`/`cat`/`ls`.<br>**`fish`** is the interactive terminal shell (launched by Ghostty), adding `starship`, `zoxide` (aliased to `cd`), `bat` (aliased to `cat`), and `eza` (`ll`/`lt`). | Never put interactive aliases, slow hooks, or prompts in `~/.zshrc` / `~/.zprofile`. |
| **Auth (`gh` + 1Password SSH Agent)** | **`gh`** (`gh auth git-credential`) handles HTTPS GitHub auth on the host Mac, matching the HTTPS URLs used by ephemeral agent sandboxes (which receive scoped fine-grained PATs / `GH_TOKEN`).<br>**1Password SSH Agent** handles SSH hosts/VMs with Touch ID on macOS (kept isolated from untrusted agent VMs). | No personal SSH keys on disk (`~/.ssh/id_*`) and no secrets committed to this repo. |

## Profiles

Managed by `.chezmoi.toml.tmpl` and `.chezmoiignore`:

- **`work-mac`** *(default on macOS)*: full desktop + CLI setup, `Brewfile`, 1Password SSH Agent, Ghostty, Karabiner, Zed, `.ideavimrc`.
- **`personal-mac`**: same macOS desktop + CLI setup with 1Password SSH Agent.
- **`agent-vm`** *(default on Linux)*: lean headless CLI setup only (`git`, `jj`, `jjui`, `fish`, `zsh`, `starship`, `helix`, `mise`, `jj-adopt-worktree`) — excludes macOS apps, `Brewfile`, and `~/.ssh/config`.

## Bootstrap

### macOS
```bash
brew install chezmoi
chezmoi init --apply patrick-schultz   # prompts once for profile, name, and optional git email
brew bundle --file=~/Brewfile
mise install
```

### Ephemeral agent VM (non-interactive)
```bash
sh -c "$(curl -fsLS get.chezmoi.io)" -- init --apply patrick-schultz

# Or force agent-vm explicitly (and optionally set commit email):
CHEZMOI_PROFILE=agent-vm sh -c "$(curl -fsLS get.chezmoi.io)" -- init --apply patrick-schultz
```

## Day-to-Day Cheatsheet

```bash
chezmoi edit ~/.config/fish/config.fish  # edit a tracked dotfile
chezmoi diff                             # preview pending changes (or drift)
chezmoi apply                            # apply changes to ~
chezmoi cd                               # open the local dotfiles git repo to commit/push
chezmoi update                           # pull latest from GitHub and apply

brew bundle --file=~/Brewfile            # install anything new in Brewfile
brew bundle cleanup --file=~/Brewfile    # list installed packages not declared in Brewfile

mise use java@temurin-17                 # pin a runtime for the current repo (or edit mise.local.toml)
```
