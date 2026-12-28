# MARK 34 — Technology Stack Assessment & Guardrails

**Research checked:** 2026-12-15 (platform target API & media policy refreshed 2026-12-26)  
**Recommendation:** Kotlin + Jetpack Compose; single Activity, single app module; no Rust/NDK in the first release; zero AI API / zero backend / zero `INTERNET` permission by default.  
**Status:** Architecture & tooling recommendation only. Phase 3 decisions (`minSdk`, exact dependency versions, optional libraries, measured size target) remain **Open**. All build/runtime checks are **`NOT RUN`** (no Android source/Gradle exists yet).

---

## 1. Google AI Studio Android workflow & compatibility guardrails

Google's official Android Developers announcement (19 May 2026) says AI Studio can generate native Kotlin/Compose Android apps, preview them in a browser emulator, install to a phone using ADB, publish for Play internal testing, and hand off via ZIP download or direct GitHub export.

A separate Android-specific help page has described ZIP-only export and says GitHub export is not yet available. These official pages conflict. Verify the actual Android Build mode UI when using it; use GitHub export only if shown and confirm the destination repository and diff. **ZIP export is the safe fallback.**

### Google AI Studio Compatibility & Guardrails

| Capability / Choice | AI Studio Android Build Mode | MARK 34 Policy |
|---|---|---|
| Kotlin + Jetpack Compose UI | **Supported** (primary generated path) | **Required** for first release |
| Material 3 + custom Compose tokens (`GlassTokens.kt`) | **Supported** | **Required** (calm Sticky Liquid Glass per [`UI_DESIGN_SYSTEM.md`](UI_DESIGN_SYSTEM.md)) |
| Standard Android SDK (`MediaStore`, `ContentResolver`, `SAF`, `ImageDecoder`, `Bitmap`, `Matrix`, `ColorMatrix`, `MessageDigest`, `RenderEffect`) | **Supported** | **Preferred** platform-first baseline |
| Single Activity (`MainActivity.kt`), single `:app` module | **Supported** | **Required** unless Phase 3 approves otherwise |
| Browser emulator preview & ADB phone install | **Supported** (platform dependent) | Use for early smoke checks; real target handset testing still mandatory |
| ZIP download export | **Supported** (documented safe fallback) | **Safe default**; stage outside active repo before diffing (see [`WORK_TREE.md`](../WORK_TREE.md)) |
| Direct GitHub export | **Uncertain** (official docs conflict) | Use **only** if visible in UI and target repo/branch/diff are verified |
| **Rust / JNI / NDK / C / C++** | **Unsupported** in documented workflow | **Prohibited** in first release |
| **Runtime Gemini / AI Studio APIs / Firebase AI Logic** | May be suggested by default templates | **STRICTLY PROHIBITED** — strip immediately if generated |
| **Any hosted AI API** (OpenAI, Claude, Groq, OpenRouter, Hugging Face Inference, etc.) | Not needed | **STRICTLY PROHIBITED** |
| **Firebase Auth / Firestore / Cloud Storage / Analytics / Crashlytics / Ads / Telemetry** | May be suggested by templates | **STRICTLY PROHIBITED** |
| **`INTERNET` permission / HTTP clients** (`OkHttp`, `Retrofit`, `Ktor`, `HttpURLConnection`) | Often injected by default | **STRICTLY PROHIBITED** by default (no approved online-only feature yet) |
| **Embedded API keys / `BuildConfig` secrets / `google-services.json`** | Risk if AI template adds them | **STRICTLY PROHIBITED** |
| **Unapproved heavy third-party libraries or bundled ML models** | Risk of silent Gradle additions | **Prohibited** without Phase 3 licence, size, and offline review |

Sources:
- https://developer.android.com/blog/posts/build-native-android-apps-in-google-ai-studio
- https://ai.google.dev/gemini-api/docs/aistudio-android

---

## 2. Kotlin vs Rust

| Area | Kotlin + Compose | Rust via JNI/NDK |
|---|---|---|
| AI Studio Android generator | Direct supported path | NDK/native code not supported in documented workflow |
| Android UI | Direct Compose | Needs Kotlin/Java host or different UI stack |
| Android platform APIs | Direct Android SDK | JNI bridging usually required |
| Build complexity | Generated Gradle project | Extra Rust toolchain, ABI builds and JNI integration |
| First-release choice | **Recommended** | **Not selected** |

Use Kotlin + Compose only for the first release. Revisit Rust only if later profiling proves a meaningful native-compute bottleneck and the project intentionally moves to a workflow that supports NDK.

