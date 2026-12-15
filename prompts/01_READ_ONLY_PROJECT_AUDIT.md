# 01 — READ-ONLY PROJECT AUDIT

Inspect the current Leaf Gallery Android project and MARK 34 requirements.

**READ ONLY.** Do not create, edit, delete, rename or move files. Do not change Gradle, manifest, package identity, signing, Firebase or workflows.

Report:
1. Complete project tree.
2. Kotlin/Compose and Android Gradle Plugin versions, if available.
3. Manifest permissions, especially INTERNET and media/storage access.
4. Direct and transitive dependencies and native libraries.
5. Firebase, Gemini, analytics, ads, telemetry, crash-reporting, network clients and remote endpoints found.
6. Any secret/key/token/config found (report path and type only; never print values).
7. Build variants and test tasks.
8. APK/AAB size if an artifact exists.
9. Differences from the MARK 34 planned tree/rules.

Do not fix anything. Finish with PASS / FAIL / BLOCKED / NOT RUN for every audit area and the safest next step.
