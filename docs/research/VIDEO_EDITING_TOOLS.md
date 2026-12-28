# Leaf Gallery — Built-in Offline Video Tools Research

**Project:** MARK 34 / Leaf Gallery  
**Date:** 2026-12-15  
**Status:** Preliminary research. Video editing is an existing Pending backlog candidate (CAND-013); this document does not approve it for implementation.

## 1. Product boundary

- Video preview and editing should operate from local phone media.
- Approved video tools must work offline and inside Leaf Gallery.
- No AI API, hosted video processing, remote transcoding, media upload, backend, account or API key.
- Keep the original video unchanged by default. Save edits as a new output unless a separately approved, recoverable overwrite flow exists.
- No INTERNET permission or network client is added for local editing.

## 2. Android implementation candidate: Jetpack Media3 Transformer

Android's current Media3 Transformer documentation describes a local Android editing/export pipeline. The official editing guide lists trimming, scaling, rotating, overlays/filters, special HDR/slow-motion handling and export. It also documents Transformer, EditedMediaItem, Composition, CompositionPlayer and Effects.

### Operations documented by Android

| Operation | Documented capability | Leaf Gallery assessment |
|---|---|---|
| Trim start/end | Clip to start/end timestamps | Strong basic-editor candidate |
| Crop | Crop effect | Candidate; test aspect-ratio and orientation handling |
| Rotate | ScaleAndRotateTransformation | Candidate |
| Resize | Scale/Presentation effects | Candidate for resolution options and export-size reduction |
| Text/image overlays | OverlayEffect supports text or image overlays | Candidate for watermark/title/text captions; timed captions need UI/timing design |
| Filters/custom effects | Built-in effects and custom OpenGL shader effects | Candidate; exact filter set remains to be designed |
| Remove audio | EditedMediaItem can remove audio | Candidate |
| Audio processing | AudioProcessor chain can modify PCM audio | Candidate; exact controls and mix sources need testing |
| Format conversion | Configurable output video/audio MIME types, e.g. H.264/AAC or H.265/AAC | Candidate; output codec compatibility varies by device |
| Export | Transformer writes an output asset; can report progress and cancellation | Candidate; test permissions, storage, cancel/error/retry |
| Speed-change export | Guide mentions slow-motion media handling, but this research did not establish the exact user-facing speed-adjustment/export workflow. | Pending additional validation |
| Split, multi-clip join, music replacement/mixing | Composition/multi-asset APIs exist, but exact UI/format/track behaviour is not validated in this research. | Separate investigation required |

## 3. Codec, compatibility and quality risks

- Device encoders/decoders, source codec, profile, resolution, frame rate and HDR support can affect export success.
- Android's guide documents HDR-preserving export only on Android 12+ devices with the required encoder capability; unsupported paths may need tone mapping or may fail.
- If input format already matches configured output, Transformer may transmux/copy compressed samples without re-encoding, avoiding re-encode cost and quality loss.
- A real transcode can consume significant CPU/GPU, battery and time; it can also produce a larger or lower-quality file if bitrate/resolution settings are poor.
- Trim optimizations have limitations and compatibility requirements. Android warns that MP4 edit-list trimming can create a privacy issue: some players may ignore the edit list and reveal content the user thought had been trimmed away. Do not use edit-list-only trim as the default safe deletion/export behaviour unless output is independently verified or fully re-encoded.
- Transformer API documentation states a default output can contain at most one video track and one audio track; unsupported extra track types are ignored. Multi-track/multi-audio promises need a custom pipeline and tests.

## 4. Dependencies and app size

The official guide currently shows Media3 Transformer, Effect and Common modules, version 1.11.1 in its sample. This is a version reference, not a decision to add these dependencies.

Before adoption:
1. Inspect latest stable release and compatibility with the generated Android Gradle Plugin/Kotlin setup.
2. Review direct and transitive dependency graph and licences.
3. Measure debug/release APK/AAB impact with APK Analyzer.
4. Check whether player modules are already included; avoid duplicate Media3 versions.
5. Verify manifest permissions and ensure no network permission/client or hosted dependency is introduced.
6. Test low-storage, low-memory and background/foreground behaviour.

No reliable package-size number has been established in this research; it must be measured in the actual Leaf Gallery build.

## 5. Offline and safety test plan

- Import/read local video via the approved MediaStore/ContentResolver permission model.
- Launch editor and complete every approved edit in airplane mode.
- Test MP4 and common phone-recorded formats, portrait/landscape, rotation metadata, large files, high-resolution files and variable frame rate.
- Check preview against final exported output.
- Test cancellation, progress, app backgrounding, process interruption, insufficient storage and export failure.
- Confirm output is playable in Android Gallery and other common players.
- Verify the original file's checksum/bytes remain unchanged.
- Verify output metadata and playback boundaries do not expose trimmed-away portions.
- Confirm no network traffic and no image/video/media upload.
- Benchmark export time, peak memory, temperature, battery and output file size on the target phone and at least one other Android device.

## 6. Scope still open

CAND-013 remains Pending. The user has not yet approved a video editor feature set. Candidate controls to discuss include basic trim, crop, rotate, resize, overlays/text, filters, mute/remove audio, audio controls, format conversion/export, video speed, multi-clip join and music replacement. Each requires exact behaviour, device compatibility, export policy and acceptance criterion before implementation.