Sources:
- https://developer.android.com/kotlin/first
- https://source.android.com/docs/setup/build/rust/building-rust-modules/android-rust-patterns

---

## 3. SDK levels — Keep `minSdk`, `targetSdk`, and `compileSdk` strictly separate

**Do NOT conflate these three values.** None are finalized in code yet (`PH1-D02` and `PH1-D12` remain Open):

| Setting | Meaning | Policy / Current Research Fact (checked 2026-12-26) | Status |
|---|---|---|---|
| `minSdk` | Oldest Android version allowed to install Leaf Gallery | Choose from real owner devices and required APIs (e.g., API 28/29 vs API 30+ trash simplicity). **Not forced to API 36** by Play policy. | **Open (`PH1-D02`)** |
| `targetSdk` | OS behavior compatibility contract the app opts into | **Google Play rule:** New apps and app updates submitted to Google Play must target **Android 16 / API 36+** from **2026-08-31**. If targeting API 36+, Android 16 app-owned-media deselection in Selected Photos Access must be handled. Private sideload-only APKs are not bound by Play's submission deadline, though platform behavior still applies. Re-check Play policy before submission. | **Open (`PH1-D02` / `PH1-D12`)** |
| `compileSdk` | SDK version used to compile against platform APIs | Must be `>= targetSdk` (e.g., API 36+ when targeting API 36) and match the installed AGP/Android Gradle toolchain in AI Studio / Android Studio. | **Open (Phase 3)** |

Key API-level behavior boundaries to guard in code (independent of final `minSdk`):
- **API 28+:** `ImageDecoder` available (older fallback needed if `minSdk < 28`).
- **API 29+:** Scoped storage, `RELATIVE_PATH`, `ContentResolver.loadThumbnail`, `IS_PENDING` staging.
- **API 30+:** `MediaStore.createTrashRequest` / `createDeleteRequest` / `MATCH_ONLY`, `DATE_EXPIRES`, updated `BiometricPrompt` authenticator combinations.
- **API 31+:** `RenderEffect` & window background blur (with fallback to translucent tint/gradient), separate cloud-backup vs D2D transfer rules.
- **API 33+:** Granular `READ_MEDIA_IMAGES` and `READ_MEDIA_VIDEO` permissions.
- **API 34+:** `READ_MEDIA_VISUAL_USER_SELECTED` Selected Photos Access & reselection UX.
- **API 36+:** App-owned media can be preselected and deselected by the user under Selected Photos Access.

---

## 4. Approved-direction vs unapproved dependencies

Zero third-party libraries are approved or added in the repository today. When Phase 3 opens and a Gradle project is created, dependencies must be classified strictly as follows:

| Category | Exact Examples | Status / Rule |
|---|---|---|
| **Approved Direction (Core Baseline)** | Kotlin stdlib, Jetpack Compose (UI, Foundation, Material 3, Animation), Activity Compose, Core KTX, Lifecycle Runtime/ViewModel Compose, Navigation Compose (minimal), Kotlin Coroutines, Android SDK platform APIs (`MediaStore`, `ContentResolver`, `DocumentsContract`/SAF, `ImageDecoder`, `Bitmap`/`Canvas`/`Matrix`/`ColorMatrix`, `java.security.MessageDigest`, `RenderEffect`) | Preferred minimal baseline; exact pinned versions selected in Phase 3 against actual AI Studio AGP/Kotlin versions. |
| **Conditional / Evaluate Only in Phase 3 (NOT yet approved)** | `androidx.media3` (local video playback `CAND-011` and/or Transformer `CAND-013`), `androidx.exifinterface` (optional `CAND-012` metadata allowlist), `androidx.biometric` (if `CAND-007` Vault approved), Google Tink Streaming AEAD (if `CAND-007` Vault approved), `androidx.datastore` (only if `SharedPreferences`/atomic JSON files prove insufficient), LiteRT / Google Play services LiteRT runtime (only if `CAND-021`/`CAND-022` model approved; note NNAPI is deprecated since Android 15) | **Do NOT add automatically.** Each requires explicit Phase 3 review of licence, transitive size, offline safety, API compatibility, and zero hidden network permissions. |
| **Not Justified Yet (Hold)** | Room / SQLite, AppSearch, Paging 3, Coil / Glide, OpenCV, external hashing libs, heavy Compose blur/glass libs, WorkManager (no background full-library scan approved) | Add **only** if real-device profiling proves platform APIs insufficient and Phase 3 explicitly approves. |
| **Permanently Prohibited** | Gemini / Google AI SDK, Firebase AI Logic, OpenAI, Anthropic Claude, Groq, OpenRouter, Hugging Face Inference, `OkHttp`, `Retrofit`, `Ktor` (until explicit non-AI online feature approved), Firebase Auth/Firestore/Storage/Analytics/Crashlytics/Remote Config, AdMob/ad SDKs, telemetry/tracking SDKs, Rust/NDK/C++ | **Never allow** in `libs.versions.toml`, `build.gradle.kts`, source, or APK. |

