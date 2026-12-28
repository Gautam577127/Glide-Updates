# Glide — Android Music Player

Fast, modern **offline + online Android music player** crafted by **Gautam Yadav** — synced lyrics, artwork-adaptive visualizers, customizable glass/solid themes, and RSA-2048 signed OTA updates.

---

## Download Stable Release — **Glide v3.2.10**

**[Download Glide-v3.2.10-signed.apk](https://github.com/Gautam577127/Glide-Updates/releases/download/latest-ota/Glide-v3.2.10-signed.apk)**  
Release page: **[https://github.com/Gautam577127/Glide-Updates/releases/latest](https://github.com/Gautam577127/Glide-Updates/releases/latest)** • Pinned backup: **[v3.2.10 Stable](https://github.com/Gautam577127/Glide-Updates/releases/tag/stable-v3.2.10)**

| Detail | Value |
| :--- | :--- |
| **Version** | `v3.2.10` (`versionCode 330`) — **STABLE** |
| **UI Build** | `#330` |
| **Updated** | `2026-12-28` |
| **Direct APK** | [Glide-v3.2.10-signed.apk](https://github.com/Gautam577127/Glide-Updates/releases/download/latest-ota/Glide-v3.2.10-signed.apk) |
| **APK SHA-256** | `e23523a34a1d534496740353bdd23d490ba4a83bbc16e946e9f1882507b27033` |

### What's in Stable Release v3.2.10
- Auto-upgrade downloaded songs: Liked Songs updates from online to offline automatically, and playing any downloaded song plays the local offline copy across all views and queues
- Fixed edge cases in like migration (no ghost online likes on toggle, older-APK fallback preserves likes, local URI guard in mixed queue, consistent online URIs, lyrics position reset on offline track switch)
- Clean Settings → Updates page showing only update status, actions, and What's New
- Instant notification controls (FLAG_RECEIVER_FOREGROUND + synchronous dispatch), Android 11 Go Edition notification self-heal, MediaControlReceiver resurrection, Song metadata fix, and +300ms lyrics timing with fixed -0.2s/+0.2s nudge buttons

---

## Features
- **Offline & Online Playback** — Local folders, playlists, Liked Songs, and fast online streaming with 512 KB pre-buffer, 16 KB first-packet delivery, and automatic recovery.
- **Spotify-Style Home & Creators** — Up to 18 creators on Home, **View All** catalog with live search, optional instant Taste chips, plus **Latest Releases** and **Public Playlists** from your creators.
- **Synced Lyrics & Visualizers** — Hand-to-hand timeline-seek sync, reliable **Resync** reload, 4 studio visualizers (Halo, Bars, Silk Wave, Pulse), 5-band EQ, and speed control.
- **Notification & Inbuilt Player Controls** — Persistent Quick Settings/lockscreen card plus customizable mini-player buttons, progress bar, `±10s` skip, remaining time, and auto-expand.
- **Downloads & Smart Security** — Parallel 6-way downloads with HD art & lyrics, local Spotify playlist snapshots, RSA-2048 + SHA-256 verification, release keystore pinning, and same-build SHA-256 update detection.

---

## Install
1. Tap **[Download Glide-v3.2.10-signed.apk](https://github.com/Gautam577127/Glide-Updates/releases/download/latest-ota/Glide-v3.2.10-signed.apk)** on your Android phone.
2. Open the `.apk` file and allow **"Install unknown apps"** if prompted.
3. Future updates arrive automatically inside **Settings → Updates & General**.
