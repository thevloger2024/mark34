# Duplicate and Similar Media Detection — Android Research

**Project:** MARK 34 / Leaf Gallery  
**Research checked:** 2026-12-17  
**Candidate:** CAND-005  
**Status:** Technical discovery only; CAND-005 remains Pending. No first-release scope, scan UI, permission, dependency, database, deletion action or app-code approval is implied.

## 1. Goal and boundaries

Explore a privacy-first, offline way to identify:
1. Exact duplicate files (same bytes).
2. Visually near-duplicate photos (same/similar image after resize, recompression or minor visual changes).
3. Potentially similar videos (an advanced, more expensive follow-up).

The scanner must only inspect media the user has permitted Leaf Gallery to access. It must work without a network connection and must never call an AI API, upload media, create a cloud index, or send hashes/metadata elsewhere.

**No AI API from any provider is permitted.** The proposed pHash/dHash techniques are deterministic signal-processing algorithms, not hosted AI. This research does not approve any model or remote service.

**Detection is not deletion.** The scanner may group candidates for review, but it must never automatically delete, move, overwrite or edit an original. Any later user-approved removal must use the separately approved file-action / Recently Deleted flow, with clear confirmation and recovery rules.

## 2. Three different confidence levels

| Detection type | Proposed technique | What it can establish | Important limitation |
|---|---|---|---|
| Exact byte-level duplicate | Same byte length, then streaming SHA-256; optionally byte-by-byte confirmation | Files with matching bytes are extremely strong exact-content matches | SHA-256 is a digest, not a mathematical proof of byte equality; strict confirmation requires comparing streams after a digest match |
| Near-duplicate photo | Perceptual hash such as pHash (DCT) or dHash, compared by Hamming distance | Often detects the same visual photo after resize/recompression or modest tonal changes | Thresholds are dataset-dependent; heavy crop, rotation, overlays, perspective changes and burst photos can cause misses or false matches |
| Similar video | Exact file hash first; optional low-resolution frame samples + perceptual hashes | Can identify exact copies and may flag clips with matching sampled frames | Frame sampling is costly and can miss edits/cuts, short segments or timing differences; similar frames do not prove the same video |

Keep labels distinct in UI and reports: **Exact content match** versus **Possible visual match**. Never label a pHash match as a confirmed duplicate without user review.

## 3. Exact duplicate detection — images and videos

### Candidate pipeline

1. Query currently accessible items from the correct MediaStore Images and Video collections using the permission model already approved for the gallery.
2. Read only a small metadata projection: volume/record identity, content URI, display name, MIME type, byte size, date/duration/dimensions where available.
3. Create cheap candidate groups by file size. Byte-identical files must have the same byte length; files with different sizes can skip byte-exact hashing but may still be visually similar.
4. For groups with two or more equal-sized items, open each content URI through ContentResolver and stream the bytes through Java `MessageDigest.getInstance("SHA-256")`. Do not load a whole video or photo into RAM.
5. Group equal SHA-256 digests as extremely high-confidence exact-content matches. For a strict byte-for-byte assertion, optionally re-open and compare streams chunk-by-chunk after a digest match.
6. Close streams/file descriptors promptly, support cancellation and skip unreadable/stale items without treating them as a match.

This uses the Java/Android platform crypto API and does not require an AI model, network service or hashing library. A streaming digest uses a bounded buffer; cost is primarily I/O proportional to bytes read.

### Performance and cache

- A whole-file SHA-256 pass reads the entire file; large videos may take substantial time and consume storage bandwidth/battery. Never hash all media continuously in the background.
- Prefer a user-initiated scan with clear progress, cancel control, and explicit choice of photos/videos/all eligible media.
- Do not hash items twice within one scan. A cache of signatures may reduce repeat work, but persistent cache schema/storage is a Phase 3 architecture decision, not approved here.
- If a cache is later approved, key it with stable volume/record identity and invalidate on media content/metadata change, size change, volume removal, MediaStore generation change or permission-scope change. Generation metadata is more robust than wall-clock DATE_MODIFIED in supported versions, but the current accessible record and file still need validation before showing a result.
- If an item cannot be opened, its permission is revoked, or storage is disconnected, report it as skipped/unavailable rather than a duplicate.
- No filename-only, same-size-only or same-date-only grouping is sufficient to call two items duplicates.

## 4. Similar photo detection — local perceptual hashing

A low-cost non-AI pipeline can use a perceptual hash:

