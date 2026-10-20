# vid2gif

Paste a video link, pick the moment, and get a GIF, animated WebP, MP4 or MOV. This wiki covers the Windows desktop app. For the command line, see the [README](https://github.com/noktoa/vid2gif#readme).

## Get it

The [releases page](https://github.com/noktoa/vid2gif/releases) has:

- `vid2gif-<version>.msi`, the installer. See [Install](Install).
- `vid2gif-app.exe`, a single file you can run from any folder.

On current Windows 10 and 11 neither needs anything installed first (the window uses WebView2, which ships with Windows).

## Helper tools

vid2gif uses yt-dlp, ffmpeg and deno (about 270 MB) to fetch and encode clips.

- The MSI includes them, so installing needs no network.
- The plain .exe downloads them on first launch, once, with a progress screen.

The app looks in its `bin` folder first, then on your PATH, so tools you already have work too. A copy in `bin` has to be the pinned version; one found only on PATH is used whatever its version. If it isn't the pinned version, the troubleshooting log says so, and an untested version may fail.

## Where things live

| What | Where |
|---|---|
| Settings, logs, web view data | `%LOCALAPPDATA%\vid2gif` |
| Helper tools | a `bin` folder next to the app (set the `VID2GIF_BIN` environment variable to move it) |

## Pages

- [Install](Install)
- [Uninstall](Uninstall)
- [Troubleshooting](Troubleshooting)
