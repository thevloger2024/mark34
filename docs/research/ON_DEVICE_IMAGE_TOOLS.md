# Leaf Gallery — On-Device Image Tools Research

**Project:** MARK 34 / Leaf Gallery  
**Date:** 2026-12-15  
**Status:** Research only. User requested built-in image enhancement and background removal, preferably offline. No model, runtime, download, or final quality tier is approved yet.

## 1. Non-negotiable product boundary

- All image processing must run on the phone. No image, video, thumbnail, prompt, metadata, or embedding may be sent to an AI provider for processing.
- No AI API, hosted inference, cloud vision, remote image-enhancement service, API key, or mandatory account.
- Image tools must be launched and controlled inside Leaf Gallery.
- Offline processing is preferred. If a model asset is downloaded once while online, it must be stored locally and the same feature must work offline afterward.
- Model downloads are not inference APIs, but any download path needs a documented host, integrity check, licence, user-visible size, explicit download action, storage management, and approval before implementation.
- Keep the normal gallery usable when a model is not installed, unavailable, or incompatible.

## 2. Background removal candidates

| Candidate | Approx. model size | Runtime / reported evidence | Trade-off | Status |
|---|---:|---|---|---|
| U²-Netp | 4.36 MiB (4,574,861 bytes) | ONNX model; Apache-2.0 model card. A third-party Android demo reports coarse edges and loss of thin structures. | Smallest candidate; quality may be weaker around hair, fur, wires and fine edges. Its actual Leaf Gallery Android-device performance is not verified. | Research candidate |
| ORMBG / ISNet converted to LiteRT | 176,240,148 bytes (~168 MiB) | LiteRT GPU recipe reports 361 ms end-to-end and 2,566 ms initial load on Pixel 8a, Android 16, LiteRT 2.2.0. Model and code reported Apache-2.0. | Larger model. That recipe explicitly says it is not verified on other devices, other Android versions, or other GPU families. Do not assume it works on the user's phone without testing. | Research candidate |

Model sizes are approximate file sizes, not APK size. A model stored in app assets increases package size; a separately downloaded model reduces the initial APK/AAB but consumes local storage and requires an online download before first offline use.

## 3. Image enhancement candidates

### 3.1 Basic non-ML editing
Brightness/exposure, contrast, highlights/shadows, saturation, warmth, crop, rotate, straighten and filters can be implemented with local image-processing code and Android bitmap/graphics APIs. These do not need AI APIs or model files. They must preserve the original until the user saves/exports an edit.

### 3.2 On-device low-light enhancement
CPGA-Net LiteRT is a candidate specifically for brightening low-light images:
- Reported model size: 0.1 MB (FP16).
- Reported Pixel 8a inference: about 2 ms for a 256×256 input using LiteRT GPU.
- Licence shown: MIT.
- It is a low-light enhancement model, not a general super-resolution, deblur, denoise or all-purpose photo-restoration model.
- The cited model card reports other runtime/device measurements, but the exact Leaf Gallery integration and the user's handset remain unverified.

### 3.3 Super-resolution / sharpening / denoise
These need separate model and image-quality research. Do not label a brightness-only model as a universal enhancer. Do not promise 2×/4× upscaling, face restoration, deblur or noise removal until a suitable model has been checked for licence, file size, RAM, latency, artifacts and target-device compatibility.

## 4. Runtime / packaging implications

- Android documents LiteRT as an on-device inference runtime supporting CPU/GPU execution. Google Play services can supply its runtime/accelerators; Android's current guide says this can save up to about 8 MB of bundled runtime/accelerator components.
- That runtime saving does not remove the model file itself. The model still consumes package or local storage.
- GPU/NPU support, memory pressure, thermal throttling and runtime availability differ by device. Provide a safe fallback or a clear "not supported on this device" state; never crash or silently claim that a failed GPU model ran.
- Benchmark on the actual target handset and at least one lower-capability device before choosing a default model.

## 5. Recommended staged investigation (not an implementation approval)

