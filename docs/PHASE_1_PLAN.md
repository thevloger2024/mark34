# MARK 34 — Phase 1: Requirements Discovery & Planning

**Project:** Leaf Gallery | **ID:** MARK 34  
**Status:** Plan ready; discovery in progress  
**Updated:** 2026-12-26

## 1. Purpose

Convert user ideas into a precise, privacy-aware, lightweight and testable first-release scope before UX design or implementation. Phase 1 is planning only; it does not authorize app coding.

## 2. Confirmed requirements

| ID | Requirement | Status |
|---|---|---|
| FR-001 | Request appropriate permission for local photos/videos. | Confirmed |
| FR-002 | Display local media the user permits. | Confirmed |
| FR-003 | Core gallery uses phone-local storage. | Confirmed |
| FR-004 | No login or sign-up. | Confirmed |
| FR-005 | No cloud backup or automatic upload. | Confirmed |
| FR-006 | No API keys or credentials in the installed app. | Confirmed |
| FR-007 | No AI API of any provider (Gemini, OpenAI, Claude, Groq, OpenRouter, Hugging Face Inference or any hosted AI service). | Confirmed |
| FR-008 | No remote AI inference or cloud AI processing. | Confirmed |
| FR-009 | Approved features are built in and work locally/offline. | Confirmed |
| FR-010 | Support both online and offline use; core gallery and approved local features work offline. | Confirmed direction; online-only features TBD |
| NFR-001 | Keep app size as small as practical. | Confirmed |

AI Studio may assist code generation during development. The installed app must not call any AI API or send media/prompts to a remote AI service.

## 3. Hard constraints

### AI API / network
- No AI API from any provider, hosted model, remote inference, remote embeddings, cloud vision or generative endpoint.
- No AI keys, tokens, secrets or credentials.
- Firebase AI Logic is prohibited because it still performs remote model calls.
- No login, backend, cloud backup, automatic upload, analytics, ads, telemetry or crash-upload SDK.
- The user has confirmed online + offline operating conditions. Core gallery and every approved local tool must work offline.
- No INTERNET permission or network client until an exact non-AI online feature or model-delivery flow is specified and documented. No AI API, remote AI, media upload or cloud backup is allowed.
- No photos, videos, thumbnails, metadata, embeddings or prompts leave the device.

### Built-in/offline
Approved tools must work inside Leaf Gallery and locally without keys, server, subscription or required companion app. The user has requested built-in background removal and image enhancement, preferably offline. Exact tool behaviour, model selection, size and device support remain pending; see [On-device image tools research](research/ON_DEVICE_IMAGE_TOOLS.md). Android OS facilities (MediaStore, ContentResolver, Photo Picker, system permission/biometric UI and Sharesheet) may be used where approved. On-device ML is not a remote API but needs a separate size, RAM, CPU/GPU, battery, licence and device assessment.

### Minimum app size
Minimize dependencies/transitive packages/assets/fonts/native binaries. Prefer platform APIs. No unapproved model bundle/download. Use R8/resource optimization appropriate to the generated AGP version and measure real artifact sizes before setting an MB target.

## 4. Phase 1 workstreams

### P1.1 — Lock baseline
Preserve all ten FR/NFR constraints, Leaf Gallery name and MARK 34 isolation.

### P1.2 — Collect ideas
Record every idea in `FEATURE_BACKLOG.md` with a CAND ID and Pending status. Competitor research is not approval.

### P1.3 — Define behaviour
For each feature record purpose, entry point, steps, controls, media scope, file changes, undo/recovery, failure states, permissions, offline feasibility, dependency/model size, privacy and acceptance criteria.

### P1.4 — Define Android media access
Keep PH1-D01 (full gallery vs selected-only), PH1-D02 (minSdk/device matrix) and PH1-D12 (distribution) open until the product scope is clear. A full gallery uses MediaStore/ContentResolver with the Android-version-specific read permissions; a selected-only workflow should use Android Photo Picker and must not promise a persistent full-library inventory.

