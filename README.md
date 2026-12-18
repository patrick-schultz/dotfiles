# dotfiles

Personal macOS & agent-VM dotfiles managed with [`chezmoi`](https://www.chezmoi.io/) and Homebrew (`Brewfile`).

## Profiles

- **`work-mac`** (default on macOS): full desktop + CLI setup, 1Password SSH agent, `Brewfile`, Ghostty, Karabiner, Zed, etc.
- **`personal-mac`**: macOS desktop + CLI setup with 1Password SSH agent.
- **`agent-vm`** (default on Linux): lean headless CLI setup only (`git`, `jj`, `jjui`, `fish`, `zsh`, `starship`, `helix`, `mise`, `jj-adopt-worktree`) — skips macOS apps, `Brewfile`, and `~/.ssh/config`.

## Bootstrap

### macOS
```bash
brew install chezmoi
chezmoi init --apply patrick-schultz
brew bundle --file=~/Brewfile
```

### Ephemeral agent VM (non-interactive)
```bash
sh -c "$(curl -fsLS get.chezmoi.io)" -- init --apply patrick-schultz
# Or explicitly force the agent-vm profile:
CHEZMOI_PROFILE=agent-vm sh -c "$(curl -fsLS get.chezmoi.io)" -- init --apply patrick-schultz
```
