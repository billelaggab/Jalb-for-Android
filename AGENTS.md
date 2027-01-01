# AGENTS.md

Instructions for coding agents working in the **Jalb** repository: an Android (Flutter) app for downloading media and files using yt-dlp and gallery-dl.

## Current status

**Stage: preparation. Do not write app code or run `flutter create` until the owner explicitly asks for it.** Allowed now: editing documentation and repository files. The next stage is the technical prototype (Phase 0) in `docs/ROADMAP.md`.

Update this section when the project moves to a new stage.

## Project identity

- `applicationId` and Kotlin package: `com.dzair.jalb`.
- License: GPL-2.0-or-later. Start every source file with an `SPDX-License-Identifier: GPL-2.0-or-later` comment.

## Read before working

| If you are working on | Read |
|---|---|
| Anything | `docs/PRD.md` and `docs/ARCHITECTURE.md` |
| Python or the bridge | `docs/ENGINE.md` |
| UI | `docs/UI_UX.md` |
| A new dependency | `docs/LICENSING.md` |
| An architectural decision | `docs/decisions/` |

## Target layout

```text
lib/
  app/            # bootstrap, routing, theme
  core/           # shared utilities, errors
  features/<name>/{data,domain,presentation}/
  l10n/           # app_ar.arb, app_en.arb
pigeons/          # Dart <-> Kotlin interface definitions
android/app/src/main/
  kotlin/com/dzair/jalb/  # services, MediaStore, bridge
  python/jalb/    # wrapper around yt-dlp and gallery-dl
  jniLibs/<abi>/  # libqjs.so, libffmpeg.so, libffprobe.so
third_party/      # native binary build scripts and checksums
test/  integration_test/
```

## Commands (valid once the project exists)

```bash
flutter pub get
dart run pigeon --input pigeons/engine.dart
dart run build_runner build
dart format --output=none --set-exit-if-changed .
flutter analyze
flutter test
(cd android && ./gradlew testDebugUnitTest lint)
python -m pytest android/app/src/main/python/tests
flutter build apk --release --split-per-abi
```

## Binding rules

### Architecture
- `presentation` never calls native channels directly; it goes through a repository in `data`.
- `domain` does not depend on Flutter or any platform package.
- Do not write `MethodChannel` code by hand. All Dart/Kotlin communication is defined in `pigeons/`.
- Never call Python on the main thread.
- Never hand-edit generated files (`*.g.dart` and Pigeon output).

### Android
- Execute binaries only from `nativeLibraryDir`. Never download and execute binaries from the app data directory.
- Do not request `MANAGE_EXTERNAL_STORAGE`. Use MediaStore or SAF.
- Every native library must support 16 KB memory pages.
- Justify any new permission in the PR description and add it to `docs/PRIVACY.md`.

### Security
- Pass engine options as data structures (dicts); never build shell commands from user input.
- Never log cookies, tokens, or signed URLs.
- Sanitize file names and block path traversal (`..`).
- Never disable TLS certificate verification.
- Never commit secrets or signing keys.

### Out of scope (refuse to implement)
- Circumventing DRM or paywalls.
- Tracking, ads, or telemetry.

### Dependencies
- Pin Python packages exactly (`==`) in `build.gradle.kts`.
- Before adding any dependency, check that its license is compatible with `docs/LICENSING.md` and that it is maintained.
- Do not use the original `ffmpeg_kit_flutter` (retired).
- Check the documentation for the current version before using an API. Do not rely on memory for Flutter, yt-dlp, gallery-dl, or Android restrictions.

## Code style

- **Language:** all documentation, identifiers, comments, and commit messages are in English.
- Dart: `flutter_lints`, `snake_case` file names, no `dynamic` except at parsing boundaries.
- Import `package:material_ui/material_ui.dart`, not `package:flutter/material.dart`.
- Kotlin: official style; coroutines instead of manual threads.
- Python: 3.13, type hints, PEP 8.
- User-facing strings live only in ARB files (Arabic and English).

## Testing and delivery

- All new logic comes with a test. A bug fix starts with a test that reproduces it.
- CI tests never contact real sites; use recorded responses or a local server.
- Before opening a PR, run formatting, analysis, and tests, and update the docs and `CHANGELOG.md`.
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`.
- Work on a branch; do not push directly to `main`.
- If you could not verify something (for example, no device is available), say so explicitly.

## When to ask the owner

- Changing a decision recorded in `docs/decisions/`.
- Changing the license, `applicationId`, or signing key.
- Adding a sensitive Android permission or a network connection the user does not initiate.
