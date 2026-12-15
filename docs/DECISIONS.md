# MARK 34 — Architecture and Product Decisions

Append significant decisions with date, rationale, source and status.

## D-001 — Official product identity
- **Date:** 2026-12-15
- **Decision:** The official app name is **Leaf Gallery**, project ID **MARK 34**.
- **Status:** Locked by user.

## D-002 — Local-first media
- **Date:** 2026-12-15
- **Decision:** Photos/videos are accessed from the user's Android device; no login/sign-up, cloud backup or automatic upload.
- **Status:** Confirmed.

## D-003 — Google AI Studio as app-building workspace
- **Date:** 2026-12-15
- **Decision:** Google AI Studio Build mode is the intended environment for creating the native Android app.
- **Status:** Confirmed.

## D-004 — Competitor research is not feature approval
- **Date:** 2026-12-15
- **Decision:** Google Photos, Samsung Gallery, Apple Photos, vivo Albums, Xiaomi Gallery and POCO Gallery are references only. Features need user approval before entering scope.
- **Status:** Active.

## D-005 — Repository identity audit
- **Date:** 2026-12-15
- **Observed:** GitHub returned repository ID `1497761562` for both the earlier `mark32` lookup and the later `mark34` lookup. The original tree contained only README with `# mark32`.
- **Action:** Following the user's current instruction, this repository is documented as MARK 34 — Leaf Gallery. Preserve the audit trail; do not import MARK 32 code or scope.
- **Status:** Recorded.

## D-006 — Android partial media access
- **Date:** 2026-12-15
- **Decision:** Account for user-selected/partial photo and video access on Android 14+ and re-check permission state when app resumes.
- **Reference:** https://developer.android.com/about/versions/14/changes/partial-photo-video-access
- **Status:** Technical requirement.

## D-007 — Phase 1 approval gate
- **Date:** 2026-12-15
- **Decision:** Phase 1 must define an approved, testable first-release scope before UI design or app implementation begins.
- **Status:** Active.

## D-008 — Kotlin and Jetpack Compose are the first-release stack
- **Date:** 2026-12-15
- **Decision:** Use Kotlin + Jetpack Compose for the native Android app generated in Google AI Studio.
- **Rationale:** Google's Android AI Studio workflow generates Kotlin/Compose projects. The Android-specific docs describe a single-activity, single-module Android project and state that NDK/native code is not supported in that workflow. Android development is Kotlin-first and Compose is the recommended modern UI toolkit.
- **Rust assessment:** Rust can be used for Android native libraries through JNI in a separate Gradle/NDK toolchain, but this adds native build, ABI and integration complexity. It is not selected for the AI Studio first release.
- **Status:** Recommended and recorded; re-evaluate only if a measured technical need appears.
- **References:**
  - https://aistudio.google.com/docs/aistudio-android
  - https://developer.android.com/kotlin/first
  - https://source.android.com/docs/setup/build/rust/building-rust-modules/android-rust-patterns

## D-009 — Zero API keys and zero runtime remote services
- **Date:** 2026-12-15
- **Decision:** The installed app must not contain/use API keys or depend on external APIs, remote Gemini, Firebase AI Logic, Firestore, Firebase Authentication, server endpoints, cloud storage or remote AI processing.
- **Clarification:** Firebase AI Logic may avoid embedding a raw API key but still makes remote model calls. It is excluded because the requirement is local/offline operation, not merely keeping a key out of the APK.
- **Engineering default:** no INTERNET permission, no network calls and no network SDKs unless the user explicitly approves a change.
- **Development-time distinction:** AI Studio uses its own model to generate code; this does not permit the generated app to use an AI API at runtime.
- **Status:** Confirmed.

## D-010 — In-built/offline feature policy
- **Date:** 2026-12-15
- **Decision:** Approved features must be built into Leaf Gallery and operate locally. Android OS facilities may be called for system-level permission/authentication/share UI, but no remote service or separate required gallery app.
- **ML model rule:** A large on-device model can materially increase app download size, storage and RAM use. Do not bundle or download one without a feature-specific size/performance report and explicit user approval.
- **Status:** Confirmed constraint; specific ML feature trade-offs remain open.

## D-011 — Minimum app size objective
- **Date:** 2026-12-15
- **Decision:** Keep the app as small as practical without sacrificing correctness or privacy.
- **Measures:** minimize dependencies/assets; use platform APIs; enable R8/code and resource shrinking in release; measure debug and release artifacts.
- **Size target:** not fixed until the first minimal app build establishes a real baseline.
- **Reference:** https://developer.android.com/topic/performance/app-optimization/enable-app-optimization
- **Status:** Confirmed quality constraint.

## D-012 — Google AI Studio Android export workflow
- **Date:** 2026-12-15
- **Decision:** Use AI Studio's native Android Build mode and export the project as ZIP for reviewed transfer into the GitHub repository.
- **Rationale:** The current Android-specific AI Studio documentation says ZIP download only and says GitHub export is not yet available for Android projects. General web-app GitHub sync documentation must not be assumed to apply to Android projects.
- **Status:** Current documented workflow; re-check before use.
- **Reference:** https://aistudio.google.com/docs/aistudio-android
