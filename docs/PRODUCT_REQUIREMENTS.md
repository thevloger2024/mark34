# MARK 34 — Leaf Gallery Product Requirements

**Status:** Confirmed baseline and local/offline constraints  
**Updated:** 2026-12-15

## 1. Product summary

Leaf Gallery is a native Android gallery for displaying/managing the user's local photos and videos. Priorities: local media, no account, no cloud backup, no AI API and practical minimum app size.

## 2. Confirmed requirements

| ID | Requirement | Acceptance check |
|---|---|---|
| FR-001 | Ask permission for local photos/videos. | Correct OS-version permission is requested; denial/partial access handled. |
| FR-002 | Display local photos/videos the user permits. | Only permitted media is shown; empty/denied/partial states are clear. |
| FR-003 | Core gallery uses local phone storage. | Core browsing works with network disabled. |
| FR-004 | No login or sign-up. | No account/auth flow or authentication backend. |
| FR-005 | No cloud backup or automatic media upload. | No media backup/upload code or service. |
| FR-006 | No API keys, tokens or AI credentials. | No AI key/secret in source, assets, Gradle configuration or APK. |
| FR-007 | No AI API of any provider. | No Gemini, OpenAI, Claude, Groq, OpenRouter, Hugging Face Inference API or other hosted AI requests. |
| FR-008 | No remote AI inference or cloud AI processing. | Images, videos, thumbnails, metadata and prompts are not sent to AI endpoints. |
| FR-009 | Approved features are built in and work locally/offline. | No required remote service, subscription or companion app for core approved features. |
| NFR-001 | Minimum practical app size. | Dependencies/assets/model sizes reviewed; real release size recorded. |

Detailed, testable criteria and evidence requirements are in [ACCEPTANCE_CRITERIA.md](ACCEPTANCE_CRITERIA.md).

## 3. AI and network restrictions

- The installed app must not call any AI API from any provider.
- No AI endpoint, model-hosting API, embedding endpoint, remote vision API or cloud inference.
- No Firebase AI Logic; it still makes remote model calls.
- No server, remote backend, Firebase Auth, Firestore, Cloud Storage, analytics, ads, telemetry or crash-upload SDKs.
- No INTERNET permission or network clients by default.
- AI Studio may use Gemini during code generation; this is development-time assistance and must not be embedded as runtime functionality.
- If local ML is proposed, it must be explicitly approved and its model/package size, memory, hardware, battery, licensing and compatibility documented.

## 4. Allowed local/platform functionality

Android platform APIs such as MediaStore, ContentResolver, system permission UI, system biometric prompt and system sharesheet may be used when the user approves the related feature. These are device OS facilities, not hosted AI APIs.

## 5. App size strategy

- Prefer platform capabilities and minimal AndroidX libraries.
- Minimize transitive dependencies, fonts, icons, demo images and duplicate resources.
- No unapproved model files or native libraries.
- Enable release optimization/shrinking according to the actual Android Gradle Plugin version.
- Establish a size target after measuring a first minimal release artifact.

## 6. Candidate features

Albums, favorites, sorting, search, private vault, recycle bin, editing, collage, slideshow, memories, duplicate detection, AI enhancements and widgets remain Pending until user approval. See [FEATURE_BACKLOG.md](FEATURE_BACKLOG.md).

## 7. Android media access

Handle Android 14+ selected/partial photo-video access. Re-check permission state when the app resumes and refresh media. Do not assume full access from a previous permission result.

See [Android media access research](research/ANDROID_MEDIA_ACCESS.md).

## 8. Change control

For every approved feature assign a stable FR ID, exact behaviour and acceptance criteria; update this file, backlog, decisions and changelog.
