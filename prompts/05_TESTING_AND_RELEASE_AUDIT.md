# 05 — TESTING AND RELEASE AUDIT

Test only the approved Leaf Gallery scope. Read `docs/ACCEPTANCE_CRITERIA.md` first and verify every applicable criterion.

Run available Gradle build, Kotlin compilation, lint, unit and instrumentation/UI tests.

Verify:
- Clean install and permission onboarding.
- Full access, selected/partial access, denial and permission changes in Settings.
- App resume after permission changes.
- Empty/large/mixed photo-video libraries and unavailable media.
- Approved file actions and recovery behaviour.
- Core approved features work with network disabled.
- No AI API from any provider is called.
- No API key, hosted AI endpoint, Internet permission, network SDK or media upload is present.
- Performance, memory, crashes and ANRs on the approved device matrix.

Never add an AI API, network permission, Firebase or remote service to make tests pass. Do not change signing/package identity or delete user files. Report exact commands/results as PASS/FAIL/BLOCKED/NOT RUN. Do not mark a planned test PASS. Do not claim release readiness until the exact APK is installed and smoke-tested on a physical phone.
