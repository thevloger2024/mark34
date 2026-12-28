# MARK 34 — Leaf Gallery Product Requirements

**Status:** Confirmed baseline and local/offline constraints  
**Updated:** 2026-12-17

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
| FR-010 | Support both online and offline operating conditions. | Core gallery and every approved local feature work with network disabled; connected mode only runs specifically approved non-AI online functions; no photo/video upload or remote AI. |
| NFR-001 | Minimum practical app size. | Dependencies/assets/model sizes reviewed; real release size recorded. |
| UI-001 | iPhone-inspired calm, simple-yet-refined Sticky Liquid Glass native Android visual system. | Sticky floating translucent chrome (top bar, bottom pill, date headers, sheets), smooth frosted blur with crisp fallback, uncluttered layout, readable contrast, restrained motion and verified accessibility across target devices (final tokens in Phase 2). |

Detailed, testable criteria and evidence requirements are in [ACCEPTANCE_CRITERIA.md](ACCEPTANCE_CRITERIA.md). See also [AI Studio Blueprint](AI_STUDIO_BLUEPRINT.md) and [Feature & Tool Tree](FEATURE_TOOL_TREE.md) for planning maps (non-approval documentation).

## 3. AI and network restrictions

- The installed app must not call any AI API from any provider.
- No AI endpoint, model-hosting API, embedding endpoint, remote vision API or cloud inference.
- No Firebase AI Logic; it still makes remote model calls.
- No server, remote backend, Firebase Auth, Firestore, Cloud Storage, analytics, ads, telemetry or crash-upload SDKs.
- No INTERNET permission, network client or model downloader is added until a specific non-AI online feature or model-delivery flow is documented and approved. Dual-mode support does not approve unspecified online services.
- Connected mode must not send photos, videos, thumbnails, metadata, embeddings or prompts off-device. No AI API or remote AI inference is allowed.
- AI Studio may use Gemini during code generation; this is development-time assistance and must not be embedded as runtime functionality.
- If a local ML model is proposed, its licence, exact package size, memory, hardware, battery, download/storage lifecycle and device compatibility must be assessed before selection.

## 4. Allowed local/platform functionality

Android platform APIs such as MediaStore, ContentResolver, system permission UI, system biometric prompt and system sharesheet may be used when the user approves the related feature. These are device OS facilities, not hosted AI APIs.

## 5. App size strategy

- Prefer platform capabilities and minimal AndroidX libraries.
- Minimize transitive dependencies, fonts, icons, demo images and duplicate resources.
- No unapproved model files or native libraries.
- Enable release optimization/shrinking according to the actual Android Gradle Plugin version.
- Establish a size target after measuring a first minimal release artifact.

## 6. User-requested feature candidates (exact scope pending)

- Built-in photo enhancement, preferably offline.
- Built-in background removal, preferably offline.
- Both connected and disconnected operating conditions; exact online-only capabilities remain to be defined.
- User-requested Private Vault / hidden media / biometric lock is captured as a Pending feature candidate; secure storage design and recovery policy are still under research.
- Recently Deleted / restore / permanent-delete protection is a Pending feature candidate; system trash expiry and older-Android fallback are under research.

These requests are captured in [FEATURE_BACKLOG.md](FEATURE_BACKLOG.md). Exact controls, quality tiers, model/runtime, model delivery, storage costs and device support are not yet approved. No implementation begins solely from this request.

### Pending local media feature candidates

- **CAND-001 — Timeline:** combined photo/video date timeline; valid capture date first, added date fallback, with explicit timezone/missing-date behaviour still to be decided.
- **CAND-002 — Albums/Folders:** folder-aware albums and provider buckets, with volume/path collision protection and counts limited to media currently accessible to the app.
- **CAND-003 — Favourites/Sorting:** app-local favourites plus user-selectable sort orders; exact choices, defaults and persistence remain open.
- **CAND-004 — Offline Local Search:** search permitted local photo/video metadata such as filename/title, type, date, folder, size, dimensions and duration. Search history, exact match semantics and filter set remain open; no OCR/face/object/semantic/GPS/transcript search is implied.
- **CAND-005 — Duplicate/Similar Media:** local exact byte-level matching with streaming SHA-256, plus optional non-AI perceptual-hash review for visually near-duplicate photos. Exact duplicates and visual matches must be labelled separately; automatic deletion is prohibited. Video frame-similarity, cache and scan scope remain open.
- **CAND-006 — Hidden Album:** app-local visibility-only markers hide selected items from all normal Leaf Gallery surfaces while preserving originals. It is not encryption, a lock or a Private Vault; other apps may still access shared originals. Exact navigation, batch/undo and stale-item policy remain open.
- **CAND-007 — Private Vault:** proposed app-private storage with authenticated encryption for media and metadata, Android Keystore-protected keys and system biometric/device-credential authentication. Key invalidation, hardware level, large-file streaming, backup/device-transfer exclusion, uninstall loss, recovery export and original-preservation policy remain open.
- **CAND-009 — File operations:** user-initiated Move, Copy, Rename, Share and Delete for accessible local photos/videos. MediaStore ownership and system consent, SAF provider capability flags, stream-copy integrity, content-URI Sharesheet grants, destination collisions and CAND-008 trash/permanent-delete separation remain open.
- **CAND-023 — Smart Delete:** dedicated, user-opened full-screen photo triage. Right swipe = Keep/Skip; left swipe = mark for review only; provide Undo and visible buttons; inspect/unmark the local queue before a separate Android system-trash confirmation. Photos-only is the starting proposal. Video support, filters/scope, ordering, favourites, session resume and minimum Android version remain open owner decisions. See [Smart Delete research](research/SMART_DELETE.md).

These candidates have not been approved for the first release. No database/library, permission, UI or implementation decision follows from their appearance here. See [Albums, Timeline and Sorting research](research/ALBUMS_TIMELINE_SORTING.md) and [Offline Local Search research](research/LOCAL_SEARCH.md). See [Duplicate Detection research](research/DUPLICATE_DETECTION.md). See [Hidden Album research](research/HIDDEN_ALBUM.md) and [File Operations research](research/FILE_OPERATIONS.md).
 See [Smart Delete swipe triage research](research/SMART_DELETE.md).

## 7. Android media access

Handle Android 14+ selected/partial photo-video access. Re-check permission state when the app resumes and refresh media. Do not assume full access from a previous permission result.

See [Android media access research](research/ANDROID_MEDIA_ACCESS.md), [On-device image tools research](research/ON_DEVICE_IMAGE_TOOLS.md), [Private Vault security research](research/PRIVATE_VAULT_SECURITY.md) and [Recently Deleted/Trash research](research/RECENTLY_DELETED_AND_TRASH.md).

## 8. UI design direction

UI-001 is the confirmed user visual direction (`D-019` / `D-031`): **iPhone-inspired calm, simple-yet-refined Sticky Liquid Glass native Android UI**. Use sticky floating translucent chrome (top bar, bottom pill, date headers, sheets), restrained frosted blur/highlights, fine borders, subtle depth and smooth restrained motion — explicitly avoiding noisy, neon or cluttered modern styling. Maintain contrast and readable controls. Blur must be adaptive and performance-aware, with a crisp blur-free translucent-gradient fallback when unsupported or too expensive. Detailed tokens and screens belong in Phase 2. See [UI Design System Direction](decisions/UI_DESIGN_SYSTEM.md) and [AI Studio Blueprint](AI_STUDIO_BLUEPRINT.md).

## 9. Change control

For every approved feature assign a stable FR ID, exact behaviour and acceptance criteria; update this file, backlog, decisions and changelog.