The updated [Android media access research](research/ANDROID_MEDIA_ACCESS.md) records API 33 granular image/video permissions, API 34+ Selected Photos Access and `READ_MEDIA_VISUAL_USER_SELECTED`, Android 16 / API 36 app-owned-media deselection behaviour, lifecycle/reselection handling, SAF boundaries and Google Play photo/video permission policy. It also separates `minSdk`, `targetSdk` and `compileSdk`.

**Google Play note checked 2026-12-26:** New apps and app updates submitted to Google Play must target Android 16 / API 36 or higher from 2026-08-31. This is a Play submission target-API rule, not the minimum Android version the app can support. Apps requesting `READ_MEDIA_IMAGES` / `READ_MEDIA_VIDEO` for API 33+ must justify why Photo Picker is insufficient and complete the required Play declaration. Do not use `MANAGE_EXTERNAL_STORAGE` for a normal gallery. Re-check both policies before submission.

### P1.5 — Local feasibility and size
Assess each candidate against [Feature Feasibility](FEATURE_FEASIBILITY.md). Identify platform APIs, libraries, licences, network behaviour, binary size, model size, RAM, CPU/GPU, battery and supported devices. Stop anything requiring an AI API.

CAND-009 file actions have been researched in [File Operations](research/FILE_OPERATIONS.md): distinguish MediaStore-owned and other-app-owned items, require user consent where needed, check SAF provider capabilities, stream and preserve copies, never silently emulate unsupported Move with copy+delete, share through content URIs, and route trash/permanent deletion through CAND-008. Exact media/destination scope and UX remain open.
CAND-023 Smart Delete is captured in [Smart Delete research](research/SMART_DELETE.md). The [Smart Delete Owner Decision Brief](SMART_DELETE_OWNER_DECISIONS.md) now presents 11 explicit first-slice choices with recommended defaults: photos-only, currently accessible MediaStore scope, no initial filters, newest-first order, protected/favourite handling, local pause/resume, reviewed batch commit, no storage estimate, API 30+ system trash only, no SAF documents, and proposed P2 staging. Every default remains pending owner approval; CAND-023 remains Pending.

Cross-cutting local gallery performance has now been researched in [Local Gallery Performance](research/LOCAL_GALLERY_PERFORMANCE.md): bounded/cancellable MediaStore queries, API-aware thumbnail loading, limited bitmap concurrency/cache invalidation, Compose stable keys and foreground-only Media3 player lifecycle. The document is a Phase 1 technical proposal; no image loader, paging/database dependency, Media3 module or background service is approved.

CAND-012 conventional photo editing now has a separate [Photo Editing Pipeline](research/PHOTO_EDITING_PIPELINE.md) study. The platform-first route uses Bitmap/Canvas/Matrix/ColorMatrix with preview-sized decode, worker-thread export and new-copy MediaStore publication. It is explicitly separate from CAND-021 segmentation and CAND-022 model-based enhancement; the backlog wording overlap between CAND-012 and CAND-022 is recorded for later resolution. No API, image library, control, format or metadata policy is approved.

### P1.6 — Prioritize
- P0: essential first release.
- P1: important if stable/privacy/size compatible.
- P2: later.
- Out of scope: excluded.
Priority is not approval; candidates stay Pending until user confirms.

### P1.7 — Sign-off
Review each P0 behaviour, acceptance criterion, permissions, local-only boundary, AI API ban and size trade-off. Get explicit approval before Phase 2.

## 5. Requirement template

Each approved FR records: ID, name, user value, exact behaviour, entry point, media scope, local data effects, permissions, offline/API status, dependencies/model size, edge cases, priority, status and acceptance criteria.

The baseline is drafted in [Acceptance Criteria & Verification Matrix](ACCEPTANCE_CRITERIA.md). These are planned verification procedures; app/runtime checks remain NOT RUN until implementation exists.

## 6. Open discovery topics

