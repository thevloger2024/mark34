# MARK 34 — Local Feature Feasibility (Phase 1 Research)

**Purpose:** Preliminary technical assessment of candidates already present in `FEATURE_BACKLOG.md`.  
**Status:** Research only. Nothing in this file is automatically approved for the first release.  
**Constraints:** No AI API of any provider, no remote AI, no API keys, no cloud backup, local/offline operation and minimum practical app size.  
**Implementation blueprint:** For the consolidated AI Studio module map, component architecture, and implementation guardrails derived from this research, see [AI Studio Blueprint](AI_STUDIO_BLUEPRINT.md).

## 1. Candidate feasibility matrix

| Candidate | Possible local implementation | External AI API needed? | Likely size/complexity | Phase 1 view |
|---|---|---:|---|---|
| Photo/video listing | Android MediaStore Images + Video collections through ContentResolver; merge normalised local results | No | Low–medium | Core gallery foundation; under scoped storage do not rely on MediaStore.Files for other apps' media |
| Timeline/date sorting | DATE_TAKEN (ms), DATE_ADDED (s), DATE_MODIFIED (s), structured ContentResolver sort args and a normalised local comparator | No | Low–medium | Good candidate; timestamp units, missing dates, merged image/video order and timezone edge cases need tests |
| Albums/folders | RELATIVE_PATH + volume identity on API 29+; provider bucket metadata as a first-level cluster and version-aware fallback | No | Low–medium | Good candidate; display-name collisions and partial-access counts need care |
| Full-screen image viewer | Android image decoding and Compose UI | No | Low–medium | Good candidate |
| Smart Delete swipe triage (CAND-023) | MediaStore Images + full-screen Compose card, permission-scoped local decision queue, Undo and reviewed batch trash request | No | Low–medium UI; medium lifecycle/permission/API compatibility | Feasible with platform APIs; deletion is not performed on swipe and requires in-app review plus API-30+ Android consent. Pre-API-30 fallback remains unresolved. See [Smart Delete research](research/SMART_DELETE.md). |
| Video playback | Android platform media APIs; Media3 is an optional library alternative | No | Medium | Compare compatibility and size before selection |
| Offline metadata search | MediaStore Images/Video metadata; parameterized ContentResolver queries plus bounded local matching | No | Low–medium | Direct queries likely sufficient; avoid an extra index until benchmarks justify it. See [local search research](research/LOCAL_SEARCH.md). |
| Duplicate detection | Equal-size prefilter + streaming SHA-256 for exact byte copies; optional pHash/dHash on bounded image thumbnails | No | Exact hashing low–medium I/O; perceptual scan medium CPU/I/O; video frames high | Platform MessageDigest and ContentResolver APIs suffice; threshold, cache and video scope require target-device tests. See [duplicate research](research/DUPLICATE_DETECTION.md). |
| Favorites | App-local persistent marker keyed to media-provider identity; reconcile inaccessible/moved/deleted items | No | Low–medium | Good candidate; exact store and stale-record policy deferred to architecture |
| Photo details/metadata | MediaStore columns; EXIF where user permits | No | Low | Local, permission-scoped |
| Rename/move/copy/share/delete | MediaStore ownership-aware updates and system consent; SAF provider capability APIs; Sharesheet content URIs | No | Medium; provider/API variation and large-file copy I/O | Technically feasible; preserve source, check provider flags, verify partial failures and keep delete separate from CAND-008. See [file operations research](research/FILE_OPERATIONS.md). |
| Recently Deleted / restore | Android 11+ MediaStore createTrashRequest + IS_TRASHED query/restore; pre-API 30 candidate app-private copy/verify/delete/restore flow | No | Medium–high; old-device fallback duplicates storage and may be lost on uninstall | Android system trash expiry is typically around 30 days; use DATE_EXPIRES rather than hard-coded retention. Permanent deletion has a separate system confirmation request. Do not request MANAGE_MEDIA just to bypass prompts. See [trash research](research/RECENTLY_DELETED_AND_TRASH.md). |
| Basic photo editing (CAND-012) | Platform Bitmap/Canvas/Matrix/ColorMatrix; ImageDecoder API 28+ with a tested lower-API fallback if required; MediaStore new-copy export | No | Low–medium without third-party image library; high-resolution decode/export memory still needs measurement | Technically feasible as a non-destructive manual editor; keep source unchanged, publish only a completed copy, and treat JPEG/PNG/WebP, EXIF and colour handling as explicit decisions. See [photo editing pipeline research](research/PHOTO_EDITING_PIPELINE.md). |
| Video trim/edit/export | AndroidX Media3 Transformer; platform MediaCodec/MediaMuxer alternative | No, for local media and local export | Medium–high; codec/device compatibility and dependency size must be tested | Official docs cover trim, crop, rotate, resize, overlays/effects, audio processing and format conversion. Speed-change export and multi-clip/audio workflows need separate validation. See [video tools research](research/VIDEO_EDITING_TOOLS.md). |
| Collage/slideshow | Local Compose/Canvas rendering | No | Low–medium | Possible without AI |
| Smart folders/categories | Folder, MIME type and metadata rules | No | Low–medium | Non-AI classification candidate |
| Face grouping / semantic search | On-device ML model and local vector/index storage | No remote API, if truly local | High model/RAM/privacy cost | Separate approval and model assessment required |
| Simple background removal (CAND-021) | On-device segmentation model + local alpha-mask/compositing | No, if inference stays on device | Published candidates include 4.36 MiB U²-Netp ONNX, 88 MB U²-Net FP16 LiteRT and 176 MB ORMBG LiteRT | Licence and formats differ; Pixel 8a results do not validate the target handset. Target-device quality, RAM and latency tests required; no model/runtime selected. See [image-tools research](research/ON_DEVICE_IMAGE_TOOLS.md). |
| Photo enhancement (CAND-022) | Separate on-device models for low-light, denoise and super-resolution; manual controls are CAND-012 | No, if inference stays on device | Published examples range from ~0.1 MB CPGA-Net low-light to 7.7 MB EDSR ×4 and 62.5 MB NAFNet denoising | Each model solves a specific task; no universal enhancer or model is selected. Verify licence, artifacts, RAM and target-device performance. See [image-tools research](research/ON_DEVICE_IMAGE_TOOLS.md). |
| Object removal / generative fill | On-device model and local inference pipeline | No remote API, if truly local | Potentially very high | Separate from background cutout; do not promise until model/device/size test |
| In-app Hidden Album | Per-item app-local visibility marker filtered from normal gallery surfaces | No | Low | No source mutation or extra media permission; use internal no-backup metadata and revalidate media identity. Not secure storage; other apps still see originals. See [Hidden Album research](research/HIDDEN_ALBUM.md). |
| Private Vault | App-private internal storage; authenticated encryption; Android Keystore key; system BiometricPrompt/device credential; optional streaming AEAD | No | High; encryption, large-video streaming, backup/D2D exclusions, recovery and key invalidation need device tests | Security-critical; do not add crypto dependency or delete originals before integrity verification and recovery policy approval. See [vault research](research/PRIVATE_VAULT_SECURITY.md). |
| Home-screen widget | Android AppWidget/Glance (if library justified) | No | Low–medium | Candidate only |

