# Caelestia Clipboard

**English** | [Português (BR)](README.pt-BR.md)

![Quickshell](https://img.shields.io/badge/Quickshell-QML-d8c2ab?style=flat&logo=qt&logoColor=white&labelColor=4f4a47)
![Backend](https://img.shields.io/badge/Backend-cliphist%20%2B%20wl--clipboard-8fa382?style=flat&labelColor=4f4a47)
![Wayland](https://img.shields.io/badge/Wayland-Hyprland-9e8f81?style=flat&logo=wayland&logoColor=white&labelColor=4f4a47)
![UI](https://img.shields.io/badge/UI-Material%203%20Expressive-635b59?style=flat&labelColor=4f4a47)

Native QML clipboard history drawer designed for **Caelestia Shell** (Quickshell + Hyprland), powered by `cliphist`. Automatically syncs with your dynamic Caelestia palette, follows Material 3 Expressive principles, and adapts its language (`EN` / `PT-BR`) to your system locale.

## Preview

<img width="1252" height="969" alt="caelestia-clipboard-03" src="https://github.com/user-attachments/assets/99abec03-14d5-4404-a495-0cf06f08db99" /> <img width="1251" height="969" alt="caelestia-clipboard-04" src="https://github.com/user-attachments/assets/25f84cee-af04-4609-b7bb-7533a8fb4a21" /> <img width="1254" height="970" alt="caelestia-clipboard-05" src="https://github.com/user-attachments/assets/8ce006f7-2c83-477c-aa3a-b82d25cf7969" />

## Features

- **100% Native Look & Feel:** Uses Caelestia `BlobGroup` concave borders, elastic deformation, `SearchBar`, ripple effects, and real-time Material You dynamic palette.
- **Smart Image Preview:** Renders async thumbnails in the list and smoothly expands a large preview card above the list only when an image entry is highlighted.
- **Auto-Paste Toggle:** One-click pill toggle in the bottom bar to automatically paste (`Ctrl+V` / `Ctrl+Shift+V` for terminals) right after selecting an entry.
- **Configurable History Limit:** Built-in history cap slider (`25` to `250`, or unlimited `∞`) that automatically prunes older entries.
- **Rich Entry Types:** Automatically detects images (with ID, resolution, and file size), URLs, hex colors (with live color swatch), and plain text.
- **Automatic Localization:** Detects your system locale (`EN` / `PT-BR`) automatically.
- **Non-Destructive Overlay:** Installs into `~/.config/quickshell/caelestia` using symlinks to `/etc/xdg/quickshell/caelestia`, keeping system updates safe.

## Requirements

- [caelestia-shell](https://github.com/caelestia-dots/shell)
- `cliphist` (with `wl-paste --type text --watch cliphist store` and `wl-paste --type image --watch cliphist store` running in your Hyprland autostart)
- `wl-clipboard` (`wl-copy`, `wl-paste`)
- `python3`

## Installation

### Quick Install (One-Liner)

Installs the QML overlay into `~/.config/quickshell/caelestia/`, checks dependencies, and configures `SUPER + V` if free (without leaving a cloned repository on disk):

```bash
git clone --depth 1 https://github.com/brayanluc/caelestia-clipboard.git /tmp/caelestia-clipboard && /tmp/caelestia-clipboard/install.sh && rm -rf /tmp/caelestia-clipboard
```

Restart Quickshell to apply:

```bash
pkill -x qs; caelestia shell -d
```

### Arch / CachyOS Prebuilt Package

Download the latest `.pkg.tar.zst` from [Releases](https://github.com/brayanluc/caelestia-clipboard/releases) and install it with `pacman`:

```bash
sudo pacman -U caelestia-clipboard-git-*.pkg.tar.zst
```

### Arch / CachyOS Build from Source (`makepkg`)

Install as a `pacman`-managed package with a `systemd --user` setup service and a `pacman` hook that keeps the overlay intact across `caelestia-shell` updates:

```bash
git clone --depth 1 https://github.com/brayanluc/caelestia-clipboard.git /tmp/caelestia-clipboard
cd /tmp/caelestia-clipboard/aur
makepkg -si
rm -rf /tmp/caelestia-clipboard
```

> **Note:** `aur/PKGBUILD` is ready to publish as `caelestia-clipboard-git` once AUR new account registration reopens.

## Keybind Setup (Hyprland)

Trigger the drawer via Caelestia IPC:

```bash
caelestia shell drawers toggle clipboard
```

Example for `~/.config/caelestia/hypr-user.lua` (if `SUPER + V` is already in use, prepend `pcall(hl.unbind, "SUPER + V")`):

```lua
hl.bind("SUPER + V", hl.dsp.exec_cmd("caelestia shell drawers toggle clipboard"))
```

## Controls Inside the Drawer

- `Up` / `Down` / `Tab` / `Ctrl+J` / `Ctrl+K`: Navigate entries
- `Enter` or Click: Copy selected entry (and auto-paste if toggled on)
- `Delete` or `Ctrl+D`: Delete selected entry from history
- `Esc` or Click Outside: Close drawer

## Uninstall

If installed via the quick install script:

```bash
git clone --depth 1 https://github.com/brayanluc/caelestia-clipboard.git /tmp/caelestia-clipboard && /tmp/caelestia-clipboard/uninstall.sh && rm -rf /tmp/caelestia-clipboard
pkill -x qs; caelestia shell -d
```

If installed via `pacman` / `makepkg`:

```bash
sudo pacman -Rns caelestia-clipboard-git
rm -rf ~/.config/quickshell/caelestia
pkill -x qs; caelestia shell -d
```
