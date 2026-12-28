# MARK 34 — Architecture and Product Decisions

Append significant decisions with date, rationale, source and status.

## D-001 — Product identity
- 2026-12-15 — Leaf Gallery, project MARK 34. Locked by user.

## D-002 — Local-first media
- 2026-12-15 — Local phone photos/videos; no login, cloud backup or automatic upload. Confirmed.

## D-003 — Google AI Studio
- 2026-12-15 — User-selected native Android build environment. Confirmed.

## D-004 — Competitor research
- 2026-12-15 — Google Photos, Samsung, Apple, vivo, Xiaomi and POCO are references only; their features need user approval.

## D-005 — Repository identity audit
- GitHub returned repository ID 1497761562 for earlier mark32 and later mark34 lookups; original README said `# mark32`. Document as MARK 34 / Leaf Gallery under user's current instruction; do not import MARK 32 code or requirements.

## D-006 — Android selected/partial media access
- Android 14+ may offer selected photos/videos. Re-check permission and media access on resume.
- Source: https://developer.android.com/about/versions/14/changes/partial-photo-video-access

## D-007 — Phase 1 approval gate
- Phase 1 is requirements discovery; first-release scope approval required before Phase 2.

## D-008 — Kotlin + Compose
- Google AI Studio native Android uses Kotlin/Jetpack Compose. Rust/NDK not selected for first AI Studio release.
- Sources: https://developer.android.com/kotlin/first ; https://developer.android.com/blog/posts/build-native-android-apps-in-google-ai-studio

## D-009 — No API keys and no remote runtime service
- No keys, backend or external runtime API. Confirmed.

## D-010 — Absolute ban on AI APIs
- No AI API from any provider, including Gemini, OpenAI, Claude, Groq, OpenRouter, Hugging Face Inference or any other hosted AI endpoint.
- No remote AI inference, media uploads or cloud model processing.
- Firebase AI Logic is excluded because it still makes remote model calls.
- AI Studio may generate source during development; this does not authorize runtime AI calls.
- Confirmed by user.

## D-011 — Built-in/offline features
- Approved features must run locally; Android system facilities may be used. On-device ML models require explicit approval and size/performance review.

## D-012 — Minimum size
- Minimize dependencies/assets/models; enable R8/resource shrinking; measure actual artifacts before setting an MB goal.
- Source: https://developer.android.com/topic/performance/app-optimization/enable-app-optimization

## D-013 — AI Studio GitHub export documentation discrepancy
- Google Android Developers' 19 May 2026 post says native Android projects can be handed off via ZIP or direct GitHub export. Another Android-specific help page has described ZIP-only export.
- Check the current Android Build UI and target repository at implementation time; ZIP is fallback.
- Sources: https://developer.android.com/blog/posts/build-native-android-apps-in-google-ai-studio ; https://ai.google.dev/gemini-api/docs/aistudio-android

## D-014 — Google Play photo/video permission assessment
- A full gallery app whose core functionality manages the user's photo/video library may need broad media permissions. Google Play restricts READ_MEDIA_IMAGES/VIDEO and may require a Play Console declaration explaining why Photo Picker is insufficient.
- Avoid MANAGE_EXTERNAL_STORAGE for an ordinary gallery.
- Source: https://support.google.com/googleplay/android-developer/answer/16935362
- Status: Product-distribution constraint; check current policy before submission.


## D-015 — Dual online/offline operating direction
- 2026-12-15 — User confirmed Leaf Gallery should support both online and offline use.
- Core gallery and every approved local feature must remain usable with network disabled.
- Exact connected-mode features are not yet specified. No generic backend, cloud backup, account, automatic media upload or remote AI processing is approved.
- A named non-AI online feature or model-pack download requires its own documented permission, privacy, host, size and offline-after-download decision.
- Status: Direction confirmed; exact online scope open.

## D-016 — Built-in background removal and image enhancement requests
- 2026-12-15 — User requested both tools as built-in Leaf Gallery features, preferably usable offline.
- Local on-device processing only; no AI API from any provider, no remote image processing and no media upload.
- Exact controls, quality expectations, model selection, delivery method, storage cost and supported-device matrix remain open.
- Status: User request captured; implementation scope not approved.

