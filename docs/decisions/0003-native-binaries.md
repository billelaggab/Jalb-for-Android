# 0003: Bundle QuickJS-NG and FFmpeg as executables

- **Status:** Proposed
- **Date:** 2027-01-01

## Context
- Since yt-dlp 2025.11.12, full YouTube support requires an external JavaScript runtime.
- yt-dlp invokes FFmpeg as an external process.
- The original `ffmpeg-kit` is retired, its successor `FFmpegKitNext` is distributed as source only, and FFI libraries do not provide an executable for yt-dlp.

## Decision
- Build QuickJS-NG and FFmpeg/ffprobe with the NDK using scripts in `third_party/`, with pinned versions and checksums.
- Package them in `jniLibs` as `lib*.so`.
- Configure FFmpeg as LGPL, trimmed to merging, remuxing, and audio extraction.

## Consequences
- We maintain the build pipeline.
- Converting audio to MP3 needs `libmp3lame` (LGPL), if we want it.
- Deno is not used because it is hard to run on Android and large.