1. Implement/assess conventional local editing first: crop, rotate, brightness, contrast, colour and before/after preview.
2. Prototype the smallest legally compatible background-removal model; compare hair, fur, transparent objects, multiple subjects and complex backgrounds.
3. Compare a higher-quality model only if the small model quality is insufficient and the additional storage/RAM cost is approved.
4. Prototype low-light enhancement separately from general enhancement; investigate super-resolution, denoise and deblur as separate feature requirements.
5. Test airplane mode, first-time model absence, interrupted download, hash mismatch, low storage, low memory, cancellation, app backgrounding and repeated processing.
6. Record model checksum, exact licence, model version, runtime version, device, Android version, peak memory, warm/cold latency, thermal behaviour and output quality.
7. Preserve original media by default. Save a new copy unless the user explicitly chooses an overwrite flow with a recoverable undo path.

## 6. Online + offline interpretation

The user has confirmed that Leaf Gallery should support both connected and disconnected use. The core gallery and each approved local editing feature must continue to work offline. The exact online-only feature list remains open. A user-initiated model-pack download or non-AI online utility may be considered only as an explicit, documented feature. It must not introduce AI APIs, remote image processing, login, cloud backup, automatic uploads, analytics, ads or telemetry.

No INTERNET permission, model downloader, network client or online service is added during this requirements/research phase.

## 7. Device compatibility gate

The published ORMBG integration is verified on Pixel 8a only and explicitly lists other devices (including MediaTek devices) as unverified. CPGA-Net's published high-speed GPU result is also Pixel 8a-specific. These measurements are research signals, not evidence for POCO M6 5G compatibility. Run a real-device proof on the user's handset before committing to either model.

## 8. References

- LiteRT on Android: https://developer.android.com/ai/custom
- LiteRT overview and Android toolchain: https://developers.google.com/edge/litert/overview
- ORMBG LiteRT integration, model size, benchmark, licence and device limitations: https://github.com/john-rocky/LiteRT-Models/blob/main/ormbg/INTEGRATION.md *(note: differs from the repo path cited in Section 9.6, `john-rocky/LiteRT-Models-Pocket-TTS` — verify active upstream path before Phase 3 benchmarking)*
- U²-Netp ONNX model card and Apache-2.0 provenance: https://huggingface.co/nfa04/u2netp-onnx
- CPGA-Net low-light LiteRT model card, size and device evidence: https://huggingface.co/litert-community/CPGA-Net-LowLight-LiteRT
- Example Android U²-Netp demo and stated quality trade-off: https://github.com/ChiangyangNPU/MattingDemo-Android


## 9. Research refresh — 2026-12-26: model inventory and current Android runtime

This is a research refresh, not a model/runtime selection or implementation approval. CAND-021 and CAND-022 remain Requested/Pending. File sizes below refer to published model files, not installed app size or peak RAM. Published device timings are not transferable to another phone.

### 9.1 CAND-021 — background removal candidates

| Candidate | Published format / file size | Licence / published evidence | Assessment for Leaf Gallery |
|---|---:|---|---|
| U²-Netp (small) | ONNX; 4,574,861 bytes (4.36 MiB) | Apache-2.0; SHA-256 is published with the model card | Lowest storage candidate. This exact artifact is ONNX, not a ready-made LiteRT Android asset. Runtime conversion/integration, quality and target-device timing remain unverified. |
| U²-Net FP16 | LiteRT/TFLite; 88 MB | Apache-2.0; model card states full GPU-node coverage for its CompiledModel recipe | Android-oriented alternative, but substantially larger than U²-Netp. No benchmark for the recorded target handset is established here. |
| ORMBG / ISNet | LiteRT/TFLite; 176 MB | Apache-2.0. Published Pixel 8a / Android 16 result: ~246 ms model inference, ~361 ms end-to-end and ~2.566 s initial model load | Higher-quality candidate to compare, not a first-release default. The published recipe explicitly does not establish compatibility/performance on all GPU families or other phones. |
| RMBG 2.0 | Source-available weights | CC BY-NC 4.0 for the published weights; commercial use requires a separate agreement | Do not shortlist for a distributable product unless the applicable commercial licence is obtained and reviewed. |

