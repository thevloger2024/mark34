# MARK 34 — Feature & Tool Dependency Tree

**Project:** Leaf Gallery — MARK 34  
**Updated:** 2026-12-28  
**Status:** Planning & traceability map only. **No `CAND-*` candidate, `PH1-D*` decision or `SD-OD-*` default is approved by appearing here.** All Android runtime, build, lint, test and device statuses remain **`NOT RUN`**.

This tree connects the confirmed baseline requirements (`FR-001`–`FR-010`, `NFR-001`, `UI-001`) to all 23 backlog candidates (`CAND-001`–`CAND-023`), Android platform APIs, research docs, acceptance criteria IDs, proposed release tiers and **critical blockers/overlaps**.

---

## 1. Visual Dependency & Blocker Tree

```text
CONFIRMED BASELINE (All non-negotiable; runtime verification NOT RUN)
├── FR-001 Local media permission ──┐
├── FR-002 Display permitted media ─┼── Blocked on: PH1-D01 (full vs selected), PH1-D02 (minSdk), PH1-D12 (distribution)
├── FR-003 Offline core gallery ────┤   Android APIs: MediaStore Images/Video, ContentResolver, API 33/34/36 perms
├── FR-004 No login / account       │
├── FR-005 No cloud / auto upload   │
├── FR-006 No API keys / secrets    │
├── FR-007 No AI API (any provider) │
├── FR-008 No remote AI inference   │
├── FR-009 Built-in offline tools   │
├── FR-010 Online + offline mode ─────── Blocked on: PH1-D05 (exact non-AI online scope; NO INTERNET by default)
├── NFR-001 Minimum practical size ───── Measured after first minimal release build (R8 + shrinking)
└── UI-001 Sticky Liquid Glass UI ────── Refined iPhone-inspired calm translucent chrome; tokens locked in Phase 2
                                         (sticky top bar, detached bottom capsule pill, sticky date headers,
                                         frosted sheets, smooth adaptive blur + crisp tint/gradient fallback)

KEY CANDIDATE DEPENDENCIES, BLOCKERS & PROPOSED SPLITS (ALL PENDING)
│
├── Core Gallery Viewing [Proposed P0]
│   ├── CAND-010 Full-screen photo viewer, zoom & details  (depends on: FR-001/002, UI-001)
│   └── CAND-011 Local video player & playback speed       (depends on: FR-001/002; Media3 candidate unapproved)
│       └── Note: CAND-019 Photo details & storage info overlaps metadata details view [Pending]
│
├── Organization, Search & File Actions [Proposed P1]
│   ├── CAND-001 Combined timeline & date grouping         (depends on: FR-001/002, PH1-D11)
│   ├── CAND-002 Real folder albums & provider buckets     (depends on: FR-001/002, PH1-D11)
│   ├── CAND-003 Local Favourites & sort orders            (depends on: CAND-001/002, PH1-D11)
│   ├── CAND-004 Offline metadata search                   (depends on: FR-001/002, CAND-001/002, PH1-D11)
│   └── CAND-009 Move / copy / rename / share / delete     (depends on: FR-001/002, PH1-D09)
│       └── DELETE BOUNDARY BLOCKER ──► CAND-008 (Recently Deleted / system trash vs permanent delete)
│
├── Trash & Smart Delete Chain [Proposed P2 — BLOCKED]
│   ├── CAND-008 Recently Deleted / Trash                  (depends on: PH1-D08; API 30+ createTrashRequest/restore)
│   │   └── Pre-API-30 fallback BLOCKED until separate copy-verify-delete & uninstall-loss approval
│   └── CAND-023 Smart Delete swipe triage ───► HARD BLOCKER: CAND-008 (commit goes to system trash, NEVER perm-delete)
│                                           ├─► HARD BLOCKER: PH1-D13 (SD-OD-01..SD-OD-11 all PENDING)
│                                           ├─► Optional link: CAND-003 (favourites exclusion if approved)
│                                           └─► Exclusion rule: CAND-006 (Hidden) & CAND-007 (Vault) excluded
│
├── Photo Editing vs On-Device ML Split [OVERLAP — OWNER CONFIRMATION PENDING]
│   ├── CAND-012 Conventional manual photo editor          [Proposed P1 — NON-ML, platform Bitmap/Canvas/ColorMatrix]
│   │   └── Blocked on: PH1-D06 (exact controls, format, EXIF allowlist, Save Copy UX)
│   ├── CAND-021 Background removal / cutout               [Proposed P2 — ON-DEVICE ML, NOT CAND-012]
│   │   └── Blocked on: PH1-D07 (model choice, licence, size, RAM, target handset, optional download gate)
│   ├── CAND-022 Photo enhancement (low-light/denoise/upscale) [Proposed P2 — MODEL-ASSISTED, NOT CAND-012]
│   │   ├── ⚠️ WORDING OVERLAP: Backlog table still mentions "basic controls" in CAND-022.
│   │   │   Proposed split (pending owner review): CAND-012 = manual non-ML; CAND-022 = model-assisted tasks.
│   │   └── Blocked on: PH1-D07 (task list, model licence, size, device benchmarks, delivery policy)
│   └── CAND-017 Intelligent object removal / gen-fill     [Deferred/TBD — separate local-model gate; zero AI API]
│
├── Duplicate Detection [Proposed P2]
│   └── CAND-005 Exact SHA-256 + near-duplicate review     (depends on: FR-001/002; review-only, NO auto-delete)
│       └── Any deletion action ──► CAND-008 / CAND-009 (separate confirmation)
│
├── Privacy Visibility vs Encrypted Security [STRICT SEPARATION — PH1-D10]
│   ├── CAND-006 Hidden Album                              [Proposed P2 — VISIBILITY-ONLY; NOT encryption/lock]
│   │   └── Originals stay in shared storage; NO .nomedia; must filter ALL normal surfaces
│   └── CAND-007 Private Vault                             [SEPARATE SECURITY GATE — NEVER merge with CAND-006]
│       └── Requires: encrypted app-private storage, Android Keystore, BiometricPrompt, streaming AEAD,
│           backup/D2D exclusion, key-invalidation & recovery-export approval before ANY implementation
│
├── Dual-Mode Network Policy [OPEN — PH1-D05]
│   └── CAND-020 Online + offline operating experience     (direction confirmed; online-only feature list PENDING)
│       └── Hard rule: NO INTERNET permission or network client until exact non-AI online feature approved
│
└── Other Deferred / Future Candidates [Proposed P2 / Deferred]
    ├── CAND-013 Offline video editor                      (Media3 Transformer candidate; speed/split/join TBD)
    ├── CAND-014 Collage and slideshow                     (Pending; unresearched beyond feasibility)
    ├── CAND-015 Memories, stories & generated collections (Pending; local-only, no AI API)
    ├── CAND-016 Smart local categories                    (Pending; no remote AI)
    └── CAND-018 Home-screen widget                        (Pending; must respect permissions & Hidden/Vault rules)
```

