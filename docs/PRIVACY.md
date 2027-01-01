# Privacy

Draft describing the target design; review before release.

- No accounts, ads, analytics, or project-operated server.
- Connections: the sites you download from and their delivery networks, and PyPI when you ask to update the engines. These parties see your IP address.
- History and settings stay on your device.
- Cookie files grant access to your account: they are stored encrypted in app storage, excluded from backups, and can be deleted. Using them may get your account restricted by the site.

## Expected permissions

| Permission | Reason |
|---|---|
| `INTERNET`, `ACCESS_NETWORK_STATE` | Downloading and the Wi-Fi only option |
| `POST_NOTIFICATIONS` | Progress notification |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_DATA_SYNC` | Background download on older versions |
| `RUN_USER_INITIATED_JOBS` | Background download on Android 14+ |
| `WRITE_EXTERNAL_STORAGE` (up to API 28) | Saving files on old devices |
