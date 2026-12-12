# Elden AIO: beta builds

Elden AIO is a companion app for **Elden Ring** on Windows, for vanilla and Seamless Co-op. It reads your save file and, when allowed, the running game. It then shows a live dashboard on this PC, a second monitor or your phone: map, stats, progress, builds, routes, boss briefs, session history and automatic save backups.

This repository only hosts the release builds. It has no source code.

## Download

Get the latest build from **[Releases](https://github.com/elc890/Elden_Aio-releases/releases/latest)**:

- `Elden-AIO-<version>-setup.exe`: a one-click installer for your Windows user. No admin rights needed.
- `Elden-AIO-<version>-portable.zip`: unzip it anywhere and run `elden-aio.exe`.
- `SHA256SUMS.txt`: checksums. In PowerShell, check one with `Get-FileHash <file>`.
- `TESTER_NOTES.txt`: what to test, and known issues.

To get notified of new builds, click **Watch → Custom → Releases**.

## Before you run it

- **SmartScreen:** the beta is not code-signed, so Windows may say "Windows protected your PC". Click **More info**, then **Run anyway**.
- **Easy Anti-Cheat:** while EAC is running, Elden AIO only reads your save file from disk. It never touches the game process. Live features (map marker, live stats, adding items) need EAC off: play offline, or through Seamless Co-op.
- **Never take an edited save onto FromSoftware's official online servers.** If you do, you're on your own.
- Back up `%APPDATA%\EldenRing` before trying the save editor. The app also backs up your save automatically before every write.

## Feedback and support

Report bugs, share feedback and get help on Discord: **https://discord.gg/9TBHs7HQZ9**

## License

Elden AIO is licensed under GPL-3.0-or-later (see `LICENSE`). Some bundled game data is used by permission of its authors and is not covered by the GPL. See `THIRD_PARTY.md` in each release.