---

## 2. Confirmed Baseline Traceability Matrix

| ID | Confirmed Baseline | Primary Android APIs / Approach | Governing Docs | Acceptance Ref | Status |
|---|---|---|---|---|---|
| `FR-001` | Ask permission for local photos/videos | API 33 `READ_MEDIA_IMAGES`/`VIDEO`, API 34+ `READ_MEDIA_VISUAL_USER_SELECTED`, API 36 app-owned deselection | [ANDROID_MEDIA_ACCESS.md](research/ANDROID_MEDIA_ACCESS.md) | `ACCEPTANCE_CRITERIA.md` §1, §7 | Confirmed; runtime `NOT RUN` |
| `FR-002` | Display permitted local photos/videos | `MediaStore.Images`/`Video` via `ContentResolver` (explicit projections) | [ANDROID_MEDIA_ACCESS.md](research/ANDROID_MEDIA_ACCESS.md) | `ACCEPTANCE_CRITERIA.md` §1, §7 | Confirmed; runtime `NOT RUN` |
| `FR-003` | Core gallery uses local phone storage | Local storage only; airplane-mode capable | [PRODUCT_REQUIREMENTS.md](PRODUCT_REQUIREMENTS.md) | `ACCEPTANCE_CRITERIA.md` §1 | Confirmed; runtime `NOT RUN` |
| `FR-004` | No login or sign-up | None (no auth SDK/OAuth) | [PROJECT_SAFETY_RULES.md](../PROJECT_SAFETY_RULES.md) | `ACCEPTANCE_CRITERIA.md` §1 | Confirmed; runtime `NOT RUN` |
| `FR-005` | No cloud backup or automatic upload | Explicit `backup_rules.xml` / `data_extraction_rules.xml` | [PROJECT_SAFETY_RULES.md](../PROJECT_SAFETY_RULES.md) | `ACCEPTANCE_CRITERIA.md` §1 | Confirmed; runtime `NOT RUN` |
| `FR-006` | No API keys, tokens or AI credentials | Source/Gradle/APK string secret scan | [PROJECT_SAFETY_RULES.md](../PROJECT_SAFETY_RULES.md) | `ACCEPTANCE_CRITERIA.md` §1 | Confirmed; runtime `NOT RUN` |
| `FR-007` | No AI API of any provider | Zero AI SDKs/endpoints (incl. Firebase AI Logic) | [TECH_STACK.md](decisions/TECH_STACK.md) | `ACCEPTANCE_CRITERIA.md` §1, §2 | Confirmed; runtime `NOT RUN` |
| `FR-008` | No remote AI inference or upload | Zero outbound media/metadata/prompt transfer | [PROJECT_SAFETY_RULES.md](../PROJECT_SAFETY_RULES.md) | `ACCEPTANCE_CRITERIA.md` §1 | Confirmed; runtime `NOT RUN` |
| `FR-009` | Approved features built-in & offline | On-device platform APIs; no companion app | [PRODUCT_REQUIREMENTS.md](PRODUCT_REQUIREMENTS.md) | `ACCEPTANCE_CRITERIA.md` §1 | Confirmed; runtime `NOT RUN` |
| `FR-010` | Online + offline operating conditions | Offline-first; no `INTERNET` until `PH1-D05` approved | [PRODUCT_REQUIREMENTS.md](PRODUCT_REQUIREMENTS.md) | `ACCEPTANCE_CRITERIA.md` §1, §3 | Confirmed dir.; online scope open |
| `NFR-001` | Minimum practical app size | R8 + resource shrinking; minimal AndroidX; measure APK/AAB | [TECH_STACK.md](decisions/TECH_STACK.md) | `ACCEPTANCE_CRITERIA.md` §1, §16 | Confirmed; runtime `NOT RUN` |
| `UI-001` | iPhone-inspired calm Sticky Liquid Glass UI | Compose translucent layers, adaptive `RenderEffect`/window blur + tint/gradient fallback | [UI_DESIGN_SYSTEM.md](decisions/UI_DESIGN_SYSTEM.md) | `ACCEPTANCE_CRITERIA.md` §4 | Direction confirmed; tokens Phase 2 |

