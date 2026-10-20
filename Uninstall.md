# Uninstall

Remove vid2gif from Settings → Apps → Installed apps.

## What is removed

The program, the Start Menu shortcut, the helper tools in `bin` (including ones the app downloaded itself, and any half-finished download), and `%LOCALAPPDATA%\vid2gif` (settings, logs, web view data).

Only the app's own files go:

- `bin` and the install folder are removed only when nothing else is left in them.
- In `bin`, only `yt-dlp.exe`, `ffmpeg.exe` and `deno.exe` are ever touched.

## What is kept

- The clips you made and your output folder are never removed.
- After a crash, a `.vid2gif-tmp-*` folder may be left in the output folder. It's safe to delete.

## All-users installs

Uninstalling clears `%LOCALAPPDATA%\vid2gif` only for the user who runs it. Other people who used the app on that PC can delete their own `%LOCALAPPDATA%\vid2gif` folder.