## D-017 — On-device image model trade-off research
- 2026-12-15 — Research found U²-Netp at about 4.36 MiB (Apache-2.0) with a quality trade-off; ORMBG LiteRT at 176,240,148 bytes (~168 MiB), tested in a published recipe on Pixel 8a only; CPGA-Net low-light enhancement at 0.1 MB (MIT), with a Pixel 8a low-light benchmark.
- No candidate is selected. These models have not been verified on the user's handset.
- LiteRT runtime may reduce bundled runtime size, but model files still consume APK or local storage.
- Sources and constraints: [on-device image tools research](research/ON_DEVICE_IMAGE_TOOLS.md), https://developer.android.com/ai/custom
- Status: Research only; device tests and user approval required.


## D-018 — Local video editor feasibility research
- 2026-12-15 — Android Media3 Transformer documentation confirms local trim, crop, rotate, scale/resize, text/image overlays, effects, audio processing/removal, format conversion and export.
- The current guide sample uses Media3 1.11.1; this is not a dependency-adoption decision. APK/AAB size, compatibility and transitive dependencies must be measured before use.
- HDR requires supported OS/device encoder capabilities. MP4 edit-list trimming can leave hidden pre-roll data visible in players that ignore edit lists; safe trimming/export must account for this.
- Speed-change export, split/join and multi-track music mixing remain unverified in this research.
- Sources: https://developer.android.com/media/implement/editing-app ; https://developer.android.com/media/media3/transformer/transformations ; https://developer.android.com/reference/androidx/media3/transformer/Transformer
- Status: Research only. CAND-013 remains Pending; no dependency or code added.


## D-019 — Liquid Glass-inspired UI direction
- 2026-12-17 — User explicitly selected a Liquid Glass-inspired look for Leaf Gallery.
- Use translucent layered surfaces, subtle frosted-glass blur, thin highlights/borders, depth and restrained motion.
- Accessibility, contrast and smooth performance take precedence over maximum blur. Provide a translucent gradient/tint fallback when blur is unsupported, disabled or too expensive.
- Detailed tokens, screen layouts and interaction design are deferred to Phase 2.
- Sources: https://developer.android.com/develop/ui/compose/graphics/blur/overview ; https://source.android.com/docs/core/display/window-blurs
- Status: Visual direction confirmed; implementation not started.

## D-020 — Private Vault and hidden-media research
- 2026-12-17 — Private Vault / Hidden Photos / biometric lock selected as the next requirements-discovery area.
- Distinguish an in-app hidden album from a secure encrypted vault. A hidden album alone must not be described as secure storage.
- Research direction: app-private internal storage, authenticated encryption, Android Keystore-protected key and system BiometricPrompt/device-credential fallback.
- Exact threat model, import/copy/move policy, recovery/export, backup exclusion, lock timeout, key invalidation and uninstall-loss warning remain open.
- Sources: https://developer.android.com/privacy-and-security/keystore ; https://developer.android.com/privacy-and-security/security-best-practices ; https://developer.android.com/reference/androidx/biometric/BiometricPrompt
- Status: Research only; CAND-006 and CAND-007 remain Pending. No code or dependency added.


## D-021 — Recently Deleted and permanent-delete protection research
- 2026-12-17 — CAND-008 was selected as the next requirements-discovery area.
- Android 11+ MediaStore supports user-confirmed trash/restore via createTrashRequest and separate permanent deletion via createDeleteRequest. Normal queries exclude trashed items by default; MATCH_ONLY can query the trash.
- DATE_EXPIRES is provider-controlled; Android documents typical trash expiry around 30 days. Leaf Gallery must read the actual expiry and not hard-code a guarantee.
- Pre-API 30 app-managed fallback would require a verified local copy before any original deletion and can consume extra storage / be lost on uninstall. Failure must leave the source untouched.
- Do not request MANAGE_MEDIA merely to bypass system confirmation prompts; no broad all-files permission.
- Sources: https://developer.android.com/reference/android/provider/MediaStore ; https://developer.android.com/reference/android/provider/MediaStore.MediaColumns ; https://developer.android.com/training/data-storage/shared/media
- Status: Research only; retention policy, source scope and supported Android fallback remain open. No code or permission added.