---

## 3. Feature Candidate Traceability Matrix (`CAND-001` – `CAND-023`)

All candidates remain **Pending / Requested**. *Proposed Tier* mirrors [PHASE_1_GAP_ANALYSIS.md](PHASE_1_GAP_ANALYSIS.md) §5 (recommendation only, not approval).

| CAND ID | Candidate Tool / Feature | Primary Android APIs / Candidate Tech *(unapproved)* | Research Doc | Acceptance Ref (`NOT RUN`) | Blockers / Dependencies | Proposed Tier |
|---|---|---|---|---|---|---|
| `CAND-001` | Combined timeline & capture-date grouping | `MediaStore` (`DATE_TAKEN` ms, `DATE_ADDED` s, `DATE_MODIFIED` s), `ContentObserver` | [ALBUMS_TIMELINE_SORTING.md](research/ALBUMS_TIMELINE_SORTING.md) | §10 | `FR-001/002`, `PH1-D11` | `P1-prop` |
| `CAND-002` | Real folder albums & provider buckets | `MediaStore` volume + `RELATIVE_PATH`, bucket metadata (avoid `MediaStore.Files` shortcut) | [ALBUMS_TIMELINE_SORTING.md](research/ALBUMS_TIMELINE_SORTING.md) | §10 | `FR-001/002`, `PH1-D11` | `P1-prop` |
| `CAND-003` | Local Favourites & sort orders | App-private local marker store + deterministic sort comparators | [ALBUMS_TIMELINE_SORTING.md](research/ALBUMS_TIMELINE_SORTING.md) | §10 | `CAND-001/002`, `PH1-D11` | `P1-prop` |
| `CAND-004` | Offline metadata search | Parameterized `ContentResolver` queries (no SQL concat; no DB by default) | [LOCAL_SEARCH.md](research/LOCAL_SEARCH.md) | §11 | `FR-001/002`, `PH1-D11` | `P1-prop` |
| `CAND-005` | Exact SHA-256 & near-duplicate review | Equal-size prefilter, streaming `MessageDigest` SHA-256, optional pHash/dHash | [DUPLICATE_DETECTION.md](research/DUPLICATE_DETECTION.md) | §12 | `FR-001/002`; delete → `CAND-008/009` | `P2-prop` |
| `CAND-006` | In-app Hidden Album *(visibility-only)* | App-private marker store (backup-excluded); **NO `.nomedia`**, NO `IS_PENDING`/`IS_TRASHED` misuse | [HIDDEN_ALBUM.md](research/HIDDEN_ALBUM.md) | §14 | `PH1-D10` (must stay distinct from `CAND-007`) | `P2-prop` |
| `CAND-007` | Private Vault *(encrypted storage)* | Android Keystore, `BiometricPrompt`/device credential, streaming AEAD (e.g. Tink candidate), `FLAG_SECURE` | [PRIVATE_VAULT_SECURITY.md](research/PRIVATE_VAULT_SECURITY.md) | §5 | **Security Gate**, `PH1-D10`, threat model & recovery sign-off | **Security Gate** |
| `CAND-008` | Recently Deleted / Trash & restore | API 30+ `MediaStore.createTrashRequest`, `MATCH_ONLY`, `DATE_EXPIRES`, `createDeleteRequest` | [RECENTLY_DELETED_AND_TRASH.md](research/RECENTLY_DELETED_AND_TRASH.md) | §6 | `PH1-D08`, `PH1-D02` (pre-30 fallback gated) | `P2-prop` |
| `CAND-009` | Move, copy, rename, share & delete | Ownership-aware `MediaStore` consent, SAF capability flags, `IS_PENDING` copy, `content://` Sharesheet | [FILE_OPERATIONS.md](research/FILE_OPERATIONS.md) | §15 | `PH1-D09`; delete → `CAND-008` | `P1-prop` (sel.) |
| `CAND-010` | Full-screen viewer, zoom & details | API 29+ `loadThumbnail` + bounded preview decode, Compose gestures, metadata projection | [LOCAL_GALLERY_PERFORMANCE.md](research/LOCAL_GALLERY_PERFORMANCE.md) | §13 | `FR-001/002`, `UI-001` | `P0-prop` |
| `CAND-011` | Video player controls & playback speed | Local foreground player (Media3 candidate; lifecycle-released; no background service) | [LOCAL_GALLERY_PERFORMANCE.md](research/LOCAL_GALLERY_PERFORMANCE.md) | §13 | `FR-001/002`, Phase 3 dep review | `P0-prop` |
| `CAND-012` | Photo editor *(manual non-ML)* | Platform `Bitmap`/`Canvas`/`Matrix`/`ColorMatrix`, EXIF orientation, `IS_PENDING` Save Copy | [PHOTO_EDITING_PIPELINE.md](research/PHOTO_EDITING_PIPELINE.md) | §9 (`CAND-012`) | `PH1-D06`; clarify overlap vs `CAND-022` | `P1-prop` |
| `CAND-013` | Offline video editor | Android Media3 Transformer (research candidate; speed/split/join/mix need validation) | [VIDEO_EDITING_TOOLS.md](research/VIDEO_EDITING_TOOLS.md) | §8 | `PH1-D04`, codec/device tests | `P2-prop` |
| `CAND-014` | Collage and slideshow | Platform `Canvas` / Compose animation (unresearched) | [FEATURE_FEASIBILITY.md](FEATURE_FEASIBILITY.md) | TBD after approval | `PH1-D04` | `P2-prop` |
| `CAND-015` | Memories, stories & collections | Local metadata grouping only (no AI API) | [FEATURE_FEASIBILITY.md](FEATURE_FEASIBILITY.md) | TBD after approval | `CAND-001`, `PH1-D04` | `P2-prop` |
| `CAND-016` | Smart local categories | Local heuristics / MediaStore paths (no AI API; optional ML gated) | [FEATURE_FEASIBILITY.md](FEATURE_FEASIBILITY.md) | TBD after approval | `PH1-D04` | `P2-prop` |
| `CAND-017` | Local object removal / gen-fill | On-device model only (no AI API; large-model gate) | [ON_DEVICE_IMAGE_TOOLS.md](research/ON_DEVICE_IMAGE_TOOLS.md) | TBD after approval | Model/size/device approval | `Deferred/TBD` |
| `CAND-018` | Home-screen widget | AppWidget / Glance (respects current permissions & Hidden/Vault exclusion) | [FEATURE_FEASIBILITY.md](FEATURE_FEASIBILITY.md) | TBD after approval | `CAND-006/007` exclusion, `PH1-D04` | `P2-prop` |
| `CAND-019` | Photo details & storage info | `MediaStore` metadata + EXIF (no unredacted GPS leak) | [LOCAL_GALLERY_PERFORMANCE.md](research/LOCAL_GALLERY_PERFORMANCE.md) | §13 | Aligns with `CAND-010` | `P0-prop` (basic) |
| `CAND-020` | Dual online + offline experience | Core offline; exact non-AI online feature TBD (no `INTERNET` by default) | [PRODUCT_REQUIREMENTS.md](PRODUCT_REQUIREMENTS.md) | §1, §3 (`FR-010`) | `PH1-D05` | `Open / TBD` |
| `CAND-021` | Built-in background removal *(Requested)* | On-device segmentation model + LiteRT candidate (no AI API) | [ON_DEVICE_IMAGE_TOOLS.md](research/ON_DEVICE_IMAGE_TOOLS.md) | §9 (`CAND-021`) | `PH1-D07`, model/size/handset gate | `P2-prop` (gated) |
| `CAND-022` | Built-in photo enhancement *(Requested)* | On-device task-specific ML (low-light/denoise/upscale) — overlap wording pending | [ON_DEVICE_IMAGE_TOOLS.md](research/ON_DEVICE_IMAGE_TOOLS.md) | §9 (`CAND-022`) | `PH1-D07`, resolve overlap vs `CAND-012` | `P2-prop` (gated) |
| `CAND-023` | Smart Delete swipe triage | Full-screen pager/gestures + visible buttons, Undo, queue, API 30+ `createTrashRequest` | [SMART_DELETE.md](research/SMART_DELETE.md) | §18 (`SD-01`–`SD-14`) | **`CAND-008`**, **`PH1-D13`** (`SD-OD-01`–`11`) | `P2-prop` (gated) |

