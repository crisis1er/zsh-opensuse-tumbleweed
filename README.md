[![Visitors](https://visitor-badge.laobi.icu/badge?page_id=crisis1er.zsh-opensuse-tumbleweed)](https://github.com/crisis1er/zsh-opensuse-tumbleweed)
![Platform](https://img.shields.io/badge/platform-openSUSE%20Tumbleweed-73BA25)
![Shell](https://img.shields.io/badge/shell-zsh%205.9%2B-blue)
![OMZ](https://img.shields.io/badge/Oh%20My%20Zsh-compatible-red)
![License](https://img.shields.io/badge/license-MIT-green)
![Version](https://img.shields.io/badge/version-v1.0-orange)

# zsh-opensuse-tumbleweed

Central Oh My Zsh configuration hub for openSUSE Tumbleweed — a single file to source that applies zsh settings tuned for the Tumbleweed rolling release environment.

Deployed and validated on a live openSUSE Tumbleweed system.

---

## What it provides

### `tumbleweed.zsh`

A configuration file to source from `~/.zshrc`. Contains zsh settings specific to openSUSE Tumbleweed:

| Setting | Value | Reason |
|---------|-------|--------|
| `HISTSIZE` | `500` | Keep last 500 commands in memory per session |
| `SAVEHIST` | `500` | Persist last 500 commands to `~/.zsh_history` |

---

## Installation

```zsh
git clone https://github.com/crisis1er/zsh-opensuse-tumbleweed \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/zsh-opensuse-tumbleweed
```

Add the following line to your `~/.zshrc`, after the `source $ZSH/oh-my-zsh.sh` line:

```zsh
source "${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/zsh-opensuse-tumbleweed/tumbleweed.zsh"
```

Reload:

```zsh
source ~/.zshrc
```

---

## Plugin ecosystem

This hub is part of a broader zsh plugin ecosystem for openSUSE Tumbleweed:

| Plugin | Description |
|--------|-------------|
| [zsh-btrfs-snapper](https://github.com/crisis1er/zsh-btrfs-snapper) | Btrfs filesystem and snapper snapshot management |
| [zsh-snap-new](https://github.com/crisis1er/zsh-snap-new) | Interactive guided snapper snapshot creation |

---

## Design decisions

- **Single source** — one `source` line in `~/.zshrc` applies all Tumbleweed-specific settings
- **Oh My Zsh compatible** — sourced after `oh-my-zsh.sh` to override defaults cleanly
- **Incremental** — settings are added as they are validated on a live system
