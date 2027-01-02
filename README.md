<div align="center">

# 🎵 Glide — Music Player for Android

**Fast, clean & ad-free offline and online music player by Gautam Yadav**

[![Stable](https://img.shields.io/badge/Stable-v3.3.1-1ED760?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Gautam577127/Glide-Updates/releases/tag/latest-ota)
[![Advanced Beta](https://img.shields.io/badge/Advanced%20Beta-v4.1.2-FA2D48?style=for-the-badge&logo=applemusic&logoColor=white)](https://github.com/Gautam577127/Glide-Updates/releases/tag/beta-ota)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#installation--updates)
[![Privacy](https://img.shields.io/badge/Tracking-None-0A84FF?style=for-the-badge&logo=shield&logoColor=white)](#privacy)

*Both apps install **side-by-side** so you can keep **Stable** and try **Advanced** at the same time.*

</div>

---

## 📥 Downloads

| Version | Type | Size | Android | Link |
| :--- | :---: | :---: | :---: | :---: |
| **🟢 Glide v3.3.1** | Stable | `3.2 MB` | 8.0+ | [⬇️ Download APK](https://github.com/Gautam577127/Glide-Updates/releases/download/latest-ota/Glide-v3.3.1-signed.apk) · [Notes](https://github.com/Gautam577127/Glide-Updates/releases/tag/latest-ota) |
| **🔴 Glide Advanced v4.1.2** | Beta | `68.3 MB` | 8.0+ | [⬇️ Download APK](https://github.com/Gautam577127/Glide-Updates/releases/download/beta-ota/Glide-Advanced-v4.1.2-signed.apk) · [Notes](https://github.com/Gautam577127/Glide-Updates/releases/tag/beta-ota) |

> - Choose **Glide v3.3.1 (Stable)** if you want a super-light, simple everyday player.
> - Choose **Glide Advanced v4.1.2 (Beta)** if you want the **Apple Music–style** design, pro audio tuning, automatic intro/outro cutting, and extra smart features.

---

## ⚖️ Stable vs Advanced

| Feature | 🟢 Glide v3.3.1 | 🔴 Glide Advanced v4.1.2 |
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

## ✨ What’s New in Glide Advanced v4.1.2

- **🎤 Permanent Lyrics Sync Fix:** Fixed the LRCLIB `null` bug, eliminated the 200-line animator storm, snapped lyrics instantly on seek/tab switch, healed stuck offsets, and tightened matching to `±8s`.
- **🎚️ Dual-Deck Crossfade & DSP Stability:** Per-deck ownership prevents DSP drops/crackling, fixed ExoPlayer `2.5s` seek freeze, and fixed `Pulse` visualizer mode sync.
- **⚡ Long-Session Reliability:** Eliminated the `512 KB/song` proxy memory leak, hardened Smart Cache atomic writes, added low-RAM trimming, and fixed headset Play & Wi-Fi↔Cellular recovery.
- **🔍 Instant Search & Exact Artwork:** Top Result accuracy (*Dilbar*, *Kesariya*, *remix*, *Post Malone*), real online cover preservation (*Pal Pal*), and reliable playlist artwork.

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

## What's New in Glide Advanced v4.1.2 (#416)

### Lyrics Sync & Visualizer Fixes
- Fixed LRCLIB JSON `null` lyrics bug so songs find real karaoke timestamps instead of displaying `null`
- Prefer synced karaoke lyrics over plain-only results when searching LRCLIB
- Eliminated 200-line UI-thread animator storm that caused lyrics lag/drift after long use
- Lyrics jump straight to live playback time when loading mid-song or switching tabs
- Healed stuck global lyrics offset & synced nudges live to Floating Mini-Lyrics (tap `0.0s` to reset)
- Tightened LRCLIB matching (`±8s` + strict title/artist check) with 5-min miss cache
- Fixed `Pulse` visualizer chip normalization

### Playback, DSP & Long-Session Stability
- Fixed ExoPlayer `2.5s` seek freeze so timeline & lyrics snap instantaneously
- Fixed Dual-Deck Crossfade DSP drop & buffer corruption via per-deck ownership tokens
- Stopped `512 KB/song` proxy RAM leak & hardened Smart Cache atomic writes
- Fixed MediaSession/headset Play, Wi-Fi↔Cellular recovery & low-RAM memory trimming
- Fixed Top Result intent matching (`remix` & `Post Malone`)
- Lowered Sing Mode normalizer cap to reduce pumping/hiss

### Audio, Visuals & Tools (v4.1–v4.1.1)
- Real Vocal Remover (Sing Mode), Slowed+Reverb/Lofi/8D, Spatial 3D Stage, Gapless Crossfade & Per-Device Audio Profiles
- Shareable `1080×1350` Lyrics & Song Cards, Floating Mini-Lyrics pill, Ambient Canvas & Playlist Cover Studio
- Lossless Clip & Ringtone Cutter, Live Download Queue Manager, Listening Timeline & Smart Storage Cleaner
- Home-feed startup flood fix (`26 → 4`), exact downloaded cover art & automatic What's New popup

---