## D-022 — Timeline, albums, folders and sorting research
- 2026-12-17 — CAND-001, CAND-002 and CAND-003 selected for requirements discovery.
- Use the MediaStore Images and Video collections for a full gallery; do not rely on MediaStore.Files for other apps' media under scoped storage.
- DATE_TAKEN is milliseconds, DATE_ADDED and DATE_MODIFIED are seconds. Prefer valid capture time for the capture timeline, use added time only as fallback, and keep modified time distinct.
- For API 29+, RELATIVE_PATH plus storage-volume identity is the proposed real-folder key; BUCKET_DISPLAY_NAME is only a presentation cluster and is not unique by itself. Counts must be limited to currently accessible media.
- Favourites are proposed as local app-only markers with no original-file mutation or cloud sync. Candidate sort orders and deterministic tie-breaks are documented in the research file.
- Sources: https://developer.android.com/reference/android/provider/MediaStore.MediaColumns ; https://developer.android.com/reference/android/provider/MediaStore ; https://developer.android.com/training/data-storage/shared/media ; https://developer.android.com/reference/android/content/ContentResolver ; https://developer.android.com/about/versions/14/changes/partial-photo-video-access
- Status: Research only. CAND-001/002/003 remain Pending; no UI, default, permission, dependency, database or code approved.
- Research document: [Albums, Timeline and Sorting](research/ALBUMS_TIMELINE_SORTING.md).

## D-023 — MediaStore cache freshness and Downloads access
- 2026-12-17 — Current Android documentation confirms `MediaStore.getVersion()` can detect substantial MediaStore changes; compare it at process startup and fully reconcile cached data if it changed. Ordinary app-side media inserts do not necessarily change this version.
- Where R Extensions 1+ generation APIs are available, `getGeneration()` and `GENERATION_ADDED` / `GENERATION_MODIFIED` can support incremental sync. Confirm version first; a changed version requires a full sync because generation values may reset. This remains optional and must not raise the minimum supported API requirement.
- A `ContentObserver` can notify Leaf Gallery that a collection may have changed; callbacks should be debounced and followed by a current-permission query. Notifications are refresh signals, not a complete index.
- Another app's `MediaStore.Downloads` item requires user-mediated SAF access; a normal photo/video permission is not a universal Downloads grant.
- Sources: https://developer.android.com/training/data-storage/shared/media ; https://developer.android.com/reference/android/provider/MediaStore ; https://developer.android.com/reference/android/content/ContentResolver
- Status: Research only. No cache implementation, SAF permission, new dependency, manifest change or first-release approval.

## D-024 — Offline metadata search research
- 2026-12-17 — CAND-004 is researched as an offline, metadata-only search over currently accessible MediaStore Images and Video records.
- Candidate fields include DISPLAY_NAME/TITLE, MIME_TYPE, date fields, SIZE, WIDTH/HEIGHT, DURATION and the approved CAND-002 folder identity. No GPS, OCR, faces/people, objects/scenes, semantic labels or audio transcript search is included.
- Use explicit projections and parameterized ContentResolver selection arguments. Never concatenate user-provided text into SQL; run off the main thread, cancel obsolete queries and paginate results.
- Initial recommendation: do not add a duplicate search index/database for basic metadata search. AppSearch LocalStorage can be evaluated only if later device benchmarks justify it; no AppSearch/Room dependency is approved now.
- Search history is not persisted by default; query text and filenames must not be logged or transmitted.
- Sources: https://developer.android.com/reference/android/content/ContentResolver ; https://developer.android.com/reference/android/provider/MediaStore.MediaColumns ; https://developer.android.com/develop/ui/views/search/appsearch ; https://developer.android.com/training/data-storage/shared/media
- Status: Research only. CAND-004 remains Pending; no UI, permission, dependency, index, database or app code approved.
- Research document: [Offline Local Search](research/LOCAL_SEARCH.md).

