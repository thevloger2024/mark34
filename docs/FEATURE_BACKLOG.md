# Leaf Gallery — Feature Backlog

**Status:** Research candidates only; none are approved solely by appearing here. Every `CAND-001`–`CAND-023` entry remains **Pending / Requested** until explicit owner approval.  
**Related maps & prompt kit (non-approval):** [Feature & Tool Tree](FEATURE_TOOL_TREE.md) | [AI Studio Blueprint](AI_STUDIO_BLUEPRINT.md) | [Tool Build Prompts](../prompts/08_TOOL_BUILD_PROMPTS.md)

| ID | Candidate feature | Reference inspiration | Status |
|---|---|---|---|
| CAND-001 | Combined photo/video timeline with capture-date grouping, day/month navigation and photo/video filters | Google Photos, Apple Photos | Pending; date precedence and timezone handling researched, UI/default grouping not approved |
| CAND-002 | Real folder albums plus carefully distinguished provider buckets; album counts, covers and folder browsing | Samsung, vivo, Xiaomi, POCO | Pending; duplicate folder names, volume identity, hierarchy and virtual-album scope open |
| CAND-003 | Local Favourites and configurable sort orders for timeline/albums/favourites | Gallery apps | Pending; local persistence, sort menu/defaults and per-view preference policy open |
| CAND-004 | Offline metadata search: filename/title, photo/video type, capture/added/modified date, folder, size, dimensions/resolution and video duration | Gallery apps | Pending; query semantics, filters, history policy and large-library performance open |
| CAND-005 | Local duplicate and near-duplicate detection for photos/videos: exact SHA-256 plus optional perceptual-hash review | Gallery apps | Pending; exact-vs-visual confidence, video frame scope, scan cache, false-positive threshold and review-only UX open |
| CAND-006 | In-app Hidden Album: app-local per-item visibility markers exclude selected media from all normal Leaf Gallery surfaces without changing originals | Gallery apps | Pending; clear non-security disclosure, identity/reconciliation, backup exclusion, batch/undo and stale-item policy open |
| CAND-007 | Private Vault: authenticated encryption for media/metadata in app-private internal storage, Android Keystore-protected key and system biometric/device-credential unlock | Samsung | Pending; hardware level, API compatibility, streaming crypto, recovery export, backup/D2D exclusion, key invalidation and original-preservation policy open |
| CAND-008 | Built-in Recently Deleted: local trash, restore, expiry visibility and separately protected permanent delete for photos/videos | Gallery apps | Pending; use MediaStore system trash where supported, researched app-local fallback only after platform/retention approval |
| CAND-009 | Move, copy, rename, share and delete for accessible local photos/videos | Gallery apps | Pending; ownership-aware MediaStore consent, SAF provider capabilities, safe copy/move fallback, content-URI sharing and CAND-008 delete boundary researched |
| CAND-010 | Full-screen viewer, zoom and media details | Gallery apps | Pending |
| CAND-011 | Video player controls and playback speed | Gallery apps | Pending |
| CAND-012 | Photo editor: crop, rotate, light, colour and filters | Google, Apple, vivo | Pending |
| CAND-013 | Built-in offline video editor: trim, crop, rotate, resize, overlays/text, filters, audio controls and export; speed, split/join and music mixing need separate validation | Samsung, Xiaomi | Pending; local processing only; exact controls TBD |
| CAND-014 | Collage and slideshow | Google, vivo | Pending |
| CAND-015 | Memories, stories and generated collections | Google, Samsung, Apple | Pending |
| CAND-016 | Smart local categories (screenshots/documents/selfies) | vivo, Google, Apple | Pending |
| CAND-017 | Local intelligent object removal / generative fill (beyond simple background cutout) | Selected competitor devices | Pending; on-device model only; no AI API |
| CAND-018 | Home-screen widget | Samsung | Pending |
| CAND-019 | Photo details and storage info | Xiaomi | Pending |
| CAND-020 | Connected + disconnected operating experience; exact online-only tools still to be defined | User request | Dual-mode direction confirmed; online feature scope Pending |
| CAND-021 | Built-in background removal with local/offline processing | User request | Requested; exact quality/model/device scope Pending |
| CAND-022 | Built-in photo enhancement (basic controls plus possible local low-light/upscale/denoise tools) | User request | Requested; exact tool list/model/device scope Pending |
| CAND-023 | Smart Delete: dedicated full-screen photo swipe triage; right = keep/skip, left = mark for review, undo and final queue review before OS trash confirmation | Google Photos prototype reporting; Pixder, Photo Rescue, Oust | Pending; photos-only baseline proposed; queue semantics, videos, filters/order, session persistence and older-Android trash support open |

