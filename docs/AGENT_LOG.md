# Agent Log

## 2026-11-30 — Unify Agent Docs & Initial Project Baseline
- **Agent used:** Gemini 4 Hydrogen (High)
- **Summary of changes:**
  - Audited `AGENTS.md` and `CLAUDE.md` against `launcher/package.json`, `launcher/main.js`, `launcher/installer.nsh`, `winkey-helper/winkey.ahk`, `.github/workflows/release.yml`, `.gitignore`, `README.md`, and `NOW.md`.
  - Consolidated verified project, layout, build/release, validation, and session-continuity guidance into `AGENTS.md` as the single source of truth.
  - Replaced `CLAUDE.md` with an `@AGENTS.md` import pointer.
  - Created `docs/AGENT_LOG.md` to establish an ongoing session log.
- **Current project state:**
  - JumpStart is a Windows 11 Electron launcher (`launcher/`) with an AutoHotkey v2 Windows-key helper (`winkey-helper/winkey.ahk`) and NSIS per-user installer (`launcher/installer.nsh`).
  - Per `NOW.md`, the project was declared complete on 2026-11-02 (latest release `v0.1.5` at `c6ee6ee`; `launcher/package.json` remains `0.1.0` with CI injecting `0.1.<run_number>`).
- **Gotchas / Decisions:**
  - Dropped the legacy rule requiring identical `AGENTS.md` and `CLAUDE.md` contents so `AGENTS.md` serves as the single source of truth.
  - Flagged that `launcher/package.json`'s `npm run dist` requires `launcher/helper/JumpStartKeys.exe` (gitignored, compiled from `winkey-helper/winkey.ahk`), which `README.md` omits.
  - No automated test or lint scripts exist in `launcher/package.json`; runtime behavior requires Windows validation.
- **Next steps:**
  - Review changes on `chore/unify-agent-docs` before merging to `main` (Markdown-only changes are ignored by `.github/workflows/release.yml`).