## D-025 — Duplicate and similar media detection research
- 2026-12-17 — CAND-005 separates exact byte-level duplicates from perceptual near-duplicate suggestions.
- Exact candidate: prefilter by equal byte size, then stream content URIs through platform SHA-256 MessageDigest; optionally compare streams byte-for-byte after matching digests for strict confirmation.
- Photo similarity candidate: small orientation-normalized thumbnails, pHash/dHash and Hamming distance. Thresholds must be calibrated against labelled fixtures; perceptual similarity is not proof of duplicate content.
- Exact video copies can use file SHA-256. Video frame similarity via scaled MediaMetadataRetriever samples is expensive/device-dependent and should be deferred unless target-device measurement proves it practical.
- Scanning should be user-initiated and cancellable. Never auto-delete, move or overwrite media; any later removal follows separately approved file-action/trash workflows.
- No third-party hashing library, OpenCV, AppSearch/database, native code or model is approved. No AI API/remote lookup is permitted.
- Sources: https://developer.android.com/reference/java/security/MessageDigest ; https://developer.android.com/reference/android/content/ContentResolver ; https://developer.android.com/reference/android/media/MediaMetadataRetriever ; https://www.mdpi.com/2079-9292/15/7/1493
- Status: Research only; CAND-005 remains Pending. No scan UI, permission, cache store, dependency or app code approved.
- Research document: [Duplicate Detection](research/DUPLICATE_DETECTION.md).

## D-026 — Hidden Album visibility-only research
- 2026-12-17 — CAND-006 is defined as an app-local visibility marker, not a secure storage function. Hidden media remains in shared storage and may still be visible to other galleries, file managers and apps with media permission.
- Proposed behaviour: exclude hidden items from all normal Leaf Gallery surfaces and show currently accessible hidden items only in a dedicated Hidden Album view. Hide/unhide does not modify original bytes, names, path, EXIF or MediaStore state.
- Do not use `.nomedia` as a per-item toggle: Android's media scanner ignore marker applies to the containing directory and subdirectories. Do not misuse IS_PENDING (unfinished insertion) or IS_TRASHED (Recently Deleted expiry/restore) for hiding.
- Store only minimal per-item visibility metadata locally, app-private and excluded from cloud backup. Exact persistence and identity/reconciliation design are Phase 3 decisions. App uninstall may remove markers while shared originals remain unchanged.
- Clearly disclose that Hidden Album is not encryption, PIN/biometric protection or Private Vault. CAND-007 remains the separate encrypted-vault candidate.
- Sources: https://developer.android.com/reference/android/provider/MediaStore#MEDIA_IGNORE_FILENAME ; https://developer.android.com/reference/android/provider/MediaStore.MediaColumns#IS_PENDING ; https://developer.android.com/reference/android/provider/MediaStore.MediaColumns#IS_TRASHED ; https://developer.android.com/training/data-storage/app-specific ; https://developer.android.com/identity/data/autobackup
- Status: Research only. CAND-006 remains Pending; no UI, lock, permission, persistence library, manifest change or app code approved.
- Research document: [Hidden Album](research/HIDDEN_ALBUM.md).

## D-027 — Private Vault crypto, authentication and recovery research
- 2026-12-17 — Expanded CAND-007 research confirms that a secure vault requires app-layer authenticated encryption for media, metadata, manifest and thumbnails; Android internal storage sandboxing alone is not the whole vault design.
- Android cryptography guidance recommends AES-GCM among suitable choices. Android Keystore should protect a non-exportable key and require system user authentication. Actual software/TEE/StrongBox level varies by handset; StrongBox is optional, slower and not guaranteed.
- BiometricPrompt authenticator combinations differ by Android version: DEVICE_CREDENTIAL alone and BIOMETRIC_STRONG + DEVICE_CREDENTIAL are unsupported on API 28–29; API 30+ supports the updated flows. Biometric enrollment or secure-lock-screen changes can invalidate authentication-bound keys.
- Large videos need bounded-memory authenticated streaming and random-access prototype tests. Google Tink Streaming AEAD is one candidate (Android artifact documented at 1.24.0/API 24+), but dependency size, native contents, licence and Keystore/user-auth integration must be evaluated. No Tink or crypto dependency is approved.
- Android Auto Backup and device-to-device transfer are distinct policy paths. For Android 12+ targets, allowBackup=false alone may not prevent D2D transfer on some OEMs; explicitly exclude vault ciphertext, manifests, wrapped keys and temp/export files from cloud backup and device transfer.
- Keep originals unchanged by default. An optional passphrase-encrypted SAF export/import may allow user-controlled device migration; lost passphrase means no recovery. No automatic cloud backup or key-loss bypass.
- Consider FLAG_SECURE as defence in depth for vault windows; it is not protection against external cameras, rooted devices or every privileged capture.
- Sources: https://developer.android.com/privacy-and-security/keystore ; https://developer.android.com/reference/androidx/biometric/BiometricPrompt.PromptInfo.Builder ; https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec.Builder ; https://developer.android.com/privacy-and-security/cryptography ; https://developer.android.com/identity/data/autobackup ; https://developer.android.com/training/data-storage/app-specific ; https://developers.google.com/tink/streaming-aead ; https://developers.google.com/tink/setup/java
- Status: Research only. CAND-007 remains Pending; no key, manifest, permission, dependency, storage file or app code approved.
- Research document: [Private Vault security research](research/PRIVATE_VAULT_SECURITY.md).

