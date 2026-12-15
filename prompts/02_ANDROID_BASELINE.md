# 02 — MINIMAL ANDROID BASELINE (PHASE GATED)

Use only after the user approves Phase 1 first-release scope, Phase 2 UX and Phase 3 architecture.

Create only the minimal native Leaf Gallery foundation in the existing AI Studio Android project.

- Kotlin + Jetpack Compose; one Activity and one app module.
- No Rust/NDK/C/C++/JNI.
- No AI API from any provider: Gemini, OpenAI, Claude, Groq, OpenRouter, Hugging Face Inference or any hosted AI endpoint.
- No remote AI inference or media/prompt upload.
- No API keys, tokens, Firebase, backend, external APIs or server.
- No INTERNET permission or runtime network request.
- No login, cloud backup, analytics, ads or telemetry.
- No unapproved feature outside P0 scope.
- Avoid unnecessary libraries, assets, fonts and bundled ML models.
- Preserve package identity, signing, generated Gradle files and user data.
- Implement only approved shell/screens and required empty/loading/error states.

Report changed files, dependencies and reasons, manifest permissions, AI API/network audit, actual build/tests, measured APK size if produced and limitations. Do not claim release readiness.
