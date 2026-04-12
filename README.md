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

### Btrfs & Snapper plugins

| Plugin | Description | Status | Command |
|--------|-------------|--------|---------|
| [zsh-btrfs-snapper](https://github.com/crisis1er/zsh-btrfs-snapper) | Full Btrfs + Snapper toolkit — scrub, balance, health report, snapshot lifecycle | ![Available](https://img.shields.io/badge/status-available-brightgreen) | `snap-*` `btrfs-*` |
| [zsh-snap-new](https://github.com/crisis1er/zsh-snap-new) | Guided interactive Btrfs snapshot creation — 7-step menu, 14 scenarios, disk usage check | ![Available](https://img.shields.io/badge/status-available-brightgreen) | `snap-new` |
| [zsh-snap-list](https://github.com/crisis1er/zsh-snap-list) | Colorized snapper listing — interactive menu, multi-config, filters, summary line | ![Available](https://img.shields.io/badge/status-available-brightgreen) | `snap-list` |
| [zsh-snap-rollback](https://github.com/crisis1er/zsh-snap-rollback) | Safe guided rollback — target summary, [y/N] confirmation, dry-run mode, reboot reminder | ![Available](https://img.shields.io/badge/status-available-brightgreen) | `snap-rollback` |
| [zsh-snap-compare](https://github.com/crisis1er/zsh-snap-compare) | Diff between two snapshots | ![Coming Soon](https://img.shields.io/badge/status-coming%20soon-yellow) | `snap-compare` |

### Zypper tools

| Repository | Description | Status | Commands |
|------------|-------------|--------|----------|
| [Zypper-Package-History-Logs](https://github.com/crisis1er/Zypper-Package-History-Logs) | Audit tool for `/var/log/zypp/history` — color-coded output, filters, package search, statistics | ![Available](https://img.shields.io/badge/status-available-brightgreen) | `zypper-history` |
| [Zypper-Package-History-Logs](https://github.com/crisis1er/Zypper-Package-History-Logs) | `zypper dup` wrapper — dry-run analysis, detects downgrades / vendor changes / removals, logs everything | ![Available](https://img.shields.io/badge/status-available-brightgreen) | `zyp-dup` |

---

## Roadmap

### Btrfs health & maintenance

| Plugin | Description | Status |
|--------|-------------|--------|
| [zsh-btrfs-scrub](https://github.com/crisis1er/zsh-btrfs-scrub) | Scrub with live status display | ![Planned](https://img.shields.io/badge/status-planned-lightgrey) |
| [zsh-btrfs-balance](https://github.com/crisis1er/zsh-btrfs-balance) | Balance with configurable thresholds | ![Planned](https://img.shields.io/badge/status-planned-lightgrey) |
| [zsh-btrfs-health](https://github.com/crisis1er/zsh-btrfs-health) | Full Btrfs health report | ![Planned](https://img.shields.io/badge/status-planned-lightgrey) |

### System & services

| Plugin | Description | Status |
|--------|-------------|--------|
| [zsh-virsh](https://github.com/crisis1er/zsh-virsh) | libvirt / KVM VM management shortcuts | ![Planned](https://img.shields.io/badge/status-planned-lightgrey) |
| [zsh-squid](https://github.com/crisis1er/zsh-squid) | Squid proxy administration helpers | ![Planned](https://img.shields.io/badge/status-planned-lightgrey) |
| [zsh-unbound](https://github.com/crisis1er/zsh-unbound) | Unbound DNS management shortcuts | ![Planned](https://img.shields.io/badge/status-planned-lightgrey) |
| [zsh-caddy](https://github.com/crisis1er/zsh-caddy) | Caddy web server helpers | ![Planned](https://img.shields.io/badge/status-planned-lightgrey) |
| [zsh-monitoring](https://github.com/crisis1er/zsh-monitoring) | System monitoring helpers | ![Planned](https://img.shields.io/badge/status-planned-lightgrey) |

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
# zsh-btrfs-snapper — full Btrfs + Snapper toolkit
git clone https://github.com/crisis1er/zsh-btrfs-snapper \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/btrfs-snapper

# zsh-snap-new — guided snapshot creation
git clone https://github.com/crisis1er/zsh-snap-new \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/snap-new

# zsh-snap-list — colorized snapper listing
git clone https://github.com/crisis1er/zsh-snap-list \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/snap-list

# zsh-snap-rollback — safe guided rollback with confirmation
git clone https://github.com/crisis1er/zsh-snap-rollback \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/snap-rollback
```

Add chosen plugins to `plugins=()` in `~/.zshrc`:

```zsh
plugins=(... btrfs-snapper snap-new snap-list snap-rollback)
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
- **GPL-3.0** — all repositories in this ecosystem are licensed under GPL-3.0
