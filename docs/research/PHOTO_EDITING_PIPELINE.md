# Offline Photo Editing Pipeline — Android Research

**Project:** MARK 34 / Leaf Gallery  
**Research checked:** 2026-12-26  
**Candidate:** CAND-012 — Photo editor  
**Status:** Technical discovery only. CAND-012 remains Pending. No editor screen, exact control set, image dependency, output format, metadata policy or implementation is approved.

## 1. Purpose and feature boundary

This study separates three candidate scopes:

| Candidate | Boundary |
|---|---|
| CAND-012 — Photo editor | Manual crop, rotate/straighten, brightness/exposure-like, contrast, colour and simple filters. These are proposed capabilities, not approved controls. |
| CAND-021 — Background removal | Local subject segmentation/matting, alpha-mask creation and compositing; requires separate model-quality, licence, size, memory and device tests. |
| CAND-022 — Photo enhancement | Model-based low-light correction, denoise, deblur or super-resolution. No model is selected and these must not be promised as generic restoration. |

**Backlog overlap:** CAND-022 currently includes “basic controls” as well as model-based tools, which overlaps CAND-012. A non-binding cleanup proposal is to keep manual editor controls under CAND-012 and reserve CAND-022 for model-based enhancement. This is not an owner decision and no candidate definitions/statuses are changed.

Hard constraints: all approved edits run locally/offline; no AI API, hosted processing, account, media upload or cloud dependency; source images are not overwritten by default; no image-processing/EXIF dependency before Phase 3 licence/size review; RAW/professional colour work and generative editing are not implied.

## 2. Platform-first editing operations

| Operation | Android building blocks | Important limit |
|---|---|---|
| Crop | Bitmap subset/region operations and drawing geometry | Crop rectangle, aspect ratios, rotation-aware coordinates and edge bounds need UX/geometry tests. |
| Rotate / straighten | Graphics Matrix and transformed bitmap rendering | 90-degree rotation is simpler; arbitrary-angle straighten needs a crop/fill rule and may cut edges. |
| Brightness / exposure-like | Canvas paint/filter or pixel/color-matrix composition | A simple matrix is not RAW exposure recovery and cannot restore clipped highlights. |
| Contrast | Composed colour transform / ColorMatrixColorFilter | Verify clipping, neutral midpoint and colour shifts. |
| Saturation / colour | ColorMatrix and ColorMatrixColorFilter | A 4×5 matrix is not a full colour-managed or advanced grading pipeline. |
| Simple filters | Deterministic combinations of local transforms | Exact names, strength and combinations remain product decisions. |
| Before/after preview | Same edit parameters applied to preview-sized pixels | Final export must use the same operation order and transform parameters. |

Android `Bitmap.createBitmap(source, …, Matrix, filter)` supports cropped/transformed renditions. `ColorMatrixColorFilter` applies a 4×5 matrix and supports transforms such as saturation. This establishes a platform implementation route, not a quality or device-performance guarantee.

## 3. Non-destructive edit session proposal

A conservative engineering approach, not an architecture decision:
1. Open the source through the current permission-checked `content://` URI.
2. Read orientation/required source metadata without modifying the original.
3. Decode a preview-sized rendition for the interactive screen.
4. Keep a small in-memory edit description (crop rectangle, rotation/straighten, colour values, selected filter), not a re-encoded file after each slider move.
5. Re-render preview as controls change; cancel stale preview work when a newer value arrives.
6. On Save, render the final output at selected dimensions, apply the same transform order, encode once and write a new media item.
7. Publish only after the stream is closed and the write/verification succeeds.

Reset and Cancel discard the in-memory edit state and leave the source unchanged. No persisted project/history database, durable undo log or cloud edit history is approved. Session-only Undo can be evaluated during UX design.

## 4. Decoding, orientation and memory

- Android `ImageDecoder` is available from API 28 and can set decoded target size in `onHeaderDecoded`. Decoding may take several seconds and must run on a worker thread. If minSdk is below API 28, define and test a downsampled compatibility path; PH1-D02 remains open.
- Never decode a multi-megapixel source at full resolution merely to show the editor preview.
- Do not retain multiple full-resolution intermediate bitmaps for each slider/transform. Reuse a deterministic render pipeline and bound in-flight preview/export work.
- Treat EXIF orientation separately from the pixel matrix. Test all supported orientation values and align preview pixels with exported pixels.
- AndroidX `ExifInterface` is optional. Its `saveAttributes()` writes to the file passed to it; never point it at the original source. Review dependency need, licence and APK footprint in Phase 3.
- Do not assume all source formats, embedded colour profiles, HDR, panoramas or RAW formats behave identically. Detect decoder failures and unsupported formats while preserving the original.

## 5. Export, formats and storage safety

