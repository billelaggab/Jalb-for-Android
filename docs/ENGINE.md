# Engine contract

Draft design, to be finalized after Phase 0.

## Operations

| Operation | Input | Output |
|---|---|---|
| `analyze` | `url`, options | `MediaInfo` or an error |
| `start` | `taskId`, `url`, `DownloadOptions` | events |
| `cancel` | `taskId` | `cancelled` event |
| `versions` | none | engine versions |

## Events
`queued` -> `running` (percent, bytes, speed, ETA) -> `postprocessing` -> `completed` | `failed` | `cancelled`

Every event carries a `taskId` and an increasing `seq`. Percent and total size may be unknown.

## Normalized errors
`unsupported_url`, `auth_required`, `geo_blocked`, `rate_limited`, `not_found`, `drm_protected`, `network`, `storage_full`, `engine_outdated`, `unknown`.

## Engine selection
1. Editable per-domain rules pick the preferred engine.
2. Otherwise, try yt-dlp, then gallery-dl if the URL is unsupported.
3. Otherwise, download directly if the response headers indicate a file.
4. The user can force an engine under "Advanced options".

Do not fall back to another engine on a network or authentication error; show the error as it is.

## yt-dlp
- Used as a library (`YoutubeDL`), not as a command line.
- `js_runtimes` points to `libqjs.so`, and `yt-dlp-ejs` is pinned to the version yt-dlp requires.
- `ffmpeg_location` points to the packaged binary. yt-dlp may not recognize the name `libffmpeg.so` automatically; test this in Phase 0 (a symlink named `ffmpeg` or equivalent).
- `progress_hooks` and `postprocessor_hooks` drive progress and cancellation.
- Never load remote JavaScript components.

## gallery-dl
- Used through its internal interface (`config` and `job`), which is not a stable API, so isolate it in one file and cover it with tests.
- Configuration is process-global: do not run gallery-dl tasks with different settings in parallel without isolation.
- Progress is counted in files, and the total may be unknown.

## Engine updates
- Download the pure-Python wheel from PyPI over HTTPS and check its SHA-256.
- Extract into a version-specific folder and prepend it to `sys.path` after restarting `:engine`.
- Run an import test, and fall back to the bundled version on failure.
- Update only when the user asks.

A checksum served by PyPI protects against corruption in transit, not against a compromised source.
