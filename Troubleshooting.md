# Troubleshooting

## Turn on logging

In the app, go to Settings → Troubleshooting. From then on the app writes one log file per run to `%LOCALAPPDATA%\vid2gif\logs` and keeps the newest 5.

The log includes the video links you used, so look through it before you send it with a bug report. Report bugs on the [issues page](https://github.com/noktoa/vid2gif/issues).

## Helper tools missing or the wrong version

- A copy in the app's `bin` folder must be the pinned version. One found only on your PATH is used whatever its version, and the log says so if it differs. A version vid2gif wasn't tested with may fail.
- If a standard user is told the helper files couldn't be set up after an all-users install, an administrator can run **Repair** on vid2gif in Installed apps. See [Install](Install#all-users-installs).
- With the plain `vid2gif-app.exe`, the tools download on first launch. If that fails, check your connection and relaunch.

## Leftover files

If a clip was interrupted by a crash, a `.vid2gif-tmp-*` folder may be left in your output folder. It's safe to delete.
