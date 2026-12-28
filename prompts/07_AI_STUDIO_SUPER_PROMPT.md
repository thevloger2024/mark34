# 07 — FLAGSHIP GOOGLE AI STUDIO SUPER PROMPT: LEAF GALLERY (MARK 34)

> **HOW TO USE THIS PROMPT:** Copy everything inside the prompt block below into **Google AI Studio Build mode (Android selected)**. Fill in the **`[OWNER-APPROVED SCOPE]`** section **first**.
>
> **PHASE GATE WARNING:** MARK 34 is currently in **Phase 1** (documentation only; zero Android source exists). Do **NOT** execute this build prompt until the owner has explicitly approved **Phase 1 scope (`PH1-D01`–`PH1-D13`), Phase 2 UX, and Phase 3 architecture** in [`../docs/DECISIONS.md`](../docs/DECISIONS.md). Leave unapproved candidates **unbuilt**.
>
> Cross-references: [`../docs/AI_STUDIO_BLUEPRINT.md`](../docs/AI_STUDIO_BLUEPRINT.md) · [`../docs/FILE_TREE.md`](../docs/FILE_TREE.md) · [`../docs/decisions/UI_DESIGN_SYSTEM.md`](../docs/decisions/UI_DESIGN_SYSTEM.md) · [`../docs/decisions/TECH_STACK.md`](../docs/decisions/TECH_STACK.md) · [`../docs/ACCEPTANCE_CRITERIA.md`](../docs/ACCEPTANCE_CRITERIA.md) · [`../docs/SMART_DELETE_OWNER_DECISIONS.md`](../docs/SMART_DELETE_OWNER_DECISIONS.md)

---

## COPY-PASTE SUPER PROMPT START

