<div align="center">

<img src="docs/logo/retrosave-icon-256.png" width="112" alt="Retrosave logo">

# Retrosave

**Cloud saves for your retro consoles.** Starting with the Nintendo DS.

Retrosave syncs your game saves between consoles and keeps a history of every
one, so a lost card or a wrong button never costs you a 100-hour save again.

[![Website](https://img.shields.io/badge/web-retrosave.games-8b5cf6)](https://retrosave.games)
[![Latest DS release](https://img.shields.io/github/v/release/Scaletta/retrosave-ds?include_prereleases&label=DS%20release&color=3b82f6)](https://github.com/Scaletta/retrosave-ds/releases/latest)
[![License: GPL v3](https://img.shields.io/badge/console%20apps-GPLv3-22c55e)](https://github.com/Scaletta/retrosave-ds/blob/main/LICENSE)

[**⬇️ Download for DS**](https://retrosave.games/download) ·
[Website](https://retrosave.games) ·
[Log in or sign up](https://retrosave.games/login) ·
[Link a console](https://retrosave.games/link)

<sub>Free · 50 MB per account · or use your own Google Drive, no sign-up · open source</sub>

</div>

> [!WARNING]
> **Beta.** It works on real hardware, but keep your own copy of saves you
> care about while it's in beta.

## 📸 Right on your DS

Both screens, full touch support, and your games with their own icons.

| <img src="docs/screenshots/wifi.png" width="160" alt="WiFi network list"> | <img src="docs/screenshots/versions.png" width="160" alt="Version history"> | <img src="docs/screenshots/saves.png" width="160" alt="Save list"> | <img src="docs/screenshots/conflict.png" width="160" alt="Conflict choice"> | <img src="docs/screenshots/sign-in.png" width="160" alt="Sign in with a QR code"> |
| :---: | :---: | :---: | :---: | :---: |
| **Online in seconds**<br><sub>Your saved WiFi connects on its own</sub> | **Undo any save**<br><sub>Every sync is a version you can go back to</sub> | **All your games**<br><sub>Every save, its icon and its sync status</sub> | **Never overwritten**<br><sub>Played on two consoles? You pick</sub> | **No passwords**<br><sub>Scan the code with your phone to link</sub> |

## ☁️ Keep your saves where you want

Pick one in the app's settings. You can switch any time.

| Retrosave account | Your own Google Drive |
| --- | --- |
| **Everything in one place** | **Your storage, your rules** |
| ✓ Browse, download and roll back saves right in the browser at [retrosave.games](https://retrosave.games) | ✓ **No Retrosave account.** Nothing to sign up for |
| ✓ See all your linked consoles side by side | ✓ **No 50 MB limit.** Saves use your own Drive space |
| ✓ Free, with 50 MB of storage | ✓ **Straight to your Drive.** Saves never pass through our servers |
| | ✓ Retrosave can only see the files it created, nothing else in your Drive |
| [Sign up free →](https://retrosave.games/login) | [Download and pick Google Drive →](https://retrosave.games/download) |

## 🎮 One account for all your consoles

Each console you link keeps its own saves, all in one place.

| Console | Status | |
| --- | --- | --- |
| **Nintendo DS** | ✅ Available now | DS, DS Lite and DSi. Flashcarts and the DSi's own SD card. |
| **Nintendo 3DS** | 🔜 Coming soon | Same account, same history. Your 3DS saves sit next to your DS saves. |
| **More consoles** | 🛠️ On the way | Retrosave is built for any console that keeps saves on a card. More will follow. |

## 🧭 How it works

1. **Put Retrosave on your SD card.** Copy the Retrosave app to your console's
   SD card and start it like any other homebrew.
2. **Link your console.** Pick "Retrosave account" in the app's settings. Scan
   the QR code with your phone and allow the link.
3. **Sync.** Press A. Your saves go to the cloud, and every other console you
   link gets them too.

Got a code on your console? [Enter it here](https://retrosave.games/link) to
link the console to your account.

## ✨ Features

- 🕓 **Every version kept.** Each sync is a new version. Roll any save back to
  an earlier one, on the console or on the website.
- 🛡️ **No silent overwrites.** Played on two consoles? Retrosave asks which save
  to keep and backs up the other one first.
- 📶 **Over your normal WiFi.** No PC, no cables. Use the console's saved WiFi or
  pick any nearby network and type its password on the touch screen. Retrosave
  remembers up to 3 and connects on its own.
- 🔒 **Your data, your call.** No ads, no tracking. Download any save, or delete
  everything with one click.
- 💻 **Open-source apps.** The console apps are open source under GPL-3.0. Read
  the code, or build it yourself.

## 📦 Repositories

| Repository | What it is |
| --- | --- |
| [**retrosave-ds**](https://github.com/Scaletta/retrosave-ds) ([`ds/`](ds)) | The Nintendo DS / DSi homebrew app. Open source, GPL-3.0. Install guide, controls and build instructions are in its README. |
| [**retrosave.games**](https://retrosave.games) | The website and sync service: accounts, the save browser, console linking. |
| *3DS app* | Coming soon. |

This repository is the starting point for the project. Console apps are linked
here as git submodules; clone with them included:

```sh
git clone --recurse-submodules https://github.com/Scaletta/Retrosave
```

## 📝 Good to know

Free accounts get 50 MB of storage. Accounts that don't log in or sync for a
year are deleted, with their saves. We email you after 6 months and again 14
days before, and logging in or syncing once keeps your account. See the
[terms](https://retrosave.games/terms#limits) and the
[privacy notice](https://retrosave.games/privacy#inactive).
