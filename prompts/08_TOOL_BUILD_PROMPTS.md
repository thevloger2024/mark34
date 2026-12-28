# 08 — MODULAR TOOL-BY-TOOL BUILD PROMPTS (LEAF GALLERY / MARK 34)

Each section below is a **self-contained copy-paste prompt** for building **one** approved Leaf Gallery tool in Google AI Studio Android Build mode. Paste [`00_MASTER_CONTEXT.md`](00_MASTER_CONTEXT.md) first in a fresh session, then paste **only** the prompt for the tool whose Phase 1–3 approval is recorded in [`../docs/DECISIONS.md`](../docs/DECISIONS.md).

> **PHASE GATE:** All `CAND-001`–`CAND-023` items and `SD-OD-01`–`11` remain **PENDING**. Do **not** run any build prompt below until that feature is explicitly approved. Keep **zero AI API**, **zero `INTERNET` permission**, **zero Rust/NDK**, **zero unapproved dependencies**, and **Sticky Liquid Glass** chrome rules across every prompt.

Cross-references: [`../docs/AI_STUDIO_BLUEPRINT.md`](../docs/AI_STUDIO_BLUEPRINT.md) · [`../docs/FEATURE_TOOL_TREE.md`](../docs/FEATURE_TOOL_TREE.md) · [`../docs/FILE_TREE.md`](../docs/FILE_TREE.md) · [`../docs/ACCEPTANCE_CRITERIA.md`](../docs/ACCEPTANCE_CRITERIA.md)

---

## Tool 1 — Permission & Partial Access Onboarding (`FR-001`, `FR-002`)

```markdown
Implement **only** Leaf Gallery's version-aware media permission & onboarding flow (`FR-001`, `FR-002`).

Target files: `permissions/MediaPermissionState.kt`, `permissions/MediaPermissionManager.kt`, `ui/screens/OnboardingScreen.kt`, `ui/components/PermissionStateCard.kt`, `ui/components/EmptyStateView.kt`, plus `res/xml/data_extraction_rules.xml` and `res/xml/full_backup_content.xml`.

Requirements:
1. Never trigger a system permission dialog automatically on cold launch. Show a calm Sticky Liquid Glass onboarding card explaining that photos/videos stay 100% on-device (zero cloud, zero account, zero AI API).
2. Version-aware states in `MediaPermissionState`:
   - API <= 32 (only if in approved `minSdk`): `READ_EXTERNAL_STORAGE`.
   - API 33 (Android 13): separate `READ_MEDIA_IMAGES` and `READ_MEDIA_VIDEO` scopes; images-only grant must NEVER expose videos, and videos-only must NEVER expose images.
   - API 34–35 (Android 14–15): distinguish `FULL`, `PARTIAL_SELECTED` (`READ_MEDIA_VISUAL_USER_SELECTED`), and `DENIED`. Under partial access, render a calm dismissible/persistent banner stating the view shows selected media only, with a user-initiated "Select more" / reselection button.
   - API 36 (Android 16, target 36+): account for user deselection of preselected app-owned items; on `ON_RESUME`, re-check permission state and signal repository invalidation so stale rows/counts/thumbnails are immediately cleared.
3. Distinguish three empty states honestly: (a) No access/denied (with Open Settings + retry button), (b) Empty selected subset ("No media selected yet" — NEVER say "no photos on device"), and (c) Truly empty permitted library.
4. Exclude app-private files from BOTH cloud backup and D2D transfer in `data_extraction_rules.xml` and `full_backup_content.xml`.

Hard bans: NO `INTERNET`, NO `MANAGE_EXTERNAL_STORAGE`, NO `MANAGE_MEDIA`, NO unapproved `ACCESS_MEDIA_LOCATION`, NO AI API, NO fake sample photos, NO logging of filenames/URIs.

Verify & report: exact files, manifest permissions, unit tests for `MediaPermissionState` transitions across API 29/32/33/34/36, and `PASS`/`FAIL`/`BLOCKED`/`NOT RUN` results.
```

---

## Tool 2 — Timeline, Albums/Folders, Favourites & Sorting (`CAND-001`, `CAND-002`, `CAND-003`)