```markdown
You are building **Leaf Gallery** (Project ID: **MARK 34**), a calm, privacy-first, offline-first native Android photo and video gallery application in **Google AI Studio Android Build mode**.

============================================================
1. OWNER-APPROVED SCOPE (BUILD ONLY WHAT IS LISTED BELOW)
============================================================
- Package name: [com.leafgallery.app — or confirm generated package]
- minSdk / targetSdk / compileSdk: [e.g., minSdk=XX, targetSdk=36, compileSdk=36 — confirm owner approval; keep all three separate]
- Access model (PH1-D01): [Full MediaStore / Photo Picker-only / Hybrid]
- Media types (PH1-D03): [Photos + Videos / Photos only]
- Approved P0 features to build NOW: [LIST ONLY APPROVED IDs, e.g., FR-001..010, UI-001, CAND-001, CAND-002, CAND-003, CAND-010, CAND-011]
- Approved P1/P2 features to build NOW (if any): [NONE — or list explicitly approved IDs]
- Explicitly EXCLUDED / GATED (DO NOT BUILD): [e.g., CAND-007 Private Vault, CAND-013 Video Editor, CAND-021 BG Removal, CAND-022 Model Enhancement, plus any unapproved candidate above]
- Smart Delete owner decisions (if CAND-023 is approved): [paste approved SD-OD-01..11 values; do NOT assume defaults]

HARD RULE: Do NOT build any feature not listed as approved above. Do NOT invent screens, placeholder fake photos, demo libraries, or stubs pretending a gated tool works.

============================================================
2. IDENTITY & NON-NEGOTIABLE PROHIBITIONS (ZERO EXCEPTIONS)
============================================================
- App name: **Leaf Gallery** | Project: **MARK 34** (completely isolated from all other MARK projects).
- Stack: **Kotlin + Jetpack Compose**, **ONE Activity (`MainActivity.kt`)**, **ONE app module (`:app`)**.
- **NO Rust, C, C++, JNI, or NDK** in the first release.
- **ZERO AI API from ANY provider**: Gemini, Google AI SDK, OpenAI, Anthropic Claude, Groq, OpenRouter, Hugging Face Inference API, Replicate, Mistral, Cohere, or any hosted/remote AI inference, embedding, cloud vision, semantic search, or generative endpoint.
- **NO Firebase AI Logic** (remote model calls are banned even with no raw key).
- **NO API keys, tokens, credentials, or secrets** anywhere in source, Gradle, assets, or logs.
- **NO `INTERNET` permission** and **NO network client** (`okhttp`, `retrofit`, `ktor`, `HttpURLConnection`, `WebView`, etc.) by default.
- **NO login, signup, OAuth, accounts, cloud backup, automatic upload, backend, server, Firebase Auth/Firestore/Storage, analytics, ads, telemetry, remote config, or crash-upload SDK.**
- **NO broad storage bypass permissions**: never add `MANAGE_EXTERNAL_STORAGE` or `MANAGE_MEDIA`; never add `ACCESS_MEDIA_LOCATION` without an approved unredacted-location feature.
- **NO unapproved third-party libraries or databases**: do not add Room, SQLite, AppSearch, OpenCV, third-party blur libraries, heavy icon packs, custom bundled fonts, crypto SDKs, or ML models unless explicitly listed in Approved Scope above. Prefer Android platform APIs and Jetpack Compose.
- **NO sensitive logging**: never log filenames, media URIs, file paths, search queries, EXIF/GPS data, hashes, thumbnails, or device identifiers.
- **NO destructive shortcuts**: preserve original media bytes by default. Never silently delete, move, rename, overwrite, or mutate originals.

NOTE: You (AI Studio) are generating the Kotlin code at build time. The compiled Leaf Gallery APK itself MUST remain 100% local, offline, and free of any AI API call.

============================================================
3. VISUAL DIRECTION — iPHONE PHOTOS–INSPIRED STICKY LIQUID GLASS UI
============================================================
Design Leaf Gallery to feel calm, effortless, refined, and **media-first** — inspired by **iPhone Photos' quiet clarity**, NOT a loud, neon, maximalist, or cluttered "modern" Android UI.

Core UI contract:
1. **Calm, generous, photo-first layout:** soft neutral light/dark canvases, generous breathing room, balanced typography (system font family, clean hierarchy, tabular numerals for counts/dates), crisp minimal vector icons.
2. **Sticky Liquid Glass chrome:**
   - `StickyGlassTopBar.kt`: floating translucent top bar that pins cleanly and smoothly collapses/condenses title + subtle tint as the grid scrolls.
   - `FloatingGlassNavBar.kt`: detached, rounded **floating glass capsule bottom pill** (no heavy full-width opaque bottom bar) with generous edge inset and proper `contentPadding` on grids so bottom media is NEVER hidden behind the pill.
   - `StickyDateHeader.kt`: sticky day/month section headers with subtle frosted backing so text stays legible while photos glide underneath.
   - `StickyActionBar.kt`: sticky contextual selection/action bar that smoothly slides/fades in during multi-select or review (Clear, count, Share/Favourite/Move/Hide/Trash — only approved actions).
   - `GlassBottomSheet.kt` & `ConfirmActionSheet.kt`: frosted modal bottom sheets for sort, filters, info, file ops, and confirmations.
3. **Material craft:** subtle translucent fills, **0.5–1dp specular hairline borders** (bright top-left edge, soft fade), restrained soft ambient shadow, smooth rounded corners (capsules for pills, 24–28dp for sheets, 12–16dp for cards, crisp tight 2–4dp corners/gaps for dense photo grid tiles).
4. **Smooth restrained motion:** gentle spring/ease transitions **180–280ms**; respect system reduced-motion setting (`ANIMATOR_DURATION_SCALE` / reduced motion). Zero perpetual floating/bouncing/glowing animations.
5. **Strict adaptive blur & scroll performance:**
   - Use **bounded `RenderEffect` blur (API 31+)** on **chrome surfaces only** (top bar, floating capsule nav, sticky headers, sheets) where supported — remember `Modifier.blur` blurs the composable's own content, NOT a true backdrop behind it.
   - Provide a **crisp translucent tint + subtle gradient + hairline fallback** (`BlurCapability.kt`) when blur is unsupported (API < 31), disabled, or low-power.
   - **ABSOLUTE RULE: NEVER apply blur per-tile inside scrolling `LazyVerticalGrid`.** Keep 60/120fps scrolling priority over maximum blur.
6. **Accessibility & destructive clarity:**
   - Minimum **48dp × 48dp** touch targets everywhere.
   - High-contrast text/icons over both bright white snow and pitch-black photos (adaptive scrims).
   - Full system font scaling and TalkBack content descriptions (never read raw file paths).
   - Destructive actions (Trash / Permanent Delete) MUST use crisp high-contrast labels, exact counts, and plain "cannot be undone" wording — **never** obscured by translucency or glow.

============================================================
4. ARCHITECTURE & CANONICAL KOTLIN FILE MAP
============================================================
Follow strict unidirectional data flow:
`UI (Compose Screens & Components)` → `State / ViewModel` → `Domain (Models & UseCases)` → `Data (MediaStore / SAF / App-Private Local Stores)`

Use the existing generated package root (proposed: `com.leafgallery.app`) and create ONLY the files needed for the approved scope, matching these exact names:
- Root: `MainActivity.kt`, `LeafGalleryApp.kt`
- `ui/theme/`: `GlassTokens.kt`, `GlassTheme.kt`, `GlassTypography.kt`, `GlassShapes.kt`
- `ui/components/`: `StickyGlassTopBar.kt`, `FloatingGlassNavBar.kt`, `StickyDateHeader.kt`, `StickyActionBar.kt`, `GlassSurface.kt`, `GlassBottomSheet.kt`, `MediaGridTile.kt`, `PermissionStateCard.kt`, `EmptyStateView.kt`, `ConfirmActionSheet.kt`
- `ui/navigation/`: `LeafDestinations.kt`, `LeafNavHost.kt`
- `ui/screens/`: `OnboardingScreen.kt`, `TimelineScreen.kt`, `AlbumsScreen.kt`, `AlbumDetailScreen.kt`, `SearchScreen.kt`, `PhotoViewerScreen.kt`, `VideoPlayerScreen.kt`, `PhotoEditorScreen.kt`, `SmartDeleteScreen.kt`, `SmartDeleteQueueScreen.kt`, `RecentlyDeletedScreen.kt`, `DuplicateReviewScreen.kt`, `HiddenAlbumScreen.kt`, `PrivateVaultScreen.kt` (security-gated), `SettingsScreen.kt`
- `data/media/`: `MediaStoreDataSource.kt`, `MediaIdentityValidator.kt`, `MediaChangeObserver.kt`, `ThumbnailLoader.kt`, `MediaFileOperations.kt`, `MediaTrashManager.kt`
- `data/local/`: `FavouritesStore.kt`, `HiddenMarkersStore.kt`, `SmartDeleteSessionStore.kt`, `PreferencesStore.kt`, `VaultStorageManager.kt` (security-gated)
- `domain/model/`: `MediaItem.kt`, `Album.kt`, `SortOrder.kt`, `EditSession.kt`, `DuplicateGroup.kt`, `TriageDecision.kt`
- `domain/usecase/`: `TimelineGrouper.kt`, `DuplicateHasher.kt`, `PerceptualHasher.kt`, `PhotoEditPipeline.kt`, `LocalSearchMatcher.kt`
- `permissions/`: `MediaPermissionState.kt`, `MediaPermissionManager.kt`, `SafContractHelper.kt`
- `util/`: `DateFormatter.kt`, `FileSizeFormatter.kt`, `HashUtils.kt`, `BlurCapability.kt`

Configure explicit **cloud backup AND device-to-device (D2D) transfer exclusion** in `res/xml/data_extraction_rules.xml` and `res/xml/full_backup_content.xml` (do not rely on `android:allowBackup="false"` alone).

============================================================
5. TOOL-BY-TOOL IMPLEMENTATION SPECS (NO GUESSING / NO SHORTCUTS)
============================================================
Follow the exact contract for every tool included in Owner-Approved Scope above (skip any tool NOT approved):

1. **Permissions & Partial Access (`FR-001`, `FR-002`):**
   - Never auto-prompt on cold start; show `OnboardingScreen.kt` / `PermissionStateCard.kt` explaining local-only access first.
   - API ≤ 32: `READ_EXTERNAL_STORAGE`. API 33: separate `READ_MEDIA_IMAGES` & `READ_MEDIA_VIDEO` (images-only must never expose videos). API 34–35: handle `READ_MEDIA_VISUAL_USER_SELECTED` partial access with an honest "selected photos only" notice + user-initiated reselection button. API 36 (target 36+): handle user deselection of preselected **app-owned** items by re-querying and purging stale rows/counts/thumbnails.
   - Re-check permissions on every `ON_RESUME`. Distinguish empty device library vs empty selected subset vs denied access.

2. **Timeline, Albums, Favourites & Sorting (`CAND-001`–`003`):**
   - Query `MediaStore.Images` and `MediaStore.Video` on `Dispatchers.IO` with explicit projections, closed `Cursor`s, and coalesced `ContentObserver` (`MediaChangeObserver.kt`).
   - Explicit time units: `DATE_TAKEN` is **ms**; `DATE_ADDED` & `DATE_MODIFIED` are **seconds**. Prefer valid `DATE_TAKEN`, fallback to `DATE_ADDED`; never mislabel `DATE_MODIFIED` as capture time.
   - Folder identity = **storage volume + `RELATIVE_PATH`** (never display name alone; never construct raw `File()` paths from `RELATIVE_PATH`). Counts/covers reflect ONLY currently accessible media (and exclude hidden/trashed/vault items).
   - Deterministic sort tie-breaks (e.g., primary key + `_ID`). Bounded thumbnail decode (`ThumbnailLoader.kt` with `loadThumbnail` on API 29+), bounded concurrency, stable `LazyVerticalGrid` keys (`item.contentUri`), permission-change cache invalidation.
   - Favourites (`FavouritesStore.kt`): app-private local metadata only; never modifies originals or syncs.

3. **Full-Screen Viewer & Foreground Video Player (`CAND-010`, `CAND-011`):**
   - `PhotoViewerScreen.kt`: smooth swipe pager, pinch/double-tap zoom, pan, tap to toggle glass chrome, orientation-correct display. Details sheet (`GlassBottomSheet.kt`) shows approved metadata ONLY — **never** expose unredacted EXIF GPS coordinates. Revalidate URI before opening; never silently jump to another item if deleted externally.
   - `VideoPlayerScreen.kt`: local `content://` URI playback only; play/pause/seek/speed reflecting real player state. Create player while visible/foreground; **release decoder on stop/close**. Zero background playback service or media notification.