The small U²-Netp and larger ORMBG options represent a storage/quality/performance trade-off, not a guaranteed ranking. An alpha matte still needs host-side resize, edge handling and compositing. Test fine hair/fur, thin wires, transparent objects, motion/blur, multiple subjects, dark-on-dark subjects, busy backgrounds and uneven lighting. Do not equate a segmentation mask with a finished, artifact-free cutout.

### 9.2 CAND-022 — enhancement is a family of separate tasks

| Task | Candidate | Published model file / result | Boundary |
|---|---|---|---|
| Low-light enhancement | CPGA-Net LiteRT | ~0.1 MB FP16; MIT; ~2 ms for 256×256 on Pixel 8a | Brightens low-light input; not a denoiser, deblurrer or super-resolution model. |
| Low-light enhancement alternative | Zero-DCE LiteRT | ~0.18 MB FP16; Apache-2.0 model card; GPU-compatible conversion is published | Candidate only; target-device latency and quality still need measurement. |
| Super-resolution | EDSR ×4 LiteRT | 7.7 MB; Apache-2.0; ~23 ms/frame reported on Pixel 8a | Upscaling only. Published timing is for a small fixed tile and does not describe whole-image export time or peak memory. |
| Super-resolution alternative | Real-ESRGAN General ×4v3 LiteRT | ~4.7 MB model; BSD-3-Clause | Separate upscaling candidate; confirm full licence notices and measure on the target handset before selection. |
| Denoising | NAFNet-SIDD width32 LiteRT | 62.5 MB FP16; ~46 ms for 256×256 reported on Pixel 8a | Task-specific denoising candidate. Confirm source/weight redistribution terms before any product use; no deblur or all-purpose restoration claim. |

No candidate above proves a universal “AI enhance” operation. Each operation needs its own user-visible name, expected input/output size, quality fixtures and acceptance threshold. Deblur remains unselected and requires its own model/licence/device research.

### 9.3 Current Android inference runtime research

- Current Google AI Edge guidance documents LiteRT CompiledModel for Android Kotlin, CPU/GPU execution and optional vendor-specific NPU runtimes. At the time checked, the guide shows LiteRT 2.5.0 artifacts and Google Play services LiteRT 17.0.0; these versions must be rechecked when implementation is approved.
- LiteRT in Google Play services may reduce bundled runtime size and receives runtime updates through Play services. That does not make inference remote: model execution remains on-device. It does create a Google Play services availability/update dependency, so test devices without compatible Play services and verify airplane-mode inference after runtime/model setup.
- The published GPU fallback path is model- and device-dependent. Do not assume every model supports CPU fallback; the ORMBG recipe is GPU-only. When the required accelerator is absent, fail safely and explain that the feature is unavailable rather than crashing or claiming success.
- NNAPI has been deprecated since Android 15; Google's October 2026 update says its removal starts in 2027. Do not choose NNAPI for a new implementation. Re-evaluate current LiteRT APIs at the time of Phase 3 architecture approval.
- No LiteRT/ONNX Runtime dependency, model, NPU driver, INTERNET permission, model downloader, background worker or model pack is approved or added by this research.

### 9.4 Target-device and delivery gate

The earlier project research names POCO M6 5G as a candidate test handset. MediaTek identifies the Dimensity 6100+ GPU as Mali-G57 MC2. That specification does not prove that a Pixel 8a GPU benchmark will transfer to the POCO. Before selecting a model, record the exact handset variant, physical RAM, Android build/API level, free storage and available accelerator from the actual device.

For each candidate, record the exact model revision, source and weight licence, redistribution requirements, file size, SHA-256, input/output tensor contract, preprocessing/postprocessing, warm and cold latency, peak RAM, GPU/CPU execution and fallback, thermal/battery behaviour, output quality and failure modes. Include a lower-capability device in the test matrix.

If owner-approved delivery later uses a model pack, require an explicit download action, visible size and destination, checksum verification before load, interruption/low-storage recovery, safe replacement and user-controlled deletion. The app must keep the normal gallery usable with no model installed. Once a model and compatible runtime are present locally, inference must pass in airplane mode. No automatic model download/update or media upload is implied.

### 9.5 Non-binding research conclusion