## Newly captured user requests (2026-12-15)

CAND-020 records the requested online + offline product direction. Core gallery and every approved local tool must still work without network access. The exact connected-mode feature list is open; no generic backend, cloud backup, media upload or AI endpoint is implied.

CAND-021 and CAND-022 record the requested built-in background removal and image enhancement. Treat them as product requests, not implementation approval. Research candidate models, but do not bundle or download a large model, enable a network permission, or promise quality/device support before an explicit model and size decision.

See [On-device image tools research](research/ON_DEVICE_IMAGE_TOOLS.md) for model sizes, licences, benchmark caveats and the small-vs-high-quality trade-off.

**Proposed split, pending owner confirmation (CAND-012 vs CAND-022 wording overlap):** CAND-012 covers conventional manual, non-ML editing controls; CAND-021 covers background segmentation/removal; CAND-022 would cover model-assisted, task-specific enhancement such as low-light correction, denoising and super-resolution. The current CAND-022 table wording still mentions “basic controls”; do not treat that overlap as resolved until the owner accepts or revises this proposal. CAND-017 generative/object removal remains a separate candidate.

CAND-013 remains Pending. Android Media3 Transformer documents local trim, crop, rotate, scale, overlays/effects, audio processing, format conversion and export. Speed-change export, split/join and multi-track music mixing require additional verification. See [Built-in offline video tools research](research/VIDEO_EDITING_TOOLS.md).

CAND-008 — Recently Deleted is now under technical research. Android 11+ MediaStore can move media to trash and restore it with system confirmation; permanent deletion uses a distinct system request. The provider's expiry is typically around 30 days but must be read from DATE_EXPIRES. Older Android fallback may need a verified app-private copy, additional storage and an uninstall-loss warning. Exact behaviour and retention remain Pending. See [Recently Deleted and Trash research](research/RECENTLY_DELETED_AND_TRASH.md).

## Newly captured UI and privacy direction (2026-12-17)

- **UI-001 — Liquid Glass:** user-confirmed visual direction; translucent glass-like surfaces, controlled blur, layered depth and accessible fallback. Detailed tokens and screens remain Phase 2 work. See [UI Design System Direction](decisions/UI_DESIGN_SYSTEM.md).
- **CAND-006/CAND-007 — Hidden album and Private Vault:** private media options have entered discovery. A hidden album is only an in-app visibility feature; a secure vault must use encrypted app-private storage and an Android Keystore-protected key with system authentication. They remain Pending until exact behaviour and recovery are approved. See [Private Vault security research](research/PRIVATE_VAULT_SECURITY.md).

## Recently Deleted feature discovery (2026-12-17)

CAND-008 now covers accidental-deletion protection, local offline recovery and a clearly separate permanent-delete flow. Android 11+ MediaStore has system trash/restore and permanent-delete confirmation requests. Typical system trash expiry is around 30 days, but Leaf Gallery must read the item's actual DATE_EXPIRES rather than assume an exact fixed period. Android versions below API 30 need a separately evaluated app-managed copy/verify/delete fallback; app uninstall and storage cost risks must be visible. No fallback auto-purge period or broad storage permission is approved. See [Recently Deleted and Trash research](research/RECENTLY_DELETED_AND_TRASH.md).

## Timeline, Albums and Sorting discovery (2026-12-17)

- **CAND-001:** Proposed combined photo/video timeline. Prefer valid `DATE_TAKEN` (milliseconds); fall back to `DATE_ADDED` (seconds, converted carefully); keep `DATE_MODIFIED` distinct from capture time. Daily/monthly grouping and newest-first default are proposals, not approved UI decisions.
- **CAND-002:** Use Images and Video MediaStore collections. On API 29+, group real folders by storage volume + `RELATIVE_PATH`; bucket metadata is a first-level cluster, not a globally unique name. Counts must reflect only accessible media. Do not use `MediaStore.Files` as a full third-party-gallery shortcut under scoped storage.
- **CAND-003:** Favourites are app-local markers, never media mutations or cloud sync. Candidate sort orders include capture date, added date, name, size and modified date in both directions; manual drag order is not part of this research.
- The exact home view, folder hierarchy, virtual albums, sort list/default, per-view persistence, removable-storage and minimum-Android decisions remain open.
- See [Albums, Timeline and Sorting research](research/ALBUMS_TIMELINE_SORTING.md). No code, manifest permission, dependency or database was added. All three candidates remain Pending.