## Basic photo editor feasibility (CAND-012; Pending)

A platform-first crop/rotate/colour adjustment pipeline appears feasible without a model or hosted service. See [Photo Editing Pipeline research](research/PHOTO_EDITING_PIPELINE.md). CAND-012 is distinct from the model-backed CAND-021 background-removal and CAND-022 enhancement requests. The current backlog wording overlaps because CAND-022 also mentions basic controls; that scope split is a proposal only and needs reconciliation before feature approval. No image-processing dependency, edit controls, output format, EXIF policy or source-overwrite workflow is approved.

## Model-assisted image tools (CAND-021/CAND-022; Requested/Pending)

Keep the candidate boundaries distinct for owner review: CAND-012 is the conventional manual editor (crop/rotate/light/colour/filter controls) and CAND-021 is segmentation-based background removal. Proposed clarification for CAND-022 is task-specific model inference (low-light enhancement, denoising and super-resolution), excluding CAND-012 manual controls. This is a scope proposal only; all three candidate statuses remain unchanged and Pending/Requested.

The refreshed model inventory and current LiteRT/NNAPI runtime caveats are in [On-device image tools research](research/ON_DEVICE_IMAGE_TOOLS.md). No model, runtime, dependency, model pack, download flow, INTERNET permission, device support tier or release priority is selected. CAND-021/CAND-022 require the exact handset, RAM, Android build and GPU path to be measured before any recommendation becomes an implementation decision.

