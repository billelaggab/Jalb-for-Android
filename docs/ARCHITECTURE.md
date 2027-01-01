# Architecture

## Overview

```mermaid
flowchart TB
  UI[Flutter UI + Riverpod] --> REPO[Repositories]
  REPO --> DB[(Drift / SQLite)]
  REPO <-->|Pigeon| HOST[Kotlin: main process]
  HOST <-->|Binder IPC| SVC[Kotlin: download service in :engine process]
  SVC --> PY[Chaquopy / CPython 3.13]
  PY --> YT[yt-dlp]
  PY --> GD[gallery-dl]
  YT --> QJS[libqjs.so]
  YT --> FF[libffmpeg.so]
  SVC --> MS[MediaStore / SAF]
```

## Layers
- **Dart:** organized by feature, with `presentation`, `domain`, and `data` layers. Riverpod for state management, Drift for storage.
- **Kotlin:** download lifecycle, notifications, file moves, and share handling.
- **Python:** a thin wrapper around both engines that maps their events to one contract ([ENGINE.md](ENGINE.md)).

The **source of truth** for task state is a database owned by, or synchronized with, the native layer, because downloads continue without the Flutter engine. The design is settled in Phase 0 and recorded in an ADR.

## Android constraints

| Constraint | Design impact |
|---|---|
| No executing files from the app data directory (API 29+) | `qjs`, `ffmpeg`, and `ffprobe` are packaged as `lib*.so` in `jniLibs` with `useLegacyPackaging = true` |
| Time limit on `dataSync` foreground services (Android 15+) | User-Initiated Data Transfer jobs on API 34+, foreground service on older versions |
| Scoped storage | Download to an app temp folder, then move to MediaStore or a SAF folder |
| Notification permission (API 33+) | Request it at the first download |
| 16 KB memory pages | Build all native libraries with suitable alignment |

## Concurrency and cancellation
- A separate `:engine` process isolates engine crashes from the UI.
- Cancellation is cooperative: a cancel token checked in progress hooks, plus termination of FFmpeg child processes.
- Killing the `:engine` process is a last resort because it interrupts all running tasks; the others are resumed afterwards.
- Default limit: two concurrent tasks.

## Risks

| Risk | Mitigation |
|---|---|
| Site changes break extractors | Update engines without shipping a new APK |
| `qjs` does not run on some devices | Test early on real hardware; `minSdk` may need to be raised |
| Missing native Python packages for the chosen Python version | Check all dependencies in Phase 0 |
| Large APK | Split per ABI, build a minimal FFmpeg |
| License conflict | [LICENSING.md](LICENSING.md) |
