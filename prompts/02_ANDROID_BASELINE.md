# 02 — MINIMAL ANDROID BASELINE (GATED)

Only use after the user approves Phase 1's scope, Phase 2 UX and Phase 3 architecture.

Create only the minimal native Leaf Gallery foundation using Kotlin + Jetpack Compose in the existing AI Studio Android project.

- One Activity and one app module.
- No Rust/NDK/C/C++/JNI.
- No Firebase, Google services configuration or backend.
- No Gemini API, external API, network request, INTERNET permission or server.
- No login, cloud backup, upload, analytics, ads or telemetry.
- No feature outside the approved P0 scope.
- Avoid unnecessary libraries, assets, fonts and bundled models.
- Preserve package name, signing and user files unless explicitly approved.
- Implement only the approved shell/screens and necessary empty/loading/error states.

Before finishing:
1. List every changed file.
2. List every added dependency and why it is needed.
3. List every manifest permission.
4. Confirm network/API audit result.
5. Run available build and tests.
6. Report APK size only if a real artifact was built.
7. List limitations; do not claim release readiness.