- Default to “Save copy”, not “overwrite original”. Lossy re-encoding can reduce quality, and a failed save must not damage the source.
- On Android 10 / API 29+, create the destination MediaStore row with `IS_PENDING=1` while writing; update it to `IS_PENDING=0` only after successful close and verification.
- On failure, clean up only the partial destination created by this export after checking ownership. Never touch the source. If cleanup fails, report an accurate recoverable error.
- If minSdk is below API 29, define/test a compatible user-visible destination flow; do not add broad storage permissions or bypass SAF/system consent.
- Prevent silent filename collision/overwrite and re-query MediaStore after publish; use the actual returned URI.

| Format | Behaviour | Consideration |
|---|---|---|
| JPEG | Lossy; no alpha transparency | Test quality/size; don't invent a universal quality value. Explicitly composite transparency onto a chosen background. |
| PNG | Lossless; quality parameter ignored | Preserves alpha where supported, but may be much larger. |
| WebP | Explicit lossy/lossless formats on API 30+; old WEBP enum is deprecated on API 30+ | Test player/recipient compatibility and lower-API fallback before choosing a default. |

Default format, supported choices, quality setting and colour-profile policy remain open.

## 6. Metadata and privacy

- Do not blindly copy every EXIF field.
- Define an explicit metadata allowlist only after product review. Capture date/orientation may be considered; GPS/location and other sensitive tags must not be retained by default without explicit requirement.
- Unredacted EXIF-location display or GPS preservation is not approved by the current baseline.
- Reopen the output URI and verify dimensions, pixel orientation, MIME type, filename and allowed metadata.
- Never log filenames, URIs, GPS, image bytes or private metadata.

## 7. Dependencies and scope not approved

- Platform-first Bitmap/Canvas/Matrix/ColorMatrix is the initial feasibility baseline.
- No OpenCV, GPU image SDK, third-party filters, native/Rust/NDK code, model runtime or large image package is approved.
- ExifInterface is optional only if a tested metadata requirement cannot be met otherwise; it requires dependency and licence review.
- ImageDecoder is API 28+; fallback is dependent on PH1-D02.
- CAND-021/022 remain separate model investigations; no model is approved, bundled or downloaded by this research.

## 8. Planned acceptance and performance tests

All checks are **NOT RUN** until CAND-012 scope is approved and Android source/build exists:
- Hash source bytes and compare source metadata before/after open, preview, edit, cancel, reset, failure and Save Copy; the source must remain unchanged.
- Test portrait/landscape, EXIF orientation, edge/corner crops, aspect ratios, 90/180/270 rotation, and preview/export alignment.
- Ensure decode/export run off the UI thread; fast slider changes cancel stale preview; no repeated full-resolution decode per interaction.
- Profile large/high-resolution images, multiple sessions, export peak memory, low-memory/process reclaim and thermals.
- Test JPEG artifacts/size, PNG alpha/lossless output and WebP interoperability/format consistency.
- Test cancellation, process death, insufficient storage, write/provider errors, filename collisions and API29 pending-to-published; no incomplete item appears complete.
- Inspect EXIF allowlist and verify GPS is not silently propagated.
- Verify airplane-mode edit/export, no unapproved permission, no AI API/network client/upload.
- Unsupported/corrupt/RAW/HDR or too-large inputs fail clearly without damaging source.

Set numeric latency, memory, quality and output-size budgets only after PH1-D02 and target-device measurements.

## 9. Official Android references checked 2026-12-26

