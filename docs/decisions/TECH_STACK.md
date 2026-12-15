# MARK 34 — Technology Stack Assessment

**Research checked:** 2026-12-15  
**Recommendation:** Kotlin + Jetpack Compose; no Rust in the AI Studio first release.

## 1. Google AI Studio Android workflow

Google's official Android Developers announcement (19 May 2026) says AI Studio can generate native Kotlin/Compose Android apps, preview them in a browser emulator, install to a phone using ADB, publish for Play internal testing, and hand off via ZIP download or direct GitHub export.

A separate Android-specific help page has described ZIP-only export and says GitHub export is not yet available. These official pages conflict. Verify the actual Android Build mode UI when using it; use GitHub export only if shown and confirm the destination repository and diff. ZIP export is the safe fallback.

Sources:
- https://developer.android.com/blog/posts/build-native-android-apps-in-google-ai-studio
- https://ai.google.dev/gemini-api/docs/aistudio-android

## 2. Kotlin vs Rust

| Area | Kotlin + Compose | Rust via JNI/NDK |
|---|---|---|
| AI Studio Android generator | Direct supported path | NDK/native code not supported in documented workflow |
| Android UI | Direct Compose | Needs Kotlin/Java host or different UI stack |
| Android platform APIs | Direct Android SDK | JNI bridging usually required |
| Build complexity | Generated Gradle project | Extra Rust toolchain, ABI builds and JNI integration |
| First-release choice | Recommended | Not selected |

Use Kotlin + Compose only for the first release. Revisit Rust only if later profiling proves a meaningful native-compute bottleneck and the project intentionally moves to a workflow that supports NDK.

Sources:
- https://developer.android.com/kotlin/first
- https://source.android.com/docs/setup/build/rust/building-rust-modules/android-rust-patterns

## 3. Absolute no-AI-API rule

The installed app must not call an AI API from any provider:
- Gemini / Google AI APIs.
- OpenAI APIs.
- Anthropic Claude APIs.
- Groq, OpenRouter or any hosted model endpoint.
- Hugging Face Inference API or equivalent AI model services.

No remote AI inference, image/video upload, embedding call, hosted vision, semantic search or generative endpoint. Firebase AI Logic is also excluded because it still performs remote model inference. AI Studio may generate source code during development; this does not permit runtime model calls from the APK.

## 4. On-device ML is not a remote AI API

Local ML can avoid hosted inference, but models may add substantial download size, app storage, RAM, processing, battery use and device-compatibility constraints. Any local model requires separate feature approval and a written size/performance assessment.

Android LiteRT documentation says its Google Play services-delivered runtime can avoid bundling the runtime/accelerator in the APK and quotes savings up to about 8 MB compared with bundling those runtime components. Model-file size is separate; Play services availability and device support must be checked.

Source: https://developer.android.com/ai/custom

## 5. Proposed lightweight architecture

- One Activity, one app module.
- Kotlin + Jetpack Compose.
- MediaStore/ContentResolver for local media.
- Version-aware media permissions.
- Local-only app state/data.
- Essential AndroidX libraries only.
- No backend, AI API clients, Firebase, network SDK, ads or telemetry.
- No Rust/NDK in first release.
- No model file before explicit approval.

## 6. App size strategy

- Minimize direct/transitive dependencies, fonts, assets and duplicate resources.
- Avoid demo photos/videos, bundled models and native binaries.
- Use platform APIs where practical.
- Enable R8 and resource optimization on release using the correct Android Gradle Plugin version.
- Measure debug APK, release APK, AAB and installed size separately.
- Set an MB goal only after the first minimal build has been measured.

R8 guide: https://developer.android.com/topic/performance/app-optimization/enable-app-optimization

## 7. Open decisions for Phase 3

Minimum/target SDK; Android support matrix; exact Compose versions; need for local database; vault encryption if approved; user-initiated sharesheet; measured size target; actual AI Studio GitHub export availability.