---

## 5. Absolute no-AI-API rule

The installed app must not call an AI API from any provider:
- Gemini / Google AI APIs.
- OpenAI APIs.
- Anthropic Claude APIs.
- Groq, OpenRouter or any hosted model endpoint.
- Hugging Face Inference API or equivalent AI model services.

No remote AI inference, image/video upload, embedding call, hosted vision, semantic search or generative endpoint. Firebase AI Logic is also excluded because it still performs remote model calls. AI Studio may generate source code during development; this does not permit runtime model calls from the APK.

---

## 6. On-device ML is not a remote AI API

Local ML can avoid hosted inference, but models may add substantial download size, app storage, RAM, processing, battery use and device-compatibility constraints. Any local model requires separate feature approval and a written size/performance assessment (see [`ON_DEVICE_IMAGE_TOOLS.md`](../research/ON_DEVICE_IMAGE_TOOLS.md)).

Android LiteRT documentation says its Google Play services-delivered runtime can avoid bundling the runtime/accelerator in the APK and quotes savings up to about 8 MB compared with bundling those runtime components. Model-file size is separate; Play services availability, offline-after-setup behavior, and device support (e.g., Mali GPU vs Pixel 8a benchmarks) must be checked. **NNAPI is deprecated (Android 15+, removal starting 2027) and must not be chosen for new work.**

Source: https://developer.android.com/ai/custom

---

## 7. Proposed lightweight architecture

- One Activity (`MainActivity.kt`), one app module (`:app`).
- Kotlin + Jetpack Compose with strict unidirectional data flow (`UI` → `ViewModel/State` → `Domain` → `Data`).
- `MediaStore` / `ContentResolver` for local shared media; `SAF` only for user-selected document flows.
- Version-aware media permissions (`permissions/`).
- Local-only app state/data (`data/local/`), excluded from cloud backup / D2D transfer where sensitive.
- Essential AndroidX libraries only; **no backend, AI API clients, Firebase, network SDK, ads or telemetry.**
- No Rust/NDK in first release; no model file before explicit approval.

---

## 8. App size strategy

- Minimize direct/transitive dependencies, fonts (use system Roboto), assets, and duplicate resources.
- Avoid demo photos/videos, bundled models, and native binaries.
- Use platform APIs where practical.
- Enable R8 and resource optimization on release builds using the correct Android Gradle Plugin version.
- Measure debug APK, release APK, AAB, and installed size separately.
- Set an MB goal only after the first minimal build has been measured.

R8 guide: https://developer.android.com/topic/performance/app-optimization/enable-app-optimization

---

## 9. Open decisions for Phase 3

- Exact `minSdk`, `targetSdk`, and `compileSdk` (`PH1-D02`, `PH1-D12`) and supported test-device matrix.
- Exact Kotlin, AGP, Gradle, and Compose BOM versions generated by AI Studio.
- Need (if any) for local database vs atomic app-private JSON/preferences.
- Optional library decisions (`Media3`, `ExifInterface`, `Biometric`, `Tink`).
- Vault encryption & recovery design if `CAND-007` is approved.
- User-initiated sharesheet behavior (`CAND-009`).
- Measured baseline APK/AAB size target (`NFR-001`).
- Actual AI Studio GitHub export availability at build time.

---

## 10. Related documents

- Master Engineering Blueprint: [`docs/AI_STUDIO_BLUEPRINT.md`](../AI_STUDIO_BLUEPRINT.md)
- UI Design System: [`docs/decisions/UI_DESIGN_SYSTEM.md`](UI_DESIGN_SYSTEM.md)
- Work & Handoff Trees: [`docs/WORK_TREE.md`](../WORK_TREE.md), [`docs/FEATURE_TOOL_TREE.md`](../FEATURE_TOOL_TREE.md)
- AI Studio Prompt Suite: [`prompts/07_AI_STUDIO_SUPER_PROMPT.md`](../../prompts/07_AI_STUDIO_SUPER_PROMPT.md), [`prompts/08_TOOL_BUILD_PROMPTS.md`](../../prompts/08_TOOL_BUILD_PROMPTS.md), [`prompts/10_COMMANDS_AND_RULES.md`](../../prompts/10_COMMANDS_AND_RULES.md)