1. [ImageDecoder API](https://developer.android.com/reference/android/graphics/ImageDecoder)
2. [Bitmap API](https://developer.android.com/reference/android/graphics/Bitmap)
3. [Matrix API](https://developer.android.com/reference/android/graphics/Matrix)
4. [ColorMatrixColorFilter API](https://developer.android.com/reference/android/graphics/ColorMatrixColorFilter)
5. [ColorMatrix API](https://developer.android.com/reference/android/graphics/ColorMatrix)
6. [Bitmap.CompressFormat API](https://developer.android.com/reference/android/graphics/Bitmap.CompressFormat)
7. [MediaStore.MediaColumns / IS_PENDING](https://developer.android.com/reference/android/provider/MediaStore.MediaColumns)
8. [AndroidX ExifInterface API](https://developer.android.com/reference/androidx/exifinterface/media/ExifInterface)
9. [Media access from shared storage](https://developer.android.com/training/data-storage/shared/media)
10. [Bitmap memory guidance](https://developer.android.com/topic/performance/memory/guide/bitmaps)

Research only. CAND-012 remains Pending; all build/runtime/editor tests remain NOT RUN.

## Google AI Studio Implementation Contract

> **Status:** Planning contract only — `CAND-012` remains **Pending** (distinct from `CAND-021` background removal and `CAND-022` model enhancement). Cross-references: [Acceptance Criteria](../ACCEPTANCE_CRITERIA.md), [AI Studio Blueprint](../AI_STUDIO_BLUEPRINT.md), [File Tree](../FILE_TREE.md).

### 1. Target Kotlin files (`com.leafgallery.app`)
- `ui/screens/PhotoEditorScreen.kt`
- `ui/components/StickyGlassTopBar.kt`, `ui/components/StickyActionBar.kt`, `ui/components/GlassBottomSheet.kt`, `ui/components/ConfirmActionSheet.kt`
- `domain/model/EditSession.kt`, `domain/model/MediaItem.kt`
- `domain/usecase/PhotoEditPipeline.kt`
- `data/media/MediaStoreDataSource.kt`, `data/media/MediaFileOperations.kt`, `data/media/MediaIdentityValidator.kt`
- `util/BlurCapability.kt`

### 2. Android platform APIs & API-level guards
- **Decode:** `android.graphics.ImageDecoder` (`Build.VERSION.SDK_INT >= Build.VERSION_CODES.P` / API 28, using `onHeaderDecoded` target sizing on a worker thread); bounded `BitmapFactory.Options.inSampleSize` fallback if `minSdk < 28`.
- **Transforms:** `android.graphics.Bitmap`, `Canvas`, `Matrix` (crop/90° rotate/straighten), `ColorMatrix` + `ColorMatrixColorFilter` (brightness/contrast/saturation/deterministic filters).
- **Compression formats:** `Bitmap.CompressFormat.JPEG`, `PNG`, and `WEBP_LOSSY` / `WEBP_LOSSLESS` (`Build.VERSION.SDK_INT >= Build.VERSION_CODES.R` / API 30+; legacy `WEBP` enum deprecated on API 30+).
- **Atomic Save Copy:** `MediaStore` insert with `IS_PENDING = 1` → encode → flush/close → verify → set `IS_PENDING = 0` (`Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q` / API 29+; compatible user-visible destination flow if `minSdk < 29`).
- Optional metadata: AndroidX `ExifInterface` **only** if Phase 3 approves the dependency and **never** pointed at the original source URI/file.

### 3. Runtime flow
**Happy path:**
1. Open source via current permission-checked `content://` URI; verify accessibility and read orientation/dimensions without mutating the source.
2. Decode a screen-sized preview bitmap on `Dispatchers.IO`; store edits only in an in-memory `EditSession` (crop rect, rotation, straighten, light/colour values, filter).
3. On slider/control updates, cancel obsolete preview jobs and re-render via `PhotoEditPipeline` with the exact same transform order used for export.
4. Support **Reset** and **Cancel** (discard `EditSession`, zero source mutation) plus before/after preview toggle.
5. On **Save Copy**, render final bitmap once at selected dimensions off the main thread, insert a new `MediaStore` row with `IS_PENDING = 1`, encode with explicit format/alpha handling (flatten transparency deliberately for JPEG; preserve for PNG), apply explicit EXIF allowlist (no silent GPS copy), close stream, verify output, and flip `IS_PENDING = 0`.
6. Re-query MediaStore and return the newly created URI.

**Failure / Permission-revoked / Offline path:**
1. On unsupported/corrupt/RAW/HDR/oversized input, fail clearly and leave the source unchanged in the gallery.
2. On source permission revocation, low storage, write error, cancel, or process death, preserve the source intact and delete only the incomplete owned `IS_PENDING` destination row when safe.
3. Run 100% offline with zero cloud enhancement, upload, or model download.

### 4. Feature-specific hard prohibitions
- Do NOT overwrite the original source image by default.
- Do NOT decode full-resolution bitmaps for interactive slider previews or retain unbounded full-resolution intermediates.
- Do NOT run decode, transform, or compression on the main thread.
- Do NOT silently copy EXIF GPS/location tags into exported copies.
- Do NOT blend `CAND-021` background removal or `CAND-022` model-based restoration/upscaling into `CAND-012` without separate approval.
- Do NOT add OpenCV, GPU filter SDKs, native/Rust/NDK code, ML runtimes, or `INTERNET` permission.
- Do NOT log filenames, URIs, GPS, or image bytes.

### 5. Sticky Liquid Glass UI touchpoints
- **`StickyGlassTopBar`**: calm translucent bar with **Cancel**, **Before/After** toggle, **Reset**, and high-contrast **Save Copy** action.
- **`StickyActionBar` / floating tool strip**: slim translucent capsule strip for tool tabs (Crop / Adjust / Filters) with generous spacing and crisp slider legibility.
- **`GlassBottomSheet`**: frosted export-options sheet (format/alpha disclosure) and **ConfirmActionSheet** for discarding unsaved edits.
- **Blur-free fallback**: via `BlurCapability`, use crisp translucent tint/gradient surfaces over the editor canvas.

### 6. Acceptance criteria cross-link
- [../ACCEPTANCE_CRITERIA.md](../ACCEPTANCE_CRITERIA.md): Section 1 (`FR-001`, `FR-002`, `FR-003`, `FR-009`, `FR-010`, `NFR-001`), Section 4 (`UI-001`), Section 9 (`CAND-012 — conventional offline photo editor (Pending)` table).
- **Execution status:** `NOT RUN` (no Android source/build exists yet).

