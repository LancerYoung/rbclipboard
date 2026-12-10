<div align="center">

<img src="docs/assets/icon.png" width="88" alt="Clipboard RS">

# Clipboard RS

**A clipboard manager for Windows · written in pure Rust · everything stays local**

Everything you copied, one keystroke away.

[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-4F8CFF?style=flat-square)](#requirements)
[![Version](https://img.shields.io/badge/version-0.1.0-8B5CF6?style=flat-square)](#download)
[![Size](https://img.shields.io/badge/size-17.6%20MB-22c55e?style=flat-square)](#download)
[![License](https://img.shields.io/badge/license-Freeware%20%C2%B7%20Closed%20source-94a3b8?style=flat-square)](LICENSE)

[**⬇ Download installer**](https://github.com/LancerYoung/rbclipboard/releases/latest/download/ClipboardRS-Setup.exe) · [All releases](https://github.com/LancerYoung/rbclipboard/releases) · [Landing page](https://lanceryoung.github.io/rbclipboard/) · [FAQ](#faq)

<sub>**English** · [简体中文](README.zh-CN.md)</sub>

</div>

---

<div align="center">
<img src="docs/assets/shot-overlay.png" width="820" alt="Bottom search sheet: a full-width rail of cards">
<br>
<sub>Press <code>Ctrl+Shift+V</code> and a rail of cards slides up from the bottom edge</sub>
</div>

---

## Why it exists

Windows' built-in `Win+V` keeps a short list of plain text, drops images and files entirely, and search is mostly hopeless.

Clipboard RS does something else: it quietly keeps everything you copy, then hands it back from the bottom of the screen. Arrow keys to walk the cards, Enter to paste. No window switching, no scrolling back through three hours of chat to find that one command.

## Download

| | |
|---|---|
| **Installer** | [ClipboardRS-Setup.exe](https://github.com/LancerYoung/rbclipboard/releases/latest/download/ClipboardRS-Setup.exe) · 17.6 MB |
| **Requirements** | Windows 10 / 11, 64-bit (x86_64) |
| **Permissions** | No admin rights, no system settings touched |
| **Default location** | `%LOCALAPPDATA%\Programs\Clipboard RS` (changeable at install time) |

### Install

1. Download `ClipboardRS-Setup.exe`
2. Run it — click **Change folder…** if you want another location
3. Desktop and Start menu shortcuts are created, and an uninstall entry is registered in *Apps & features*

You can also pass the directory on the command line (forward slashes are normalized to backslashes):

```bat
ClipboardRS-Setup.exe --dir D:/Apps/ClipboardRS
```

<div align="center">
<img src="docs/assets/shot-installer.png" width="380" alt="Installer: shows the target folder and offers to change it">
</div>

### Uninstall

Use *Settings → Apps → Installed apps*, or run the installer again. Uninstall reads `InstallLocation` back from the registry, so no orphan folders are left behind. History lives in `%LOCALAPPDATA%\clipboard-rs` — delete that folder for a full wipe.

## Features

- **Seven formats, all kept** — text / URL / color / image / files / HTML / RTF. When one copy carries several flavors, all of them are stored; the card shows the primary one
- **Bottom search sheet** — full display width, flush against the bottom edge, 150 ms ease-out; acrylic blur on Windows 11, automatic fallback to translucency on older builds
- **SQLite + FTS5 full-text search** — type and it filters, with body text and source app indexed; BLAKE3 content hashing dedupes identical copies
- **Paste that adapts** — one record is written as files, bitmap, PNG and plain text at once, and the target picks what it can take (see below)
- **Any key combination** — `Ctrl+Shift+V` by default, but not a handful of presets: hit *Record* and press whatever you like; conflicts and invalid combos are rejected on the spot, reset to default anytime
- **Chinese / English UI** — switch in Settings; main window and sheet update immediately
- **Boss key** — `Ctrl+Shift+C` opens Settings directly by default
- **Install where you want** — pick a folder in the wizard, no leftovers on uninstall
- **No cloud, no account** — no sign-in, no sync, no telemetry; database and images stay on your disk
- **Auto-clean, favorites kept** — 180-day retention by default; tagged or starred entries are never pruned
- **Single instance** — launching again just brings the existing window forward

## Whatever the input field is, it lands

Paste failures are rarely a broken clipboard — usually the target only accepts one format. Clipboard RS writes several formats at once and lets the target pick the one it can take:

| Target | Actually receives |
|---|---|
| Explorer / desktop | `CF_HDROP` files, dropped straight in |
| Notepad / input fields | `CF_UNICODETEXT` full path |
| Word / chat apps | `CF_DIB` + `PNG` bitmap |
| Browser address bar | plain text |

Every file is checked before writing:

- Takes files → gets the files
- Text only → gets the full path
- **Source file deleted** → a notice at the bottom of the sheet, not a silent empty paste
- Some files missing → the rest are still pasted, and you're told how many were gone
- Paste didn't land → the sheet stays open and says why

## Shortcuts

| Action | Keys |
|---|---|
| Show / hide the sheet | `Ctrl` + `Shift` + `V` (customizable) |
| Open settings | `Ctrl` + `Shift` + `C` (customizable) |
| Move between cards | `←` `→` |
| Paste item 1–9 directly | `Ctrl` + `1` … `9` |
| Copy selection to clipboard | `Enter` |
| Dismiss the sheet | `Esc` |

The sheet hides itself when it loses focus, keeps the selection scrolled into view, and turns a vertical wheel into horizontal scrolling along the rail.

<div align="center">
<img src="docs/assets/shot-settings-en.png" width="820" alt="Settings: language, theme, light/dark mode, overlay height and boss key recording">
<br>
<sub>Settings · Appearance and boss key (record any combination; conflicts rejected)</sub>
</div>

## Where your data lives

```
%LOCALAPPDATA%\clipboard-rs\
├─ clipboard.db   SQLite database (WAL mode, FTS5 index)
├─ blobs\         original images, bucketed by month
└─ thumbs\        thumbnails (reserved)
```

The app makes no network requests. Works offline; uninstall to clear it.

## FAQ

<details>
<summary><b>Does it work on Windows 10?</b></summary>

Yes. Windows 11 22H2 and later get system acrylic (`DWMWA_SYSTEMBACKDROP_TYPE`); Windows 10 falls back to a translucent background. Features are identical on both.
</details>

<details>
<summary><b>Why does pasting do nothing in some apps?</b></summary>

Check whether the sheet closed by itself. If it did, the paste went through; if it's still open, it failed and the reason is shown at the bottom of the sheet. Most inputs accept the multi-format write — a few terminal emulators only accept their own paste gesture.
</details>

<details>
<summary><b>Will it conflict with my existing clipboard tool?</b></summary>

Running several clipboard managers at once tends to make them fight over writes. Keep only one resident.
</details>

<details>
<summary><b>Is it open source?</b></summary>

No. This repository publishes compiled installers only, no source code. The installer is free for personal and commercial work, but may not be reverse-engineered, rebranded or resold — see [LICENSE](LICENSE).
</details>

## Support the author

<div align="center">
<img src="docs/assets/qr.png" width="200" alt="WeChat donation QR code">
<br>
<sub>Free, ad-free, offline. If it saves you a few minutes a day, you're welcome to buy the author a coffee.</sub>
</div>

---

<div align="center">
<sub>© 2026 Clipboard RS · Closed-source distribution, installers only · No user data collected</sub>
</div>