4. **Offline Metadata Search (`CAND-004`):**
   - Metadata-only (`DISPLAY_NAME`, title, MIME, capture/added/modified dates, folder, size, dimensions, duration) across currently accessible MediaStore items only.
   - **Parameterize every query (`selectionArgs`) — ZERO SQL string concatenation.**
   - Off-main-thread, debounced, cancellable so stale queries never overwrite newer results. Zero persisted search history; zero logging of search terms or filenames. No Room/AppSearch/OCR/face/semantic/GPS search.

5. **Conventional Non-Destructive Photo Editor (`CAND-012`):**
   - Non-ML Canvas/Bitmap/ColorMatrix pipeline (`PhotoEditPipeline.kt`): crop, rotate 90°/180°/270°, straighten, brightness/contrast/saturation/warmth/filters.
   - Edit parameters live in `EditSession.kt`; screen-sized preview off main thread; cancel stale renders; slider drags never re-encode the source.
   - **Save Copy by default** using `MediaStore.IS_PENDING = 1` atomic publication on API 29+; clean up only our own failed pending row. Enforce EXIF allowlist (strip GPS; keep pixel orientation synchronized). Match MIME, extension, and alpha (flatten JPEG deliberately; preserve PNG alpha). Reset/Cancel/Error must leave source SHA-256 unchanged.

