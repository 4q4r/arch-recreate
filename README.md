<div align="center">

<h1>🛠️ arch-recreate</h1>

**A self-contained, four-stage rebuild of one Arch Linux workstation — from the live ISO to a configured sway desktop.**

[![Arch Linux](https://img.shields.io/badge/Arch_Linux-x86__64-1793D1?style=for-the-badge&logo=archlinux&logoColor=white)](https://archlinux.org/)
[![Bash](https://img.shields.io/badge/Bash-4_stages-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)](https://www.gnu.org/software/bash/)
[![UEFI + GRUB](https://img.shields.io/badge/UEFI-GRUB-5C5C5C?style=for-the-badge&logo=linux&logoColor=white)](https://www.gnu.org/software/grub/)
[![Btrfs](https://img.shields.io/badge/Btrfs-zstd:5-2D6A4F?style=for-the-badge&logo=linux&logoColor=white)](https://btrfs.readthedocs.io/)
[![Sway](https://img.shields.io/badge/Sway-tty1-4A90E2?style=for-the-badge&logo=wayland&logoColor=white)](https://swaywm.org/)
[![License: none](https://img.shields.io/badge/License-none-C0392B?style=for-the-badge)](#-license)

[How it works](#-how-it-works) · [Stages](#-installation--usage) · [Requirements](#-requirements) · [Security](#-security--limitations) · [License](#-license)

</div>

---

> **⚠️ Destructive and personal.** Stage 1 repartitions and formats the disk you select, and the script recreates one specific machine's configuration — including kernel parameters tuned for that machine's hardware. Read `bootstrap.sh`, adapt it to your hardware, and test it on a disposable disk before running it anywhere that matters.

---

## 📑 Table of Contents

- [Features](#-features)
- [How It Works](#-how-it-works)
- [Project Structure](#-project-structure)
- [Requirements](#-requirements)
- [Installation & Usage](#-installation--usage)
- [Wallpaper Picker](#-wallpaper-picker)
- [Security & Limitations](#-security--limitations)
- [Troubleshooting](#-troubleshooting)
- [License](#-license)

---

## ✨ Features

- **Four explicit stages.** Each stage targets one environment — live ISO, chroot, first boot, and dotfile restore — and asks for confirmation before doing the destructive work.
- **Self-contained payload.** System configuration files, dotfiles, a prebuilt status-bar binary, and the author's embedded README all live inside `bootstrap.sh`. Running `./bootstrap.sh extract` writes them next to the script.
- **Interactive with sane defaults.** Username, hostname, timezone, swap size, and target disk are prompted once and saved to `bootstrap.env`, which Stage 2 reuses inside the chroot.
- **UEFI + GRUB + GPT.** A single-disk layout with a 1 GiB ESP at `/boot`, a swap partition, and a Btrfs root on the top-level subvolume.
- **Tuned kernel and memory.** `linux-zen`, `amd-ucode`, zram sized to RAM with zstd, a disk swap at lower priority, zswap disabled, and a sysctl drop-in that enables BBR + `fq` with larger network buffers.
- **Network without NetworkManager.** `systemd-networkd`, `iwd`, and `systemd-resolved`, with Wi-Fi joined through `iwctl`.
- **Sway from a TTY.** No display manager: `.bash_profile` starts sway on tty1. PipeWire, TLP, Bluetooth, and the usual desktop stack are installed and enabled.
- **Wallpaper picker on `$mod+w`.** A small rofi menu regenerates the color scheme with `wal`, sets the wallpaper with `awww`, and reloads sway.
- **A deliberate exclusion list.** Application stacks — containers, overlays, LLM runtimes, browsers, IDEs, messengers, and VM/torrent toolchains — are left out so the script reproduces the system and desktop, not the author's whole home directory.

## 🧭 How It Works

```mermaid
flowchart TD
    ISO["Arch ISO live environment"] --> S1["Stage 1<br/>partition, format, mount, pacstrap"]
    S1 --> CHROOT["arch-chroot /mnt"]
    CHROOT --> S2["Stage 2<br/>system config, packages, user account"]
    S2 --> REBOOT["Reboot and log in on tty1"]
    REBOOT --> S3["Stage 3<br/>yay, AUR packages, user services"]
    S3 --> S4["Stage 4<br/>restore dotfiles outside sway"]
    S4 --> DESKTOP["Configured sway desktop"]
```

| Stage | Runs in | What it does |
| :-- | :-- | :-- |
| **1** | Arch ISO live environment | Verifies 64-bit UEFI and network access, wipes the selected disk after a `WIPE` confirmation, creates GPT partitions, formats them, mounts the target, and runs `pacstrap`. Copies the script and `bootstrap.env` into `/mnt/root`. |
| **2** | `arch-chroot /mnt` | Extracts the embedded payload, configures locale, timezone, hostname, initramfs, GRUB, networking, sysctl, zram, packages, services, timers, and the user account. |
| **3** | First boot, as the regular user | Builds and installs `yay`, installs `python-pywal` from the AUR, enables user services, and creates the picture directories used by the sway configuration. |
| **4** | As the regular user, outside sway | Extracts the payload and copies the bash files, `~/.config` tree, cached `wal` theme, and local binaries into the home directory. |

The embedded README is available without extracting anything:

```bash
./bootstrap.sh readme
```

## 📂 Project Structure

The repository itself contains two files:

```text
arch-recreate/
├── bootstrap.sh     # interactive four-stage installer with an embedded payload (~2.8 MB)
└── wall-select      # rofi wallpaper picker installed as ~/.local/bin/wall-select
```

`./bootstrap.sh extract` materializes the payload beside the script:

```text
arch-recreate/
├── bootstrap.sh
├── wall-select
├── README.md                  # the author's embedded notes
├── system/                    # system configuration, verbatim from the source machine
│   ├── default-grub
│   ├── mkinitcpio.conf
│   ├── pacman.conf
│   ├── reflector.conf
│   ├── resolved.conf
│   ├── zram-generator.conf
│   ├── docker-daemon.json     # not applied by the script
│   ├── iwd/main.conf
│   ├── network/               # 00-mac.link, 10-eth0.network, 20-wifi.network
│   ├── sysctl/99-sysctl-monolith.conf
│   └── systemd-system/        # duperemove-root.service and .timer
└── dotfiles/
    ├── bashrc, bash_profile, .bash_logout
    ├── alacritty/, eww/, fontconfig/, gtk-3.0/, gtk-4.0/
    ├── local-bin/             # wall-select, wall-change
    ├── nwg-look/, rofi/, swaync/, wal/, waybar/, xdg-desktop-portal/
    ├── sway/                  # config, status.sh, ferrite (prebuilt binary)
    ├── environment.d/, git/, starship.toml
    └── cache-wal/             # pre-generated theme so colors work before the first wal run
```

## 🧰 Requirements

- **An x86_64 machine booted in 64-bit UEFI mode.** Stage 1 refuses to continue otherwise.
- **An Arch Linux installation ISO.** Stage 1 checks for the live environment before touching a disk.
- **A network connection.** Stage 1 pings `archlinux.org`; on Wi-Fi, join first with `iwctl station wlan0 connect <SSID>`.
- **A target disk you are willing to erase.** The script lists block devices and requires you to type `WIPE`.
- **Root in Stages 1–2, a regular user in Stages 3–4.** The script enforces both.
- **AMD-era hardware assumptions.** The package set includes `amd-ucode`, `xf86-video-amdgpu`, and `vulkan-radeon`, and the GRUB command line carries GPU workarounds for the source machine's integrated graphics. Review both before running on different hardware.
- **No build toolchain on the host.** Bash, `pacman`, `pacstrap`, and the Arch ISO are enough; `yay` is built during Stage 3.

## 🚀 Installation & Usage

> **Read the script first.** It is a personal installer, not a supported distribution. Every destructive command is in Stage 1, and every embedded configuration can be inspected with `extract`.

### Option A — pipe from GitHub

Boot the Arch ISO, connect to the network, then run:

```bash
curl -fsSL https://raw.githubusercontent.com/4q4r/arch-recreate/main/bootstrap.sh | bash
```

The script detects that it was piped, downloads itself to a temporary file, re-executes from there, and reads prompts from `/dev/tty` so the pipe stays usable.

### Option B — clone and run

```bash
git clone https://github.com/4q4r/arch-recreate.git
cd arch-recreate
chmod +x bootstrap.sh wall-select
```

With no argument, the script suggests a stage based on the current environment and asks you to confirm:

```bash
./bootstrap.sh
```

Or run each stage explicitly:

```bash
./bootstrap.sh 1                          # live ISO: partition, format, mount, pacstrap
arch-chroot /mnt /root/bootstrap.sh 2     # chroot: configuration, packages, user
# reboot, log in as your user on tty1
./bootstrap.sh 3                          # yay, AUR packages, user services
./bootstrap.sh 4                          # dotfiles — run this outside sway
```

**Stage 1** asks for the username, hostname, timezone, disk swap size, and target disk. The default layout is:

| Partition | Size | Filesystem | Mount |
| :-- | :-- | :-- | :-- |
| 1 | 1 GiB | FAT32 | `/boot` |
| 2 | 16 GiB by default | swap | — |
| 3 | remaining space | Btrfs, top-level subvolume | `/` with `noatime,compress=zstd:5,ssd,discard=async` |

**Stage 2** must run inside `arch-chroot /mnt`. It refuses to run on the live ISO by checking the root filesystem type.

**Stage 3** installs `yay` from the AUR and then `python-pywal`, which was removed from the official repositories. It also enables the user services used by the desktop session.

**Stage 4** copies the dotfiles into `$HOME`. Run it from a TTY with sway stopped: the running `ferrite` status bar keeps its binary busy, and `cp` fails with `Text file busy` (ETXTBSY).

### Extracting without installing

```bash
./bootstrap.sh extract    # writes system/, dotfiles/, and README.md next to the script
./bootstrap.sh readme     # prints the embedded README
```

> **Note:** `extract` writes `README.md` beside the script. Running it inside a clone overwrites this file with the author's embedded notes — run it in a scratch directory, or back up this README first.

## 🖼 Wallpaper Picker

`wall-select` is a rofi front end for `wal`, `awww`, and `swaymsg`. The sway configuration binds it to `$mod+w`:

1. It lists images from `~/Изображения/Wallpapers`.
2. It regenerates the color scheme with `wal -i`.
3. It sets the selected image with `awww img`.
4. It reloads sway so borders and the bar pick up the new palette.

Wallpapers are not included in the repository. Copy your own images into that directory before using the picker, or change `WALL_DIR` in the script.

## 🔒 Security & Limitations

- **Destructive by design.** Stage 1 runs `sgdisk -Z`, creates a fresh partition table, and formats the target. There is no rollback and no confirmation beyond typing `WIPE`.
- **Runs as root.** Stages 1 and 2 need root privileges to partition, mount, `pacstrap`, and write system configuration. Review the script before granting that access.
- **One machine, not a general installer.** The configuration reproduces a specific setup: a single-disk layout (NVMe on the source machine), AMD CPU/GPU packages, a Btrfs root on the top-level subvolume, a Russian locale and keymap, and GRUB parameters aimed at the source machine's graphics hardware. Expect to edit it for different hardware.
- **Embedded prebuilt binary.** `dotfiles/sway/ferrite` is shipped as a base64 payload. Its source is not in this repository, so you are trusting the author's build.
- **Network and AUR access.** `pacstrap`, `yay`, and `python-pywal` download code during the install. The piped invocation also downloads the script from `raw.githubusercontent.com`.
- **Excluded applications are intentional.** Container runtimes, overlay networks, local LLM runtimes, proxy stacks, browsers, IDEs, messengers, and VM/torrent toolchains are not installed. Add them after the base system is up.
- **No tests, no CI, and no tagged releases.** The repository is a personal snapshot of one machine as of 2026-10-13. Package and installer changes can break it without notice.
- **Btrfs snapshots are not configured.** The root lives on the top-level subvolume, which makes snapshot-and-rollback workflows awkward. The embedded README explains how to switch to `@`/`@home` subvolumes if you want them.

## 🧯 Troubleshooting

| Symptom | Cause | Fix |
| :-- | :-- | :-- |
| `stage 1 runs from the archiso live environment only` | You are not booted from the Arch ISO. | Boot the ISO and run Stage 1 there. |
| `no network` | The live environment has no connection. | Join Wi-Fi with `iwctl station wlan0 connect <SSID>`, then retry. |
| `stage 2 runs inside 'arch-chroot /mnt'` | You ran Stage 2 on the live ISO. | Run `arch-chroot /mnt /root/bootstrap.sh 2`. |
| `Text file busy` during Stage 4 | sway is running and `ferrite` is executing from the target path. | Log out of sway, switch to a TTY, and run `./bootstrap.sh 4` again. |
| No Wi-Fi after the first reboot | NetworkManager is not installed by design. | Use `iwctl`; the stack is `systemd-networkd` + `iwd` + `systemd-resolved`. |
| GPU artifacts or flicker | The GRUB command line carries workarounds for the source machine's iGPU. | Review `GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub` and remove parameters that do not apply. |
| Wallpaper picker shows an empty list | The wallpaper directory does not exist or contains no images. | Create `~/Изображения/Wallpapers` and copy images into it. |
| `wal: command not found` | Stage 3 has not run, or `python-pywal` failed to install. | Re-run `./bootstrap.sh 3` and check the AUR build output. |

## 📄 License

No LICENSE file is present in this repository. The script, the embedded configuration, and the dotfiles are the author's personal work; no license is granted for reuse or redistribution unless the author states otherwise. If you want to reuse a substantial part of it, ask the author first.
