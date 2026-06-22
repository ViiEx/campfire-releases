# Campfire — Desktop

Official installers and auto-update feed for the **Campfire** desktop app —
*a place to hang out, not just talk.*

Campfire desktop is a native wrapper around the Campfire web app
([campfire.gr](https://campfire.gr)) that adds a system tray, background
running, voice/video device access, and automatic background updates.

> This repository hosts only the built installers and update metadata. The
> app's source code lives in a separate private repository.

## Download

Get the latest installer for your platform from the
**[latest release »](../../releases/latest)**

| Platform | Download |
| --- | --- |
| **Windows** | the `.exe` installer |
| **macOS** (Apple Silicon) | the `.dmg` |
| **Linux** | the `.AppImage` (portable, self-updating) or `.deb` (Debian/Ubuntu) |

## First launch

These builds aren't code-signed yet, so your OS may warn the first time you
open the app:

- **Windows** — SmartScreen may show "Windows protected your PC." Click
  **More info → Run anyway**.
- **macOS** — Gatekeeper may say the app "can't be opened." Right-click the app
  → **Open**, then confirm. (Or clear the quarantine flag:
  `xattr -dr com.apple.quarantine /Applications/Campfire.app`.)
- **Linux (AppImage)** — make it executable first, then run it.

## Install on Linux

AppImage — no installation needed:

```bash
chmod +x Campfire-*.AppImage
./Campfire-*.AppImage
```

Debian / Ubuntu:

```bash
sudo apt install ./campfire_*_amd64.deb
# or: sudo dpkg -i campfire_*_amd64.deb
```

## Auto-update

Campfire checks for updates on launch and periodically in the background. When a
newer version is published here, it downloads automatically and prompts you to
restart to apply it.

- **Windows** and **Linux AppImage** — updates apply automatically.
- **macOS** — silent auto-update will arrive once builds are signed + notarized;
  until then, re-download the latest `.dmg`.
- **Linux `.deb`** — update by re-downloading the latest `.deb`.

## Releases

Installers are built and published automatically by CI for each tagged release.
Browse the [releases page](../../releases) for version history.