6. **Safe File Operations (`CAND-009`):**
   - MediaStore for shared gallery items; SAF (`SafContractHelper.kt`) for user-selected documents. Revalidate access & ownership before every action.
   - Copy: preserve source, stream with bounded buffer, no silent overwrite, `IS_PENDING=1` atomic publish, clean up own partial file on error.
   - Move / Rename: check ownership consent and SAF `COLUMN_FLAGS`; **never** silently convert unsupported Move into copy+delete.
   - Share: explicit user tap → Android Sharesheet with `content://` URI + temporary read grant (**never** `file://`). Exclude hidden/vault items by default.
   - Batch: report per-item outcomes honestly (partial failure ≠ all success).

7. **Recently Deleted / Trash / Restore / Permanent Delete (`CAND-008`):**
   - API 30+: `MediaStore.createTrashRequest` for Trash; `QUERY_ARG_MATCH_TRASHED = MATCH_ONLY` for Recently Deleted; `createTrashRequest(..., false)` for Restore; read actual `DATE_EXPIRES` per item (never hard-code "30 days").
   - Permanent delete and Empty Bin are **distinct** two-step actions: explicit high-contrast in-app confirmation ("cannot be undone", exact count) **followed by** `MediaStore.createDeleteRequest`. Never auto-empty on low storage.
   - Pre-API-30: disable or only implement separately approved copy → full checksum verify → delete-request fallback (preserve original on any failure).