## D-028 — File operations and scoped-storage safety research
- 2026-12-17 — CAND-009 research covers user-initiated Move, Copy, Rename, Share and Delete for accessible local photos/videos.
- MediaStore is the primary path for shared photos/videos. On Android 10+ a media item owned by Leaf Gallery can be updated; changing DISPLAY_NAME or RELATIVE_PATH can rename/move it. Other-app-owned media requires the applicable user-consent flow (RecoverableSecurityException on Android 10; createWriteRequest/createDeleteRequest/createTrashRequest group flows on Android 11+ where applicable).
- SAF DocumentsContract operations are provider-capability based. Check FLAG_SUPPORTS_COPY/MOVE/RENAME/DELETE; copy/move APIs are API 24+, rename is API 21+. A rename can return a new URI/document ID. A missing move capability must not trigger silent copy+delete.
- Copy should stream, preserve source, prevent overwrite and publish no partial output; MediaStore IS_PENDING is only for staging a new incomplete item. Share via Sharesheet content:// URI and temporary read grant, never file:// or raw paths.
- Delete must distinguish CAND-008 trash from permanent deletion and use OS/provider user consent. Do not request MANAGE_MEDIA or MANAGE_EXTERNAL_STORAGE to bypass prompts.
- Sources: https://developer.android.com/training/data-storage/shared/media ; https://developer.android.com/reference/android/provider/MediaStore ; https://developer.android.com/reference/android/provider/DocumentsContract ; https://developer.android.com/training/secure-file-sharing/share-file ; https://developer.android.com/reference/androidx/core/content/FileProvider
- Status: Research only. CAND-009 remains Pending. Exact media types, destinations, collisions, batch UX, fallback move, share metadata/hidden-vault policy and minSdk remain open. No permission, dependency, provider, UI, manifest change or app code approved.
- Research document: [File Operations](research/FILE_OPERATIONS.md).


## D-029 — Smart Delete swipe triage research

- 2026-12-26 — The owner requested a dedicated Smart Delete page where each photo is displayed full-screen; right swipe keeps/skips, and left swipe marks the photo for deletion.
- Research compared a reported Google Photos swipe-cleanup prototype (APK teardown reporting) with swipe-cleaner app flows (Pixder, Photo Rescue and Oust). The reusable pattern is one-item-at-a-time triage, progress, undo and a separate review queue. The Google Photos source is prototype reporting, not proof of general availability.
- **Proposed safety decision:** a swipe records a local decision only. Right = Keep/Skip; left = Mark for review. Never delete/trash during a swipe. The user must inspect the full queue, may unmark items, then make a distinct in-app confirmation followed by Android system consent before media moves to Recently Deleted.
- On Android 11 / API 30+, MediaStore system trash request is the preferred platform route and must be handled through the OS confirmation flow. Permanent deletion is out of scope. Connect to CAND-008; do not request MANAGE_MEDIA to bypass confirmation.
- Before API 30, CAND-008's older-version fallback remains unresolved. Smart Delete must not silently delete; disable the commit action until a safe, approved, tested fallback exists.
- Proposed first scope: photos only; video support, filters, ordering, favourite policy, session persistence, batching, minSdk and staging priority remain open owner decisions.
- No Android code, UI, permission, dependency, database, manifest or network integration is approved. CAND-023 remains Pending; this is not release approval.
- Research: [Smart Delete swipe triage](research/SMART_DELETE.md); platform: https://developer.android.com/reference/android/provider/MediaStore and https://developer.android.com/training/data-storage/shared/media; interaction examples listed in the research note.