```markdown
Implement **only** Leaf Gallery's combined Timeline, Albums/Folders, local Favourites, and Sorting (`CAND-001`–`003`) inside the approved access model.

Target files: `data/media/MediaStoreDataSource.kt`, `data/media/MediaChangeObserver.kt`, `data/media/ThumbnailLoader.kt`, `data/local/FavouritesStore.kt`, `domain/model/MediaItem.kt`, `domain/model/Album.kt`, `domain/model/SortOrder.kt`, `domain/usecase/TimelineGrouper.kt`, `ui/components/StickyDateHeader.kt`, `ui/components/MediaGridTile.kt`, `ui/screens/TimelineScreen.kt`, `ui/screens/AlbumsScreen.kt`, `ui/screens/AlbumDetailScreen.kt`, `util/DateFormatter.kt`, `util/FileSizeFormatter.kt`.

Requirements:
1. Query `MediaStore.Images` and `MediaStore.Video` on `Dispatchers.IO` with explicit projections and closed `Cursor`s (do NOT rely on `MediaStore.Files` for other apps' library under scoped storage).
2. Explicit date units: `DATE_TAKEN` is **milliseconds**; `DATE_ADDED` and `DATE_MODIFIED` are **seconds**. Prefer valid `DATE_TAKEN` (fallback to `DATE_ADDED * 1000L`); NEVER mislabel `DATE_MODIFIED` as capture time.
3. Album identity = **storage volume + `RELATIVE_PATH`** (never display name alone; NEVER construct raw `File()` paths from `RELATIVE_PATH`). Counts and cover thumbnails MUST reflect only currently accessible media (and filter out hidden/trashed/vault items if present).
4. Deterministic sorting (newest/oldest capture, added, modified, name locale-aware, size) with `_ID` tie-break. Sort picker lives in a frosted `GlassBottomSheet`.
5. `MediaChangeObserver`: coalesce `ContentObserver` callbacks into cancellable fresh queries; check MediaStore version change on startup for full reconciliation; use R Extensions generation APIs only when available and version is unchanged.
6. `ThumbnailLoader`: preview-sized decode (`ContentResolver.loadThumbnail` on API 29+), bounded concurrency + bounded LRU cache, invalidated immediately on permission reduction/revocation. `LazyVerticalGrid` uses stable `contentUri` keys and `contentType`.
7. `FavouritesStore`: app-private local metadata only (excluded from cloud backup + D2D transfer). Never modifies original bytes or syncs. Reconcile stale/moved/inaccessible items safely via `MediaIdentityValidator`.
8. Sticky Liquid Glass UI: `StickyGlassTopBar`, `StickyDateHeader` (sticky day/month headers), `FloatingGlassNavBar` with bottom content padding. **NEVER apply blur per-tile inside `LazyVerticalGrid`.**

Hard bans: NO Room/SQLite/AppSearch unless separately approved, NO Coil/Glide without approval, NO `INTERNET`, NO AI API, NO logging of paths/URIs/filenames.

Verify & report: unit tests for `TimelineGrouper` (timezone/epoch/zero-date/unit conversion), album duplicate-name separation, deterministic sort ties, `FavouritesStore` stale-item safety, and `PASS`/`FAIL`/`BLOCKED`/`NOT RUN` results.
```

---

## Tool 3 — Full-Screen Photo Viewer & Foreground Video Player (`CAND-010`, `CAND-011`)

```markdown
Implement **only** Leaf Gallery's full-screen Photo Viewer and foreground Video Player (`CAND-010`, `CAND-011`).

Target files: `ui/screens/PhotoViewerScreen.kt`, `ui/screens/VideoPlayerScreen.kt`, `ui/components/GlassBottomSheet.kt` (reuse), `data/media/MediaIdentityValidator.kt`.

Requirements:
1. **Photo Viewer (`CAND-010`):**
   - Open only a currently accessible `content://` URI; revalidate identity so external delete/move never silently swaps to a different item.
   - Smooth horizontal pager, pinch-to-zoom + double-tap zoom, pan when zoomed, EXIF orientation-correct rendering, tap to toggle calm translucent top/bottom glass chrome (180–280ms fade).
   - Details sheet (`GlassBottomSheet`) shows approved metadata ONLY (dimensions, file size, MIME, capture/added date, folder label, resolution). **DO NOT display or expose unredacted EXIF GPS coordinates.**
   - Original bytes and metadata remain strictly read-only.
