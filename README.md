# Prompt Toolbox — downloads

A small always-on-top window that holds your reusable prompts. Think of it as an
editable clipboard box: keep the prompts you retype constantly in one place, and
click one to copy it.

Native on Windows, macOS and Linux via [Tauri](https://tauri.app) — it draws its
UI with the webview your system already has, so the download is a couple of
megabytes rather than a bundled browser.

### ⬇ [Get the latest release](../../releases/latest)

Windows gets an installer (`.exe`, or `.msi` for scripted installs); macOS gets a
universal `.dmg` that runs on both Apple Silicon and Intel; Linux gets an
`.AppImage` and a `.deb`.

On Debian or Ubuntu, take the `.deb` — it uses the system WebKit and is about
2 MB. The `.AppImage` runs on any distribution and is about 80 MB, because it
cannot assume an unknown system has a webview and so carries its own. The size
gap is that, and nothing else.

## What it does

- **A frameless floating window** that snaps to any screen corner and stays above
  whatever you are writing in.
- **Click to copy.** One click puts a prompt on the clipboard.
- **Fill-in-the-blanks.** A prompt containing `{{topic}}` asks for the value at
  copy time, so one prompt covers many uses.
- **Folders, tags, search and drag-to-reorder**, for when the collection grows.
- **A global hotkey** to summon and dismiss it, plus a tray icon.
- **A plain JSON file** you can read, hand-edit, back up, or keep in git.

## The builds are not code-signed

Signing certificates cost money and this is a personal project, so Windows
SmartScreen and macOS Gatekeeper will both object. Each release's notes explain
exactly what you will see and what to click. Linux is unaffected.

## Where the source is

This repository holds the downloads only. The source is private for now, so
issues and pull requests here have nowhere to go — if you have found a bug or
want a feature, email me rather than filing it.

## License

MIT.