1. Obtain a small, bounded image decode from the authorized content URI. On API 29+, `ContentResolver.loadThumbnail(uri, size, cancellationSignal)` is the modern thumbnail API; older supported versions need an appropriately downsampled decode path. Avoid deprecated `MediaStore.Images.Thumbnails` calls.
2. Normalize EXIF/display orientation before computing the signature; test rotated and mirrored phone photos. Preserve aspect ratio and avoid thumbnail center-cropping that could distort the comparison.
3. Convert to grayscale/luminance and resize to a fixed small matrix.
4. Compute pHash using low-frequency Discrete Cosine Transform coefficients, or a simpler dHash using adjacent-pixel brightness differences.
5. Compare 64-bit hashes using Hamming distance. Smaller distance indicates greater perceptual similarity.
6. Calibrate the threshold using a labelled set of true near-duplicates and unrelated but visually similar photos from real target devices. Do not hard-code a generic threshold before measuring precision/recall.

### Expected behaviour and limitations

- Useful candidates: same photo saved at another resolution, recompressed copy, slightly altered brightness/contrast or minor colour adjustment.
- Difficult cases: heavy crop, rotation/flip, perspective correction, screenshots with borders/text, collage, watermark, burst shots, very dark/bright images and different images with similar large shapes.
- pHash/dHash are deterministic signal-processing algorithms; they do not understand people, objects, scenes or meaning and are not AI APIs.
- A perceptually close pair is only a review suggestion. Similarity algorithms can group distinct burst frames or unrelated pictures with similar composition.
- If high robustness to major transformations is ever desired, learned image embeddings may be considered only as a separate on-device ML project after model size, licence, RAM/CPU/GPU, battery, offline behaviour and handset performance are assessed. No hosted AI endpoint is allowed.

## 5. Similar video detection — advanced option

Exact byte-level duplicate detection for videos can use the same streaming SHA-256 pipeline.

A possible future visual-similarity experiment:
- Pre-filter using duration, dimensions, MIME/container and other non-sensitive metadata.
- Use Android `MediaMetadataRetriever` to retrieve a small number of scaled frames at selected relative timestamps.
- Compute a perceptual hash for each sampled frame and compare temporal sequences, not just one thumbnail.
- Treat a match as a low-confidence review suggestion. Two different videos can share a title card, intro, static screen or common scene; a short sample can miss a trim or inserted section.
- Test variable frame rate, rotated videos, unusual codecs, HDR, missing frames, short clips, black frames, audio-only content and OEM decoder differences.
- Limit concurrency, support cancellation, release retrievers/bitmaps immediately and avoid decoding full-resolution frames.

**Research recommendation:** do not put near-duplicate video analysis in the minimum CAND-005 scope until measurements on real devices prove it is practical. Keep exact video file duplicates as the initial video candidate; treat frame-similarity scanning as a later optional extension. Audio fingerprinting/transcription is outside this candidate.

## 6. Safe review experience (proposed only)

- Separate result groups into exact-content matches and possible visual matches.
- Show thumbnails side by side, file name, size, dimensions, duration and available date/folder information so the user can make an informed decision.
- Do not automatically pick a “best” copy based solely on resolution, file size or timestamp. A smaller/compressed file may be the one the user wants to keep.
- Let the user dismiss/ignore a group. Review and deletion are separate actions.
- Do not add a one-tap “clean all” or auto-delete option. If deletion is approved in a later feature, route through the approved confirmation/trash/restore design.
- Exclude inaccessible items, Recently Deleted items and Private Vault items from the ordinary scan by default. Any inclusion must be an explicit, separately approved scope choice.
- If CAND-006 Hidden Album is approved, exclude hidden items from ordinary duplicate/similarity scans and review groups. Only a separately and clearly scoped Hidden Album action could include them.
- No originals are modified during scan or review.

## 7. Privacy, permission and data integrity

- Query only current permitted MediaStore items. Selected/partial access means the scanner cannot claim it found every duplicate on the device.
- Re-check access on resume and when a permission/selected-media change is observed. Never reveal a cached result for an item that is no longer accessible.
- Do not persist file hashes, perceptual hashes, paths or scan history unless a local cache is explicitly approved. If approved, keep it app-private, clearable and excluded from cloud backup.
- Never log or upload filenames, media URIs, hashes, thumbnails or scan results. Hashes can reveal that two files match and should be treated as sensitive metadata.
- Detect a file changed or disappeared during hashing; discard the partial digest and mark the item skipped.
- No new permissions are needed solely for hashing records already readable under the gallery's approved media access. Do not request MANAGE_EXTERNAL_STORAGE or ACCESS_MEDIA_LOCATION for duplicate detection.
- No analytics, background cloud sync, AI API, backend or network-based hash lookup.

## 8. Dependencies and app-size strategy

- Exact SHA-256: use platform `java.security.MessageDigest`; no third-party hashing dependency is needed.
- Image signatures: implement a small deterministic pHash/dHash algorithm locally only if the user approves this scope; no ML model is required for classical perceptual hashing.
- Thumbnails: prefer platform `ContentResolver.loadThumbnail` where available; downsample fallback should be memory bounded.
- Video frames: use platform `MediaMetadataRetriever` for a future experiment; validate API availability and codec support on the selected Android range.
- No AppSearch, Room, database, OpenCV, TensorFlow/LiteRT, native code or bundled model is approved by this research. Revisit only with measured need and a Phase 3 dependency/size/privacy review.

