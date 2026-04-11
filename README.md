[![Visitors](https://visitor-badge.laobi.icu/badge?page_id=crisis1er.zsh-opensuse-tumbleweed)](https://github.com/crisis1er/zsh-opensuse-tumbleweed)
![Platform](https://img.shields.io/badge/platform-openSUSE%20Tumbleweed-73BA25)
![Shell](https://img.shields.io/badge/shell-zsh%205.9%2B-blue)
![OMZ](https://img.shields.io/badge/Oh%20My%20Zsh-compatible-red)
![License](https://img.shields.io/badge/license-GPL--3.0-blue)
![Version](https://img.shields.io/badge/version-v1.0-orange)

# zsh-opensuse-tumbleweed

Central hub for the **openSUSE Tumbleweed zsh ecosystem** — a collection of Oh My Zsh plugins and tools built for daily Tumbleweed administration.

This repository is the entry point. It provides shared zsh settings and links to every plugin and tool in the ecosystem. Install plugins individually or combine them — each one is independent.

Deployed and validated on a live openSUSE Tumbleweed system.

---

## Ecosystem

### Oh My Zsh plugins

| Plugin | Description | Install |
|--------|-------------|---------|
| [zsh-snap-new](https://github.com/crisis1er/zsh-snap-new) | Guided interactive Btrfs snapshot creation — 7-step menu, 14 scenarios, disk usage check, type auto-detection | `snap-new` |
| [zsh-snap-list](https://github.com/crisis1er/zsh-snap-list) | Colorized snapper listing — interactive menu or direct flags, multi-config, filters, summary line | `snap-list` |
| [zsh-btrfs-snapper](https://github.com/crisis1er/zsh-btrfs-snapper) | Full Btrfs + snapper command set — scrub, balance, health report, snapshot lifecycle | `snap-*`, `btrfs-*` |

### Zypper tools

| Repository | Description | Commands |
|------------|-------------|---------|
| [Zypper-Package-History-Logs](https://github.com/crisis1er/Zypper-Package-History-Logs) | Audit tool for `/var/log/zypp/history` — color-coded output, filters, package search, statistics, retroactive downgrade detection | `zypper-history` |
| [Zypper-Package-History-Logs](https://github.com/crisis1er/Zypper-Package-History-Logs) | `zypper dup` wrapper — dry-run analysis before every upgrade, detects downgrades / vendor changes / removals, logs everything | `zyp-dup` |

---

## This repository — `tumbleweed.zsh`

A configuration file to source from `~/.zshrc`. Contains zsh settings specific to openSUSE Tumbleweed:

| Setting | Value | Reason |
|---------|-------|--------|
| `HISTSIZE` | `500` | Keep last 500 commands in memory per session |
| `SAVEHIST` | `500` | Persist last 500 commands to `~/.zsh_history` |

---

## Installation

### 1. This hub (shared zsh settings)

```zsh
git clone https://github.com/crisis1er/zsh-opensuse-tumbleweed \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/zsh-opensuse-tumbleweed
```

Add to `~/.zshrc` after `source $ZSH/oh-my-zsh.sh`:

```zsh
source "${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/zsh-opensuse-tumbleweed/tumbleweed.zsh"
```

### 2. Oh My Zsh plugins (pick what you need)

```zsh
# snap-new — guided snapshot creation
git clone https://github.com/crisis1er/zsh-snap-new \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/snap-new

# snap-list — colorized snapper listing
git clone https://github.com/crisis1er/zsh-snap-list \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/snap-list

# btrfs-snapper — full Btrfs + snapper toolkit
git clone https://github.com/crisis1er/zsh-btrfs-snapper \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/btrfs-snapper
```

Add chosen plugins to `plugins=()` in `~/.zshrc`:

```zsh
plugins=(... snap-new snap-list btrfs-snapper)
```

### 3. Zypper tools

```bash
# zypper-history — audit tool
sudo curl -o /usr/local/bin/zypper-history \
  https://raw.githubusercontent.com/crisis1er/Zypper-Package-History-Logs/main/zypper-history
sudo chmod +x /usr/local/bin/zypper-history

# zyp-dup — safe zypper dup wrapper
sudo curl -o /usr/local/bin/zyp-dup \
  https://raw.githubusercontent.com/crisis1er/Zypper-Package-History-Logs/main/zyp-dup
sudo chmod +x /usr/local/bin/zyp-dup
```

Reload:

```zsh
source ~/.zshrc
```

---

## Design decisions

- **One repo per plugin** — independent install, independent contribution, independent versioning
- **This hub as entry point** — one place to discover the full ecosystem
- **Incremental** — use only what you need; plugins do not depend on each other
- **Validated on a live system** — every tool is tested on a real openSUSE Tumbleweed rolling release