The lowest-risk progression to evaluate is: complete the CAND-012 conventional editor separately; compare U²-Netp against an Android-ready LiteRT segmentation build on the actual target; and evaluate one narrowly scoped low-light model before expanding to denoise/upscale. This is a test order only, not selection, scope approval, package-size approval or first-release prioritisation.

### 9.6 References checked 2026-12-26

- U²-Netp ONNX model card, Apache-2.0, file size and SHA-256: https://huggingface.co/nfa04/u2netp-onnx
- U²-Net FP16 LiteRT model card and file size: https://huggingface.co/litert-community/U-2-Net
- ORMBG LiteRT model card, Apache-2.0 and 176 MB file: https://huggingface.co/litert-community/ormbg-LiteRT
- ORMBG Android integration and Pixel 8a measurements: https://github.com/john-rocky/LiteRT-Models-Pocket-TTS/blob/main/ormbg/INTEGRATION.md *(note: differs from the repo path cited in Section 8, `john-rocky/LiteRT-Models` — verify active upstream path before Phase 3 benchmarking)*
- BRIA RMBG 2.0 published non-commercial licence: https://huggingface.co/briaai/RMBG-2.0
- CPGA-Net LiteRT model card and Pixel 8a results: https://huggingface.co/litert-community/CPGA-Net-LowLight-LiteRT
- Zero-DCE LiteRT model card: https://huggingface.co/mlboydaisuke/zero-dce-litert
- EDSR ×4 LiteRT model card: https://huggingface.co/litert-community/EDSR-x4-LiteRT
- Real-ESRGAN ×4v3 LiteRT model card: https://huggingface.co/litert-community/real-esrgan-x4v3-litert
- NAFNet-SIDD LiteRT model card: https://huggingface.co/litert-community/NAFNet-SIDD-width32-LiteRT
- LiteRT Android getting started: https://developers.google.com/edge/litert/overview
- LiteRT in Google Play services update (2026-10-28): https://developers.googleblog.com/en/smaller-apps-and-faster-gpu-inference-with-litert-in-google-play-services/
- Android NNAPI migration/deprecation guidance: https://developer.android.com/ndk/guides/neuralnetworks/migration-guide
- MediaTek Dimensity 6100+ specifications: https://www.mediatek.com/products/smartphones/mediatek-dimensity-6100plus

## Google AI Studio Implementation Contract

> **Status:** Planning contract only — `CAND-021` (background removal) and `CAND-022` (model-assisted enhancement) remain **Requested/Pending**. No model, runtime, download flow, or `INTERNET` permission is approved yet. Cross-references: [Acceptance Criteria](../ACCEPTANCE_CRITERIA.md), [AI Studio Blueprint](../AI_STUDIO_BLUEPRINT.md), [File Tree](../FILE_TREE.md).

### 1. Target Kotlin files (`com.leafgallery.app`)
- `ui/screens/PhotoEditorScreen.kt` *(conventional `CAND-012` entry; separate model-tool panels/screens require Phase 3 approval before adding to canonical tree)*
- `ui/components/StickyGlassTopBar.kt`, `ui/components/StickyActionBar.kt`, `ui/components/GlassBottomSheet.kt`, `ui/components/ConfirmActionSheet.kt`, `ui/components/EmptyStateView.kt`
- `data/media/MediaStoreDataSource.kt`, `data/media/MediaFileOperations.kt`, `data/media/MediaIdentityValidator.kt`
- `domain/model/EditSession.kt`, `domain/model/MediaItem.kt`
- `domain/usecase/PhotoEditPipeline.kt` *(manual transforms only — keep model inference strictly separate once approved)*
- `util/HashUtils.kt`, `util/FileSizeFormatter.kt`, `util/BlurCapability.kt`