## 9. Open product decisions

1. Does CAND-005 include exact duplicates only in the first release, or also near-duplicate photos?
2. Should video near-duplicate frame analysis be deferred entirely?
3. Should the first scan be user-initiated only, and should the user choose Photos, Videos or both?
4. Should signatures be temporary per scan or cached locally between scans?
5. What exact result labels and confidence explanation should be displayed?
6. Should hidden items, vault media, Recently Deleted or removable storage ever be included?
7. What is the acceptable scan-time, battery and memory budget on the POCO M6 5G and a lower-capability device?
8. What review-only actions are needed? Deletion remains separately gated by CAND-009/CAND-008 and explicit approval.

## 10. Verification checklist for later implementation

- [ ] Exact byte copies with different filenames are grouped together; same-name files with different bytes are not falsely grouped.
- [ ] Exact hashing is performed as a streaming SHA-256 digest and never reads entire large media into RAM.
- [ ] Equal-size prefilter reduces redundant reads; unequal-size files remain eligible for visual-similarity analysis.
- [ ] Digest matches are labelled exact-content candidates; optional byte comparison confirms strict equality.
- [ ] pHash/dHash correctly handles known resized/recompressed/brightness-adjusted fixtures and avoids unacceptable false positives on unrelated similar scenes.
- [ ] Thresholds are calibrated against labelled test pairs and report precision/recall, not chosen by guesswork.
- [ ] EXIF rotation/orientation, mirroring, aspect ratio, crop, watermark, collage and burst-photo edge cases are tested.
- [ ] Video exact duplicates work by file hash; any frame-based comparison is separately enabled, cancellable and labelled lower confidence.
- [ ] All work is cancellable; stale jobs do not publish results after permission changes or screen closure.
- [ ] Large media sets do not block the UI, cause OOM, or create unacceptable battery/thermal load.
- [ ] Permission revocation, selected-media reselection, file move/delete, storage ejection and unreadable files never produce stale or false duplicate results.
- [ ] Scanning and review do not modify media; no automatic delete, move or overwrite exists.
- [ ] Vault/hidden/Recently Deleted scope follows explicit decisions and private content is not unexpectedly surfaced.
- [ ] Network-disabled scan works; merged manifest, dependency graph and runtime traffic show no INTERNET/API/AI requirement.
- [ ] Hashes, filenames, paths and scan history are not logged or transmitted; any approved cache is app-private and clearable.

## 11. Official and technical references

1. Android `MessageDigest` SHA-256: https://developer.android.com/reference/java/security/MessageDigest
2. Android `ContentResolver.loadThumbnail` with requested size and cancellation: https://developer.android.com/reference/android/content/ContentResolver
3. Android image thumbnail migration away from deprecated `MediaStore.Images.Thumbnails`: https://developer.android.com/reference/android/provider/MediaStore.Images.Thumbnails
4. Android bitmap memory guidance and downsampling: https://developer.android.com/topic/performance/memory/guide/bitmaps
5. Android `MediaMetadataRetriever` scaled video frame retrieval: https://developer.android.com/reference/android/media/MediaMetadataRetriever
6. Android MediaStore metadata and generation-change columns: https://developer.android.com/reference/android/provider/MediaStore.MediaColumns
7. Comparative evaluation of classical perceptual hashes and learned embeddings (2026): https://www.mdpi.com/2079-9292/15/7/1493
8. DCT-sign perceptual hashing research: https://www.jstage.jst.go.jp/article/ieejeiss/137/10/137_1433/_article/-char/en

---
**Conclusion:** Exact duplicate detection is feasible with local streaming SHA-256 and platform APIs. Similar-photo detection is feasible as a non-AI perceptual-hash review aid, but thresholds and false-positive rates require real-device calibration. Similar-video detection is materially more expensive and should be considered a later optional extension. CAND-005 remains Pending; no scan UI, permissions, dependency, database, deletion behaviour or Android source code was approved.

## Google AI Studio Implementation Contract

> **Status:** Planning contract only — `CAND-005` remains **Pending**. Cross-references: [Acceptance Criteria](../ACCEPTANCE_CRITERIA.md), [AI Studio Blueprint](../AI_STUDIO_BLUEPRINT.md), [File Tree](../FILE_TREE.md).

