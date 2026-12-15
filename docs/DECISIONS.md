# MARK 34 — Architecture and Product Decisions

Append significant decisions with date, rationale, source and status.

## D-001 — Official product identity
- Date: 2026-12-15
- Leaf Gallery, Project MARK 34.
- Status: Locked by user.

## D-002 — Local-first media
- Date: 2026-12-15
- Local photos/videos, no login, no cloud backup and no automatic upload.
- Status: Confirmed.

## D-003 — Google AI Studio as development environment
- Date: 2026-12-15
- User selected Google AI Studio for native Android app development.
- Status: Confirmed.

## D-004 — Competitor research does not approve features
- Google Photos, Samsung, Apple, vivo, Xiaomi and POCO are references only.
- Status: Active.

## D-005 — Repository identity audit
- GitHub returned repository ID 1497761562 for earlier mark32 and later mark34 lookups. Original README was `# mark32`.
- Document as MARK 34 / Leaf Gallery per user's current instruction. Do not import MARK 32 code or requirements.
- Status: Recorded.

## D-006 — Android selected/partial media access
- Android 14+ may offer selected photos/videos. Permission state and MediaStore results must be refreshed when access changes/app resumes.
- Official reference: https://developer.android.com/about/versions/14/changes/partial-photo-video-access
- Status: Technical requirement.

## D-007 — Phase 1 approval gate
- Requirements discovery and first-release sign-off must finish before UX design/implementation.
- Status: Active.

## D-008 — Kotlin + Jetpack Compose
- Google's native Android Build mode generates Kotlin/Compose projects. Use this path for first release.
- Rust through JNI/NDK is technically possible in separately configured Android development but not selected for the AI Studio first release.
- Status: Recommended stack.
- Sources: https://developer.android.com/kotlin/first ; https://developer.android.com/blog/posts/build-native-android-apps-in-google-ai-studio

## D-009 — No API keys and no external runtime APIs
- The installed app does not contain API keys or use remote runtime APIs/services.
- Status: Confirmed.

## D-010 — Absolute ban on AI APIs
- No AI API from any provider, including Gemini, OpenAI, Claude, Groq, OpenRouter, Hugging Face Inference API or any hosted/remote model service.
- No remote AI inference, image understanding, embedding, face recognition or generative endpoint.
- Firebase AI Logic is excluded because it still performs remote model inference.
- AI Studio may be used to write code during development; this does not permit AI API usage inside the app.
- Status: Confirmed by user.

## D-011 — Built-in/offline features
- Approved features must run locally and must not require a remote AI API, account, server or paid service.
- Android system capabilities may be used where approved.
- On-device ML is allowed only as an approved local implementation with model-size, RAM, CPU/GPU, battery and licensing impact documented.
- Status: Confirmed product constraint.

## D-012 — Minimum practical app size
- Minimize libraries, transitive dependencies, assets and bundled models. Optimize release with R8/resource shrinking compatible with actual AGP version; measure artifacts before setting an MB goal.
- Official reference: https://developer.android.com/topic/performance/app-optimization/enable-app-optimization
- Status: Confirmed quality constraint.

## D-013 — AI Studio GitHub export documentation discrepancy
- Google Android Developers' 19 May 2026 announcement says Android apps can be handed off by ZIP download or direct GitHub export.
- A separate Android-specific AI Studio help page has stated ZIP-only export / GitHub export not yet available.
- Therefore, verify the actual Android Build mode UI and connected repository behaviour before choosing the transfer method. Keep reviewed ZIP export as fallback.
- Sources: https://developer.android.com/blog/posts/build-native-android-apps-in-google-ai-studio ; https://ai.google.dev/gemini-api/docs/aistudio-android
- Status: Current research caveat; recheck at execution time.
