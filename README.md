# ft_linux — Custom Linux From Scratch (LFS / BLFS)

A custom `x86_64` Linux distribution built from source following **Linux From Scratch (LFS)** and **Beyond Linux From Scratch (BLFS)**. Powered by a monolithic **`7.1.8-cpapot`** kernel, **SysVinit**, a full **Xorg + i3** tiling window manager environment, **PulseAudio**, and **Nix** for declarative user-space applications.

![Neofetch & System Specs](assets/neofetch.png)

---

## System Specifications

| Component | Details |
| :--- | :--- |
| **Distribution** | `ft_linux` (LFS / BLFS custom build) |
| **Architecture & Host** | `x86_64` — Oracle VirtualBox (`4 vCPUs`, `4 GiB RAM`, `20 GiB Disk`) |
| **Kernel** | `Linux 7.1.8-cpapot` (monolithic build — all required drivers compiled built-in) |
| **Bootloader** | `GRUB 2.12` (`BOOT_IMAGE=/vmlinuz-7.1.8-cpapot root=/dev/sda3 ro video=1920x1080`) |
| **Init & Device Manager** | `SysVinit 3.14` (`PID 1`) + `lfs-bootscripts` + `eudev 3.2.11` + `sysklogd 2.7.2` |
| **Core Toolchain** | `GCC 16.2.0`, `Glibc 2.44`, `Binutils 2.47`, `Python 3.14.7`, `OpenSSL 4.0.1` |
| **Display Server** | `Xorg Server 21.1.13` + `D-Bus 1.16.2` (`1920x1080` resolution) |
| **Window Manager & UI** | `i3 4.25`, `Polybar`, `Picom` (compositor), `Rofi`, `Terminator`, `feh` |
| **Theming** | `Arc-Dark` (GTK3) + `breeze-dark` icons |
| **Shell & Monitoring** | `Zsh 5.9.2` (Oh My Zsh), `Bash 5.3`, `Vim 9.2`, `gotop`, `htop`, `neofetch` |
| **Audio Stack** | `PulseAudio`, `pavucontrol`, `Cava`, `Cavasik` |
| **User-Space Packages** | `Nix` (`753` packages in user profile — `Firefox`, `Spotify`, etc.) |

---

## Visual Tour

### Clean Desktop & Status Bar (`i3` + `Polybar` + `feh`)
Minimal tiling workspace with custom wallpaper rendering and a top `Polybar` displaying active workspaces, PulseAudio volume status, and system clock.

![Clean Desktop](assets/desktop.png)

### Multitasking, Compositing & Audio (`Picom` + `gotop` + `Spotify`)
Side-by-side tiled layout demonstrating `Picom` window transparency, real-time resource monitoring via `gotop` (~280 MiB idle RAM footprint), and hardware-accelerated audio playback through `PulseAudio`.

![Workflow & Audio](assets/workflow.png)

### Application Launcher (`Rofi`) & Web Browsing (`Firefox`)
Keyboard-driven workflow powered by `Rofi` (`drun`) and full network/TLS stack validation with `Firefox` running across multiple `i3` workspaces.

| Application Launcher (`Rofi`) | Web Browser (`Firefox`) |
| :---: | :---: |
| ![Rofi Launcher](assets/rofi.png) | ![Firefox](assets/firefox.png) |

---

## Partition Table & Filesystems (`/etc/fstab`)

```text
/dev/sda (20 GiB)
├── /dev/sda1   500 MiB   ext4   /boot       (GRUB 2.12 + vmlinuz-7.1.8-cpapot)
├── /dev/sda2   2.0 GiB   swap   [SWAP]
└── /dev/sda3  17.5 GiB   ext4   /           (Root filesystem + /sources)
```

Kernel virtual filesystems mounted at boot: `proc`, `sysfs`, `devpts`, `devtmpfs`, `tmpfs` (`/run`, `/dev/shm`), and `cgroup2`.

---

## Boot Pipeline

1. **GRUB 2.12** loads `/boot/vmlinuz-7.1.8-cpapot` directly with a `1920x1080` framebuffer.
2. **SysVinit (`PID 1`)** runs `/etc/inittab` and `lfs-bootscripts` to mount filesystems, populate `/dev` via `eudev`, initialize networking, and start `sysklogd`.
3. **X11 Session** starts via `startx` (`exec dbus-launch --exit-with-session i3` in `~/.xinitrc`), spawning `Polybar`, `Picom`, `feh`, and `PulseAudio`.

---

## Repository Structure

```text
ft_linux/
├── README.md
├── assets/
│   ├── desktop.png          # Clean i3 + Polybar desktop
│   ├── neofetch.png         # Terminal running Neofetch & system specs
│   ├── workflow.png         # Tiled layout with gotop, Picom, and Spotify
│   ├── rofi.png             # Rofi application launcher
│   └── firefox.png          # Firefox running on workspace 2
├── boot/
│   ├── grub.cfg             # GRUB 2.12 configuration
│   └── fstab                # Filesystem mount table
├── configs/
│   ├── xinitrc              # Xorg + D-Bus + i3 startup script
│   ├── zshrc                # Zsh + Oh My Zsh configuration
│   ├── i3/                  # i3 keybindings, gaps, and workspace rules
│   ├── polybar/             # Status bar modules and styling
│   ├── picom/               # Compositor transparency and shadows
│   ├── rofi/                # Application launcher theme
│   └── terminator/          # Terminal emulator configuration
└── sysinfo/
    ├── uname.txt            # Kernel build signature
    ├── lsblk.txt            # Block device layout
    └── packages.txt         # Full list of compiled source tarballs (/sources)
```

---

## Engineering Highlights

- **Monolithic Zero-Module Kernel:** Compiled `Linux 7.1.8-cpapot` with all VirtualBox storage, `ext4`, input, framebuffer, network, and audio drivers built directly into `vmlinuz` (`lsmod` intentionally empty), removing the need for an `initramfs`.
- **Source-Built Graphical Stack (BLFS):** Manually resolved and compiled the entire X11 dependency chain (`xorgproto`, `libxcb`, `libdrm`, `fontconfig`, `freetype`, `cairo`, `pango`, `Xorg Server 21.1.13`) before building `i3` and desktop utilities.
- **Pure Base + Declarative User-Space (Nix):** Kept the core OS strictly compiled from source while integrating `Nix` in user-space to install heavy binary applications (`Firefox`, `Spotify`) cleanly without polluting `/usr` or `/lib`.