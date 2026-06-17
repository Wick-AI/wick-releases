# Wick for macOS — Releases

This repository hosts the **signed, notarized DMG releases** and **Sparkle appcast** for the [Wick](https://heywick.ai) macOS app.

## Download

**[⬇ Download Wick for Mac (latest)](https://github.com/Wick-AI/wick-releases/releases/latest/download/Wick.dmg)**

> macOS 14 Sonoma or later required. DMG is Developer ID-signed and notarized by Apple — Gatekeeper will clear it on first launch.

Stable, always-current download URL (suitable for the heywick.ai Download button and documentation links):

```
https://github.com/Wick-AI/wick-releases/releases/latest/download/Wick.dmg
```

## Auto-updates (Sparkle)

Once installed, Wick checks for updates automatically via the Sparkle appcast served at:

```
https://www.heywick.ai/appcast.xml
```

Each release in this repository corresponds to a Sparkle update. The appcast enclosure URLs point here so Sparkle can download the DMG without authentication.

## What's in this repo

| Asset | Description |
|-------|-------------|
| `Wick.dmg` | Developer ID-signed, notarized, and stapled disk image — exactly what Gatekeeper expects |
| Sparkle signatures | EdDSA-signed inside `appcast.xml`; the private key never leaves BC's keychain |

## Source

Source code lives in the private [Wick-AI/wick](https://github.com/Wick-AI/wick) repository. This repo contains **no source code** — only distributable release artifacts.

Visit [heywick.ai](https://heywick.ai) to learn more.