2. **Video Player (`CAND-011`):**
   - Local `content://` playback only (zero streaming/remote URLs).
   - Play/pause, scrub/seek bar, duration/position, and playback speed selector reflecting real player state.
   - Create/prepare player **only** while visible in foreground; **release player and decoder immediately on `ON_STOP` / navigate away**.
   - **NO background playback service, NO media notification, NO audio focus hijacking when backgrounded.**
   - Handle corrupt, missing, unsupported-codec, and revoked-URI errors cleanly with a user-friendly fallback card (never crash).

Hard bans: NO `INTERNET`, NO AI API, NO `ACCESS_MEDIA_LOCATION`, NO remote codec downloads, NO unapproved playback libraries (confirm Media3 dependency approval first if proposed), NO logging of URIs/filenames.

Verify & report: lifecycle release check, GPS redaction check, error-state UI test, and `PASS`/`FAIL`/`BLOCKED`/`NOT RUN` status.
```

---

## Tool 4 — Offline Metadata Search (`CAND-004`)

```markdown
Implement **only** Leaf Gallery's offline metadata-only local search (`CAND-004`).

Target files: `domain/usecase/LocalSearchMatcher.kt`, `ui/screens/SearchScreen.kt`, reusing `data/media/MediaStoreDataSource.kt` and `ui/components/StickyGlassTopBar.kt` / `GlassBottomSheet.kt`.

