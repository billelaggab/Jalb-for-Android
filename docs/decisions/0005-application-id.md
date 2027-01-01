# 0005: Application ID

- **Status:** Accepted (owner's choice)
- **Date:** 2027-01-01

## Decision
The `applicationId` and Kotlin package name are `com.dzair.jalb`.

## Consequences
- Create the project with `flutter create --org com.dzair --project-name jalb --platforms android .`
- The ID must not change after the first release, because Android would treat the result as a different app.
- Register this package name for Android developer verification ([RELEASE.md](../RELEASE.md)).
