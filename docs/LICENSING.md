# Licensing

> These are engineering notes, not legal advice.

## Components

| Component | License |
|---|---|
| Jalb code | GPL-2.0-or-later |
| gallery-dl | **GPL-2.0-only** |
| yt-dlp | Unlicense (some optional dependencies use other licenses) |
| Chaquopy | MIT |
| QuickJS-NG | MIT |
| FFmpeg | LGPL-2.1+, provided it is built without `--enable-gpl`, `--enable-version3`, and `--enable-nonfree` |
| Flutter | BSD-3-Clause |
| CPython | PSF |
| OpenSSL 3 (part of the Python runtime) | Apache-2.0 |
| AndroidX / Kotlin | Apache-2.0 |

Verify the licenses of all actual dependencies, direct and transitive, in Phase 0.

## Open issue (blocks public release)

gallery-dl is licensed under version 2 of the GPL **only**. The FSF considers Apache-2.0 incompatible with GPLv2. The app would bundle gallery-dl with Apache-2.0 components, and the whole may be considered a single work.

For the same reason:
- We do not license the code under GPL-3.0.
- We do not use `youtubedl-android` (GPL-3.0).

### Options

| Option | Note |
|---|---|
| A. Ask the gallery-dl author for a linking exception or clarification | Cleanest if granted; other contributors may need to agree |
| B. Isolate gallery-dl as a separate component the user installs optionally | Reduces risk but does not necessarily resolve it |
| C. Consult a licensing specialist | Recommended before 1.0 |
| D. Drop gallery-dl | The project loses a core feature |

**Proposal:** proceed with Phase 0, pursue option A in parallel, and publish no public APK until this is resolved.

## Distribution obligations
Publish the matching source and build scripts with every release, and show license texts inside the app.