## Offline Local Search discovery (2026-12-17)

- **CAND-004:** Proposed on-device metadata search using only currently accessible MediaStore image/video records. Candidate fields: filename/title, MIME type, capture/added/modified dates, approved folder identity, file size, dimensions/resolution and video duration.
- Use parameterized ContentResolver queries; never concatenate user-entered query text into SQL. Query off the UI thread, cancel obsolete queries, use explicit projections and paginate results.
- Initial recommendation is no separate search database or index: direct MediaStore metadata search is simpler and avoids duplicate sensitive filenames/paths. AppSearch LocalStorage may be evaluated only if real-device benchmarks later show a need; it is not approved or added.
- Search history is not persisted by default. Search terms and filenames must never be logged, uploaded or sent to telemetry.
- OCR, faces/people, object recognition, semantic search, GPS, audio transcription and duplicate/similarity search are outside CAND-004 and require separate research/approval. No AI API of any provider is allowed.
- See [Offline Local Search research](research/LOCAL_SEARCH.md). CAND-004 remains Pending; no permission, UI, database, dependency or app code was added.

## Duplicate and Similar Media discovery (2026-12-17)

- **CAND-005:** Proposed local exact-file duplicate detection using streaming SHA-256 after cheap equal-size grouping; possible near-duplicate photo review using pHash/dHash and Hamming distance.
- Exact byte-level match and visual similarity must be separate result types with different confidence labels. Perceptual similarity is not proof that two photos are duplicates; calibrate thresholds using labelled examples.
- Exact video file copies can use SHA-256. Video frame-similarity analysis is expensive and codec/device-dependent, so defer it as a separately enabled future extension unless target-device testing proves it practical.
- Scanning should be user-initiated, cancellable and local. Never auto-delete/move/overwrite media; any later deletion follows separately approved CAND-008/CAND-009 workflows.
- No AI API, third-party hash library, model, database, OpenCV or native code is approved. See [Duplicate Detection research](research/DUPLICATE_DETECTION.md).
- CAND-005 remains Pending; scan scope, cache and UI are not approved.

## Hidden Album discovery (2026-12-17)

- **CAND-006:** Proposed app-local visibility-only markers. Hidden items leave ordinary Leaf Gallery timeline/albums/search/favourites/duplicates/memories/categories/widgets and appear in a separate Hidden Album view.
- Originals remain in shared storage and unchanged. This is not encryption, password/biometric protection or a secure vault; other gallery apps, file managers and apps with media access may still see the media.
- Do not use `.nomedia` for per-item hiding because Android's marker affects the containing directory and subdirectories for the media scanner. Do not misuse MediaStore IS_PENDING or IS_TRASHED as hide flags.
- Keep only minimal hidden-item metadata in app-private local storage, excluded from cloud backup; no database/dependency is approved. App uninstall can remove the hidden-state index while originals remain.
- Hide state must be consistently filtered from all normal Leaf Gallery surfaces and be reconciled against current permissions/media identity. See [Hidden Album research](research/HIDDEN_ALBUM.md).
- CAND-006 remains Pending; no app lock, permission, UI, storage dependency or implementation is approved.

## Private Vault security discovery (2026-12-17)

- **CAND-007:** Expanded security research for app-private encrypted media, encrypted metadata/thumbnails, Android Keystore key protection, system BiometricPrompt/device-credential fallback, key invalidation and recovery.
- AndroidX BiometricPrompt authenticator combinations differ: DEVICE_CREDENTIAL-only and BIOMETRIC_STRONG + DEVICE_CREDENTIAL are unsupported on API 28–29; API 30+ supports the newer combinations documented by Android.
- Android Keystore key protection varies by device (software/TEE/StrongBox); StrongBox is optional, slower and not guaranteed. Biometric enrollment or secure-lock-screen changes can invalidate authentication-bound keys.
- Android Auto Backup and device-to-device transfer require explicit exclusions. android:allowBackup="false" alone may not stop device transfer on some Android 12+ devices/OEMs.
- Large video needs authenticated streaming encryption and bounded-memory/random-access tests. Google Tink Streaming AEAD is a research candidate only; no dependency is approved.
- Keep original media unchanged by default. Optional passphrase-encrypted export/import is a possible local recovery route; no key-loss bypass or automatic cloud backup exists.
- See [Private Vault security research](research/PRIVATE_VAULT_SECURITY.md). CAND-007 remains Pending; no manifest, dependency, key, UI, code or recovery policy is approved.

