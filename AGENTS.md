# Repository Instructions

This file is the single source of truth for agent guidance in this repository. (`CLAUDE.md` imports this file.)

## Project Overview

- **JumpStart** is a Windows 11 fullscreen Start launcher built with Electron (`launcher/`, Electron `^33.4.11`, `electron-builder` `^25.1.8`) and an AutoHotkey v2 Windows-key hook helper (`winkey-helper/winkey.ahk`).
- The per-user NSIS installer is configured in `launcher/package.json` (`build.nsis`) and `launcher/installer.nsh`, outputting `dist/JumpStart-Setup.exe`.

## Repository Layout

- `launcher/` — Electron app (`main.js`, `preload.js`, `autostart.js`, `index.html`), PowerShell helpers (`list-store-apps.ps1`, `extract-icons.ps1`), default filter lists (`system.txt`, `ignore.txt`), tray icon (`tray.png`), NSIS include (`installer.nsh`), and `package.json`.
- `winkey-helper/winkey.ahk` — AutoHotkey v2 script compiled into `launcher/helper/JumpStartKeys.exe` (gitignored).
- `.github/workflows/release.yml` — GitHub Actions workflow that compiles the helper, builds the installer, and publishes releases on push to `main`.
- `NOW.md` — Session continuity bookmark (project marked complete as of 2026-11-02).
- `docs/AGENT_LOG.md` — Chronological log of agent sessions and decisions.

## Build, Run & Release

- **Prerequisites:** Windows 10/11, Node.js (v20+ per `README.md`; CI uses Node 22), and AutoHotkey v2 + `Ahk2Exe` when compiling the key helper.
- **Run locally:**
  ```powershell
  cd launcher
  npm install
  npm start
  ```
- **Build installer:**
  ```powershell
  cd launcher
  npm run dist
  ```
  `launcher/package.json` packages `launcher/helper/JumpStartKeys.exe` via `extraResources`, and `launcher/helper/` is gitignored. Compile `winkey-helper/winkey.ahk` to `launcher/helper/JumpStartKeys.exe` before running `npm run dist` (see `.github/workflows/release.yml` for the exact `Ahk2Exe.exe` command; `README.md` omits this step).
- **Tests:** No automated test or lint scripts exist in `launcher/package.json` (only `start` and `dist`).
- **Release workflow:** `.github/workflows/release.yml` runs on pushes to `main` except Markdown-only changes (`paths-ignore: ['**.md']`). It builds `dist/JumpStart-Setup.exe` with version `0.1.<run_number>` (package source version in `launcher/package.json` stays `0.1.0`) and publishes a GitHub release. Check the workflow before pushing non-Markdown changes to `main`.

## Validation & Scope

- Windows-specific launcher, registry (`HKCU\Software\Microsoft\Windows\CurrentVersion\Run`), PowerShell (`list-store-apps.ps1`, `extract-icons.ps1`), AutoHotkey helper, and NSIS installer behavior requires Windows runtime validation; always distinguish source inspection from runtime verification.
- Keep changes within the user's authorized scope.

## Session Continuity

- Read `NOW.md`, `README.md`, and `docs/AGENT_LOG.md` (plus `HANDOVER.md` or nested instruction files where present) at the start of every session before making changes.
- Respect `NOW.md`: the project is marked complete (2026-11-02); do not resume feature implementation unless explicitly directed.
- Update `NOW.md` (using fields `Doing`, `State`, `Next step`, `Blocked by`, `Updated`) when active project state changes, and append a concise entry to `docs/AGENT_LOG.md` before finishing any task. Base entries on verified findings and explicitly mark uncertainties.