## Timeline, albums, folders and sorting feasibility

Android's MediaStore supplies capture, added and modified timestamps, relative directory metadata, bucket metadata and volume-aware collection access. DATE_TAKEN is milliseconds; DATE_ADDED and DATE_MODIFIED are seconds. Keep those units explicit. A valid capture timestamp should be preferred for a capture timeline; added time is a fallback, while modified time should remain a separately labelled concept.

For API 29+, RELATIVE_PATH is useful for folder organisation but is not a filesystem path. Pair it with volume identity so same-named folders on separate volumes do not merge. BUCKET_DISPLAY_NAME is a useful first-level cluster, not a unique key. Under scoped storage, MediaStore.Files is not a shortcut to query all other apps' media; use the Images and Video collections with the correct permission state. Android 14+ selected-media permissions mean all timeline/album results and counts must be based on currently accessible items.

Structured ContentResolver sort arguments support ordered columns and tie-break columns. A combined image/video timeline should normalise timestamp units and use a deterministic comparator. Favourites can be an app-local marker without modifying the underlying media; no Room/DataStore dependency is approved during research. See [Albums, Timeline and Sorting research](research/ALBUMS_TIMELINE_SORTING.md).

For cache freshness, use `MediaStore.getVersion()` at process startup to detect substantial index changes and trigger a full reconciliation. A `ContentObserver` may signal that a relevant collection changed; coalesce its callbacks and re-query with the current permission state. On devices exposing R Extensions 1+ generation APIs, generation-based incremental sync is an optional optimization after verifying the MediaStore version. Do not require extension APIs for the minimum supported device. Access to another app's `MediaStore.Downloads` item requires a user-mediated SAF flow; a normal gallery media permission does not imply universal Downloads access.

## Duplicate and similar media feasibility

CAND-005 separates byte-identical duplicates from visually near-duplicate images. For exact copies, group items by equal byte size first, then stream accessible content URIs through platform `java.security.MessageDigest` SHA-256. This avoids loading large media files into RAM. A same-size match is not enough; use the digest and optionally byte-stream confirmation before labelling a pair as byte-identical.

For photo near-duplicates, a small local pHash (DCT) or dHash can operate on bounded, orientation-normalized thumbnails. Compare bit signatures by Hamming distance; do not choose a universal threshold without labelled handset fixtures and precision/recall measurements. Perceptual hashes are fast but can miss heavy crop/rotation or confuse different burst frames and images with similar composition.

Android `ContentResolver.loadThumbnail` is the modern cancellable thumbnail API on API 29+; downsampled fallback is required for older supported versions. Bitmap decoding must be bounded. Video near-duplicate analysis could sample scaled frames using `MediaMetadataRetriever`, but this is costly and codec/OEM-dependent. Initial recommendation: exact video-file hashes only; defer video frame similarity.

Do not run a constant background scan. Prefer user-initiated, cancellable work with progress and limited concurrency. A persistent hash cache is a separate architecture decision; it must be app-private, clearable, permission-aware and invalidated when media changes. Hashes and scan results are sensitive local metadata.

No auto-delete, bulk-clean or original-file mutation is permitted. Any future removal must use the separately approved file-action/trash flow. No hashing library, OpenCV, AppSearch, database, native code or ML model is approved in Phase 1. See [Duplicate Detection research](research/DUPLICATE_DETECTION.md).

## Offline local search feasibility

CAND-004 is feasible with existing MediaStore metadata: DISPLAY_NAME/TITLE, MIME_TYPE, DATE_TAKEN, DATE_ADDED, DATE_MODIFIED, SIZE, WIDTH, HEIGHT, DURATION and the approved folder identity. Search Images and Video collections separately and merge normalized result models under the current permission scope.

Use an explicit projection and parameterized selection arguments; never concatenate user input into a SQL clause. Run queries off the main thread, cancel stale searches and paginate. Do not decode full-resolution images for metadata matching. Avoid logging query text or filenames and do not persist search history by default.

