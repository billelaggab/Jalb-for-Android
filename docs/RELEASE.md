# Release and distribution

## Channels
1. **GitHub Releases** (primary): a signed APK per ABI with SHA-256 checksums.
2. **IzzyOnDroid / F-Droid** (later): the bundled binaries and engine updates may conflict with their rules; review before submitting.
3. **Google Play:** out of scope, because video downloaders conflict with store policies, especially for YouTube.

## Android developer verification
Enforcement started in Brazil, Indonesia, Singapore, and Thailand on 30 September 2026, and the gradual global rollout begins in January 2027. Apps distributed outside stores will need the developer and package name to be registered; otherwise Android makes users go through extra installation steps.

- [ ] Review [Google's official documentation](https://developer.android.com/developer-verification), then register before the first public release.

## Release steps
1. Update engine versions and run smoke tests.
2. Update `CHANGELOG.md` and `version` in `pubspec.yaml`.
3. Tag `vX.Y.Z`.
4. Build and sign (secrets in GitHub Environments).
5. Publish the APKs, checksums, and the matching source of GPL/LGPL components.
