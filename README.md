# Facebook Video Speed Controller

<p align="center">
  <strong>Manifest V3 Chrome & Edge extension turning Facebook video playback into a power suite: 0.25x–4.0x speed, Auto-PiP, 300% audio boost, and frame capture.</strong>
</p>

<p align="center">
  <a href="https://github.com/aajli-Abdallah/Fb-video-speed/releases/tag/v3.1.0"><img src="https://img.shields.io/badge/Release-v3.1.0-indigo.svg" alt="Version 3.1.0" /></a>
  <img src="https://img.shields.io/badge/Platform-Chrome%20%7C%20Edge%20%7C%20Brave%20(MV3)-blue.svg" alt="Manifest V3" />
  <img src="https://img.shields.io/badge/UI-Glassmorphic%20Overlay%20%7C%20Tabbed%20Popup-blueviolet.svg" alt="Tabbed Popup UI" />
  <img src="https://img.shields.io/badge/Privacy-100%25%20Local%20%7C%20Storage%20Only-success.svg" alt="100% Local" />
  <img src="https://img.shields.io/badge/License-Copyright%20%C2%A9%202026-amber.svg" alt="Copyright AAJLI Abdallah" />
</p>

---

**Facebook Video Speed Controller** is a lightweight, zero-tracking Manifest V3 browser extension for Facebook Feed, Watch, expanded videos, and Reels. It injects a responsive glassmorphic playback bar directly onto videos, giving you granular speed control (`0.25x`–`4.0x`), adjusted remaining time, Auto-PiP on scroll, Web Audio volume amplification up to `300%`, ±5s seek jumpers, and native-resolution PNG frame screenshots.

---

## 📖 Table of Contents
- [Highlights & Principles](#-highlights--principles)
- [Key Features](#-key-features)
  - [Playback Speed & Adjusted Remaining Time](#-playback-speed--adjusted-remaining-time)
  - [Auto-PiP on Scroll & Native PiP](#-auto-pip-on-scroll--native-pip)
  - [Audio Booster & Frame Capture](#-audio-booster--frame-capture)
  - [Tabbed Popup Dashboard](#-tabbed-popup-dashboard)
- [Design & User Experience](#-design--user-experience)
- [Privacy & Offline First](#-privacy--offline-first)
- [Technical Architecture](#-technical-architecture)
- [Documentation & Blueprint](#-documentation--blueprint)
- [Changelog & Releases](#-changelog--releases)
- [Roadmap](#-roadmap)
- [Author](#-author)

---

## 💡 Highlights & Principles

- **100% Local & Zero Telemetry:** Requests only `storage` permission to save preferences locally. No analytics, no external requests, and no tracking.
- **Observer-Driven Performance:** Uses `IntersectionObserver`, `ResizeObserver`, and `requestAnimationFrame` debouncing for zero lag and minimal battery impact.
- **Centralized Speed State:** One selected speed follows you seamlessly across Feed, Watch, expanded videos, and Reels.

---

## 🎯 Key Features

### ⚡ Playback Speed & Adjusted Remaining Time
- **Expanded Range & Stepping:** Control playback from `0.25x` to `4.0x` with granular `−0.1x` / `+0.1x` stepper buttons and customizable presets.
- **Adjusted Remaining Time:** Displays real remaining duration at your current playback speed (e.g., a `10:00` video at `2x` shows `5:00`) in both the compact pill and expanded tray.
- **Quick Seek Jumpers (±5s):** Rewind or skip forward 5 seconds with one click.

### 📺 Auto-PiP on Scroll & Native PiP
- **Auto-PiP on Scroll:** Optional toggle that pops a playing video into floating Picture-in-Picture when scrolled out of view and returns it when you scroll back.
- **One-Click PiP:** Dedicated overlay button for instant native Picture-in-Picture across tabs.

### 🔊 Audio Booster & Frame Capture
- **Audio Volume Booster (Up to 300%):** Amplifies quiet speech using the Web Audio API (`GainNode`) with quick cycling (`100%`, `150%`, `200%`, `300%`).
- **High-Resolution Frame Screenshot:** Captures and downloads the exact video frame at native resolution as a PNG.

### 🎛️ Tabbed Popup Dashboard
- **Speed / Tools / Style Tabs:** Master enable/disable toggle, `0.25x`–`4.0x` slider (`0.05x` steps), custom preset editor, audio boost slider, tool visibility toggles, and corner docking (Top-Right, Top-Left, Bottom-Right, Bottom-Left).

---

## 🎨 Design & User Experience

- **Compact Pill & Grace Period:** Shows a clean floating pill (`⚡ 1.5x`) that expands on hover/click and waits 1 second after cursor exit before collapsing.
- **Smart Auto-Hide & Themes:** Fades out after 2 seconds of inactivity to keep subtitles clear; supports Auto, Light, and Dark popup themes with 3D glassmorphic squircle icons (`16px`, `48px`, `128px`).

---

## 🔒 Privacy & Offline First

All settings and presets are stored locally via `chrome.storage`. The extension performs **zero** network requests, collects **zero** user data, and only injects into `facebook.com` pages.

---

## 🏗️ Technical Architecture

- **Standard:** Chrome Extension Manifest V3 (`manifest.json`)
- **Content Scripts:** `content.js` + `content.css` (DOM observers, Web Audio `GainNode`, PiP & Canvas screenshot capture)
- **Popup UI:** `popup.html` + `popup.js` (tabbed Speed / Tools / Style controller)
- **Permissions:** `storage` only

---

## 📚 Documentation & Blueprint

Load unpacked in `chrome://extensions` (or `edge://extensions` / `brave://extensions`) with **Developer mode** enabled by selecting the repository root folder.

---

## 📦 Changelog & Releases

Releases are available under GitHub [Releases](https://github.com/aajli-Abdallah/Fb-video-speed/releases):
- [Fb-video-speed v3.1.0](https://github.com/aajli-Abdallah/Fb-video-speed/releases/tag/v3.1.0) &ndash; Auto-PiP on scroll, adjusted remaining time, modern tabbed UI with dark mode, 1s pill hover grace period, and new squircle icons.
- [Fb-video-speed v3.0.2](https://github.com/aajli-Abdallah/Fb-video-speed/releases/tag/v3.0.2) &ndash; Stability and overlay refinements.
- [Fb-video-speed v3.0.0](https://github.com/aajli-Abdallah/Fb-video-speed/releases/tag/v3.0.0) &ndash; Audio booster (300%), native PiP, PNG frame capture, and ±5s seek jumpers.

---

## 🗺️ Roadmap

- [x] **v3.0.0 – v3.0.2:** Compact pill UI, audio booster, PiP, frame screenshot, ±5s seek.
- [x] **v3.1.0:** Auto-PiP on scroll, adjusted remaining time, tabbed popup UI, dark mode, 1s hover grace period.
- [ ] **Future:** Keyboard shortcut customization and per-channel speed memory.

---

## 👤 Author

**AAJLI Abdallah**  
- 📧 Email: [ingenieur.aajli@gmail.com](mailto:ingenieur.aajli@gmail.com)  
- 🐙 GitHub: [@aajli-Abdallah](https://github.com/aajli-Abdallah)  
- 🌐 Website: [aajli.com](https://aajli.com)  

© 2026 AAJLI Abdallah. All rights reserved.
