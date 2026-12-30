<h1 align="center">HLS Downloader</h1>

<p align="center">
  <strong>Windows desktop tool that connects to a user-prepared Chrome CDP session and saves HLS videos as highest-quality MP4</strong>
</p>

<p align="center">
  <a href="https://github.com/ForUltraplayer/hls-downloader/releases/latest"><img src="https://img.shields.io/github/v/release/ForUltraplayer/hls-downloader?label=Release&color=22c55e" alt="Latest Release"></a>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4" alt="Windows">
  <img src="https://img.shields.io/badge/Language-Python%203.10%2B-3776AB" alt="Python 3.10+">
  <img src="https://img.shields.io/badge/Requires-Chrome%20%C2%B7%20FFmpeg-555555" alt="Chrome and FFmpeg">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="README.md">한국어</a> · English<br>
  <a href="#highlights">Highlights</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#reference">Reference</a> ·
  <a href="#development-and-build">Development</a> ·
  <a href="#license">License</a>
</p>

---

Connects via CDP (Chrome DevTools Protocol) to a video session you opened and played in Chrome, downloads HLS playlists and TS segments, and muxes them into MP4 with FFmpeg.

Supports sequential queuing of multiple URLs and ships as a standalone `HLS_Downloader.exe` that requires no Python installation.

```text
Video page: https://video.example/watch/sample
Playlist:   https://cdn.example/sample/master.m3u8
Origin:     https://player.example
Referer:    https://player.example/
Folder:     D:\Videos
Output:     D:\Videos\sample.mp4
```

<sub>Origin and Referer default to empty, and no site URLs are bundled. The `.example` addresses above are placeholders illustrating format—use values matching the video page and player request logs.</sub>

> [!NOTE]
> **Supported scope & manual control**: Supports **completed, unencrypted MPEG-TS HLS** only (encrypted HLS, separate audio tracks, fMP4, byte-range playlists, and live streams are not supported). Download success is not guaranteed on all sites. The app never navigates, reloads, or clicks play/verification buttons automatically—use **Continue after playback** (**재생 후 계속**) when manual playback is needed.

## Highlights

- **Dedicated Chrome CDP profile**: Launches Chrome with an isolated profile (`%USERPROFILE%\chrome-debug`, port `9222`) to preserve logins and cookies without modifying your default Chrome profile.
- **Two download modes**: **Existing site mode** (**기존 사이트 방식**) reads `videoPlayerConfig` or `playlist.html` / `video.html` requests, while **Generic HLS · m3u8** (**일반 HLS · m3u8**) inspects `.m3u8` URLs, completed request logs, and HLS MIME responses received after attach.
- **Automatic highest-quality selection**: Picks master playlist variants by resolution (width×height) → `BANDWIDTH` → `AVERAGE-BANDWIDTH` → first entry with a log notice. Ad vs. main-video playlist candidates are selected by the user.
- **Passive page-header detection**: **Apply page headers** (**페이지 헤더 적용**) locates the frame with an actual `.m3u8` request—including out-of-process iframes—without sending any new HTTP requests.
- **Sequential queue & standalone EXE**: Processes links in order and moves to the next URL on individual failures. `HLS_Downloader.exe` runs without Python and saves Origin, Referer, and output folder to `headers.json`.

## Installation

Requires Windows, Google Chrome, and FFmpeg.

