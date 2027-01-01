# Product requirements

## Goal
A simple, reliable Android tool: the user pastes or shares a link and gets the file on their device.

## Users
- Casual users who want to save a video or images in as few taps as possible.
- Advanced users who want control over formats, file name templates, and cookies.

## Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| F1 | Enter a link by pasting or via Share | MVP |
| F2 | Analyze the link and show title, thumbnail, and formats | MVP |
| F3 | Download video at a chosen quality, or audio only | MVP |
| F4 | Download an image or gallery with item selection | MVP |
| F5 | Download a direct file with resume | MVP |
| F6 | Queue: pause, resume, cancel, retry | MVP |
| F7 | Background download with progress notification | MVP |
| F8 | Download history with open, share, and delete | MVP |
| F9 | Choose the save folder | MVP |
| F10 | In-app engine updates with checksum verification | 1.0 |
| F11 | Playlists | 1.0 |
| F12 | Import a cookies file | 1.0 |
| F13 | File name templates, subtitles, and metadata | 1.0 |
| F14 | Speed limit, Wi-Fi only downloads, and proxy | Later |

"Pause" in yt-dlp and gallery-dl means cancelling the operation and later resuming from partial files, which not every site supports.

## Non-functional requirements
- Android 7.0 (API 24) and above, provisionally; to be confirmed in Phase 0.
- ABIs: `arm64-v8a`, plus `x86_64` for the emulator.
- The UI never freezes during analysis or download.
- Arabic and English, RTL support, light and dark themes.
- No telemetry, accounts, or intermediary server.
- APK size per ABI: measure in Phase 0, then set a ceiling.

## Out of scope
DRM, paywalls, an iOS version, Google Play publishing, an advanced media player, and a built-in browser.

## MVP success criteria
- Starting a download takes at most two taps after analysis of a shared link.
- Downloads continue after the UI is closed.
- Files appear in the gallery or file manager without a broad storage permission.
- Error messages are understandable, and technical details can be copied.

## Decided
- `applicationId`: `com.dzair.jalb` ([ADR 0005](decisions/0005-application-id.md)).
- Project license: GPL-2.0-or-later ([ADR 0004](decisions/0004-license.md)).

## Open decisions
1. Resolving the gallery-dl and Apache-2.0 compatibility issue ([LICENSING.md](LICENSING.md)).
2. Distribution channels ([RELEASE.md](RELEASE.md)).