## D-030 — Smart Delete owner decision brief (proposal register only)

- 2026-12-26 — The Phase 1 planning continuation created [Smart Delete Owner Decision Brief](SMART_DELETE_OWNER_DECISIONS.md), which organises eleven open first-slice choices as SD-OD-01 through SD-OD-11.
- Suggested defaults cover photos-only scope, current MediaStore permission scope, no initial filters, newest-first ordering, protected/favourite handling, local session resume, batch queue confirmation, no storage estimate, API 30+ system trash, no SAF-only documents and P2 staging.
- These are recommendations for owner review, not selected product decisions. No owner acceptance is recorded by this entry. CAND-023 remains Pending; PH1-D13 remains open; Phase 1 remains In Progress.
- No app source, UI, permission, manifest, dependency, database, background worker, network, AI API, signing, APK/AAB or release workflow is approved or changed.
- Status: Proposal/documentation register only — owner decision required.

## D-031 — Owner UI refinement: iPhone-inspired Sticky Liquid Glass direction
- 2026-12-28 — Refines `D-019` with the owner's explicit aesthetic preference: **iPhone-inspired, calm, simple-yet-refined Sticky Liquid Glass UI**.
- Key design traits: sticky floating translucent top bar, bottom pill navigation, sticky date headers and sheets; restrained frosted blur with a crisp blur-free translucent fallback when unsupported, disabled or too costly; high-contrast readable typography and destructive controls; calm spacing and smooth restrained motion.
- Explicit anti-goal: **NOT** noisy, neon, over-animated or cluttered modern UI.
- Final visual tokens, exact screen layouts, blur radii and interaction timings remain Phase 2 design deliverables, and runtime smoothness/contrast checks remain `NOT RUN` until device testing.
- Related: [UI Design System Direction](decisions/UI_DESIGN_SYSTEM.md), [AI Studio Blueprint](AI_STUDIO_BLUEPRINT.md), [Sticky Liquid Glass UI Prompt](../prompts/09_STICKY_LIQUID_GLASS_UI_PROMPT.md).
- Status: Visual direction refined; final tokens and screens remain Phase 2.

## D-032 — Complete Tree Suite, AI Studio Blueprint & Prompt Kit (documentation only)
- 2026-12-28 — Added the consolidated Phase 1 planning/handoff documentation package:
  - [Work Tree](WORK_TREE.md)
  - [Feature & Tool Tree](FEATURE_TOOL_TREE.md)
  - [AI Studio Blueprint](AI_STUDIO_BLUEPRINT.md)
  - [AI Studio Super Prompt](../prompts/07_AI_STUDIO_SUPER_PROMPT.md)
  - [Tool Build Prompts](../prompts/08_TOOL_BUILD_PROMPTS.md)
  - [Sticky Liquid Glass UI Prompt](../prompts/09_STICKY_LIQUID_GLASS_UI_PROMPT.md)
  - [Commands and Rules](../prompts/10_COMMANDS_AND_RULES.md)
- **Non-approval boundary:** These documents organize requirements, tool boundaries, UI direction and prompt templates only. They grant **zero** feature, permission, library, ML model, database, network exception or implementation code approvals. All `CAND-001`–`023` items, `PH1-D01`–`13` decisions and `SD-OD-01`–`11` Smart Delete defaults remain Pending; all Android build/runtime checks remain `NOT RUN`.
- **Audit-register note:** Historical duplicate IDs already present in `docs/CHANGELOG.md` are preserved untouched in accordance with the append-only audit rule in `MARK-UNIVERSAL-CHANGE-CONTROL.md`.
- Status: Documentation/blueprint package recorded; Phase 1 remains In Progress.
