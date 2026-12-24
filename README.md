# Orbit

A fast file search and app launcher for Windows and Linux.
Tap Ctrl twice, type, press Enter.

**[Download the latest version](https://github.com/j-f-carrillo/orbit-releases/releases/latest)**

Orbit is free to use; see [LICENSE.txt](LICENSE.txt). It is an early version, so
expect rough edges.

## Where is the source code?

I plan to make Orbit open source, but the code is not public yet. This page has
the downloads only.

I am not a Rust application developer by trade. The code I normally write is for
private, internal company utilities, and I am building Orbit with Claude. AI is
fantastic, but I don't feel I know enough about this project yet to be sure I
wouldn't accidentally leak something or take on unnecessary risk by publishing
the code. For an app that I may be the only one using, that doesn't seem worth it
right now.

If there is interest, I will make the code public eventually. If you would like
to see that, please [open an issue](https://github.com/j-f-carrillo/orbit-releases/issues)
and tell me.

## Install

**Windows:** download `orbit-…-windows-x64.zip` and unzip it somewhere permanent,
for example `%LOCALAPPDATA%\Orbit`. Open a terminal in that folder and run:

```
.\orbit autostart on
.\orbit start
```

Administrator rights are not needed. The programs are not signed, so Windows may
warn about an unknown publisher the first time.

**Arch / Omarchy:** download the `.pkg.tar.zst` file, then:

```
sudo pacman -U orbit-search-*.pkg.tar.zst
orbit autostart on && orbit start
```

**Other Linux:** unpack `orbit-…-linux-x64.tar.gz` somewhere permanent and run
`./orbit autostart on && ./orbit start` in that folder.

**Double Ctrl on Linux** is set up per desktop. On Hyprland (Lua config), copy
`orbit.lua` to `~/.config/hypr/`, replace `ORBIT_BIN` in it with the full path of
`orbit`, and add `require("hypr.orbit")` to `hyprland.lua`. The file is in
`integrations/hyprland`, or in `/usr/share/orbit/hyprland` with the Arch package.
On other desktops, bind any key to `orbit toggle`.

`SHA256SUMS` lists the checksum of each download.

## Keys

| Key | Action |
|---|---|
| Ctrl, Ctrl | Open or close |
| Enter, Ctrl+1…9 | Open the selected result, or that row |
| Ctrl+Enter | Show it in the file manager |
| Right, Ctrl+O | More actions |
| Ctrl+C | Copy its path |
| Ctrl+E | Wide view with size and date |
| Backspace in an empty box | Leave folder search |

On Linux only double Ctrl opens Orbit. On Windows, clicking blank space in an
Explorer folder also shows a small search box for that folder in the corner. It
takes no keys until you click it, and goes away when you do anything else. Turn
this on or off, also for Nemo, under Settings, Integration.

The tray icon opens Orbit when clicked. Its menu pauses indexing, rescans, opens
the settings, controls starting at login, and quits. `tray = false` in
`config.toml` hides it.

## Settings

Open them from the tray icon, the app launcher or with `orbit settings`. Changes
are saved to `config.toml`, which you can also edit by hand; comments are kept.

## Searching

`bud rep` matches both words in any order; a word may also match a parent
folder. `*.xlsx` and `?` are wildcards, `"two words"` is a phrase, and
`docs/report` matches paths. Small typos are forgiven. Filters:

`ext:jpg` · `type:pdf` · `type:folder` · `type:image` (video, audio, doc, code…) ·
`folder:documents` · `size:>100mb` · `modified:today` · `modified:7d`

## Configuration

`orbit config` prints where `config.toml` is. It explains every setting,
including shortcuts. Changes apply within seconds.

To search only some folders, give them a keyword under Settings, Folders: with the
keyword `work`, typing `work invoice` looks only in those folders.

`orbit index add /mnt/nas/Projects` includes a network share, or one folder on it; `orbit index exclude PATH`
skips a folder. `orbit --help` lists the rest. Most commands accept `--json`.

## Plugins

A plugin can be written in any language; see [plugins](docs/plugins.md). A small
calculator is included as an example.

## Known limits

- **Windows:** double Ctrl does not work while a program running as administrator
  is focused. Store apps are not listed yet.
- **Linux:** made for Hyprland, Sway and KDE. GNOME and X11 are untested.
