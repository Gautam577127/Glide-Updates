<div align="center">

# 🎵 Glide — Music Player for Android

**Fast, clean & ad-free offline and online music player by Gautam Yadav**

[![Stable](https://img.shields.io/badge/Stable-v3.3.1-1ED760?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Gautam577127/Glide-Updates/releases/tag/latest-ota)
[![Advanced Beta](https://img.shields.io/badge/Advanced%20Beta-v4.1.5-FA2D48?style=for-the-badge&logo=applemusic&logoColor=white)](https://github.com/Gautam577127/Glide-Updates/releases/tag/beta-ota)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#installation--updates)
[![Privacy](https://img.shields.io/badge/Tracking-None-0A84FF?style=for-the-badge&logo=shield&logoColor=white)](#privacy)

*Both apps install **side-by-side** so you can keep **Stable** and try **Advanced** at the same time.*

</div>

---

## 📥 Downloads

| Version | Type | Size | Android | Link |
| :--- | :---: | :---: | :---: | :---: |
| **🟢 Glide v3.3.1** | Stable | `3.2 MB` | 8.0+ | [⬇️ Download APK](https://github.com/Gautam577127/Glide-Updates/releases/download/latest-ota/Glide-v3.3.1-signed.apk) · [Notes](https://github.com/Gautam577127/Glide-Updates/releases/tag/latest-ota) |
| **🔴 Glide Advanced v4.1.5** | Beta | `68.3 MB` | 8.0+ | [⬇️ Download APK](https://github.com/Gautam577127/Glide-Updates/releases/download/beta-ota/Glide-Advanced-v4.1.5-signed.apk) · [Notes](https://github.com/Gautam577127/Glide-Updates/releases/tag/beta-ota) |

> - Choose **Glide v3.3.1 (Stable)** if you want a super-light, simple everyday player.
> - Choose **Glide Advanced v4.1.5 (Beta)** if you want the **Apple Music–style** design, pro audio tuning, automatic intro/outro cutting, and extra smart features.

---

## ⚖️ Stable vs Advanced

| Feature | 🟢 Glide v3.3.1 | 🔴 Glide Advanced v4.1.5 |
| :--- | :---: | :---: |
| **📦 App Size** | `3.2 MB` *(Ultra-light)* | `68.3 MB` *(Full engine)* |
| **🎨 Design & Profiles** | Midnight & Accent Themes | **Apple Music *(default)***, Spotify, YouTube Music, Glide Studio + Custom Editor |
| **▶️ Streaming & Seeking** | Standard streaming | Faster buffering & smooth instant seeking |
| **🎚️ Sound & Equalizer** | 5-Band EQ | **10-Band EQ**, Bass Boost, Stereo Width & Loudness Balance |
| **🌊 Music Visualizers** | Halo, Bars, Silk, Pulse | **Real Beat-Reactive** Halo, Bars, Silk & Pulse |
| **✂️ Intro / Outro Cut** | — | Automatic clean trim for downloads & existing songs *(MP3, M4A, FLAC & more)* |
| **📈 Most Replayed Graph** | — | YouTube-style timeline heatmap while scrubbing *(online & offline)* |
| **🔄 Update Songs Tool** | — | Live progress & per-song cut report (`Trimmed`, `Clean`, `Unmatched`) |
| **🧠 Smart Feed & Queue** | Basic recommendations | Balanced **Multi-Creator Feed** & **Unlimited Queue** (`+12` & auto-load) |
| **🎧 Smart Mix & AutoMix** | — | Instant local **Smart Mix** & smooth song crossfade |
| **🏆 Most Played Chart** | Basic | Ranked strictly by real repeat plays & listening time |
| **📝 Synced Lyrics** | ✅ | ✅ Instant snap when seeking |
| **🔔 Media Notifications** | ✅ Full controls | ✅ Full controls *(Previous, Pause, Next, Like, Close)* |
| **🔒 App Lock & Backup** | ✅ | ✅ With v3.x backup import support |
| **🔁 In-App Updates** | ✅ Separate channel | ✅ Separate channel |

---

## ✨ What’s New in Glide Advanced v4.1.5

- **🎧 Ear-Safe 4D / 8D / 16D Surround Orbit:** Fixed blank earbud irritation with minimum ear floors (`42–60%`), centered sub-bass, and real Haas/ITD micro-delay — combinable with `Slow+Rev` or `Lofi`.
- **📶 Polite Wi-Fi Requests:** Cut home-feed burst from `33 → ~6` queries (`30-min` cache) to prevent Google IP `HTTP 403` rate-limits.
- **🪟 Scrollable Opaque Update Dialogs:** Long notes scroll smoothly with buttons always visible.
- **🎤 Lyrics & Stability (`v4.1.2`):** Fixed LRCLIB `null` lyrics bug, permanent lyrics sync, dual-deck DSP ownership, and `512 KB/song` RAM leak.

---

## 📲 Installation & Updates

1. Download either APK from the **[Downloads](#-downloads)** table above.
2. Open it on your phone and allow **Install unknown apps** if asked.
3. Get future updates inside **Settings → About → Check for Updates**.

> *Graph data is saved privately inside the app — your `.m4a` and `.mp3` music files remain standard and play normally in every music player.*

---

## 🛡️ Privacy

- **Zero ads, zero tracking, zero accounts required.**
- Everything stays strictly on your device — only optional music search, lyrics, and update checks use the internet.

---

<div align="center">

Made with ❤️ by **Gautam Yadav** · [Stable Releases](https://github.com/Gautam577127/Glide-Updates/releases/tag/latest-ota) · [Beta Releases](https://github.com/Gautam577127/Glide-Updates/releases/tag/beta-ota)

</div>

---

## What's New in Glide Advanced v4.1.5 (#419)

### Highlights
- **Fixed Ringtone & Clip Preview** with a 3-tier engine (direct URI → file descriptor → FFmpeg fallback) — works even when main player is paused, stopped, or playing another song → `Offline Song → ⋮ → Cut Clip / Ringtone`
- **Auto-Stop & Smooth Re-Seek:** Preview auto-stops on end point, Home/app switch, or audio focus loss, and re-seeks smoothly with sliders & `15s / 25s / 30s` presets
- **All-Tools Edge-Case Hardening:** Double-tap, null-state, deleted-file & lifecycle guards across Storage Cleaner, Lyrics Card, Download Queue, Download Studio, Listening Timeline, Playlist Cover Studio, Sound FX & Floating Lyrics
- **Sound FX `Reset FX` Button:** One-tap reset + synced `Sing` mode slider → `Now Playing → FX`
- **Safer Storage Cleaner:** `±8s` duplicate check (keeps Remix/Acoustic versions safe) & active cache protection
- **Floating Mini-Lyrics:** Clamped inside screen bounds with exact overlay permission prompt

### Sound & FX — Where to Find
- **4D / 8D / 16D Ear-Safe Surround Orbit** → `Now Playing → FX`
- **Slowed + Reverb & Lofi modes** → `Now Playing → FX`
- **Vocal Remover (Sing Mode)** → `Now Playing → FX` *(or `Sing` button)*
- **Spatial 3D Stage (`Studio` / `Concert Hall`)** → `Now Playing → FX`
- **Gapless & Crossfade (`0–12s`)** → `Now Playing → FX`
- **Per-Device Audio Profiles** → `Settings → Sound & EQ`

### Lyrics & Visuals — Where to Find
- **Shareable Lyrics & Song Cards** → `Now Playing → Lyrics → Card` *(or hold any line)*
- **Floating Mini-Lyrics Pill** → `Now Playing → Lyrics → Pin`
- **Live Synced Karaoke Lyrics & `0.0s` reset** → `Now Playing → Lyrics`
- **Live Ambient Canvas backdrop** → `Now Playing → FX`
- **Halo / Bars / Silk / Pulse visualizers** → `Now Playing → Song`
- **Playlist Cover Studio** → `Library → Playlists → ⋮ → Edit Cover`

### Library & Tools — Where to Find
- **Clip & Ringtone Cutter** → `Offline Song → ⋮ → Cut Clip / Ringtone`
- **Download Queue Manager** → `Top bar ↓ icon` *(or `Settings → Downloads`)*
- **Listening Timeline** → `Settings → Stats & Taste`
- **Smart Storage Cleaner & Duplicate Finder** → `Settings → General`
- **Appearance Profiles** → `Settings → top banner`

### Recent Fixes
- Fixed `"null"` lyrics & long-session lyrics drift
- Fixed Wi-Fi home-feed request bursts & fast streaming
- Fixed search Top Result accuracy & exact downloaded artwork
- Fixed Update Available popup scrolling & solid backgrounds

---