# 00 — MASTER CONTEXT: MARK 34 / LEAF GALLERY

Build **Leaf Gallery**, an independent native Android application and **MARK 34** project.

## Identity and stack
- Official app name: Leaf Gallery.
- Project ID: MARK 34.
- Build environment: Google AI Studio Build mode, with Android selected.
- Stack: Kotlin + Jetpack Compose.
- Expected project shape: one Activity and one Android app module.

## Product goal
A fast, polished Android gallery for browsing and managing photos/videos stored locally on the user's phone.

## NON-NEGOTIABLE CONSTRAINTS
1. No API keys, credentials, tokens or secrets in the installed app.
2. No runtime remote APIs, server calls or external-service dependencies.
3. No Gemini API calls from the app.
4. No Firebase AI Logic, Firebase App Check, Firestore, Firebase Authentication or Cloud Storage.
5. No login, sign-up or account.
6. No cloud backup or automatic media upload.
7. No analytics, ads, telemetry, remote config or crash-upload SDKs.
8. No INTERNET permission or network requests by default.
9. All approved features must be built into Leaf Gallery and work locally/offline.
10. Never bundle or download a large ML model without a size/performance assessment and user approval.
11. Keep the app small: minimal dependencies, resources, fonts, assets and native binaries.
12. No Rust, C, C++, JNI or NDK in the AI Studio first-release project.

## AI Studio clarification
AI Studio may use Gemini during development to generate source code. This does not permit the installed app to make runtime AI/network calls. Do not enable Firebase integrations.

## Android guidance
- Use Kotlin and Jetpack Compose.
- Prefer Android platform APIs such as MediaStore and ContentResolver for local media.
- Handle Android-version-aware media permission, including selected/partial access on Android 14+.
- Re-check permissions on resume; do not assume full library access.
- Ask only for permissions required by approved features.
- Do not request broad all-files access for a normal gallery.
- Avoid third-party libraries unless their purpose, size and network behaviour are justified.

## Scope control
- Do not add a feature just because it exists in Google Photos, Samsung Gallery, Apple Photos, vivo, Xiaomi or POCO.
- Implement only features explicitly approved and recorded in MARK 34 documentation.
- If a feature needs a remote service or large local model, stop and report the trade-off.
- Do not begin implementation while the project is still in Phase 1 planning.

## Safety and workflow
- Inspect the project and relevant docs before edits.
- Never overwrite unrelated files, user data, signing configuration or workflows.
- Do not rename the app, package or application ID without approval.
- Keep changes small and coherent.
- After every task, report changed files, dependencies, manifest permissions, network use, tests and limitations.
- Never claim a build or test succeeded unless actually run.

Acknowledge these constraints and wait for a phase-approved task. Do not generate the app yet.
