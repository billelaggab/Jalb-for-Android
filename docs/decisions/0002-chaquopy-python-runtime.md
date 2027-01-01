# 0002: Chaquopy to run both engines

- **Status:** Proposed (to be accepted after Phase 0)
- **Date:** 2027-01-01

## Context
yt-dlp and gallery-dl are both written in Python. We need one runtime that runs both on Android.

## Alternatives
| Alternative | Why not |
|---|---|
| `youtubedl-android` | Wraps yt-dlp only, and its GPL-3.0 license is incompatible with gallery-dl |
| External Termux | Poor installation experience |
| Remote server | Cost and privacy |
| `serious_python` | Not evaluated in depth; revisit if Chaquopy fails |

## Decision
Chaquopy 17.2 with CPython 3.13.

## Consequences
- Direct calls from Kotlin, and packages managed by pip at build time.
- Larger APK.
- Python 3.13 on Chaquopy is limited to 64-bit ABIs (to be confirmed in Phase 0).