## File operations discovery (2026-12-17)

- **CAND-009:** Research covers Rename, Move, Copy, Share and Delete for currently accessible local photos/videos. Use MediaStore for gallery media and SAF for user-selected/provider-managed locations; never assume provider support without checking capability flags.
- Rename/move of media owned by other apps may require Android user consent. Prefer MediaStore metadata update for supported same-volume moves; use SAF provider-native move/rename only when supported. Do not silently turn unsupported Move into copy+delete.
- Copy must preserve the source, stream with bounded memory, avoid overwrite and publish no partial destination. MediaStore IS_PENDING is only a write-staging mechanism; it is not a hiding flag.
- Share only from an explicit user action using content:// URIs and temporary read grants through the system Sharesheet. Never use file:// URIs or silently upload media. Hidden Album and Private Vault items are excluded by default.
- Delete must distinguish CAND-008 trash/Recently Deleted from permanent deletion, use the appropriate Android user/system consent, and never claim success before provider re-query.
- No new manifest permission, dependency, FileProvider, SAF grant, database or app code is approved. See [File Operations research](research/FILE_OPERATIONS.md). CAND-009 remains Pending.

## Required approval filter

For every candidate:
1. Define exact behaviour and acceptance criteria.
2. Confirm it does not call any AI API or remote AI service.
3. Identify Android platform APIs and dependencies required.
4. Record dependency licence, transitive size and network behaviour.
5. For on-device ML, record model size, RAM, CPU/GPU, battery, licensing and device compatibility.
6. Confirm privacy, file mutation, undo and restore behaviour.
7. Assign P0/P1/P2/out of scope only after user approval.

## Hard boundaries

- No API keys, AI APIs, remote AI endpoints or cloud inference from any provider.
- No login, cloud backup or automatic media upload.
- No backend/Firebase/network analytics/ads/telemetry.
- No INTERNET permission or network client until an exact non-AI online feature or model-delivery flow is specified and approved.
- All approved features must work locally/offline.
- No large model bundle/download without explicit approval.
- Competitor features are inspiration, not approval.


## Smart Delete discovery (2026-12-26)

- **CAND-023 — Smart Delete:** user-requested dedicated page with one photo shown full-screen at a time. Right swipe records Keep/Skip; left swipe records Mark for review in a local removal queue. Swiping never deletes or trashes the source.
- A separate review queue must show all proposed removals, support inspection and unmarking, and require a distinct in-app confirmation followed by Android's system confirmation before moving eligible media to Recently Deleted.
- Provide Undo and visible Keep / Mark for review buttons as accessible alternatives to gestures. Show accurate progress and permission-scoped counts.
- The initial scope proposal is photos only. Video support, album/date filters, default ordering, favourites policy, session persistence, minSdk and old-Android fallback remain owner decisions.
- Integrate successful trash operations with CAND-008. Do not permanently delete, bypass the system prompt, or invent an exact trash-retention period. Keep inaccessible, hidden, vault and already-trashed media out of the normal queue by default.
- The feature remains local/offline, without AI APIs, online scoring, uploads, account, analytics, ads or telemetry. No new permission, dependency, database or background worker is approved.
- See [Smart Delete swipe triage research](research/SMART_DELETE.md). All acceptance checks remain NOT RUN and CAND-023 remains Pending.

---
**Related planning maps & prompt kit (non-approval):** [Feature & Tool Tree](FEATURE_TOOL_TREE.md) | [AI Studio Blueprint](AI_STUDIO_BLUEPRINT.md) | [Tool Build Prompts](../prompts/08_TOOL_BUILD_PROMPTS.md)  
All `CAND-001`–`CAND-023` items remain **Pending / Requested** until explicit owner approval.