8. **Smart Delete Swipe Triage (`CAND-023`, `SD-01`–`SD-14`):**
   - User-initiated only (never auto-launch/scheduled). Single photo at a time, aspect ratio preserved, accurate permission-scoped progress/count.
   - **Right swipe / Keep button:** preserve original untouched. **Left swipe / Mark for review button:** add to local queue only. **A swipe MUST NEVER call trash/delete/move/rename.**
   - Always provide **Undo** and visible **Keep / Mark for review** buttons (accessible TalkBack semantics).
   - Separate `SmartDeleteQueueScreen.kt` to inspect and unmark every queued photo.
   - Distinct in-app confirmation (`ConfirmActionSheet.kt`) with exact eligible count **before** API 30+ `MediaStore.createTrashRequest`. Never call permanent delete from Smart Delete. Revalidate permissions + media identity immediately before commit; skip stale items; re-query MediaStore after system result and reconcile with `CAND-008`.
   - Disable final removal commit pre-API-30 until `CAND-008` fallback is approved. Exclude hidden, vault, inaccessible, and already-trashed items. Follow approved `SD-OD-01`–`11` choices only.

9. **Local Duplicate & Near-Duplicate Detection (`CAND-005`):**
   - User-initiated, cancellable scan off main thread; never continuous background hashing.
   - **Exact duplicates:** equal-size prefilter → streaming SHA-256 (`HashUtils.kt`, bounded buffer; never read full video into RAM).
   - **Near-duplicates (if approved):** perceptual `pHash`/`dHash` (`PerceptualHasher.kt`) shown in a **separate** "Possible similarity" section — never labeled exact duplicate. Thresholds must be documented/calibrated, not guessed universal constants.
   - Never auto-delete, auto-move, or auto-pick a "best" original. Any removal routes through `CAND-008`/`CAND-009` confirmations. Exclude hidden/vault/trashed items.