A separate index is not justified for the initial candidate. Android AppSearch offers local full-text indexing, but introduces index lifecycle and sync requirements; if a measured need emerges, evaluate LocalStorage only as a separate architecture decision. Do not use AppSearch PlatformStorage/PlayServicesStorage for private gallery metadata without a separate privacy review. No AppSearch, Room or other database dependency is approved in Phase 1.

OCR, faces/people, object/scene labels, semantic search, GPS and audio transcripts are outside CAND-004. They require separate model/permission/size/privacy research; no hosted AI API is allowed. See [Offline Local Search research](research/LOCAL_SEARCH.md).

## Recently Deleted / recycle-bin feasibility

Android 11+ supports a user-confirmed MediaStore trash state. Leaf Gallery can request trash and restore through createTrashRequest; trashed items are excluded from ordinary MediaStore queries by default and can be queried using MATCH_ONLY. A separate createDeleteRequest asks the system to permanently delete selected items. System DATE_EXPIRES is typically about 30 days but is provider-controlled and must be read per item. Do not use MANAGE_MEDIA to bypass confirmation prompts for this ordinary gallery use case.

Below Android 11, no equivalent system trash request exists in this researched MediaStore API. An app-managed fallback would need to copy to app-private storage, verify the copy, then obtain permission before deleting the original; it increases storage and can be lost when the app is uninstalled. If any step fails, leave the source untouched. Non-MediaStore documents require a user-mediated SAF flow. See [Recently Deleted and Trash research](research/RECENTLY_DELETED_AND_TRASH.md).

## Liquid Glass UI feasibility

A Liquid Glass-inspired UI is feasible with native Jetpack Compose drawing and platform blur. Compose surface blur and Android cross-window/background blur are different effects; cross-window blur is expensive and is not available on every device. Use it sparingly and always provide a readable translucent tint/gradient fallback. Do not add a heavy UI blur library without a documented need. Test scrolling, frame pacing, readability, battery and reduced-effects mode on the target device. See [UI Design System Direction](decisions/UI_DESIGN_SYSTEM.md).

## Hidden Album feasibility

CAND-006 is a low-complexity, local visibility-filter candidate. Store minimal per-item hidden markers in app-private local metadata and apply the filter consistently to every normal gallery surface. Keep the item in a separate Hidden Album view. No shared-media bytes, filename, EXIF or folder location need to be changed.

Do not use `.nomedia` as a per-item hide flag: Android defines it as a directory-level media-scanner ignore marker, affecting the folder and subfolders outside Leaf Gallery. Do not use MediaStore IS_PENDING (unfinished insertion) or IS_TRASHED (Recently Deleted state) as visibility flags. IS_FAVORITE is also not an app-private hide field.

Use internal app-private storage with explicit no-backup treatment for the hidden-state index, because the project forbids cloud backup. App-specific data is removed on uninstall; the shared original remains, so reinstall may restore normal visibility. Media identity must be validated (collection + volume + row/URI plus metadata fingerprint); stale or changed IDs must never hide another item. No Room/DataStore/library is approved in Phase 1.

The UI must disclose that the source stays in shared storage and may remain visible to other gallery apps/file managers or apps with media permission. Hidden Album is not PIN/biometric protected and is not a Private Vault. See [Hidden Album research](research/HIDDEN_ALBUM.md).

## Private Vault feasibility

CAND-007 is feasible only with app-layer authenticated encryption plus a device-protected key. Android's internal app-specific storage is sandboxed and Android 10+ internal storage is encrypted, but a vault must still encrypt its own content, sensitive metadata, manifest and thumbnails. Store ciphertext under a private no-backup location and keep all decrypted data out of ordinary caches/shared storage.

Android cryptography guidance recommends AES-GCM among supported choices. Use Android Keystore for a non-exportable key and require system user authentication for key use. The actual security level varies by device: inspect software/TEE/StrongBox and do not assume StrongBox exists. StrongBox has resource/performance trade-offs and should not be silently required or silently claimed.