## 7. References

- Android: Create a basic video editing app using Media3 Transformer: https://developer.android.com/media/implement/editing-app
- Android: Media3 Transformer transformations: https://developer.android.com/media/media3/transformer/transformations
- Android: Media3 Transformer getting started: https://developer.android.com/media/media3/transformer/getting-started
- Android API reference: Transformer: https://developer.android.com/reference/androidx/media3/transformer/Transformer

## Google AI Studio Implementation Contract

> **Status:** Planning contract only — `CAND-013` remains **Pending** (no video editor library or scope is approved yet). Cross-references: [Acceptance Criteria](../ACCEPTANCE_CRITERIA.md), [AI Studio Blueprint](../AI_STUDIO_BLUEPRINT.md), [File Tree](../FILE_TREE.md).

### 1. Target Kotlin files (`com.leafgallery.app`)
- `ui/screens/VideoPlayerScreen.kt` *(entry point / preview; separate editor screen requires `CAND-013` approval before adding to canonical tree)*
- `ui/components/StickyGlassTopBar.kt`, `ui/components/StickyActionBar.kt`, `ui/components/GlassBottomSheet.kt`, `ui/components/ConfirmActionSheet.kt`
- `data/media/MediaStoreDataSource.kt`, `data/media/MediaFileOperations.kt`, `data/media/MediaIdentityValidator.kt`
- `domain/model/MediaItem.kt`
- `util/DateFormatter.kt`, `util/FileSizeFormatter.kt`, `util/BlurCapability.kt`

### 2. Android platform APIs & API-level guards
- Candidate pipeline: AndroidX **Media3 Transformer** (`Transformer`, `EditedMediaItem`, `Effects`, `ScaleAndRotateTransformation`, `Crop`, `OverlayEffect`, `AudioProcessor`) — **unapproved until Phase 3** dependency/size/licence/AGP check (avoid duplicate Media3 versions if ExoPlayer is adopted for `CAND-011`).
- Platform alternative: `MediaCodec` + `MediaMuxer` (low-level, higher complexity).
- **HDR guard:** HDR-preserving export documented only on Android 12+ (`Build.VERSION.SDK_INT >= Build.VERSION_CODES.S`) with capable encoder; handle tone-mapping or unsupported-format error gracefully.
- **Atomic Save Copy:** `MediaStore` `IS_PENDING = 1` → export → verify → `IS_PENDING = 0` (`Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q` / API 29+; compatible user-visible destination flow if `minSdk < 29`).
- Note: Trim optimizations via MP4 edit-list can expose trimmed-away frames in players that ignore edit lists — verify actual output or force full re-encode when privacy-safe trim is required.

### 3. Runtime flow
**Happy path:**
1. Open local video via current permission-checked `content://` URI; validate codec/dimensions/duration and confirm source accessibility.
2. Preview edits locally without mutating source bytes; keep an explicit in-memory edit spec (trim bounds, crop/rotate, resize, audio removal, approved overlays/filters).
3. On **Export Copy**, insert a new `MediaStore` video row with `IS_PENDING = 1` (API 29+), start local export off the main thread with progress callback and active **Cancel** control.
4. Close/flush output, verify playable metadata/duration/trim boundaries (confirm original source checksum unchanged), and flip `IS_PENDING = 0`.
5. Re-query MediaStore and return the new exported URI.

**Failure / Permission-revoked / Offline path:**
1. On unsupported codec/HDR/multi-track input, fail clearly and explain the unsupported format without crashing or damaging the source.
2. On cancel, low storage, thermal/memory pressure, permission revocation, or process death, abort export cleanly, delete only the incomplete owned `IS_PENDING` destination when safe, and leave the original untouched.
3. Run 100% offline with zero remote transcoding or uploads.

### 4. Feature-specific hard prohibitions
- Do NOT overwrite the original source video by default.
- Do NOT rely on MP4 edit-list-only trimming as secure removal of excluded frames without independent verification.
- Do NOT promise speed-change export, split/multi-clip join, or multi-track music mixing until separately validated.
- Do NOT add Media3 Transformer / Effect / Common dependencies in Phase 1 or duplicate mismatched Media3 versions.
- Do NOT add `INTERNET` permission, cloud transcoding, or AI video APIs.
- Do NOT log filenames, URIs, paths, or private media metadata.

### 5. Sticky Liquid Glass UI touchpoints
- **`StickyGlassTopBar`**: calm translucent bar with **Cancel**, clip duration readout, and high-contrast **Export Copy** action.
- **`StickyActionBar` / floating trim bar**: slim translucent capsule strip for tool controls and accessible trim/progress readout with explicit **Cancel Export** button.
- **`GlassBottomSheet`**: frosted export settings sheet (codec/resolution disclosure and estimated size notice).
- **Blur-free fallback**: via `BlurCapability`, use crisp translucent tint/gradient scrims over the video preview surface.

### 6. Acceptance criteria cross-link
- [../ACCEPTANCE_CRITERIA.md](../ACCEPTANCE_CRITERIA.md): Section 1 (`FR-001`, `FR-002`, `FR-003`, `FR-009`, `FR-010`, `NFR-001`), Section 4 (`UI-001`), Section 8 (`CAND-013`).
- **Execution status:** `NOT RUN` (no Android source/build exists yet).

