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
