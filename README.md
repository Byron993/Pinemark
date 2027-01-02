<div align="center">
  <img src="./assets/pinemark-icon-512.png" alt="Pinemark Icon" width="108" height="108" />

  # Pinemark

  **One sheet of paper, for calmer tasks on macOS.**

  **Native macOS Menu Bar Taskbook · Apple Calendar Sync · Voice Input, OCR & AI Summary · Crafted Themes · 100% Local**

  [![Version](https://img.shields.io/badge/version-v1.23.1-2D5542?style=flat-square)](https://github.com/Byron993/Pinemark/releases/latest)
  [![Platform](https://img.shields.io/badge/macOS-14.0%2B-1D1D1F?style=flat-square)](https://pinemarkapp.com/?lang=en)
  [![Arch](https://img.shields.io/badge/arch-Apple%20Silicon%20(M1--M6)%20%26%20Intel-33658A?style=flat-square)](https://pinemarkapp.com/?lang=en)

  <p>
    <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a>
  </p>

  <p>
    <a href="https://pinemarkapp.com/?lang=en"><strong>🌐 Official Website</strong></a> ·
    <a href="https://pinemarkapp.com/releases/Pinemark-1.23.1-Universal.dmg"><strong>📥 Download Universal DMG</strong></a> ·
    <a href="https://github.com/Byron993/Pinemark/releases/latest/download/Pinemark-1.23.1-Universal.dmg"><strong>💿 GitHub Releases Mirror (.dmg)</strong></a> ·
    <a href="https://github.com/Byron993/Pinemark/issues"><strong>💬 Feedback &amp; Issues</strong></a>
  </p>
</div>

---

## ✨ Why Pinemark?

Most to-do apps feel like a second job—bloated windows, noisy red badges, mandatory cloud accounts, and recurring subscriptions.

**Pinemark** is a featherweight, native macOS menu bar taskbook built for calm, focused daily work across Apple Silicon (`M1–M6`) and Intel Macs:

- 📅 **Native Apple Calendar Sync**: Opt in to sync timed tasks, routines, and installment reminders to a dedicated `Pinemark` calendar—never touching your existing calendars—and see live conflict warnings when scheduling. Syncs to iPhone, iPad, and Apple Watch over iCloud.
- 🎙️ **On-Device Voice Input, Screenshot OCR & AI Summary**: Dictate tasks directly on your Mac, paste long messages or screenshots (`⌘V`), and let AI turn them into clean tasks with accurate dates, time ranges, venues, and reminders. Works with your own `OpenAI`, `Claude`, `DeepSeek`, `OpenRouter`, or custom OpenAI-compatible API key (encrypted locally on your Mac) or **100% free and offline via local `Ollama`**.
- 🎨 **Paper Palettes, Featured Themes & Custom Photos (Light & Dark)**: Choose from 6 calm paper palettes (**Pine, Sakura, Oat Latte, Sea Salt, Lavender, Peach**), enjoy crafted **Featured** themes (**Paper Doodle**, **Portal Rift**, **Starry Christmas**), or import your own photos with Favorites and Daily Shuffle.
- ⌨️ **Quietly Lives in Your Menu Bar (`⌥ + Q`)**: Summon or dismiss right over full-screen apps with `⌥ + Q` and return focus automatically, with an optional **Show Icon in Dock** toggle.
- 🍃 **Calm Projects & Monthly Payoff Grouping**: Surface only one Next Step per topic on your home sheet, fold distant tasks away, and group monthly credit card installments with automatic splits and payoff countdowns.
- 🛡️ **100% Local Plain-Text JSON**: No sign-up, no telemetry, no cloud lock-in. Export to `JSON` or `Markdown` anytime, or point your data folder to `iCloud Drive` for automatic backup.
- 🌍 **Native English & Simplified Chinese UI**: Follows your macOS language automatically, with quiet built-in software updates.

---

## ✨ Live Interactive Preview

<p align="center">
  <a href="https://pinemarkapp.com/?lang=en">
    <img src="https://pinemarkapp.com/og-preview.png?v=3" alt="Pinemark for macOS — Try the Live Interactive Preview" width="88%" />
  </a>
</p>

<p align="center">
  <sub>Click the preview above to try themes, Light/Dark modes, Voice Input, OCR, and Apple Calendar sync live at <a href="https://pinemarkapp.com/?lang=en"><strong>pinemarkapp.com</strong></a>.</sub>
</p>

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `⌥ + Q` (`Option + Q`) | Toggle Pinemark in place on the active screen |
| `⌥ + W` (`Option + W`) | Switch between **Tasks** and **Topics** |
| `⌥ + F` (`Option + F`) | Search across active, upcoming, and completed history |

---

## 📥 Download & Licensing

- **System Requirements**: `macOS 14.0 (Sonoma)` or later · Universal Binary (`arm64` Apple Silicon + `x86_64` Intel).
- **First-Launch Installation**: Open the `.dmg` and drag **Pinemark** into `Applications`. Because this indie build is not yet Apple-notarized, click **Done** if macOS prompts on first launch, then open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** (only required once).
- **7-Day Full-Featured Free Trial**: No account or credit card required. Export and Reveal in Finder remain permanently unlocked—your data is always yours.
- **Pay Once, Own Forever ($2.99 Early-Bird Lifetime)**: Zero subscriptions. **1 license key activates up to 2 Macs**, with one-click deactivation in Settings and 100% offline daily use.
  - 🌐 **Official Website**: [https://pinemarkapp.com/?lang=en](https://pinemarkapp.com/?lang=en)
  - 🔑 **Buy Lifetime License ($2.99 Early-Bird)**: [Purchase Lifetime License](https://www.creem.io/product/prod_3JwQP2GcZWUOdND05rBQE6)
  - 🧾 **Self-Service Key Claim**: [https://pinemarkapp.com/claim?lang=en](https://pinemarkapp.com/claim?lang=en)

### Latest Release Verification (`v1.23.1`)
- **Universal DMG**: `Pinemark-1.23.1-Universal.dmg`
  - **SHA-256**: `7551c1ec93bf38793d5458df75902b20d3a330daea03dd83a82aa046da073261`
- **In-App Update ZIP**: `Pinemark-1.23.1-Universal.zip`
  - **SHA-256**: `5faaf7204169c0a724d41e3b5076761a453f07aae504960444b2281ef6dd69b2`

---

## 📝 Recent Updates

> View the full version history at [pinemarkapp.com/changelog](https://pinemarkapp.com/changelog?lang=en).

### `v1.23.1` (2027-01-03)
- Improved spoken Chinese and English recognition in Voice Input and AI Smart Summary for more accurate time ranges and reminders
- Smoothed pauses during continuous English voice dictation
- General performance and stability improvements

### `v1.23.0` (2027-01-02)
- Added native on-device Voice Input for New Task, Subtasks, and AI Smart Summary
- Improved AI Smart Summary accuracy for time ranges, locations, and Apple Calendar sync
- File and image pickers now always open cleanly in front of Pinemark

### `v1.22.2` (2027-01-02)
- Improved cross-version protection for local task data
- Refined Local Storage and iCloud backup copy

### `v1.22.1` (2026-12-31)
- Upgraded monthly payoff plans with automatic total-to-installment splits, card bill grouping, and drag reordering
- Introduced the new Paper Doodle featured theme and streamlined the featured theme order
- Improved rendering smoothness and memory efficiency across the app

### `v1.21.11` (2026-12-30)
- Added hand-drawn doodle featured themes to the theme gallery
- Featured themes now automatically switch between Light and Dark appearance and restore your prior mode when returning to Classic

---

## 💬 Feedback & Feature Requests

This repository is the **official release portal and issue tracker** for Pinemark. Found a bug or have an idea? Open a [GitHub Issue](https://github.com/Byron993/Pinemark/issues) or email `support@pinemarkapp.com`.

---

<div align="center">
  <sub>Copyright © 2027 Byron. All rights reserved. Pinemark is commercial software distributed with a 7-day free full-featured trial.</sub>
</div>
