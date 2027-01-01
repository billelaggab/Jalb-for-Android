# Roadmap

## Preparation (current)
- [x] Documentation and repository files
- [x] Choose the license (GPL-2.0-or-later)
- [x] Choose the `applicationId` (`com.dzair.jalb`)
- [ ] Owner approves the distribution channels
- [ ] Create the GitHub repository, enable private vulnerability reporting, and protect `main`

## Phase 0: technical prototype
The goal is to retire the main risks before building the UI. **Do not move on until it succeeds on a real arm64 device.**
- [ ] Flutter + Chaquopy import yt-dlp and gallery-dl
- [ ] `qjs` runs and yt-dlp solves the YouTube challenge
- [ ] FFmpeg merges separate video and audio streams
- [ ] gallery-dl downloads an image gallery
- [ ] Progress and cancellation work across the bridge
- [ ] Measure APK size and engine startup time
- [ ] Verify 16 KB alignment
- [ ] Fix the final `minSdk`

## Phase 1: core
Queue, database, background service, storage, notifications.
**Acceptance:** a download completes after the UI is closed and the file appears on the device.

## Phase 2: MVP
Requirements F1-F9, Arabic and English, error handling.
**Acceptance:** the success criteria in [PRD.md](PRD.md).

## Phase 3: version 1.0
F10-F13, licensing resolved, signing, release pipeline, in-app license notices.
