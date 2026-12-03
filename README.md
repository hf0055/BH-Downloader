<div align="center">

# BH Downloader for Android

### Free all-in-one video downloader, HLS / m3u8 stream saver, torrent client, private browser, ad blocker and VPN for Android

[![Download APK](https://img.shields.io/github/v/release/hf0055/BH-Downloader?label=Download%20APK&style=for-the-badge&color=2f6fed)](https://github.com/hf0055/BH-Downloader/releases/latest)
![Android 7+](https://img.shields.io/badge/Android-7%2B-3ddc84?style=for-the-badge&logo=android&logoColor=white)
![32 and 64-bit](https://img.shields.io/badge/CPU-32%20%26%2064--bit-555?style=for-the-badge)
![Price: free](https://img.shields.io/badge/Price-Free-ff4f8b?style=for-the-badge)

**Download videos, music, files and torrents on Android: YouTube and 1,800+ sites, any web player (HLS / m3u8 / TS / DASH), 4K / 1080p / 720p or MP3, subtitles in any language, playlists, live streams. Free, no account, no sign-up.**

[**⬇ Download the latest APK**](https://github.com/hf0055/BH-Downloader/releases/latest) · [What's new](CHANGELOG.md) · [Screenshots](#screenshots) · [FAQ](#faq)

</div>

---

## Why BH Downloader?

Most Android downloaders do one thing. BH Downloader puts everything in one light app:

| | |
|---|---|
| 🎬 **Video downloader** | YouTube, Instagram, Facebook, TikTok, X (Twitter), Reddit, Vimeo, Dailymotion and 1,800+ more sites |
| 📡 **Stream saver** | Any video playing in a web page: HLS (`.m3u8`), MPEG-TS (`.ts`), DASH (`.mpd`), MP4, even when the site hides the link |
| 🎵 **MP3 converter** | MP3 at 320 / 192 / 128 kbps, or the original audio (M4A / Opus) |
| 💬 **Subtitles** | Every language the site has, plus automatic / translated ones, saved as `.srt` next to the video |
| 🧲 **Torrent client** | Magnet links and `.torrent` files, with DHT, trackers and peer exchange |
| 🌐 **Private browser** | Tabs, incognito, sleeping tabs, full-screen video, a **Download** button on every video |
| 🛡️ **Ad blocker** | 14 open block lists in the browser and phone-wide DNS blocking for every app |
| 🔐 **VPN** | V2Ray (VMess / VLESS / Trojan / Shadowsocks), WireGuard, SSH, HTTP / SOCKS proxies, subscriptions |
| 📲 **Nearby Share** | Send files and messages to a PC or another phone on the same Wi-Fi (LocalSend protocol) |
| 🔄 **Auto-update** | The app updates itself from this page; the download engine (yt-dlp) keeps itself fresh |

---

## Features in detail

### 🎬 Download any video, any quality
- **Share → "Download with BH"** from YouTube, Instagram or any app. BH reads the link first, then shows every quality with its **size**: 2160p 4K, 1440p 2K, 1080p (60 fps), 720p, 480p, 360p, 240p, 144p.
- **Audio only**: MP3 320 / 192 / 128 kbps, or the original audio track.
- **Several audio languages** (dubbed videos): choose which language you want.
- **Subtitles**: tick any languages (English, Urdu, Hindi, Arabic, Spanish…), including automatic and translated captions. They are saved as `.srt` files next to the video.
- **Playlists and channels**: see every video, tick the ones you want (or *Select all*) and choose one quality for all of them. A video link that is part of a playlist offers **Whole playlist** too.
- **Live streams**: record a live stream and stop whenever you like; what was recorded is saved.
- **Skip the choice**: optional, start in your default quality straight away.

### 📡 HLS / m3u8 / TS stream downloader (any web video player)
Many sites play video through a web player (hls.js, video.js, JW Player…) without a download button, often inside an iframe and from addresses without `.m3u8` in them. BH recognises the stream by its **content**, not its address, and has **its own HLS engine**:
- Every quality of the stream as **MP4** (pieces joined and converted) **or TS** (the stream exactly as it is).
- **File size for each quality**: exact when the server gives it, otherwise measured on pieces across the whole video and worked out from the **duration**. You always get a download option.
- Sends the same **Referer, Origin and cookies** as the player, so protected streams still download.
- **AES-128** encrypted streams, separate audio tracks, and pieces disguised as `.jpg` / `.png` images are all handled.
- **Pause and resume** continue where they stopped; 6 pieces download at the same time.
- DRM-protected video (Widevine) cannot be saved, and BH says so clearly.

### 📥 Download manager
- **Downloads list** with filters (All, Running, Paused, Done, Video, Music, Other), search, multi-select.
- **Sort**: newest, oldest, name, biggest, most done, running first.
- **At the same time: 1–4 downloads** at once, or one after the other.
- **Pause, resume, retry, restart, rename, update an expired link** (like IDM / ADM).
- **Moving progress bar** while a download gets ready, then the real progress, speed and time left.
- **Wi-Fi only**: on mobile data new downloads wait, and start by themselves on Wi-Fi.
- **Direct files** (zip, apk, pdf, mp3…) with up to 16 connections each (aria2).
- **Open in the right app**: videos in your player, music in your music app, APKs in the installer, a torrent folder opens its biggest video.
- Everything goes to **`Download/BH Downloader/`**, sorted into folders: `Video`, `Music`, `Documents`, `Compressed`, `Programs`, `Images`, `Torrents`.

### 🧲 Torrents
- A separate **Torrents** tab: magnet links (a copied magnet is used at once), `.torrent` files from the file picker, Share or a website.
- DHT, local peer discovery, peer exchange and a large tracker list for fast starts.
- **Bookmarks** with a *Torrent sites* folder for the sites you use.

### 🌐 Private browser
- Tabs, **incognito tabs** (no history, separate cookies), browsing history, desktop-site switch.
- **Sleeping tabs**: unused tabs sleep to save memory and battery and wake up when you open them.
- **Download pill on every video** plus a **⬇ N** button showing how many videos the page loaded.
- Videos you watch for 5 seconds are **read in advance**, so the qualities appear instantly when you tap Download.
- Search with DuckDuckGo (default), Brave, Startpage, Bing or Google.
- **No login needed**: YouTube and other sites keep their own recommendations for you through their cookies, which BH saves properly.
- **Bookmarks** with folders (Torrent sites, Movies, Other, and your own).

### 🛡️ Ad blocker and VPN
- **14 open block lists**: AdAway, StevenBlack, Peter Lowe, MVPS, AdGuard DNS, HaGeZi Pro, OISD big, EasyList, EasyPrivacy, AdGuard Mobile Ads, uBlock filters.
- **Phone-wide DNS ad blocker** for every app (choose all apps or only some).
- **VPN**: V2Ray (VMess, VLESS, Trojan, Shadowsocks via Xray-core), WireGuard, SSH tunnels, HTTP / SOCKS, subscriptions with automatic refresh and a ping test.

### ⚡ Light and fast
- **Battery saver** mode: fewer awake tabs, nothing read in advance.
- **Clean up** button: frees cache and temporary files and shows how much space was saved.
- Engines inside the app: **yt-dlp** (updates itself from the nightly channel when a site changes), **FFmpeg**, **aria2**.

---

## Screenshots

| Quality choice | Download button in the browser | Subtitles |
|:---:|:---:|:---:|
| <img src="docs/screenshots/01-quality-choice.png" width="240" alt="BH Downloader quality choice: 4K, 1080p, 720p and MP3 with file sizes"> | <img src="docs/screenshots/02-browser-download-button.png" width="240" alt="Download button on a video in the BH Downloader browser"> | <img src="docs/screenshots/04-subtitles.png" width="240" alt="Choose subtitle languages to download"> |

| HLS stream as MP4 or TS | Playlist download | Menu |
|:---:|:---:|:---:|
| <img src="docs/screenshots/05-hls-stream-mp4-ts.png" width="240" alt="HLS m3u8 stream download as MP4 or TS with sizes"> | <img src="docs/screenshots/06-playlist.png" width="240" alt="Download a whole YouTube playlist or chosen videos"> | <img src="docs/screenshots/07-side-menu.png" width="240" alt="BH Downloader side menu"> |

| Downloads | Sort and parallel downloads | Torrents |
|:---:|:---:|:---:|
| <img src="docs/screenshots/13-downloads.png" width="240" alt="Downloads list"> | <img src="docs/screenshots/15-sort-and-parallel.png" width="240" alt="Sort downloads and choose 1 to 4 at the same time"> | <img src="docs/screenshots/08-torrents.png" width="240" alt="Torrent downloader with magnet links and torrent files"> |

| Bookmarks | VPN and ad blocker | Settings |
|:---:|:---:|:---:|
| <img src="docs/screenshots/09-bookmarks.png" width="240" alt="Bookmarks with folders"> | <img src="docs/screenshots/10-vpn-ad-blocker.png" width="240" alt="Phone-wide ad blocker and VPN"> | <img src="docs/screenshots/11-settings.png" width="240" alt="Settings: Wi-Fi only, clean up, battery saver"> |

| Updates and engine | One ad a day |
|:---:|:---:|
| <img src="docs/screenshots/12-settings-updates.png" width="240" alt="App updates from GitHub and yt-dlp engine updates"> | <img src="docs/screenshots/14-daily-ad.png" width="240" alt="One short ad every 24 hours keeps BH free"> |

---

## Install

1. Open the [**latest release**](https://github.com/hf0055/BH-Downloader/releases/latest) on your phone and download the right file:
   - `BH-Downloader-Android-<version>.apk`: **Android 10 or newer** (most phones), smaller download
   - `BH-Downloader-Android-<version>-legacy.apk`: **Android 7, 8 or 9**, or older 32-bit phones
2. Open the file. If Android asks, allow **Install unknown apps** for your browser or file manager.
3. Open BH Downloader and allow **notifications** (to see download progress).
4. Share a link to **"Download with BH"**, or open the **Browser** in the menu and tap **Download** on any video.

**Requirements:** Android 7.0 or newer. On Android 7–9 and 32-bit phones everything works except the V2Ray / SSH VPN types (use WireGuard there).

**Updates:** BH checks this page by itself (at most twice a day) and asks before downloading a new version. You can also tap *Check for updates* in the menu.

---

## How BH stays free

BH Downloader has **no investors, no funding and no donations**. It runs only on ads, and it shows **just one short ad every 24 hours**:

- The ad never interrupts a download that is running.
- After you watch it, there are no more ads for 24 hours.
- No banners, no pop-ups while you browse, no paid version.

---

## FAQ

**Is BH Downloader free?**
Yes. Every feature is free, with no account and no sign-up. One short ad every 24 hours pays for it.

**Can it download YouTube videos in 4K and 1080p 60 fps?**
Yes, every quality YouTube offers, plus MP3, subtitles, playlists and live streams.

**How do I download a video from a site that has no download button?**
Open the site in BH's browser and play the video. Tap the **Download** pill on the video, or the **⬇** button. BH finds the stream (HLS m3u8, TS, DASH or MP4) and lets you save it as MP4 or TS.

**Why does an HLS video show "~" before the size?**
Some servers don't say how big a stream is. BH then measures pieces across the whole video and works the size out from the duration. It's usually within a few percent.

**Where are my files?**
In `Download/BH Downloader/` on your phone, sorted into Video, Music, Documents, Compressed, Programs, Images and Torrents. Reinstalling or updating BH does not touch them.

**A YouTube video stopped working. What do I do?**
Nothing: when a site changes, BH updates its download engine (yt-dlp) by itself and tries again. You can also tap *Settings → Download engine → Update now*.

**Does BH need root?**
No. Everything works on a normal phone, no root needed.

**Which APK do I download?**
Android 10 or newer: the normal APK. Android 7, 8 or 9, or an old 32-bit phone: the `-legacy` APK. Not sure? Settings → About phone shows your Android version.

**Is the source code available?**
No. This page hosts the app (APK releases), the change log and screenshots.

---

## Report a problem or ask for a feature

Open an [issue](https://github.com/hf0055/BH-Downloader/issues) and include the BH version (menu → Settings, at the bottom), your Android version and the link that failed.

---

## Privacy

No account, and your downloads and history stay on your phone. Read the full [privacy policy](PRIVACY.md).

---

## Please download responsibly

BH Downloader is a tool. Download only content you own, content that is free to download, or content you have permission to save. Respect the copyright and the terms of the sites you use. DRM-protected content is not supported.

---

<div align="center">

**BH Downloader** · created by **[HF0055](https://github.com/hf0055)**

If BH helps you, ⭐ star this page and share it with a friend.

<sub>Keywords: video downloader for Android, free YouTube downloader APK, YouTube to MP3, 4K video downloader, m3u8 downloader, HLS downloader, TS video downloader, stream downloader, Instagram reels downloader, TikTok downloader without watermark, Facebook video downloader, X / Twitter video downloader, playlist downloader, subtitle downloader, live stream recorder, torrent downloader Android, magnet link downloader, download manager like IDM / ADM, private browser with ad blocker, DNS ad blocker, V2Ray VPN Android, Snaptube alternative, Vidmate alternative, NewPipe alternative, Seal alternative.</sub>

</div>