### 2. Android platform APIs & API-level guards
- **On-device runtime (unapproved candidate):** LiteRT `CompiledModel` (standalone or Play-services-delivered; recheck current stable version at Phase 3 approval). Do **NOT** use Android NNAPI (deprecated since Android 15; removal starting 2027).
- **Accelerator & fallback guard:** GPU/NPU/CPU support is model- and device-dependent (e.g., ORMBG recipe is GPU-only; Pixel 8a benchmarks do NOT verify MediaTek Mali-G57 MC2 / POCO M6 5G). Probe capability safely; never assume CPU fallback exists.
- **Image decode/export:** `ImageDecoder` (API 28+; downsampled fallback if `minSdk < 28`), `MediaStore` `IS_PENDING = 1` → write/verify → `IS_PENDING = 0` (API 29+).
- **Alpha output:** PNG preserves alpha where promised; JPEG/opaque export must flatten onto an explicit user-chosen background.
- **Integrity (if optional model packs are ever approved):** `HashUtils` (`SHA-256`) verification against pinned checksum before loading any model file.

### 3. Runtime flow
**Happy path (only after a model/runtime is approved and locally present):**
1. User selects a specific, honestly named tool (e.g. **Background removal** or task-specific **Low-light enhancement** / **Denoise** / **Upscale** — never a vague "universal AI restore").
2. Verify local model file existence, pinned `SHA-256` checksum, and accelerator availability before opening tensor buffers.
3. Decode bounded working input off the main thread (`Dispatchers.Default`/`IO`), run local inference with active progress and **Cancel** button, composite alpha/output off the main thread.
4. Show before/after comparison; export strictly as a **new copy** (`IS_PENDING = 1` → flush/verify → `IS_PENDING = 0`) leaving source bytes/metadata intact.

**Failure / Permission-revoked / Offline path:**
1. When no model is installed, runtime is unavailable, or Play services lacks LiteRT, keep the core gallery and manual `CAND-012` editor completely usable and display a clear unavailable state (no crash, no silent remote fallback).
2. On interrupted/corrupted model file, checksum mismatch, or low storage, reject the file, clean up partial data, and explain safe retry/removal.
3. On accelerator failure, OOM, thermal pressure, cancel, or permission revocation, abort cleanly and leave the original photo untouched.
4. Once model + runtime are present locally, execute 100% offline in airplane mode with zero outbound traffic.

### 4. Feature-specific hard prohibitions
- Do NOT call ANY hosted AI API, cloud vision service, or remote inference endpoint (zero API keys, zero media/thumbnail/metadata uploads).
- Do NOT add `INTERNET` permission, model downloaders, or background download workers without explicit owner approval of host, size, licence, checksum, and storage-management UX.
- Do NOT bundle/select `RMBG 2.0` (`CC BY-NC 4.0`) for commercial/distributable use without a separate licence agreement.
- Do NOT use deprecated Android NNAPI for a new implementation.
- Do NOT present a low-light-only model (e.g., CPGA-Net) as general denoise/deblur/super-resolution.
- Do NOT overwrite the original photo or silently claim success when inference/GPU init fails.
- Do NOT add LiteRT, ONNX Runtime, OpenCV, or native/NDK libraries before Phase 3 approval and target-handset benchmarks.

### 5. Sticky Liquid Glass UI touchpoints
- **`StickyGlassTopBar`**: calm translucent bar with **Cancel**, exact task name, **Before/After** toggle, and high-contrast **Save Copy** action.
- **`GlassBottomSheet`**: frosted export options (PNG alpha vs opaque background choice) or future model-pack size/licence/checksum/delete sheet (only if delivery is approved).
- **`EmptyStateView`**: calm frosted card when a model is absent or unsupported on the device, keeping navigation effortless back to gallery/manual editing.
- **Blur-free fallback**: via `BlurCapability`, use crisp translucent tint/gradient chrome so GPU headroom stays available for image work.

### 6. Acceptance criteria cross-link
- [../ACCEPTANCE_CRITERIA.md](../ACCEPTANCE_CRITERIA.md): Section 1 (`FR-003`, `FR-006`, `FR-007`, `FR-008`, `FR-009`, `FR-010`, `NFR-001`), Section 2 (Provider-neutral AI API ban), Section 3 (Network gate), Section 4 (`UI-001`), Section 9 (`CAND-021 — background removal`, `CAND-022 — model-assisted enhancement`, `Optional model-pack delivery gate`).
- **Execution status:** `NOT RUN` (no model/runtime approved and no Android source/build exists yet).
