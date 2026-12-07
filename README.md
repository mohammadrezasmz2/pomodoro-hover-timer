# Pomodoro Timing — Windows Focus Timer, Notes & Habit Tracker

Pomodoro Timing is a Windows desktop productivity app built with Electron. It
runs locally, stays available from the system tray, and combines Pomodoro
timers with notes, reminders, habit tracking, daily tasks, weekly summaries,
and calendar/statistics views.

> فارسی: [README.fa.md](README.fa.md)

## Download for Windows

[![Download Pomodoro Timing for Windows x64](https://img.shields.io/badge/Download-Windows%20x64-2ea44f?style=for-the-badge)](https://github.com/mohammadrezasmz2/pomodoro-hover-timer/releases/download/v1.7.4/Pomodoro-Timing-1.7.4-Windows-x64.zip)

**[Download v1.7.4 — Windows x64](https://github.com/mohammadrezasmz2/pomodoro-hover-timer/releases/download/v1.7.4/Pomodoro-Timing-1.7.4-Windows-x64.zip)**

[Release notes](https://github.com/mohammadrezasmz2/pomodoro-hover-timer/releases/tag/v1.7.4) · [SHA-256 checksum](https://github.com/mohammadrezasmz2/pomodoro-hover-timer/releases/download/v1.7.4/Pomodoro-Timing-1.7.4-Windows-x64.zip.sha256)

1. Download the portable ZIP and extract **all** its contents into a folder.
2. Open `Run.bat` to start the app.
3. Optionally run `Install.bat` to create Desktop and Windows Startup shortcuts.

The portable package includes Electron. You do not need to install Node.js or npm
to run it. The **Source code** archives on the release page are for development.

## Features

- Multiple Pomodoro timers with editable duration, goal, progress, and task name
- Manual opening from the tray icon, Windows Start menu or `Ctrl+Alt+P`
- Optional top-center hover in Settings (off by default), with multi-monitor support
- Three named note tabs with separate text backups and daily repeating reminders
- Horizontal window positioning with the ↔ handle, restored after restart
- Quick show/hide shortcut: `Ctrl + Alt + P`
- System-tray operation and optional Windows autostart
- Daily notes saved locally in the user's Documents folder
- Daily task list and habit tracker
- Weekly productivity summary and statistics/calendar view
- Reminder system
- Persian and English interface
- Persian, Gregorian, and Hijri date display options
- Dark and light themes
- No backend or cloud account required

## Platform

The current application and packaging scripts target **Windows x64**. The app
source is Electron/HTML/CSS/JavaScript, but Windows-specific behavior such as
PowerShell-based Start-menu detection means other desktop platforms are not
currently supported without changes.

## Development

Requirements:

- Node.js 22.12 or newer (Node 24 is recommended for development)
- npm
- Windows for testing Windows-specific behavior

```bash
npm ci
npm start
```

Electron is pinned to `44.4.3`. Development and Windows packaging both read the
version from package.json; package-lock.json locks the development dependencies.

## Static checks

```bash
npm run check
```

This validates JavaScript syntax and verifies that required application files
are present.

## Build a Windows portable ZIP

On Windows:

```powershell
npm run build:windows
```

or directly:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/build-portable.ps1
```

The build script downloads the official Electron version pinned in package.json,
checks its SHA-256 against the official SHASUMS256.txt,
copies this repository's app source into it, preserves Electron/Chromium
license files, adds the supplied Windows launcher scripts, and writes a release
ZIP plus SHA-256 checksum to `dist/`.

## GitHub Actions

- **CI** checks the repository on pushes and pull requests.
- **CodeQL** performs JavaScript security analysis.
- **Windows Build / Release** creates a portable Windows ZIP. A tag such as
  `v1.7.4` also creates a GitHub Release and attaches the ZIP and checksum.
- **Dependabot** checks the Electron development dependency and GitHub Actions.

## Data and privacy

Application data is stored locally under the user's Documents folder in
`Pomodoro Timing`. The source in this repository does not require a server-side
API or account to operate.

## Repository layout

```text
.
├─ main.js                 Electron main process
├─ preload.js              context-isolated renderer bridge
├─ _startwatch.ps1         Windows Start-menu watcher
├─ renderer/               HTML/CSS/renderer JavaScript
├─ build/                  application icons
├─ packaging/windows/      launcher/install helper scripts
├─ scripts/                checks and portable build script
└─ .github/                CI, release, security, issue/PR templates
```

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md), the
[Code of Conduct](CODE_OF_CONDUCT.md), and [SECURITY.md](SECURITY.md) before
submitting changes.

## License

Pomodoro Timing is released under the [MIT License](LICENSE).
Third-party attribution is listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Reliability and testing

Unzip each new release into a new folder. Data remains in Documents\Pomodoro Timing;
make a copy of that folder before upgrading. The primary JSON is written atomically;
pomodoro-data.json.bak keeps the previous valid snapshot. Restart.bat requests a
graceful save and restart. If saving fails, the app stays open and shows an error.

Running timers count time during sleep and while the app is closed. Pause a timer
to exclude that time. Deadlines use the system clock: changing the clock forward
can complete a timer early; moving it backward never increases the displayed time
but can delay the deadline. Each completed interval is recorded once.

```bash
npm run check
npm test
# Windows, after npm ci:
npm run test:electron
```

CI runs behavior tests and an isolated real Electron launch/quit/restore test on
Windows. Manual checks for Start-menu integration, audio, sleep and physical
monitor/DPI combinations are listed in [docs/TESTING.md](docs/TESTING.md).

See [the Persian quick guide](docs/USER_GUIDE.fa.md) for everyday use and backups.

## Related projects

If this project is useful to you, consider starring it on GitHub, sharing it with someone who would benefit, or sending constructive feedback via [Issues](https://github.com/mohammadrezasmz2/pomodoro-hover-timer/issues).

- [vinyl-tray-player](https://github.com/mohammadrezasmz2/vinyl-tray-player) — Local Windows music player with a turntable-style interface.
- [QR-Clip](https://github.com/mohammadrezasmz2/QR-Clip) — Offline QR text transfer for quick notes and links.

[Browse all projects](https://github.com/mohammadrezasmz2?tab=repositories)