Requirements:
1. Search **only** currently accessible MediaStore image/video metadata (filename/`DISPLAY_NAME`, title, MIME type, capture/added/modified date range, folder identity, size, dimensions/resolution, video duration).
2. **SQL safety:** use explicit projections and **parameterized `selectionArgs` only**. **NEVER concatenate user-entered text into a SQL selection string.** Escape SQL `LIKE` wildcards (`%`, `_`, `\`) safely.
3. Run off the main thread (`Dispatchers.IO`) with debounce and coroutine cancellation so stale query results can never overwrite newer input. Paginate/cap results for large libraries.
4. Filter chips in a calm horizontal frosted row or `GlassBottomSheet` (Photos/Videos, Date, Folder, Size, Duration).
5. Refresh/clear immediately on permission reduction, selected-access change, or MediaStore update. Exclude hidden/trashed/vault items.
6. **Privacy:** do **NOT** persist search history by default. **NEVER** log, cache long-term, or transmit search queries or filenames.

Hard bans: NO OCR, NO face/object/person/scene recognition, NO semantic/embedding search, NO GPS search, NO audio transcription, NO Room/AppSearch/SQLite index unless approved after real benchmarks, NO AI API, NO `INTERNET`.

Verify & report: unit tests for quotes, SQL-like input (`' OR 1=1 --`), wildcards (`%`, `_`), Unicode, null metadata, cancellation order, and `PASS`/`FAIL`/`BLOCKED`/`NOT RUN` results.
```

---

## Tool 5 — Conventional Non-Destructive Photo Editor (`CAND-012`)

```markdown
Implement **only** Leaf Gallery's conventional, non-ML, non-destructive photo editor (`CAND-012`). Do NOT add ML background removal or enhancement (`CAND-021`/`022`).

Target files: `domain/model/EditSession.kt`, `domain/usecase/PhotoEditPipeline.kt`, `ui/screens/PhotoEditorScreen.kt`, reusing `data/media/MediaIdentityValidator.kt` and `ui/components/GlassBottomSheet.kt`.

Requirements:
1. Controls: crop (bounded within image), rotate 90°/180°/270°, straighten (if approved), brightness/exposure-like, contrast, saturation, warmth, and simple deterministic ColorMatrix filters.
2. **Non-destructive session:** store parameters in `EditSession`; slider drags update a **screen-sized preview bitmap** off the main thread with stale-render cancellation. **NEVER** re-encode or mutate the source file on slider moves, Reset, Cancel, or error.
3. Preview and export MUST apply the exact same transform order (`PhotoEditPipeline`).
4. **Save Copy by default (atomic publication):**
   - Write to a new MediaStore row with `IS_PENDING = 1` on API 29+, then flip `IS_PENDING = 0` ONLY after full successful write & flush.
   - On cancel, low storage, or write failure, delete ONLY our own incomplete pending row; source stays untouched.
   - Output MIME, filename extension, and encoded bytes MUST match (JPEG deliberately flattens transparency; PNG preserves alpha; WebP matches lossy/lossless choice).
5. **EXIF GPS privacy:** copy metadata via an **explicit allowlist only** — **do NOT copy GPS/location tags**; synchronize EXIF orientation with exported pixel orientation.
6. Handle corrupt, unsupported, RAW/HDR, oversized, and revoked-source images gracefully without OOM or source mutation.

Hard bans: NO ML models, NO AI API, NO `INTERNET`, NO OpenCV, NO Rust/NDK, NO overwrite-by-default, NO silent GPS copying.

Verify & report: unit tests for transform order, crop bounds, EXIF allowlist, Save Copy source-hash preservation, and `PASS`/`FAIL`/`BLOCKED`/`NOT RUN` results.
```

---

## Tool 6 — Safe File Operations: Copy, Move, Rename, Share (`CAND-009`)

```markdown
Implement **only** Leaf Gallery's safe local file operations: Copy, Move, Rename, and Share (`CAND-009`). Delete/Trash MUST delegate to `CAND-008` (`MediaTrashManager.kt`).

Target files: `data/media/MediaFileOperations.kt`, `permissions/SafContractHelper.kt`, `ui/components/ConfirmActionSheet.kt` (reuse), `ui/components/StickyActionBar.kt` (reuse).

Requirements:
1. Revalidate permission, provider identity, and ownership immediately before every operation. Never trust stale URIs or cached rows.
2. Use MediaStore for shared gallery items and SAF (`SafContractHelper`) for user-selected/provider documents. **NEVER** construct raw filesystem paths from `RELATIVE_PATH` or request `MANAGE_EXTERNAL_STORAGE` / `MANAGE_MEDIA`.
3. **Copy:** preserve source intact, stream with bounded memory (never load whole video into RAM), prevent silent overwrite (handle name collisions cleanly), stage with `IS_PENDING = 1` on API 29+, publish only when complete, and clean up only our own partial destination on failure.
4. **Move & Rename:** handle other-app-owned media using Android's required user-consent request (`createWriteRequest` on API 30+). Check SAF `DocumentsContract.Document.COLUMN_FLAGS` (`FLAG_SUPPORTS_MOVE`, `FLAG_SUPPORTS_RENAME`, `FLAG_SUPPORTS_COPY`) before offering actions. **NEVER silently convert an unsupported Move into copy+delete.** Refresh returned/new URIs afterward.
5. **Share:** explicit user tap only → Android Sharesheet with `content://` URI + `FLAG_GRANT_READ_URI_PERMISSION` (`ClipData` properly populated). **NEVER use `file://` URIs** or automatic uploads. Exclude Hidden Album and Private Vault items from ordinary bulk actions/sharing by default.
6. **Batch operations:** report honest per-item outcomes (`Succeeded / Skipped / Failed / Cancelled`). One denied item must NEVER be reported as "all succeeded".

Hard bans: NO `file://`, NO `MANAGE_MEDIA`, NO `MANAGE_EXTERNAL_STORAGE`, NO silent copy+delete fallback, NO silent overwrite, NO `INTERNET`, NO AI API.

Verify & report: collision handling, partial-batch result tests, SAF capability-flag gating, Share `content://` verification, and `PASS`/`FAIL`/`BLOCKED`/`NOT RUN` results.
```

---

## Tool 7 — Recently Deleted / Trash / Restore / Permanent Delete Protection (`CAND-008`)

```markdown
Implement **only** Leaf Gallery's Recently Deleted / Trash / Restore / Permanent Delete Protection (`CAND-008`).

Target files: `data/media/MediaTrashManager.kt`, `ui/screens/RecentlyDeletedScreen.kt`, `ui/components/ConfirmActionSheet.kt` (reuse), `ui/components/StickyActionBar.kt` (reuse).

Requirements:
1. **Ordinary gallery exclusion:** verify `Timeline`, `Albums`, `Search`, `Duplicates`, and `Smart Delete` exclude trashed items (`IS_TRASHED = 1`).
2. **Recently Deleted query:** on API 30+, query with `MediaStore.QUERY_ARG_MATCH_TRASHED = MediaStore.MATCH_ONLY`. Read actual **`MediaStore.MediaColumns.DATE_EXPIRES`** per item (handle seconds vs missing/null cleanly). **NEVER hard-code or promise "30 days".**
3. **Move to Trash (API 30+):** use `MediaStore.createTrashRequest(resolver, uris, true)` and launch Android's `IntentSender`. Handle approval, cancel, denial, and partial provider results by re-querying MediaStore before updating UI.
4. **Restore (API 30+):** use `MediaStore.createTrashRequest(resolver, uris, false)` and re-query afterward to verify item returned to ordinary gallery.
5. **Permanent Delete & Empty Bin (strictly separate two-step flow):**
   - High-contrast `ConfirmActionSheet` displaying exact item count and plain wording: *"Permanently delete N items? This cannot be undone."* (Never obscure destructive labels with blur or glow.)
   - Only after explicit tap, launch `MediaStore.createDeleteRequest` (API 30+) and honor the system result.
   - **Empty Bin** is always a deliberate user action — **NEVER** auto-purge on low storage.
6. **Pre-API-30 fallback (ONLY if approved in scope):** copy full file to app-private bin → verify full SHA-256 checksum/read-back → only then request original deletion. On ANY copy, checksum, storage, or consent failure, **preserve the original intact**. Show clear uninstall/data-loss disclosure and storage usage. Do not auto-purge.

Hard bans: NO `MANAGE_MEDIA` to bypass prompts, NO silent permanent delete, NO hard-coded 30-day promise, NO `INTERNET`, NO AI API.

Verify & report: API 30+ trash/restore/delete tests, cancel/denial state tests, `DATE_EXPIRES` missing-value handling, and `PASS`/`FAIL`/`BLOCKED`/`NOT RUN` results.
```

---

## Tool 8 — Smart Delete Swipe Triage (`CAND-023`, `SD-01`–`SD-14`)

```markdown
Implement **only** Leaf Gallery's Smart Delete swipe triage (`CAND-023`), strictly obeying **`SD-01` through `SD-14`** in [`../docs/ACCEPTANCE_CRITERIA.md`](../docs/ACCEPTANCE_CRITERIA.md) and the **owner-approved** values of `SD-OD-01`–`SD-OD-11` pasted below.

Approved `SD-OD-01`–`SD-OD-11`: [PASTE OWNER-APPROVED DECISIONS — DO NOT ASSUME DEFAULTS]

Target files: `domain/model/TriageDecision.kt`, `data/local/SmartDeleteSessionStore.kt` (only if pause/resume `SD-OD-06` is approved; excluded from cloud + D2D backup), `ui/screens/SmartDeleteScreen.kt`, `ui/screens/SmartDeleteQueueScreen.kt`, reusing `data/media/MediaTrashManager.kt`, `data/media/MediaIdentityValidator.kt`, `ui/components/ConfirmActionSheet.kt`.

Requirements:
1. **`SD-01`:** User-initiated entry only. Zero timers, notifications, or auto-launch.
2. **`SD-02`:** Single accessible item full-screen with aspect ratio preserved, accurate progress/total, and honest selected/partial-access banner. Exclude inaccessible, hidden, vault, and already-trashed items (`SD-11`).
3. **`SD-03` (Keep):** Right swipe AND visible **Keep** button record `Keep/Skip` locally. Original bytes/metadata/EXIF untouched. Zero mutating API calls.
4. **`SD-04` (Mark for review):** Left swipe AND visible **Mark for review** button ONLY add to the local pending-removal queue. **A swipe MUST NEVER call trash, delete, move, or rename.**
5. **`SD-05` (Undo):** Reverse the most recent decision accurately without skipping or duplicating items (handle rapid swipes, double taps, deck edges).
6. **`SD-06` (Queue review):** Separate `SmartDeleteQueueScreen` lists all queued items, lets the user inspect each photo and unmark it, updates count accurately, and creates ZERO OS requests while editing.
7. **`SD-07`–`SD-09` (Two-step commit to Trash only):**
   - Distinct high-contrast `ConfirmActionSheet` shows exact eligible count and "Move to Recently Deleted" action.
   - Only after explicit tap, on API 30+, call `MediaStore.createTrashRequest` (via `MediaTrashManager`). **NEVER call permanent delete (`createDeleteRequest`) from Smart Delete.**
   - Handle cancel, denial, unavailable system UI, provider errors, and partial success honestly; re-query MediaStore before reporting outcome and reconcile with `CAND-008`.
   - Pre-API-30: **disable** the final commit button until a verified `CAND-008` fallback is approved.
8. **`SD-10` & `SD-14`:** Revalidate permissions, selected/partial access, and `MediaIdentityValidator` on resume and immediately before commit; skip stale/inaccessible entries (never substitute another item). Recover cleanly across rotation and process death per approved `SD-OD-06`.
9. **`SD-13` (Accessibility & UI):** Sticky Liquid Glass top bar, calm uncluttered dark/neutral triage canvas, visible 48dp+ **Keep / Undo / Mark** controls, TalkBack semantics (do not read sensitive filenames by default), font scaling, and reduced-motion support.
10. Do NOT add Pixder-style up-swipe favourites or storage-saved estimates unless explicitly approved in `SD-OD-01`–`11`.

Hard bans: NO AI scoring, NO upload, NO `INTERNET`, NO permanent delete, NO `MANAGE_MEDIA`, NO unapproved database/worker.

Verify & report: map test results explicitly to **`SD-01` through `SD-14`** as `PASS` / `FAIL` / `BLOCKED` / `NOT RUN`.
```

---

## Tool 9 — Local Duplicate & Near-Duplicate Detection (`CAND-005`)

```markdown
Implement **only** Leaf Gallery's offline Duplicate & Near-Duplicate Detection (`CAND-005`).

Target files: `domain/model/DuplicateGroup.kt`, `domain/usecase/DuplicateHasher.kt`, `domain/usecase/PerceptualHasher.kt` (only if near-duplicate photos approved), `util/HashUtils.kt`, `ui/screens/DuplicateReviewScreen.kt`.

Requirements:
1. User-initiated, **cancellable** scan with clear progress indicator running off the main thread. Zero continuous background full-library hashing.
2. Scan ONLY currently accessible permitted media; exclude hidden, vault, trashed, and inaccessible items.
3. **Two clearly separated result categories (never mix them):**
   - **Exact Byte Duplicates:** group by equal byte size first (cheap prefilter) → compute **streaming SHA-256** (`HashUtils`, bounded byte buffer; NEVER load whole files/videos into RAM). Verify all streams/FDs close on success/error/cancel.
   - **Possible Similar Photos (only if approved):** compute `pHash`/`dHash` (`PerceptualHasher`) and label strictly as **"Possible visual similarity — review carefully"**, never "Duplicate". Keep threshold configurable/documented as calibrated, not a universal magic fact.
4. Video frame similarity is OUT OF SCOPE unless separately approved after device benchmarks (exact video-file SHA-256 is fine).
5. **Review-only safety:** NEVER auto-delete, auto-move, auto-overwrite, or auto-select a "best" original. Any user-chosen removal routes explicitly through `CAND-008` / `CAND-009` confirmations.
6. Any approved scan cache stays app-private, clearable, excluded from cloud + D2D backup, and invalidated on permission/content/volume changes.

Hard bans: NO OpenCV, NO third-party hash library, NO Room/SQLite unless approved, NO ML model, NO AI API, NO `INTERNET`, NO logging of hashes/URIs/filenames.

Verify & report: streaming-hash unit tests (identical bytes different names, same size different bytes, cancel mid-stream), confidence-label UI check, and `PASS`/`FAIL`/`BLOCKED`/`NOT RUN` results.
```

---

## Tool 10 — In-App Hidden Album (`CAND-006` — Visibility-Only)

```markdown
Implement **only** Leaf Gallery's in-app visibility-only Hidden Album (`CAND-006`). **This is NOT Private Vault (`CAND-007`).**

Target files: `data/local/HiddenMarkersStore.kt`, `data/media/MediaIdentityValidator.kt`, `ui/screens/HiddenAlbumScreen.kt`.

Requirements:
1. **Honest non-security disclosure (mandatory in UI & Settings):** clearly display *"Hidden items stay in shared storage unchanged and may still be visible to other gallery apps, file managers, USB/MTP, or apps with media access. This is not encryption or a secure vault. Uninstalling Leaf Gallery may clear the hidden list while your files remain on the device."* **NEVER** use the words *encrypted*, *secure*, *vault*, *locked*, *PIN-protected*, or *biometric-protected* for Hidden Album.
2. Hide / Unhide updates ONLY the minimal app-private marker store (`HiddenMarkersStore.kt`), excluded from **both** cloud backup and D2D transfer.
3. **NEVER** create/delete `.nomedia` files. **NEVER** misuse `IS_PENDING`, `IS_TRASHED`, or `IS_FAVORITE` to hide. **NEVER** move, copy, rename, modify, or touch EXIF on original media.
4. Filter hidden items out of **every** normal Leaf Gallery surface: Timeline, Albums/counts/covers, Search, Favourites, Duplicates, Smart Delete, and bulk Share. Show them ONLY inside `HiddenAlbumScreen`.
5. Validate `MediaIdentityValidator` (URI + secondary metadata fingerprint) and current permissions before applying/reading a marker so stale IDs can NEVER hide an unrelated file or leak cached thumbnails.
6. Failed marker write MUST leave originals untouched and MUST NOT report success.

Hard bans: NO `.nomedia`, NO claiming encryption/security, NO optional PIN/biometric unless separately approved as its own security decision, NO `INTERNET`, NO AI API.

Verify & report: original SHA-256 unchanged test, exclusion across every normal surface, failed-write rollback test, disclosure copy check, and `PASS`/`FAIL`/`BLOCKED`/`NOT RUN` results.
```

---

## Tool 11 — Gated / Optional Tool Specs (DO NOT BUILD Without Separate Approval)

> **STOP — GATED SPECIFICATIONS ONLY.** None of the three tools below are approved for Phase 1 or the first default build. Do **not** paste into a build prompt until the listed gate document is signed off by the owner.

### 11A. On-Device Background Removal & Model Enhancement (`CAND-021`, `CAND-022`)
- **Required gate before coding:** owner approves exact task split (`CAND-012` non-ML vs `CAND-021` BG cutout vs `CAND-022` low-light/denoise/SR separately — never market low-light as universal enhancement), exact model revision, licence (watch CC BY-NC restrictions like RMBG 2.0!), SHA-256, file size, bundled vs user-initiated model-pack download, and **real target-handset benchmark** (Pixel 8a timings do NOT prove POCO M6 5G / Mali-G57 MC2 support).
- **Runtime guardrails:** on-device LiteRT only (**NO NNAPI** — deprecated Android 15); safe CPU/unavailable fallback (note ORMBG GPU-only recipes); Save Copy only (source untouched, alpha preserved for PNG); bounded memory & cancellable off main thread; airplane-mode test after local model presence. Zero remote AI APIs. Zero auto-downloads.

### 11B. Built-In Offline Video Editor (`CAND-013`)
- **Required gate before coding:** owner approves exact MVP controls (trim, crop, rotate, resize, overlays, filters, audio, export) and Android Media3 Transformer dependency (licence, size, API floor).
- **Guardrails:** 100% offline local export; source file unchanged; verify output on multiple players; **do NOT rely on MP4 edit-list trimming as secure deletion of excluded frames**; speed-change export, split/join, and multi-track music mix require separate validation. Handle cancellation, low storage, thermal load, and HDR/codec fallback honestly.

### 11C. Private Vault (`CAND-007` — EXPLICIT SECURITY GATE)
- **Required gate before coding:** formal owner sign-off on threat model, `minSdk`, authenticator matrix, Keystore hardware-level fallback, streaming AEAD choice & independent security review, recovery export policy, original-source removal flow, and `FLAG_SECURE` policy in [`../docs/research/PRIVATE_VAULT_SECURITY.md`](../docs/research/PRIVATE_VAULT_SECURITY.md).
- **Target files (only post-gate):** `data/local/VaultStorageManager.kt`, `ui/screens/PrivateVaultScreen.kt`.
- **Non-negotiable security contract:**
  - Authenticated streaming encryption of **media bytes AND filenames, paths, dates, manifests, thumbnails, and previews** (never custom DIY chunk/nonce crypto without review).
  - Android Keystore non-exportable keys; inspect actual security level (`software` / `TEE` / `StrongBox`) — never falsely claim StrongBox.
  - System `BiometricPrompt` + device-credential matrix (handle API 28–29 vs API 30+ restrictions explicitly; zero custom PIN/password/template storage).
  - **Fail closed** on key invalidation, biometric enrollment change, or lock-screen reset — **NEVER** generate a replacement key and show an empty vault while ciphertext exists.
  - Zero plaintext temp files, cache, thumbnail, log, notification, or Recents snapshot leaks (`FLAG_SECURE`).
  - Explicit exclusion from **both** cloud backup and D2D transfer (`data_extraction_rules.xml` + `full_backup_content.xml`).
  - Original shared media preserved by default; optional removal only after authenticated read-back integrity verification + separate consent. Clear uninstall/key-loss disclosure (zero cloud reset).
