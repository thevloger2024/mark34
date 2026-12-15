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
- ORMBG LiteRT integration, model size, benchmark, licence and device limitations: https://github.com/john-rocky/LiteRT-Models/blob/main/ormbg/INTEGRATION.md
- U²-Netp ONNX model card and Apache-2.0 provenance: https://huggingface.co/nfa04/u2netp-onnx
- CPGA-Net low-light LiteRT model card, size and device evidence: https://huggingface.co/litert-community/CPGA-Net-LowLight-LiteRT
- Example Android U²-Netp demo and stated quality trade-off: https://github.com/ChiangyangNPU/MattingDemo-Android
