# MARK 34 — Technology Stack Assessment

**Checked:** 2026-12-15  
**Recommendation:** Kotlin + Jetpack Compose; no Rust in the AI Studio first release.

## Google AI Studio native Android workflow

The Android Build mode generates Kotlin + Jetpack Compose projects. Its Android-specific documentation lists a single Activity, single app module, Gradle Kotlin DSL, Compose/Material 3, browser emulator and ZIP project download. It currently states no NDK/native code support and ZIP download only for Android projects.

Official doc: https://aistudio.google.com/docs/aistudio-android

## Kotlin vs Rust

| Area | Kotlin + Compose | Rust through JNI/NDK |
|---|---|---|
| AI Studio Android generator | Directly supported | Not supported as native code in the documented workflow |
| Android UI | Direct Compose support | Needs a Kotlin/Java host or a different stack |
| Platform APIs | Direct Android SDK access | JNI bridge generally needed |
| Build complexity | Generated Gradle project | Extra Rust cross-compilation, ABI and JNI packaging |
| Decision | First release | Not selected |

Android is Kotlin-first: https://developer.android.com/kotlin/first  
Android Rust JNI patterns: https://source.android.com/docs/setup/build/rust/building-rust-modules/android-rust-patterns

## Proposed lean architecture

- One app module and one Activity.
- Kotlin + Jetpack Compose.
- MediaStore/ContentResolver for local media.
- Version-aware permissions.
- Local-only data and state.
- Essential AndroidX dependencies only.
- No server, API clients, Firebase, Internet permission, network SDKs, ads or telemetry.
- No bundled ML model without approval.

## App-size strategy

1. Minimize direct and transitive dependencies.
2. Remove unused resources and duplicate assets.
3. Avoid large bundled fonts, sample media, models and native libraries.
4. Enable R8 and resource shrinking in the release build according to AGP version.
5. Measure actual debug APK, release APK, AAB and installed size separately.
6. Do not set an arbitrary MB target before the first minimal build.

R8 official guide: https://developer.android.com/topic/performance/app-optimization/enable-app-optimization

## Offline feature feasibility

Basic gallery functions can use platform APIs/local code. Advanced AI tools such as generative object removal, semantic search and face embeddings need local models or significant algorithms. A local model can increase APK/storage/RAM usage; a remote model API is prohibited by current requirements. Assess each AI feature individually before approval.

## Open Phase 3 decisions

- Minimum and target SDK.
- Android version/device support matrix.
- Exact Compose/Material baseline.
- Whether any local database is necessary.
- Vault encryption design, if approved.
- User-initiated share intent, if approved.
- Actual app size target after baseline build.