Timeline/albums/sorting research is documented but product decisions remain open: home view, day/month grouping, nested-folder hierarchy, virtual albums, sort choices/defaults and per-view persistence. CAND-004 offline metadata search is now researched; its entry point, searchable fields/matching modes, filters, search-history policy and performance target remain open. See [Offline Local Search research](research/LOCAL_SEARCH.md). CAND-005 duplicate detection is researched; exact-vs-visual scope, pHash threshold, video frame analysis, cache and review-only behaviour remain open. CAND-010 full-screen viewer and CAND-011 video player remain Pending; query, thumbnail, Compose and player lifecycle/performance risks are recorded in [Local Gallery Performance research](research/LOCAL_GALLERY_PERFORMANCE.md), while exact viewer controls, playback speed values and background behaviour remain open. CAND-012 manual photo editing is researched separately; control set, aspect ratios, output format, metadata and export behaviour remain open in [Photo Editing Pipeline](research/PHOTO_EDITING_PIPELINE.md). See [Duplicate Detection research](research/DUPLICATE_DETECTION.md). CAND-006 Hidden Album is researched as app-local visibility-only state; normal-surface filtering, stale-item reconciliation, backup exclusion and clear non-security disclosure remain to be approved. See [Hidden Album research](research/HIDDEN_ALBUM.md). Other topics include CAND-009 file-action decisions (photo/video-only versus general SAF documents, destination roots, collision and extension rules, copy verification, cross-volume move fallback, batch partial-success UX, share metadata/EXIF and hidden/vault sharing policy); photo/video editing (including exact video editor controls); Private Vault and hidden-album separation; CAND-007 crypto/key lifecycle, hardware level, API 28/29 vs 30+ biometric/device-credential compatibility, streaming encryption, backup/D2D exclusion, uninstall loss and recovery export; Recently Deleted source scope, retention and permanent-delete protection; exact online-only features; Liquid Glass screen design; background-removal quality/model size; enhancement operations/model size; model delivery; Android support matrix; Play distribution and permission declaration; measured APK size target.

Topics are resolved incrementally, not through a compulsory questionnaire.

### Phase 1 closure register — 2026-12-26

The consolidated Phase 1 Gap Analysis records PH1-D01 through PH1-D13 for owner review.

## 7. Exit checklist

- [ ] All user ideas captured and status-marked.
- [ ] Confirmed requirements separated from candidates.
- [ ] P0 features have exact behaviours and acceptance criteria.
- [x] Draft verification criteria prepared for current confirmed baseline (execution NOT RUN).
- [ ] Approve CAND-012 manual edit controls, crop/aspect rules, output formats, metadata policy and save-copy UX; resolve overlap with CAND-022.
- [x] Consolidated Phase 1 gap analysis and proposed release staging prepared for owner review (not an approval).
- [x] Refresh Android 13–16 media permission, partial-access/reselection and current Google Play target-API research (documentation only).
- [x] Research large-library query/paging, thumbnail/memory, Compose lazy-layout and local video-player lifecycle risks (documentation only; runtime checks NOT RUN).
- [x] Research a non-destructive, platform-first offline photo-editing pipeline for CAND-012 (documentation only; exact controls and runtime checks remain Pending/NOT RUN).
- [ ] Choose full-gallery vs selected-only access, minSdk/device matrix and distribution route; validate permission edge cases for that approved range.
- [ ] Play permission strategy recorded if Play distribution is selected.
- [ ] No-AI-API/no-cloud/offline constraints have measurable checks.
- [ ] Local feasibility, dependencies and model/size impact documented.
- [ ] Exact online functions and any approved network permission documented.
- [ ] Background-removal and enhancement behaviour, model/package size, delivery, device support and offline tests approved.
- [ ] Private Vault threat model, authentication fallback, key recovery, backup/uninstall data-loss warning and source-media handling approved.
- [ ] CAND-007 AES-GCM/streaming-AEAD design, Keystore hardware level, biometric/device-credential API matrix, key invalidation handling, cloud+D2D exclusion, recovery export and large-media performance are approved.
- [ ] Recently Deleted source scope, retention/expiry display, older-Android fallback, restore and permanent-delete confirmation approved.
- [ ] CAND-001 timeline date precedence/grouping and missing-date/timezone behaviour approved.
- [ ] CAND-002 folder-vs-bucket model, nested folders, virtual albums and multi-volume collision handling approved.
- [ ] CAND-003 favourite persistence/stale-item policy, sort choices/defaults and per-view preference behaviour approved.
- [ ] CAND-004 metadata-search fields, matching/filter behaviour, history policy, permission scope and performance criteria approved.
- [ ] CAND-005 exact-vs-visual scope, false-positive tolerance, video frame analysis, scan/cache lifecycle and review-only UX approved.
- [ ] CAND-006 Hidden Album navigation, all-surface visibility filtering, batch/undo, stale-item reconciliation, backup/uninstall disclosure and non-security wording approved.
- [ ] CAND-009 media types, destinations, MediaStore/SAF operation matrix, name collision/extension policy, copy integrity, cross-volume Move fallback, share privacy, batch partial-success UX and CAND-008 delete integration approved.
- [ ] CAND-023: explicitly accept/revise SD-OD-01 through SD-OD-11 in [Smart Delete Owner Decision Brief](SMART_DELETE_OWNER_DECISIONS.md); approve CAND-008 system-trash compatibility and the related acceptance criteria.
- [ ] Liquid Glass screens pass contrast, accessibility, blur-fallback and performance review in Phase 2.
- [ ] P0/P1/P2/out-of-scope approved.
- [ ] Open risks and compatibility decisions visible.
- [ ] User explicitly approves first-release scope.