Use AndroidX BiometricPrompt/Manager for strong biometrics and device credential. Authenticator combinations are not identical on API 28-29 and API 30+, so the minSdk decision and authentication/key-policy matrix are blockers. Biometric enrollment or secure lock-screen changes can irreversibly invalidate keys. Preserve ciphertext and fail closed; never generate a replacement key and present an empty vault.

Large videos require bounded-memory authenticated streaming and random-access playback tests. Google Tink Streaming AEAD is a possible library candidate; current setup documents the Android artifact and API 24 support, but its dependency footprint, licence, native contents, Android Keystore integration and biometric-auth workflow must be prototyped before adoption. Do not use archived AndroidKeysetManager examples or silently downgrade to an unprotected keyset. No Tink or other dependency is approved.

Auto Backup includes app data unless excluded. For Android 12+ targets, cloud backup and device-transfer rules are separate; android:allowBackup="false" alone may not prevent OEM device transfers. Exclude vault ciphertext, wrapped keys, keyset/manifest, thumbnails and temporary/export files from cloud backup and device transfer. A device-bound Keystore key should not be assumed migratable.

No server-based recovery exists. Optional SAF export with user-held passphrase-encryption could provide device migration, but lost passphrase means lost recovery. The default should preserve the source original; optional source removal is a separate, user-confirmed action after cryptographic validation. Never claim forensic secure erase. See [Private Vault security research](research/PRIVATE_VAULT_SECURITY.md).
## Video editor feasibility

Android Jetpack Media3 Transformer can edit local media and export locally. Documented operations include timestamp trimming, scaling/resizing, rotation, crop, text/image overlays, effects/filters, audio removal/processing and format conversion. The official guide currently illustrates Media3 1.11.1, but dependency adoption and size must be measured in the real build.

Do not assume every phone codec/HDR path is supported. HDR editing depends on Android version and encoder capability. Some trim optimizations have compatibility constraints; MP4 edit-list trim can hide rather than fully remove unwanted frames in some players, so privacy-safe export must be verified. Speed-change export, split/join and replacement music/multi-track mixing need separate research.

No video editor dependency is approved or added during Phase 1. See [Built-in offline video tools research](research/VIDEO_EDITING_TOOLS.md).

## File-operation feasibility (CAND-009; Pending)

MediaStore and SAF cover different sources. For shared photos/videos, use the Images/Video MediaStore collection and content URIs. API 29+ allows an app to update media it owns; changing DISPLAY_NAME or RELATIVE_PATH can rename/move the file. Under scoped storage, other-app-owned media ordinarily needs user consent: RecoverableSecurityException on Android 10 and MediaStore.createWriteRequest() on Android 11+. Re-check access and re-query after a mutation. Do not turn RELATIVE_PATH into a raw filesystem path.

For user-selected Downloads, document-provider locations or destinations outside MediaStore's supported scope, use SAF. DocumentsContract copy/move/rename/delete operations are capability-based: inspect FLAG_SUPPORTS_COPY, MOVE, RENAME and DELETE first. copyDocument/moveDocument are API 24+ and renameDocument is API 21+; rename may return a replacement URI/document ID. A provider that lacks a native Move capability must not trigger an unapproved destructive copy-then-delete fallback.

Copy should be non-destructive and stream bytes with bounded memory. For a new MediaStore item on API 29+, use IS_PENDING only while the new destination is incomplete, then publish it after the write succeeds. For SAF, use provider-native copy when available or a separately tested create/write stream fallback. On interruption or low storage, do not publish a partial file and leave the source untouched. Name collisions must never overwrite silently.

Share through the Android Sharesheet using ACTION_SEND/ACTION_SEND_MULTIPLE, accurate MIME type, content:// URIs and temporary FLAG_GRANT_READ_URI_PERMISSION. Never use Uri.fromFile()/file:// or raw paths. FileProvider is only a candidate for app-private files and would require a narrowly configured provider; none is approved. Sharing is an explicit user-directed external handoff, not a Leaf Gallery upload, and the receiving app may independently use its network.

Delete must distinguish moving to CAND-008 Recently Deleted from permanent deletion. Android 11+ MediaStore createTrashRequest/createDeleteRequest provide different user-confirmed flows. SAF delete requires provider delete support. No MANAGE_MEDIA or MANAGE_EXTERNAL_STORAGE convenience permission is recommended. Hidden Album and Private Vault items remain excluded from ordinary bulk actions and sharing unless separately approved.

