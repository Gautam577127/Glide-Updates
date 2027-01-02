<div align="center">

# 🎵 Glide — Music Player for Android

**Fast, ad-free offline & online music player crafted by Gautam Yadav**

[![Stable](https://img.shields.io/badge/Stable-v3.3%20(%23356)-1ED760?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Gautam577127/Glide-Updates/releases/tag/latest-ota)
[![Advanced Beta](https://img.shields.io/badge/Advanced%20Beta-v4.0%20(%23413)-FA2D48?style=for-the-badge&logo=applemusic&logoColor=white)](https://github.com/Gautam577127/Glide-Updates/releases/tag/beta-ota)
[![Android](https://img.shields.io/badge/Android-8.0%2B%20(API%2026)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#installation--updates)
[![No Telemetry](https://img.shields.io/badge/Privacy-Zero%20Tracking-0A84FF?style=for-the-badge&logo=shield&logoColor=white)](#privacy--security)

*Both apps install **side-by-side** with separate data and independent update channels.*

</div>

---

## 📥 Downloads

| Edition | Channel | Version | Size | Android | Download |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **🟢 Glide** | **Stable** | `v3.3` (`#356`) | `3.2 MB` | Android 8.0+ | [⬇️ Download APK](https://github.com/Gautam577127/Glide-Updates/releases/download/latest-ota/Glide-v3.3-signed.apk) · [Release Notes](https://github.com/Gautam577127/Glide-Updates/releases/tag/latest-ota) |
| **🔴 Glide Advanced** | **Beta** | `v4.0` (`#413`) | `68.3 MB` | Android 8.0+ | [⬇️ Download APK](https://github.com/Gautam577127/Glide-Updates/releases/download/beta-ota/Glide-Advanced-v4.0-signed.apk) · [Release Notes](https://github.com/Gautam577127/Glide-Updates/releases/tag/beta-ota) |

> **Which version should I choose?**
> - Pick **Glide v3.3 (Stable)** for a tiny **`3.2 MB`**, proven everyday player.
> - Pick **Glide Advanced v4.0 (Beta)** for the flagship **Apple Music–styled** native UI, **C++20 DSP & real FFT visualizers**, **Media3 ExoPlayer**, **FFmpeg 6.1.1 lossless intro/outro trimming**, and platform profiles.

---

## ⚖️ Glide v3.3 (Stable) vs Glide Advanced v4.0 (Beta)

| Feature | 🟢 Glide v3.3 (Stable) | 🔴 Glide Advanced v4.0 (Beta) |
| :--- | :---: | :---: |
| **📦 APK Size** | `3.2 MB` | `68.3 MB` *(universal: arm64, armv7 + NEON, x86_64)* |
| **📱 Package ID** | `com.gautam.spotplay` | `com.gautam.glide.advanced` *(installs side-by-side)* |
| **🎨 UI Architecture** | Lightweight Classic UI | **100% Native Android UI** (Zero WebView) |
| **✨ Platform Profiles** | Midnight & Accent Themes | **Apple Music *(default)***, Spotify, YouTube Music, Glide Studio + Custom Editor |
| **▶️ Playback Engine** | Android `MediaPlayer` | **Media3 ExoPlayer 1.5.1** *(direct CDN keep-alive, instant Wi-Fi seek)* + fallback |
| **🎚️ Audio DSP & EQ** | 5-Band Android EQ | **C++20 Native DSP** · 10-Band Biquad EQ · Bass Boost · Stereo Width · RMS Norm · Soft-Knee Limiter |
| **🌊 Visualizers** | Animated Halo, Bars, Silk, Pulse | **Real 512-pt FFT Spectrum** & Beat Energy *(Halo, Bars, Silk, Pulse)* |
| **✂️ Intro / Outro Trim** | — | **FFmpeg 6.1.1 (16KB)** lossless trim on downloads & existing library *(MP3, M4A, Opus, WebM, FLAC)* |
| **📈 Most Replayed Graph** | — | **YouTube-style Seekbar Heatmap** *(online & offline cache)* |
| **🔄 Library Updater (`Update Songs`)** | — | Live progress dialog, exact cut log (`Intro −33s`, `Outro −21s`, `Clean`), Android 11+ write prompt |
| **🧠 Smart Feed & Queue** | Basic recommendations | Balanced **Multi-Creator Non-Repeating Feed** & **Unlimited Queue** (`+12` & auto-load) |
| **🎧 Smart Mix & AutoMix** | — | Local **Smart Mix** & smooth **AutoMix Crossfade** |
| **🏆 Most Played Ranking** | Basic | Strict play-count + listen-time ranking *(30s play threshold, `#rank • plays×` badges)* |
| **🗄️ Local Database** | JSON / SharedPreferences | **SQLite WAL** indexed mirror + fast metadata search |
| **🔔 Android 11 Go Notifications** | ✅ Full compact controls | ✅ Full compact controls (`Previous`, `Pause`, `Next`, `Like`, `Close`) |
| **📝 Synced Lyrics** | ✅ | ✅ Instant seek-sync & embedded M4A/MP3 tag preservation |
| **🔒 App Lock & Backup** | ✅ | ✅ Including selective import from v3.x backups |
| **🛡️ Local Crash Diagnostics** | — | **Local-only CrashGuard** log viewer *(Settings → About)* |
| **🔁 In-App Updates** | `latest-ota` *(RSA-signed)* | `beta-ota` *(RSA-signed, independent channel)* |

---

## 🌟 Highlights of Glide Advanced v4.0 (`#413`)

| Category | Features |
| :--- | :--- |
| **🎨 Multi-Platform Design** | Opens in **Apple Music** *(default)* with translucent surfaces, rounded artwork, and smooth animations. Switch anytime between **Apple Music**, **Spotify**, **YouTube Music**, **Glide Studio**, or build your own **Custom Profile**. |
| **🔊 Flagship Audio Engine** | Powered by **Media3 ExoPlayer 1.5.1** and a custom **C++20 native DSP** (`libglide_dsp.so`) with 10-band EQ presets *(Flat, Bass Boost, Pop, Rock, Hip-Hop, Vocal, Electronic, Acoustic, Late Night)*, Bass Boost (`0–12 dB`), Stereo Width (`0–200%`), RMS loudness normalization, and a soft-knee limiter. |
| **⚡ Fast Online Streaming** | Direct CDN playback with persistent HTTP keep-alive, `45s` buffer cache, `350ms` start, `900ms` post-seek resume, and accurate pause/play resume with zero backward rewind. |
| **✂️ Clean Playback & Downloads** | Automatic **SponsorBlock** intro/outro detection & **FFmpeg 6.1.1** lossless trimming for both new downloads and existing songs. Live **`Updating Songs`** dialog displays percentage, current step, `Graphs / Trimmed / Clean` counters, and a per-song cut log. |
| **📊 Most Replayed & Smart Charts** | Interactive **YouTube-style heatmap graph** while scrubbing (saved privately — never modifies your audio bytes for graphs). Accurate **Most Played** chart ranked strictly by repeat plays & listening time. |
| **🧭 Discovery & Library** | Multi-creator non-repeating feed, super-fast search, unlimited auto-loading queue, folders, playlists with custom artwork & drag reorder, synced lyrics, Home screen widget, tag/cover editor, and backup/restore. |

---

## 🆕 Latest Changes — Glide Advanced v4.0 (`#413`)

- 📦 **Compressed Native Libraries:** APK reduced from **`141 MB` → `68.3 MB`** with **zero** features or ABIs removed (`arm64-v8a`, `armeabi-v7a` + NEON, `x86_64`).
- 🎯 **Fixed Pause/Play Rewind:** Resuming after pausing stays at the exact millisecond — no snap-back to earlier seek points.
- ⚡ **Faster Online Seeking (Wi-Fi):** ExoPlayer now streams directly from the CDN instead of double-hopping through the local proxy, with faster start & rebuffer thresholds.
- 🍎 **Apple Music Default Profile:** Automatically applied once after updating (future manual profile choices stay preserved).
- 🎚️ **C++20 DSP + FFmpeg 6.1.1 + SQLite WAL + CrashGuard:** Full native engine integrated in pure Java + C++20 NDK.
- 🔄 **Live `Updating Songs` Dialog & `Most Played` Fix:** Detailed per-song cut log, Android 11+ combined write permission prompt, and strict play-count ranking.

---

## 📲 Installation & Updates

1. Download your preferred APK from the **[Downloads](#-downloads)** table above.
2. Open the APK and allow **Install unknown apps** if prompted.
3. Future updates arrive automatically inside **Settings → About → Check for Updates** *(RSA-signed for authenticity)*.
   - **Stable** updates track `latest-ota` (`Glide v3.x`).
   - **Advanced Beta** updates track `beta-ota` (`Glide Advanced v4.x`).

> **Note:** Graph heatmaps and checked flags are stored strictly in each app's private storage — your `.m4a` and `.mp3` files remain 100% standard and playable in any music player.

---

## 🛡️ Privacy & Security

- **Zero Telemetry & Zero Device Tracking** — no analytics, no remote logging, no user accounts required.
- **Local-Only Diagnostics** — `CrashGuard` stores the latest crash trace strictly on your device inside Settings → About.
- **Signed In-App Updates** — every release manifest (`latest.json`) is verified via pinned **RSA signatures** + **SHA-256** checksums before installation.

---

<div align="center">

Built by **Gautam Yadav** · [Stable Releases](https://github.com/Gautam577127/Glide-Updates/releases/tag/latest-ota) · [Beta Releases](https://github.com/Gautam577127/Glide-Updates/releases/tag/beta-ota)

</div>
