<div align="center">

<img src="packaging/icon.png" width="128" height="128" alt="BrowDeck logo" />

# BrowDeck

**A gamepad-first file browser for Linux, built for Steam gamemode / gamescope.**

[![Latest Release](https://img.shields.io/github/v/release/krakerz/BrowDeck?style=for-the-badge&logo=github&label=Release&color=7EC8E3)](https://github.com/krakerz/BrowDeck/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/krakerz/BrowDeck/total?style=for-the-badge&label=Downloads&color=4A5A6A)](https://github.com/krakerz/BrowDeck/releases)
[![Platform](https://img.shields.io/badge/Linux-x86__64-3DDC84?style=for-the-badge&logo=linux&logoColor=white)](https://github.com/krakerz/BrowDeck/releases/latest)
[![License](https://img.shields.io/github/license/krakerz/BrowDeck?style=for-the-badge&color=5C7CFA)](LICENSE)

[Installation](#installation) • [Features](#features) • [Dependencies](#dependencies) • [Building](#building-from-source) • [Usage](#usage) • [FAQ](#faq)

</div>

## Description

Every action — navigate, select, copy/cut/delete, extract, change
permissions — is reachable from a controller alone, no nested right-click
menus. Windowed at 1280x800 (Steam Deck LCD's native resolution) by
default; borderless fullscreen is available via `config.toml`.

> [!NOTE]
> Mouse and keyboard also work throughout, and optional [IProLaunch](https://github.com/krakerz/IProLaunch) integration is enabled automatically when `iprolaunch` is installed.

![BrowDeck screenshot](docs/screenshot.png)

## Features

- Full gamepad navigation — d-pad/stick movement stays confined to
  whichever pane (sidebar, file list, actions/preview, toolbar) is
  focused; LB/RB switches between panes
- Copy, cut, delete (to trash), extract (`.zip`/`.tar`/`.tar.gz`/`.tgz`,
  plus `.rar` if `unrar` or `7z` is installed), rename/new folder, and
  change permissions (single file or a whole multi-selection), all from
  a button-driven actions panel
- Cancel running copy, move, extract, compress, and update-download jobs;
  a cancelled job leaves no half-written files behind
- Pasting never overwrites: a same-named item is saved as "name (2)"
- "Open with" from the Actions row: pick which installed app opens a file
  (default app listed first; Flatpak apps included, terminal-only apps
  left out)
- On a Steam Deck, pressing A on a name or password field, or focusing
  the search bar, opens Steam's on-screen keyboard automatically, and the
  text being typed is shown at the top of the screen, with a cursor, so
  the keyboard doesn't hide it
- Multi-select for batch operations
- Sidebar: XDG places, real block-device mounts with USB/microSD
  detection, pinned folders, a trash view with restore/empty, a
  selection info card (owner/group/size/permissions/link target), and
  Eject for USB drives and SD cards (unmounts, then powers the drive off
  where supported)
- Pin any folder to the sidebar; unpin from the Actions strip or the
  sidebar itself
- Sort the file list by name, size, or modified date, ascending or
  descending
- Mimetype-aware file icons (archives, images, audio, video, PDFs, code,
  fonts, …)
- Image thumbnails in the file list, following the icon-size zoom
- Quick preview pane for images and text files
- Show/hide hidden files toggle (hidden by default)
- In-folder search, with an optional recursive (subfolder) mode
- Material Design icons; LT/RT adjusts the scale of the sidebar and main
  pane specifically
- CJK (Japanese/Chinese/Korean) filename rendering
- R3 opens a Menu (Quit, with a confirmation step; Check for Update; and
  IProLaunch, when installed, which opens its window at BrowDeck's size)
- Check for Update looks up the latest published GitHub release and, if
  it's newer, downloads and installs it in place (prompts a restart)
- Optional IProLaunch integration — an "Add to IProLaunch" action for
  `.exe`/`.bat` files when IProLaunch is installed

## Dependencies

### Runtime

- Linux display server (X11, Wayland, or gamescope / Xwayland) and OpenGL
  graphics drivers (required by `eframe`/`egui`)
- `libudev` shared library (required by `gilrs` for gamepad support)
- Optional external tools:
  - `udisksctl` (`udisks2`) — mounting, unmounting, and ejecting drives
  - `fc-match` (Fontconfig) — CJK font lookup
  - `unrar` or `7z`/`7za` — `.rar` archive extraction
  - `steam` — automatic on-screen keyboard on Steam Deck
  - [IProLaunch](https://github.com/krakerz/IProLaunch) — `.exe`/`.bat`
    registration and launching

### Build

- Rust toolchain ≥ 1.85 (2024 edition)
- `pkg-config` and `libudev` development headers (required by `gilrs` /
  `libudev-sys`):
  - Debian / Ubuntu:
    ```sh
    sudo apt-get update && sudo apt-get install -y libudev-dev
    ```
  - Other Linux distributions: install your distribution's `pkg-config`
    and `libudev` development packages

## Installation

Download the latest `BrowDeck-<version>-x86_64.tar.gz` archive from the
[Releases page](https://github.com/krakerz/BrowDeck/releases), extract
it, and run `./install.sh` (see the bundled `INSTALL.txt`):

- Installs the `browdeck` binary to `~/.local/bin/browdeck`
- Installs the desktop entry and icon under `~/.local/share/`
- Copies the example configuration to
  `~/.config/browdeck/config.example.toml` without overwriting an
  existing `config.toml`

To add BrowDeck to Steam Game Mode, add `~/.local/bin/browdeck` as a
Non-Steam Game.

To remove everything `install.sh` installed, run `./uninstall.sh` from
the extracted archive (your `~/.config/browdeck/` directory is left in
place).

Or build from source (below).

## Building from source

Install the build dependencies above, then clone and build:

```sh
git clone https://github.com/krakerz/BrowDeck.git
cd BrowDeck
cargo build --release
./target/release/browdeck
```

## Usage

Launch the file browser:

```sh
browdeck
```

Command-line options:

```sh
browdeck --help      # print help and exit
browdeck --version   # print the installed version and exit
```

### Controls

Navigate with the d-pad or left stick; the right stick moves the
selection (or scrolls, in Preview) faster. Gamepad button reference:

| Button    | Action                                                       |
|-----------|--------------------------------------------------------------|
| A         | Activate (open/select focused item)                          |
| B         | Back — close a menu, or go up a directory                    |
| X         | Actions — select the focused item and open the actions panel |
| Y (tap)   | Refresh the active pane                                      |
| Y (hold)  | Search                                                       |
| L3        | Toggle multi-select                                          |
| R3        | Menu (Check for Update, IProLaunch, Quit)                    |
| Start     | Open the selected item                                       |
| Select    | Toggle preview pane width                                    |
| LB / RB   | Switch pane (Sidebar / main list / Preview / Toolbar)        |
| LT / RT   | Icon scale down / up                                         |

Everything is also reachable with a mouse and keyboard.

To eject a USB drive or SD card, right-click it in the sidebar's Mounts
list, or press X on it with a gamepad and choose Eject. To cancel a
running copy, move, extract, compress, or update download, open the Menu
(R3) or Actions (X) and press Down to reach Cancel.

### Configuration

BrowDeck writes `$XDG_CONFIG_HOME/browdeck/config.toml` (falling back to
`~/.config/browdeck/config.toml`) itself on first run, with defaults
already set. Every key is optional (see `config/config.example.toml`):

- `fullscreen = false` — launch in borderless fullscreen at the display's
  native resolution instead of windowed
- `show_header = true` — show the thin title header above the toolbar to
  keep toolbar icons clear of Steam/gamescope's performance overlay
- `width = 1280`, `height = 800` — window size when `fullscreen = false`

## FAQ

**Why windowed by default, not fullscreen?**
Confirmed the reliable combination under gamescope's nested Xwayland on
real Steam Deck hardware. Set `fullscreen = true` in `config.toml` for
borderless fullscreen instead.

**Does it work without a gamepad?**
Yes — mouse and keyboard work throughout, and the status bar's button
legend always shows as a reference for the equivalents.

**Does it follow symlinks?**
Directory listings and navigation follow symlinks; recursive search
doesn't descend into symlinked directories, to avoid loops.

**Does it support `.rar`, or password-protected archives?**
`.rar` extraction works if `unrar` or `7z`/`7za` is installed (BrowDeck
shells out to it — RAR isn't a format it reads on its own, and the
official library isn't something to bundle into a GPL project); the
Extract button greys out with a tooltip if neither is found. Compressing
*to* `.rar` isn't supported at all. A password-protected `.zip` or
`.rar` prompts for the password right in the Actions strip (with a
Cancel) instead of just failing. `.tar`/`.tar.gz` have no
password-protection concept at all — nothing to unlock there.

**How does Check for Update work?**
Manual only — nothing is checked automatically. R3 → Menu → Check for
Update looks up the latest *published* GitHub release (drafts aren't
visible to it) and compares it against the running version. If it's
newer, a row offers to download and install it: BrowDeck replaces its own
installed binary in place and asks you to restart to finish.

**How does the IProLaunch integration work?**
At startup, BrowDeck checks `~/.config/iprolaunch/bin-path` for the
[IProLaunch](https://github.com/krakerz/IProLaunch) CLI binary. If found,
selecting an `.exe`/`.bat` file and opening the actions panel shows an
"Add to IProLaunch" button; already-registered files show a disabled
checkmark instead.

---

### Notes

Built and maintained with the help of AI.
