# Test strategy

| Level | Covers | Tool |
|---|---|---|
| Unit (Dart) | domain, repositories | `flutter test` |
| Widget | screens in both RTL and LTR | `flutter test` |
| Unit (Kotlin) | queue, file names | JUnit |
| Unit (Python) | wrapper and error classification | pytest |
| Integration | bridge and downloads from a local server | `integration_test` |
| Smoke | real sites | manually before each release |

## Cases that must be covered
Network loss, full storage, process killed mid-download, device reboot, notification permission denied, Arabic, long, and duplicate file names, malicious URLs, failed engine update.

## Rules
- No connections to real sites in CI.
- No real cookies or accounts in tests.