If any required item is open, Phase 1 remains In Progress.

## 8. Handoff

After sign-off, Phase 2 designs navigation, screens, user flows, wireframes, accessibility and permission/error states. App implementation remains gated behind Phase 3.

## 9. Planning links

- [Phase 1 gap analysis](PHASE_1_GAP_ANALYSIS.md)
- [File tree](FILE_TREE.md)
- [Plan tree](PLAN_TREE.md)
- [Prompt tree](PROMPT_TREE.md)
- [Work tree](WORK_TREE.md)
- [Feature & Tool tree](FEATURE_TOOL_TREE.md)
- [AI Studio blueprint](AI_STUDIO_BLUEPRINT.md)
- [Feature feasibility](FEATURE_FEASIBILITY.md)
- [On-device image tools research](research/ON_DEVICE_IMAGE_TOOLS.md)
- [Built-in offline video tools research](research/VIDEO_EDITING_TOOLS.md)
- [Private Vault security research](research/PRIVATE_VAULT_SECURITY.md)
- [Recently Deleted and Trash research](research/RECENTLY_DELETED_AND_TRASH.md)
- [Albums, Timeline and Sorting research](research/ALBUMS_TIMELINE_SORTING.md)
- [Local Gallery Performance research](research/LOCAL_GALLERY_PERFORMANCE.md)
- [Photo Editing Pipeline research](research/PHOTO_EDITING_PIPELINE.md)
- [Offline Local Search research](research/LOCAL_SEARCH.md)
- [Duplicate Detection research](research/DUPLICATE_DETECTION.md)
- [Hidden Album research](research/HIDDEN_ALBUM.md)
- [File Operations research](research/FILE_OPERATIONS.md)
- [Smart Delete swipe triage research](research/SMART_DELETE.md)
- [Smart Delete Owner Decision Brief](SMART_DELETE_OWNER_DECISIONS.md)
- [Liquid Glass UI design system](decisions/UI_DESIGN_SYSTEM.md)
- [Acceptance criteria](ACCEPTANCE_CRITERIA.md)
- [Google AI Studio prompts](../prompts/README.md)
  - [AI Studio super prompt](../prompts/07_AI_STUDIO_SUPER_PROMPT.md)
  - [Tool build prompts](../prompts/08_TOOL_BUILD_PROMPTS.md)
  - [Sticky Liquid Glass UI prompt](../prompts/09_STICKY_LIQUID_GLASS_UI_PROMPT.md)
  - [Commands and rules](../prompts/10_COMMANDS_AND_RULES.md)
- [Technology assessment](decisions/TECH_STACK.md)
