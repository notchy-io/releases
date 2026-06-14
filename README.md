# Notchy — downloads

**Notchy** is a dynamic-island control panel for your AI coding agents — monitor
Claude Code and Cursor sessions, approve permissions, and reply right from the
macOS notch. Learn more at **https://notchy.pages.dev**.

This repo hosts the app downloads. The source lives in a private repo during the
beta; only the built `.dmg` releases are published here.

## Download

Grab the latest `.dmg` from the **[Releases](../../releases/latest)** page.

## Install (takes ~30 seconds)

1. Open the `.dmg` and drag **Notchy** into **Applications**.
2. **First launch** — the beta isn't notarized by Apple yet, so clear Gatekeeper
   once: right-click `Notchy` → **Open** → **Open**. (Or in Terminal:
   `xattr -dr com.apple.quarantine /Applications/Notchy.app`.)
3. Grant **Accessibility** when asked (System Settings ▸ Privacy & Security ▸
   Accessibility) — Notchy uses it to focus the right terminal tab and send
   replies.

Updates open normally — every build is signed with the same identity, so you
won't repeat steps 2–3.

## Requirements

- macOS on Apple Silicon
- Works with a built-in notch, or as a top-center bar on Macs without one

---
Beta feedback welcome via the [Issues](../../issues) tab.
