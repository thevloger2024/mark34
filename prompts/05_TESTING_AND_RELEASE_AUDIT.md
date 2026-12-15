# 05 — TESTING AND RELEASE AUDIT

Test the approved Leaf Gallery scope without expanding it.

Run available Gradle build, Kotlin compilation, lint, unit tests and instrumentation/UI tests.

Test:
- Clean install and first-run permission prompt.
- Full media access, selected/partial access, denial and permission changes in Settings.
- App resume after permission changes.
- Empty library, large library, mixed photos/videos and unavailable/deleted media.
- Offline operation with network disabled.
- Stability, memory and crash/ANR behaviour on the supported device matrix.

Rules:
- Do not add API keys, Internet permission, Firebase or remote services to fix tests.
- Do not change signing or application identity.
- Do not delete user files.
- Report exact commands/tasks and actual results as PASS/FAIL/BLOCKED/NOT RUN.
- Do not mark release-ready until the exact APK is installed and smoke-tested on a physical device.