---

## 4. Explicit Blocker Summary for Owner Review

1. **`CAND-023` → `CAND-008` + `PH1-D13` (`SD-OD-01`–`SD-OD-11`):** Smart Delete must **not** call permanent deletion. Its final queue commit depends directly on `CAND-008` Recently Deleted / API 30+ `createTrashRequest` (and any approved pre-API-30 fallback). Every `SD-OD-01`–`SD-OD-11` choice in [SMART_DELETE_OWNER_DECISIONS.md](SMART_DELETE_OWNER_DECISIONS.md) remains **PENDING**.
2. **`CAND-012` vs `CAND-021` / `CAND-022`:** Proposed clean split keeps `CAND-012` strictly manual/non-ML (zero model weight), `CAND-021` for on-device background segmentation, and `CAND-022` for task-specific model-assisted enhancement (low-light, denoise, deblur, super-resolution). Current backlog wording in `CAND-022` still mentions "basic controls"; treat that overlap as **pending owner confirmation** (`PH1-D06`, `PH1-D07`).
3. **`CAND-006` vs `CAND-007` (`PH1-D10`):** Hidden Album (`CAND-006`) is visibility-only and leaves shared originals readable by other apps. Private Vault (`CAND-007`) is encrypted app-private storage with Keystore/biometric auth and a **separate Security Gate**. Never bundle or market them as equivalent.
4. **`CAND-009` / `CAND-005` → `CAND-008`:** Neither file operations nor duplicate review may perform silent or unconfirmed deletion; trash vs permanent-delete semantics must align with `CAND-008`.
5. **Network & SDK gates (`PH1-D01`, `PH1-D02`, `PH1-D05`, `PH1-D12`):** Full gallery vs selected-only, `minSdk`, Play `targetSdk 36+`, and any non-AI online feature for `CAND-020` remain open. Zero `INTERNET` permission is authorized today.

## 5. Related documents

- [Feature Backlog](FEATURE_BACKLOG.md)
- [Product Requirements](PRODUCT_REQUIREMENTS.md)
- [Phase 1 Gap Analysis](PHASE_1_GAP_ANALYSIS.md)
- [Acceptance Criteria](ACCEPTANCE_CRITERIA.md)
- [Smart Delete Owner Decisions](SMART_DELETE_OWNER_DECISIONS.md)
- [File Tree](FILE_TREE.md)
- [AI Studio Blueprint](AI_STUDIO_BLUEPRINT.md)
- [Phased Tool Build Prompts](../prompts/08_TOOL_BUILD_PROMPTS.md)
