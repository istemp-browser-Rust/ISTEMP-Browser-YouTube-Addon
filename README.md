# YouTube add-on for ISTEMP Browser

An optional add-on for [ISTEMP Browser](https://github.com/istemp-browser-Rust/ISTEMP-Browser). With it, the YouTube card in the browser's Tools panel can save a video as MP3 or MP4.

## Please read first

Only download videos you made yourself, that are free to use (for example under a Creative Commons licence), or that you have permission to download. YouTube's terms of service do not allow other downloads. What you download is your own responsibility.

## Install

1. Install [ISTEMP Browser](https://github.com/istemp-browser-Rust/ISTEMP-Browser/releases/latest), version 0.15.0 or newer.
2. Download **ISTEMP-Browser-YouTube-Addon-1.0.0.exe** from the [latest release](../../releases/latest) and run it. The installer finds the browser by itself. For the portable copy, choose the folder that has `ISTEMP Browser.exe` in it.
3. In the browser, open the Tools panel, paste a link in the YouTube card and press Download.

The add-on stays when the browser is updated. To remove it, use Windows Settings > Apps.

The installer is not code-signed yet, so Windows SmartScreen may show a warning. The release notes list its SHA-256, so you can check your download.

## What is in it

| Program | Licence | Source code |
| --- | --- | --- |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) 2026.12.12 | Unlicense | [yt-dlp](https://github.com/yt-dlp/yt-dlp/releases/tag/2026.12.12) |
| [FFmpeg](https://ffmpeg.org) 9.1, [gyan.dev](https://www.gyan.dev/ffmpeg/builds/) essentials build, unchanged | GPL 3 | [ffmpeg-9.1.tar.xz](https://ffmpeg.org/releases/ffmpeg-9.1.tar.xz) |
| [Deno](https://deno.com) 2.9.10 | MIT | [deno](https://github.com/denoland/deno/releases/tag/v2.9.10) |
| Python 3.13, in a small helper program | PSF | [python.org](https://www.python.org/downloads/source/) |

The full licences are in [LICENSES.txt](LICENSES.txt), and the libraries inside FFmpeg in [FFMPEG-README.txt](FFMPEG-README.txt).

Not affiliated with or approved by YouTube or Google.