No new dependency or permission appears necessary for the researched platform paths, but exact permission matrix depends on media ownership and selected API range. All file I/O requires off-main-thread execution, cancellation/progress for long copies, collision handling, storage/provider error recovery and post-operation provider verification. No implementation, manifest change or dependency is approved in Phase 1.

## 2. Online + offline operating direction

The user has confirmed that Leaf Gallery should support both connected and disconnected use. Core browsing and every approved local tool must work offline. The exact online-only functions remain open. A future non-AI online function or user-initiated model-pack delivery may be considered only after its purpose, host, permissions, size, privacy and offline-after-download behaviour are documented and approved. This does not allow AI APIs, remote AI inference, media uploads, cloud backup, login or a general backend.

No network client, INTERNET permission or model downloader is added during Phase 1.

## 3. What "built in" means

A feature is considered built-in when the user operates it from Leaf Gallery and the approved feature runs on the phone. It must not require:
- an API key or AI API from any provider;
- remote AI inference or cloud image processing;
- account, subscription, website or server;
- automatic media upload;
- another mandatory gallery or editor app.

Android OS facilities (MediaStore, ContentResolver, Photo Picker, system permission dialogs, Keystore, biometric prompt and Sharesheet) are allowed where they are the correct platform capability. These are not hosted AI APIs.

## 4. Important AI limitation

"No AI API" does not mean every AI feature can be delivered for free with no size cost. If a future feature uses local machine learning:
- the model file may be large;
- inference consumes RAM, CPU/GPU and battery;
- devices may not support the same acceleration;
- model licences and security updates need review;
- a model delivered by Google Play services still has device/service availability considerations.

Android currently documents LiteRT as an on-device model runtime. Its Google Play services runtime can avoid bundling the runtime/accelerator components in the APK, but the model itself still has a size/storage cost. This is a possible architecture option, not an approval or requirement.

Reference: https://developer.android.com/ai/custom

## 5. Media permission and Play distribution risk

A normal gallery that manages and maintains all user photos/videos may need broad image/video access to fulfil its core function. Google Play restricts `READ_MEDIA_IMAGES` and `READ_MEDIA_VIDEO`: apps targeting Android 13+ must use system pickers when those suffice, and apps that still need broad access must submit a Play Console declaration explaining why the photo picker is insufficient.

Therefore:
- Decide whether Leaf Gallery is a full device gallery or only a user-selected media viewer.
- If it is a full gallery, document why persistent/broad access is core functionality.
- Avoid `MANAGE_EXTERNAL_STORAGE`; it is not needed for normal photo/video gallery access.
- If Play distribution is planned, prepare the media-permission declaration and privacy disclosures.

References:
- https://support.google.com/googleplay/android-developer/answer/16935362
- https://developer.android.com/about/versions/14/changes/partial-photo-video-access

## 6. Android permission facts to carry into Phase 3

- Android 12L and lower: legacy `READ_EXTERNAL_STORAGE` where needed.
- Android 13: separate `READ_MEDIA_IMAGES` and `READ_MEDIA_VIDEO`.
- Android 14+: selected/partial access; a custom gallery should handle `READ_MEDIA_VISUAL_USER_SELECTED` when using its own permission-controlled gallery interface.
- Re-check permissions when the app resumes; a previous grant may no longer represent current access.
- Use MediaStore/ContentResolver for the shared media library and query off the main thread.
- Photo Picker is appropriate for user-selected access; it is not identical to a full gallery's persistent all-media experience.

## 7. Decision still needed

The user has confirmed local photos/videos should be displayed, but the exact first-release boundaries remain to be collected:
- whether the app is a full device gallery or a user-curated selected-media gallery;
- supported Android versions;
- included media types and folders;
- actions (edit/move/delete/restore/share);
- exact background-removal quality tier and acceptable model/package size;
- which enhancement operations are required (basic adjustments, low-light, denoise, deblur, upscale, etc.);
- how model files may be delivered (bundled or user-initiated download) and acceptable local storage cost;
- exact online-only functions, if any, beyond the online/offline operating direction;
- supported Android versions and physical-device benchmark results.

Keep all candidates Pending until the user approves them.
