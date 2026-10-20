# Install

1. Run `vid2gif-<version>.msi`. It isn't code-signed, so Windows SmartScreen may say it "protected your PC". Click **More info**, then **Run anyway**.
2. Choose **Install just for you** (default, no administrator rights) or **Install for all users of this machine** (Windows asks for an administrator).
3. Keep the suggested folder or pick your own. Just for you: `%LOCALAPPDATA%\Programs\vid2gif`. All users: `C:\Program Files\vid2gif`.
4. To use your own yt-dlp, ffmpeg or deno, open **Customize** and untick it. Each description warns it may not work if the version differs from the one vid2gif was tested with.

The installer adds a Start Menu shortcut and an entry in Settings → Apps → Installed apps, and puts the ticked tools in `<install folder>\bin`. An unticked tool is found on your PATH instead.

## Upgrading

Install a newer MSI. It upgrades in place, replaces the tools with its own, and keeps your settings.

## All-users installs

There is one shared copy of the tools, and only administrators can change it. If a standard user is told the helper files couldn't be set up (a tool in neither `bin` nor PATH), an administrator can run **Repair** on vid2gif in Installed apps.

## Silent install

`msiexec /i vid2gif-<version>.msi /qn` installs everything. To choose tools, add `ADDLOCAL=Main,ToolYtDlp,ToolFfmpeg,ToolDeno` with only the ones you want.