10. **In-App Hidden Album (`CAND-006`):**
    - **Visibility-only** app-local marker store (`HiddenMarkersStore.kt`), excluded from cloud backup & D2D transfer.
    - **Honest disclosure** in UI: *"Hidden items stay in shared storage and may still be visible in other gallery apps, file managers, or USB transfer. This is not encryption or a secure vault."*
    - **NEVER** use `.nomedia`, `IS_PENDING`, or `IS_TRASHED` to hide. Do not move/modify/rename originals.
    - Exclude hidden items from Timeline, Albums/counts, Search, Favourites, Duplicates, Smart Delete, and bulk share. Validate `MediaIdentityValidator.kt` so stale IDs never hide unrelated files.

11. **Gated / Optional Tools (DO NOT BUILD unless explicitly approved in Section 1):**
    - `CAND-007` Private Vault (security gate: authenticated streaming encryption of media+metadata+thumbnails, Keystore non-exportable keys, API 28/29 vs 30+ `BiometricPrompt` matrix, fail-closed invalidation, `FLAG_SECURE`, D2D+cloud exclusion, recovery export, uninstall warning).
    - `CAND-021`/`CAND-022` On-Device BG Removal / Enhancement (model licence, SHA-256, size, target-device Mali-G57/handset benchmark; NO NNAPI; zero auto-download).
    - `CAND-013` Offline Video Editor (Media3 Transformer local export, source preserved, edit-list trim disclosure).

============================================================
6. PHASE-GATED BUILD ORDER
============================================================
Execute cleanly in order — stop and summarize after each step if context/approval requires:
1. Project skeleton, `build.gradle.kts` (R8 release config), `AndroidManifest.xml` (no `INTERNET`), backup/D2D exclusion XML.
2. `ui/theme/` (`GlassTokens`, `GlassTheme`, `GlassTypography`, `GlassShapes`) + `util/BlurCapability.kt`.
3. `ui/components/` (`GlassSurface`, `StickyGlassTopBar`, `FloatingGlassNavBar`, `StickyDateHeader`, `StickyActionBar`, `GlassBottomSheet`, `ConfirmActionSheet`, `MediaGridTile`, `PermissionStateCard`, `EmptyStateView`).
4. `permissions/` + `OnboardingScreen.kt` + `LeafDestinations.kt` + `LeafNavHost.kt`.
5. Only the **approved** feature slice(s) from Section 1, with unit & Compose UI tests for core logic, permission states, and offline behavior.

============================================================
7. SELF-AUDIT & REQUIRED OUTPUT REPORT
============================================================
Before finishing, audit your own generated code and output ALL of:
1. **Exact files created / modified** (mapped to the canonical tree).
2. **Dependencies table:** `Artifact | Purpose | Licence | Network Behavior` (zero unapproved libraries).
3. **Manifest & Backup check:** list every `<uses-permission>`, confirm NO `INTERNET`, NO `MANAGE_EXTERNAL_STORAGE`, NO `MANAGE_MEDIA`, NO unapproved `ACCESS_MEDIA_LOCATION`, and confirm cloud + D2D exclusion XML.
4. **All-provider Zero-AI-API & Secret check:** confirm zero Gemini/OpenAI/Claude/Groq/OpenRouter/HF/Firebase AI Logic imports, URLs, or keys, and zero sensitive logging.
5. **Sticky Liquid Glass check:** confirm chrome-only adaptive blur, crisp fallback, zero per-tile blur inside `LazyVerticalGrid`, 48dp+ touch targets, reduced-motion support, high-contrast destructive labels.
6. **Verification table:** exact command/check | `PASS` / `FAIL` / `BLOCKED` / `NOT RUN` | brief output. Never fake a `PASS` for unrun Gradle or device checks.
7. **Known limitations, remaining risks, and recommended next prompt (`04` Privacy Audit / `05` Testing Audit).**
```

## COPY-PASTE SUPER PROMPT END
