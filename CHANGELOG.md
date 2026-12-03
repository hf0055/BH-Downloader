# What's new in BH Downloader

## 1.5.1 (December 2026)

### New
- **Older phones supported**: a second APK (`-legacy`) for **Android 7, 8 and 9** and **32-bit phones**. The in-app updater picks the right file for each phone.
- **New Nearby Share**:
  - an **On/Off** switch (Off hides the phone completely);
  - the **QR code opens a page in any browser**, so phones and PCs without BH can send files and messages to you and download files you share;
  - **copy buttons** for the IP, the code and the link, and the four connect actions in one row;
  - faster device finding: it announces several times, checks the list and scans the Wi-Fi by itself when nothing is found.

### Improved
- **Faster YouTube analysis**: YouTube's player data is cached instead of being fetched and solved again for every video, and the unneeded HLS list is skipped. Errors (private or removed videos) show at once.
- Streaming sites: addresses that are not real video streams are skipped quickly.

### Removed
- **Root mode** (hosts file). Phones that used it get a one-time **Remove** button to restore the normal hosts file.
- A site-specific reader for an unlicensed movie service.


## 1.5.0 (November 2026)

### New
- **HLS / m3u8 / TS streams from any web player**: BH has its own stream engine now.
  - It recognises a stream by its content, even inside iframes and when the address has no `.m3u8` in it.
  - Every quality is offered as **MP4 or TS**, each with its **file size**: exact when the server gives it, otherwise worked out from the duration.
  - It sends the player's Referer, Origin and cookies, and handles AES-128 encryption, separate audio tracks and pieces disguised as images.
  - Pause and resume continue where they stopped.
- **Subtitles in every language** the site has, plus automatic / translated captions, saved as `.srt` next to the video.
- **Audio language choice** for videos with several dubbed audio tracks.
- **Live stream recording**: stop it whenever you like and keep what was recorded.
- **Whole playlist** button when a shared video link is part of a playlist.
- **1–4 downloads at the same time** (in the Sort menu).
- **Sort** the downloads list: newest, oldest, name, biggest, most done, running first.
- **Edit, Update link and Restart** for any download (like IDM / ADM).
- **Wi-Fi only**: on mobile data new downloads wait and start by themselves on Wi-Fi.
- **Side menu** in place of the bottom bar, with a separate **Torrents** tab and **Bookmarks** with folders.
- **App updates from GitHub Releases**: BH checks by itself and asks before downloading.
- **Clean up** (frees cache and temporary files) and **Battery saver** mode.
- **One short ad every 24 hours** keeps BH free. It never interrupts a running download. No banners, no paid version.

### Improved
- A smaller, cleaner download list with thumbnails, a thin progress bar and one-line details.
- The progress bar moves while a download is getting ready, then shows the real progress.
- The browser **Download** pill works with one tap on every site. Videos watched for 5 seconds are read in advance, so qualities appear instantly.
- Browser cookies are saved properly: YouTube and other sites keep their own recommendations without a login.
- yt-dlp updates from the nightly channel and retries by itself when a site (YouTube) changes.

### Fixed
- The Download pill sometimes did nothing on a tap.
- Some links were saved as a web page instead of the video.

## 1.4
- Torrents: magnet links and `.torrent` files from websites, Share or the file picker are detected by themselves.
- Finished files open in the right app (player, music app, installer).
- Reading of videos on sites without a known reader (the page's own video addresses).

## 1.3
- A shared link is read first, then you choose the quality or MP3 (like Snaptube).
- DuckDuckGo is the browser's default search; 14 ad-block lists; root hosts-file mode.

## 1.0 – 1.2
- First versions: video downloads from YouTube and 1,800+ sites, MP3, direct files, built-in browser, VPN, Nearby Share.