- **Prebuilt executable**: Download `HLS_Downloader.exe` or `HLS_Downloader.zip` from [GitHub Releases](https://github.com/ForUltraplayer/hls-downloader/releases/latest). Python is not required.
- **From source**: Install Python 3.10+, Tkinter, and the packages in `requirements.txt`, then launch via `run.cmd` or `python hls_downloader.py`.

## Quick Start

1. Click **Open Chrome** (**Chrome 열기**), or reuse a Chrome instance already launched with CDP port `9222`.
2. Open the video page manually in Chrome, complete any checks or ads, and start playing the actual video.
3. Enter video page URLs or playlist URLs, one per line.
4. Select **Existing site mode** (**기존 사이트 방식**) or **Generic HLS · m3u8** (**일반 HLS · m3u8**).
5. Enter Origin and Referer. In generic HLS mode, click **Apply page headers** (**페이지 헤더 적용**) to look up values from the document/iframe that requested the playlist.
6. Choose an output folder and click **Download queue** (**대기열 다운로드**).

Format Origin as `https://player.example` and a root Referer as `https://player.example/`. Any detailed Referer path you enter is kept as typed.

## Reference

<details>
<summary><strong>Download modes &amp; header rules</strong></summary>

- **Existing site mode**: Uses `videoPlayerConfig` in the document/iframe or request logs for `playlist.html` / `video.html`.
- **Generic HLS**: Checks `.m3u8` URLs, completed request URL logs, and HLS MIME responses received after attachment. Users choose between ad and main-video candidates; quality within the same video is chosen automatically.
- **Highest-quality selection**: Prefers higher resolution (width×height) in the master playlist, breaking ties by `BANDWIDTH`. Without resolution metadata, compares `BANDWIDTH` (falling back to `AVERAGE-BANDWIDTH` when missing or invalid). If no quality metadata exists, uses the first entry and logs a notice. A directly entered media playlist has no alternate variants and downloads as-is.
- **Apply page headers**: Finds frames with actual `.m3u8` request logs. Prompts you to pick when multiple players exist, and logs a notice when no record is found.
- **Out-of-process iframes**: Verifies the CDP parent target ID so only frames belonging to that tab are inspected. Header detection sends no new HTTP requests.
- **Referer policy**: Cross-origin Referer uses player origin + `/` to match Chrome's default policy; same-origin keeps the detailed path. Sites requiring custom policies or extra authentication need separate handling.
- **Open-tab & context requirements**: Detail URLs require a matching open tab in Chrome. Direct playlist URLs use the browser context where a document/iframe for that Origin is open.
- **Request engine & log masking**: Downloads use `page.request`, sharing the browser context's cookies (not identical to Chrome's native network stack). Query strings are kept on real requests and masked in error logs; segment format is not inferred from the playlist extension.

</details>

<details>
<summary><strong>Queue, output files &amp; Chrome profile</strong></summary>

**Queue behavior**

- Processes links sequentially in input order; individual failures are logged and processing continues with the next link.
- **Stop** (**중지**) cancels the active job and remaining queue; an in-flight request may take up to 60 seconds to finish.
- One queue shares mode, headers, and output folder. Split links that need different settings into separate queues.

**Output & persistence**

- Saves MP4 files directly into the chosen folder. Filenames derive from the input URL (up to 10 characters excluding extension), adding numeric suffixes on collisions to keep existing files intact.
- Deletes temporary chunks and TS files after success so only the MP4 remains; keeps intermediate files on failure or stop.
- Click **Open folder** (**폴더 열기**) to open the destination in File Explorer.
- Origin, Referer, and output folder are persisted to `headers.json` next to the executable and restored on next launch. The output folder is remembered even when headers are empty; user settings files are excluded from release ZIPs and Git.
- Completion and error statuses are reported only through the log panel and status display.

**Chrome profile**

- **Open Chrome** launches installed Chrome with `--remote-debugging-port=9222` and a separate `%USERPROFILE%\chrome-debug` user data directory.
- This profile is reused to keep logins and settings. Stopping a download job never closes Chrome.
- Attaching CDP directly to the default Chrome data directory is not provided ([Chrome documentation](https://developer.chrome.com/blog/remote-debugging-port)).

</details>

## Development and Build

Requires Python 3.10+, Tkinter, and FFmpeg (plus FFprobe for Chrome integration verification).

```powershell
python -m pip install -r requirements.txt
python hls_downloader.py
python -m unittest discover -s tests
python tests/verify_chrome.py --work-dir C:\Temp\hls-fixture
```

Integration tests run against a localhost fixture server using a dedicated port and profile isolated from your Chrome session. They verify audio/video MP4 creation, iframe headers, sequential queuing, failure/stop handling, and settings persistence without contacting external video sites.

```powershell
python -m pip install pyinstaller
powershell -NoProfile -File build.ps1 -BuildDirectory C:\Temp\hls-build
```

User settings, browser profiles, cookies, logs, downloads, and build outputs are excluded from Git.

## License

Distributed under the [MIT](LICENSE) License.
