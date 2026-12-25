<div align="center">
  <img src="./assets/pinemark-icon-512.png" alt="Pinemark Icon" width="108" height="108" />

  # Pinemark

  **One sheet of paper, for calmer tasks on macOS.**

  **Native macOS Menu Bar Taskbook · Apple Calendar Sync · AI Smart Summary · 6 Pure Themes in Light & Dark · 100% Local**

  [![Version](https://img.shields.io/badge/version-v1.21.6-2D5542?style=flat-square)](https://github.com/Byron993/Pinemark/releases/latest)
  [![Platform](https://img.shields.io/badge/macOS-14.0%2B-1D1D1F?style=flat-square)](https://pinemarkapp.com/?lang=en)
  [![Arch](https://img.shields.io/badge/arch-Apple%20Silicon%20(M1--M6)%20%26%20Intel-33658A?style=flat-square)](https://pinemarkapp.com/?lang=en)

  <p>
    <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a>
  </p>

  <p>
    <a href="https://pinemarkapp.com/?lang=en"><strong>🌐 Official Website</strong></a> ·
    <a href="https://pinemarkapp.com/releases/Pinemark-1.21.6-Universal.dmg"><strong>📥 Download Universal DMG</strong></a> ·
    <a href="https://github.com/Byron993/Pinemark/releases/latest/download/Pinemark-1.21.6-Universal.dmg"><strong>💿 GitHub Releases Mirror (.dmg)</strong></a> ·
    <a href="https://github.com/Byron993/Pinemark/issues"><strong>💬 Feedback &amp; Issues</strong></a>
  </p>
</div>

---

## ✨ Why Pinemark?

Most to-do apps today feel like a second job—bloated Electron windows, aggressive red overdue badges, mandatory cloud accounts, and recurring monthly subscriptions.

**Pinemark** is a featherweight native SwiftUI macOS menu bar taskbook crafted for calm, focused daily work and life across Apple Silicon (`M1–M6`) and Intel Macs:

- 📅 **Native Apple Calendar Sync (iPhone, iPad & Apple Watch)**: Opt in to sync timed tasks, weekly/monthly routines, and installment reminders into a dedicated `Pinemark` calendar via EventKit—never touching your existing calendars. Automatically reaches your iPhone, iPad, and Apple Watch over iCloud with live same-day workload and time-conflict warnings when scheduling.
- ⚡ **Paste a Message or Screenshot → Get a Clean Task in 1 Second**: Paste long group messages, emails, or screenshots (`⌘V` / Image picker, read 100% locally via on-device **Apple Vision OCR** at zero OCR cost without uploading images) into **AI Smart Summary** to deterministically extract **what, where, and when**, while folding long URLs and phone numbers into one-click action pills. Works with your own `OpenAI`, `Claude`, `DeepSeek`, `OpenRouter`, or custom OpenAI-compatible API key (encrypted locally on your Mac) or **100% free & offline via local `Ollama`**.
- 🎨 **6 Pure Paper Palettes + Featured Artwork Themes (Light & Dark)**: Switch effortlessly among **Pine, Sakura, Oat Latte, Sea Salt, Lavender, and Peach**, or step into **Featured → Starry Christmas**—a full-panel Van Gogh impasto *Starry Night* painting with gentle 24fps snowfall and true in-window frosted satin glass cards.
- ⌨️ **Quietly Lives in Your Menu Bar (`⌥ + Q`)**: Defaults to the rightmost third-party menu bar slot so it stays visible even on notched MacBooks (with an optional **Show Icon in Dock** toggle). Summon or dismiss right over full-screen apps with `⌥ + Q` and return keyboard focus automatically.
- 🍃 **Calm Left-Rail Projects & Anxiety-Free Routines**: Surface only **one Next Step** per project on your home sheet while folding distant tasks out of sight. Monthly installment routines automatically count down remaining periods and stop on payoff.
- 🛡️ **100% Local Plain-Text JSON & Free iCloud Sync**: No sign-up, no telemetry, no cloud lock-in. Tasks live as plain `JSON` on your Mac with one-click `JSON` / `Markdown` export and backup import/export. Point the data folder to `iCloud Drive` to sync seamlessly across two Macs.
- 🌍 **Full Native English & Simplified Chinese UI + One-Click Auto-Update**: Follows your macOS system language automatically and supports verified in-app updates (SHA-256 + Bundle ID + code signature check).

---

## 🖼️ Interface Preview

<p align="center">
  <img src="./assets/01-theme-cover.png" alt="Pinemark 6 Calm Paper Palettes" width="48%" />
  &nbsp;
  <img src="./assets/02-ai-notice-summary.png" alt="Pinemark AI Smart Summary" width="48%" />
</p>
<p align="center">
  <img src="./assets/03-menubar-flow.png" alt="Pinemark Menu Bar Popover & Option+Q" width="48%" />
  &nbsp;
  <img src="./assets/05-monthly-repayment.png" alt="Pinemark Monthly Installment Countdown" width="48%" />
</p>

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `⌥ + Q` (`Option + Q`) | Toggle Pinemark popover in place on the active screen & restore focus on close |
| `⌥ + W` (`Option + W`) | Instantly switch between **Tasks** and **Topics** views |
| `⌥ + F` (`Option + F`) | Global instant search across active, upcoming, and completed history |

---

## 📥 Download & Licensing

- **System Requirements**: `macOS 14.0 (Sonoma)` or later · Universal Binary (`arm64` Apple Silicon `M1–M6` + `x86_64` Intel).
- **First-Launch Installation**: Open the `.dmg` and drag **Pinemark** into `Applications`. Because this indie build is not yet Apple-notarized, click **Done** if macOS blocks the first launch, then open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** (only required once).
- **7-Day Full-Featured Free Trial**: No account or credit card required. Even after the trial ends, one-click `JSON` / `Markdown` export and *Reveal in Finder* remain permanently unlocked—your data is never held hostage.
- **Pay Once, Own Forever ($4.99 Early-Bird Lifetime)**: Zero subscriptions. **1 license key activates up to 2 Macs simultaneously**, with one-click *Deactivate This Mac* in Settings and 100% offline daily operation.
  - 🌐 **Official Website & Live Interactive Preview**: [https://pinemarkapp.com/?lang=en](https://pinemarkapp.com/?lang=en)
  - 🔑 **Buy Lifetime License ($4.99 Early-Bird)**: [Purchase Lifetime License](https://www.creem.io/product/prod_3JwQP2GcZWUOdND05rBQE6)
  - 🧾 **Instant License Key Claim**: [https://pinemarkapp.com/claim.html?lang=en](https://pinemarkapp.com/claim.html?lang=en)

### Latest Release Verification (`v1.21.6`)
- **Universal DMG**: `Pinemark-1.21.6-Universal.dmg`
  - **SHA-256**: `301a238f7c21cf46c86e3ea4c7dced958470dafa1d01abb445486dbed562d9e8`
- **In-App Update ZIP**: `Pinemark-1.21.6-Universal.zip`
  - **SHA-256**: `d28d7fc1a5d429d74caacba220e30710b38b93752d6f1b7eb89bd252fbb4e485`

---

## 📝 Recent Changelog

> View the complete version history at [pinemarkapp.com/changelog.html](https://pinemarkapp.com/changelog.html?lang=en).

### `v1.21.6` (2026-12-25)
- **Configurable AI Smart Summary Reminder Lead Time (30m Default)**: Added a native segmented bar (`10m / 20m / 30m / Custom`) under **Settings → More Settings → AI Smart Summary** for all providers (including Ollama), with an expandable inline custom input (`0–180 min`, `0 = at start`)
- **Calendar Sync Lead-Time Alignment**: Apple Calendar Sync and scheduling conflict checks automatically honor your configured lead time (while staying backward-compatible with legacy 20-minute reminders)

### `v1.21.5` (2026-12-25)
- **Distraction-Free Main Header**: Removed persistent notification-disabled banners from the main popover header, fully respecting users who prefer to keep macOS notifications off
- **Calm Opt-Out Settings**: Disabled Notifications and inactive Apple Calendar Sync rows now display in calm neutral text instead of red warning badges

### `v1.21.4` (2026-12-24)
- **Featured Themes (`Classic | Featured` in Settings)**: Upgraded Theme Color with a native Apple-style segmented switcher and horizontal wallpaper-style artwork cards so future seasonal & artistic themes scale effortlessly without adding extra rows
- **Debut Featured Theme — Starry Christmas**: A serene Van Gogh impasto oil painting spanning the full popover with gentle 24fps snowfall (0% CPU when closed, respects Reduce Motion) and true in-window coordinate-locked frosted satin glass cards that keep tasks sharp while letting the golden crescent moon and candlelit tree softly glow through; defaults to Dark mode when selected while leaving Light mode freely selectable (and automatically restores your prior appearance when returning to Classic)

### `v1.21.3` (2026-12-24)
- **On-Device Apple Vision Screenshot OCR**: Paste screenshots (`⌘V`) or click **Image / Replace** inside **AI Smart Summary** (both **New Task** and **Add Subtask**) to read text 100% locally on your Mac at zero OCR cost without uploading original images (works on every macOS 14+ Apple Silicon & Intel Mac)
- **Collapsible Image Attachment Card**: Keeps the popover tidy by folding raw OCR text behind a compact card (click the thumbnail to preview the screenshot, expand **Show text** to edit and re-extract), automatically chaining into your AI provider with clear two-step progress, empty-image zero-token protection, and blurry-image warnings

### `v1.21.2` (2026-12-24)
- Menu bar icon now defaults to the rightmost third-party slot right beside Control Center so it stays visible on crowded or notched MacBook menu bars (preserving any manually `⌘`-dragged position)
- Added an optional **Show Icon in Dock** native toggle in Settings → Behavior & Notifications (off by default) with click-to-open, `⌘+Tab` activation, and a standard app menu without accidental `⌘Q` quit

### `v1.21.1` (2026-12-23)
- Upgraded all Settings toggles to native macOS pill switches tinted to your active theme palette
- Streamlined bilingual Chinese & idiomatic Apple-style English copy across every Settings section

### `v1.21.0` (2026-12-23)
- Added native **Apple Calendar Sync (EventKit)**: maintains a dedicated `Pinemark` calendar without touching your other calendars (syncs automatically to iPhone, iPad, and Apple Watch over iCloud), mapping timed tasks to time blocks, dated tasks to all-day events, weekly/daily routines across a 60-day rolling horizon, monthly installments up to payoff, and keeping completed tasks with `✓` for 90 days for review
- Added live same-day workload and time-overlap warnings when scheduling tasks, plus an optional collapsible **Today's Calendar** card and one-click Calendar button in the header

### `v1.20.9` (2026-12-23)
- Polished English AI Smart Summary reliability with punctuation-insensitive location deduplication, `"closes / ends / expires"` deadline detection, US/UK street address fallback extraction, and expanded North American phone recognition (`1-800-...` & dot-separated formats)
- Added direct self-service order claim link inside English Settings

### `v1.20.8` (2026-12-23)
- Replaced legacy Login Keychain reads/writes for license state and AI API keys with a hardware-bound AES-256-GCM local vault (`0600` owner-only), eliminating repeated macOS Keychain password prompts after auto-updates
- Hardened one-click in-app update restarts with modal dismissal and single-instance cleanup

---

## 💬 Feedback & Feature Requests

This repository serves as the **official release portal, changelog, and issue tracker** for Pinemark. Found a bug or have an idea? Open a [GitHub Issue](https://github.com/Byron993/Pinemark/issues) or email `support@pinemarkapp.com`.

---

<div align="center">
  <sub>Copyright © 2026 Byron. All rights reserved. Pinemark is commercial software distributed with a 7-day free full-featured trial.</sub>
</div>
