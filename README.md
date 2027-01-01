# Jalb

An open-source Android app for downloading videos, images, and files from links. Built with Flutter and powered by [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [gallery-dl](https://codeberg.org/mikf/gallery-dl).

> **Status: preparation stage.** There is no app code and no installable release yet. See the [roadmap](docs/ROADMAP.md).

## Planned features

- Download video and audio with a choice of quality and format (yt-dlp).
- Download images, galleries, and albums (gallery-dl).
- Download direct file links with resume support.
- Receive links from the Android Share menu.
- Background download queue with progress notifications.
- Arabic and English UI with full RTL support.
- No ads and no tracking.

## Tech stack

| Layer | Choice |
|---|---|
| UI | Flutter (Dart), Material 3 via `material_ui` |
| Native bridge | Kotlin + Pigeon |
| Python runtime | Chaquopy |
| Engines | yt-dlp, gallery-dl |
| JavaScript runtime | QuickJS-NG (required for YouTube) |
| Merging and conversion | FFmpeg (LGPL build) |

## Documentation

Start at the [documentation index](docs/README.md). Contributors: see the [contributing guide](docs/CONTRIBUTING.md). Coding agents: see [AGENTS.md](AGENTS.md).

## Responsible use

Only download content that you own or have permission to download, and follow your local laws and each site's terms. The app does not circumvent DRM. See the [disclaimer](docs/DISCLAIMER.md).

## License

Original code is licensed under **GPL-2.0-or-later**; see [LICENSE](LICENSE). There is a license compatibility issue that **must be resolved before the first public release**, documented in [docs/LICENSING.md](docs/LICENSING.md).