### 1. Target Kotlin files (`com.leafgallery.app`)
- `ui/screens/DuplicateReviewScreen.kt`
- `ui/components/StickyGlassTopBar.kt`, `ui/components/StickyActionBar.kt`, `ui/components/ConfirmActionSheet.kt`, `ui/components/EmptyStateView.kt`, `ui/components/PermissionStateCard.kt`
- `domain/usecase/DuplicateHasher.kt`, `domain/usecase/PerceptualHasher.kt`
- `domain/model/DuplicateGroup.kt`, `domain/model/MediaItem.kt`
- `data/media/MediaStoreDataSource.kt`, `data/media/MediaIdentityValidator.kt`, `data/media/ThumbnailLoader.kt`
- `util/HashUtils.kt`, `util/FileSizeFormatter.kt`, `util/BlurCapability.kt`

### 2. Android platform APIs & API-level guards
- `java.security.MessageDigest.getInstance("SHA-256")` with bounded stream buffer via `ContentResolver.openInputStream(uri)`.
- `ContentResolver.loadThumbnail(uri, size, cancellationSignal)` (guard `Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q` / API 29; bounded downsampled decode fallback if `minSdk < 29`; avoid deprecated `MediaStore.Images.Thumbnails`).
- `ExifInterface` orientation handling (or platform `ImageDecoder` orientation normalization on API 28+) before computing perceptual hashes.
- Optional future video frame experiment only: `android.media.MediaMetadataRetriever` (scaled frames, deferred from baseline scope).
- Kotlin coroutines on `Dispatchers.IO` / `Dispatchers.Default` with structured cancellation and bounded concurrency.

### 3. Runtime flow
**Happy path:**
1. User explicitly initiates scan on `DuplicateReviewScreen` and chooses scope (Photos / Videos / All eligible; exclude Hidden, Vault, and Recently Deleted by default).
2. Query currently accessible MediaStore items with minimal metadata projection (`id`, `volume`, `uri`, `size`, `mimeType`, `displayName`, `date`, `dimensions`, `duration`).
3. **Exact pass:** group by equal byte `SIZE`; for groups with ≥ 2 items, stream bytes through `DuplicateHasher` (`SHA-256`); group identical digests (optional chunk-by-chunk equality verification) and label as **Exact content match**.
4. **Perceptual pass (photos, if enabled/approved):** obtain bounded orientation-normalized thumbnails via `ThumbnailLoader`, compute pHash/dHash in `PerceptualHasher`, compare 64-bit Hamming distance against a calibrated threshold (not hard-coded guesswork), and label separately as **Possible visual match**.
5. Report progress and render side-by-side comparison cards without auto-selecting a "best" copy.
6. Keep review strictly non-destructive; any user-chosen removal routes explicitly to `CAND-008` / `CAND-009` confirmation flows.

**Failure / Permission-revoked / Offline path:**
1. On scan cancel, permission revocation, or screen close, cancel active coroutines and `CancellationSignal`s immediately; close all streams/file descriptors in `use { }` blocks.
2. If a file changes, disappears, or fails to open mid-hash, discard the partial digest and mark the item skipped rather than matching it.
3. On partial/selected access, state honestly that only currently accessible items were scanned.
4. Clear temporary in-memory results if permission scope changes on resume; zero network access required.

### 4. Feature-specific hard prohibitions
- Do NOT auto-delete, auto-move, overwrite, or offer a one-tap "clean all" action.
- Do NOT load entire large photos or videos into RAM for hashing.
- Do NOT group solely by filename, byte size, or date and call items duplicates.
- Do NOT label perceptual-hash (`pHash`/`dHash`) matches as confirmed exact duplicates.
- Do NOT log or transmit hashes, filenames, URIs, paths, or scan results.
- Do NOT run continuous background duplicate scanning.
- Do NOT add OpenCV, Room, AppSearch, LiteRT/ML models, native/NDK code, or third-party hashing libraries without Phase 3 approval.

### 5. Sticky Liquid Glass UI touchpoints
- **`StickyGlassTopBar`**: calm translucent bar with scan scope label, progress indicator during active scan, and Cancel button.
- **`StickyActionBar`**: pinned frosted bottom capsule when items are explicitly selected for review/dismissal/trash routing (clear high-contrast warning when routing to `CAND-008`).
- **`ConfirmActionSheet` & `EmptyStateView`**: frosted modal sheet distinguishing Exact vs Possible Visual matches and explaining that scanning never deletes files.
- **Blur-free fallback**: via `BlurCapability`, use crisp translucent tint/gradient surfaces; keep side-by-side thumbnail grids free of per-tile blur.

### 6. Acceptance criteria cross-link
- [../ACCEPTANCE_CRITERIA.md](../ACCEPTANCE_CRITERIA.md): Section 1 (`FR-001`, `FR-002`, `FR-003`, `FR-009`, `FR-010`), Section 4 (`UI-001`), Section 12 (`CAND-005` table).
- **Execution status:** `NOT RUN` (no Android source/build exists yet).

