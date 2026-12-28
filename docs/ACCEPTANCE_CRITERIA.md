# Leaf Gallery — Acceptance Criteria & Verification Matrix

**Status:** Planning draft. All app/runtime checks are **NOT RUN** because no Android application source/build has been created.

## 1. Confirmed requirement verification

| ID | Acceptance criteria | Verification method | Status |
|---|---|---|---|
| FR-001 Permission | A clean install requests the correct OS-version media access; full, selected/partial and denied states do not crash. Access changes in Settings are rechecked on resume. | Fresh install; allow, select, deny, revoke, resume; manifest and permission-flow review. | NOT RUN |
| FR-002 Local media display | Only photos/videos currently accessible to the app appear. Empty, partial, deleted/moved and unsupported media states are handled. | Seed test media; compare against permitted MediaStore results; test empty and changed files. | NOT RUN |
| FR-003 Local operation | Approved core gallery flows work with Wi-Fi/mobile data disabled and have no server dependency. | Cold launch and browse in airplane mode/network-disabled state; inspect runtime traffic. | NOT RUN |
| FR-004 No account | Clean install reaches approved gallery functionality without login, signup, OAuth or account creation. No auth backend/SDK. | Fresh-install walkthrough; dependency/config review. | NOT RUN |
| FR-005 No backup/upload | No automatic upload, media sync or cloud backup. Photos, videos, thumbnails and metadata are not sent to a server. | Source/dependency/config review; runtime network inspection; Android backup configuration review. | NOT RUN |
| FR-006 No keys | No AI API key, token, client secret or service credential in source, Gradle, assets, logs or APK/AAB. | Secret scan and APK/AAB string/config inspection; never reveal secret values. | NOT RUN |
| FR-007 No AI API from any provider | No client/call path to Gemini, OpenAI, Claude, Groq, OpenRouter, Hugging Face Inference or any hosted AI provider. No remote inference, embeddings, cloud vision or generative endpoint. | Source/dependency/SBOM scan, merged manifest, APK strings and runtime traffic inspection. | NOT RUN |
| FR-008 No remote AI/media transfer | No photos, videos, thumbnails, metadata, embeddings or prompts leave device for remote processing. | Network path review and runtime traffic capture; manifest and dependency review. | NOT RUN |
| FR-009 Built-in/offline features | Every approved feature operates from inside Leaf Gallery without API key, hosted service, account, subscription or required companion app. | Feature-by-feature test with network disabled using its own acceptance criteria. | NOT RUN |
| FR-010 Online + offline modes | Core gallery and all approved local tools work with Wi-Fi/mobile data disabled. When connected, only explicitly approved non-AI online functions run; no remote AI, media/metadata upload, cloud backup or tracking occurs. | Cold-launch and exercise core flows offline; repeat online; inspect merged manifest, dependency graph and runtime traffic against an explicit allowlist. | NOT RUN |
| NFR-001 Minimum practical size | Dependencies/assets/models are justified; release shrinking is configured for actual AGP; real APK/AAB/installed sizes are recorded. | Dependency report, APK Analyzer and optimized release build. | NOT RUN |

## 2. Provider-neutral AI API ban audit

All hosted/remote AI APIs are prohibited, including Gemini, OpenAI, Anthropic Claude, Groq, OpenRouter, Hugging Face Inference and any other provider. Firebase AI Logic is also prohibited because it performs remote model calls. A provider not named here is still prohibited if it exposes a hosted AI API.

## 3. Network gate

Dual online/offline operation is now a confirmed product direction, but exact online-only features remain open. Do not add INTERNET permission or a network client until a specific non-AI online feature or user-initiated model-pack delivery is documented and approved. No AI endpoint, remote inference, image/video/thumbnail/metadata upload, cloud backup, login, analytics, ads or telemetry is allowed. Static code search alone is insufficient: inspect merged manifest, dependency graph, binary and runtime network traffic.

## 4. Sticky Liquid Glass UI verification (UI-001; design direction confirmed)

- Verify iPhone-inspired calm, simple-yet-refined translucent glass surfaces, layered depth, restrained blur and fine edge highlights across approved screens — without noisy, neon or cluttered modern styling.
- **Sticky top bar collapse:** Verify sticky translucent top bar collapses/transitions cleanly during scroll without hiding content, jumping layout or clipping titles/actions.
- **Floating bottom pill clearance:** Verify floating bottom navigation pill keeps safe media clearance (appropriate bottom padding/inset) so the last row of photos/videos and controls remain reachable and unobscured.
- **Sticky date headers:** Verify date headers pin smoothly over scrolling media with readable contrast and clean handoff between sections, without flicker or overlap.
- **Smooth restrained motion:** Verify transitions use calm 180–280ms motion curves and honor system reduced-motion settings without bounce clutter or jank.
- **No per-tile scrolling blur:** Verify blur is applied only to bounded sticky chrome/sheets and never per grid tile during scroll.
- **Blur-free fallback:** Verify a crisp translucent tint/gradient fallback when blur is unsupported, disabled or too costly; the UI must remain visually coherent and readable without blur.
- **High-contrast destructive controls:** Verify Delete, Permanent Delete, Remove and Reset actions preserve high-contrast legibility and distinct accessible labelling over light/dark media and glass surfaces.
- Measure scrolling/frame pacing, memory, battery and thermal impact on the target handset and a lower-capability device.
- Verify contrast over light/dark photos, text scaling, touch targets, focus/pressed/selected/error states and reduced-motion/reduced-effects behaviour.
- Confirm no control depends only on blur, glow or colour to communicate its state.
- Cross-references (documentation/non-approval): [AI Studio Blueprint](AI_STUDIO_BLUEPRINT.md), [Commands and Rules](../prompts/10_COMMANDS_AND_RULES.md).
- Status: NOT RUN until Phase 2 design review and real-device tests.

## 5. Private Vault candidate verification (CAND-007; Pending)

CAND-006 Hidden Album is visibility-only and must never be labelled encryption or secure storage. CAND-007 requires separate encrypted app-private storage and an authentication threat model.

| Candidate check | Required observable behaviour | Verification method | Status |
|---|---|---|---|
| Authenticated encryption | Media bytes, filenames, source paths/URIs, dates, metadata manifest, thumbnails and previews are encrypted/authenticated; tampering fails closed. | Inspect storage bytes and format; corrupt/truncate/modify ciphertext and AAD; verify no plaintext is rendered. | NOT RUN |
| Key protection | Keys are generated/protected in Android Keystore, not hard-coded or saved as plaintext files/preferences; actual security level is identified. | Inspect key generation and KeyInfo; test software/TEE/StrongBox capability and invalid key handling. | NOT RUN |
| Authentication gate | No vault content is opened before the selected system authentication policy succeeds; no custom PIN or biometric template is stored. | Test BiometricManager availability, strong biometric, device credential, no hardware/enrollment, cancel, failure and lockout. | NOT RUN |
| API compatibility | Allowed authenticator combinations and Keystore auth settings work on all supported Android versions; API 28/29 restrictions are handled. | Device/emulator matrix across API 28/29 and API 30+; test device-credential-only and combined policies. | NOT RUN |
| Key invalidation | Biometric enrollment/lock-screen reset/Keystore invalidation never results in silent key regeneration or a false empty vault. | Enroll/remove biometrics, change/disable secure lock screen, force key invalidation; verify ciphertext preserved and recovery instructions displayed. | NOT RUN |
| Large-file streaming | Large photos/videos encrypt/decrypt with bounded memory, correct authentication and working seek/random access where supported. | Test long videos and files larger than available RAM; corrupt/reorder/truncate segments; profile memory and playback. | NOT RUN |
| Plaintext leakage | No plaintext media or sensitive metadata remains in normal cache, shared storage, temp files, logs, notifications, app-switcher previews or telemetry. | Inspect app-private/shared/cache directories, logs, Recents, manifest and runtime traffic after viewing and process kill. | NOT RUN |
| Atomic import / integrity | Import publishes a vault item only after complete encryption, authentication/read-back and metadata commit; interruptions leave no visible partial item. | Kill app, revoke permission, fill storage, change source and inject I/O/tag/manifest errors at every stage. | NOT RUN |
| Original preservation | Original remains unchanged by default. Optional removal requires separate user confirmation after complete vault verification. | Compare source bytes/metadata before/after import; test cancellation/failure and any approved removal consent flow. | NOT RUN |
| Backup and device transfer | Vault data, keyset and metadata are excluded from cloud backup and D2D transfer unless an explicit recovery export is selected. | Inspect manifest/data-extraction rules for target SDK and legacy devices; run backup/restore and OEM device-transfer tests. | NOT RUN |
| Recovery and uninstall | Loss of device key, uninstall/data clear or migration is disclosed; optional passphrase-encrypted export restores on another device; wrong/lost passphrase never bypasses encryption. | Restore export on a second device; test wrong/lost passphrase, corrupt/partial export, reinstall and absent-key states. | NOT RUN |
| Session and screenshot privacy | App relocks under approved timeout/background rules; vault snapshots/screenshots are protected where FLAG_SECURE is enabled. | Background/foreground, process death, screen lock, recents preview and screenshot/screen-share checks. | NOT RUN |
| Offline / no service | Vault import, unlock, view, lock and restore from local export work offline with no Internet/AI/API/telemetry path. | Airplane-mode tests; inspect merged manifest, dependency graph, strings and runtime traffic. | NOT RUN |

All tests are planned, not completed. Exact threat model, hardware fallback, minimum Android version, auth timeout, streaming crypto choice, recovery export, original-removal policy and screenshot preference remain open in [Private Vault research](research/PRIVATE_VAULT_SECURITY.md). Status: NOT RUN.
## 6. Recently Deleted candidate verification (CAND-008; Pending)

- On Android 11+, verify trash uses the MediaStore user confirmation request; cancellation/denial leaves the item in its prior state.
- Verify the ordinary gallery query excludes trashed media and Recently Deleted uses the correct MATCH_ONLY query and only the intended items.
- Verify Restore reverses the trash state and the item returns to the expected folder/location where supported.
- Read actual DATE_EXPIRES per item and display it honestly; never hard-code an exact 30-day guarantee. Test missing/expired/unavailable items.
- Verify permanent deletion is clearly separate from trash/restore, requires an in-app irreversible-action confirmation, and then uses the Android system delete confirmation for shared media.
- Verify Empty Bin is a distinct user-confirmed action, never an automatic low-storage operation.
- On pre-API 30 fallback, verify the app-private copy is completely written and checksum/read-back validated before any original deletion request. On failure, low storage or declined permission, preserve the original.
- Test duplicate filenames, source moved externally, storage removal, permissions revoked, process death, restore conflict and app uninstall/data-loss disclosure.
- Confirm all flows work offline with zero media upload.
- Status: NOT RUN; exact retention policy, Android support range and fallback approval remain open.

## 7. Permission scenario matrix

The runtime status of every check in this section is **NOT RUN** until an Android application source/build and approved support range exist.

| Scenario | Expected result |
|---|---|
| Fresh install | No assumed access; explain the purpose and request access only when the user enters the relevant gallery feature. |
| API 32 and lower (only if in minSdk range) | Use the legacy media-read permission path appropriate to the actual OS; do not assume scoped-storage behaviour is identical on all API levels. |
| Android 13 / API 33 | Images and videos are separate permission scopes. Images-only access must not expose videos, and video-only access must not expose images. |
| Android 14–15 / API 34–35 full access | The full accessible MediaStore library appears for the granted media types. |
| Android 14–15 / API 34–35 selected access | Only currently selected items appear; the UI must state that the visible set may be incomplete and offer a user-initiated reselection action. |
| Android 16 / API 36, target API 36+ | App-owned media may be preselected in the system selected-media dialog. If the user deselects an app-owned item, the app must treat access as revoked and remove stale content/counts/thumbnails. |
| Denied / revoked | No inaccessible media or cached preview is exposed; no crash; a clear explanation and user-controlled settings/retry path are shown. |
| Access changed in Settings | Re-check state on resume and refresh the result set before showing cached media. |
| Selected URI becomes unavailable | Handle open/query failure; remove or clearly mark unavailable content without leaking stale thumbnails. |
| Empty device library vs partial subset | Do not report “no photos on device” when the app only sees a selected subset or has no access. |
| Photo Picker-only flow | Selected URIs work for the chosen task without requesting broad library permissions. |
| Network disabled | Permission explanation, picker launch and local browsing remain usable without network access. |
| Manifest boundary | No `MANAGE_EXTERNAL_STORAGE`; no unapproved `ACCESS_MEDIA_LOCATION`; no `INTERNET` permission/network client by default. |

### 7.1 Product access-model decision support — PH1-D01 (still open)

| Choice | Expected product capability | Trade-off |
|---|---|---|
| Full gallery via MediaStore | Timeline/albums/search can query all media the user currently permits, subject to full/partial permissions | Broad image/video read permissions may need a Google Play declaration explaining why Photo Picker is insufficient. |
| Photo Picker only | User selects individual/multiple items for a specific task | Does not provide a persistent full-device-gallery inventory; album/timeline/full-library promises must be narrowed. |
| Hybrid | Full gallery plus user-initiated picker flows | Picker does not remove the broad permission need for the full-library part. |

No model is approved here. PH1-D01 (full gallery vs selected-only) and PH1-D12 (distribution) remain owner decisions.

### 7.2 Android API and release-policy checks

- Test Android 13 / API 33 granular image/video grants when that API is inside the final support range.
- Test Android 14 / API 34 and Android 15 / API 35 full, partial, selected, reselection, denial, Settings revocation and app-resume refresh.
- Test Android 16 / API 36 with target API 36+ for app-owned media deselection and subsequent access revocation.
- Keep `minSdk`, `targetSdk` and `compileSdk` separate. The minimum supported Android version remains PH1-D02; the target SDK does not define the minimum installable Android version.
- Google Play policy checked on 2026-12-26 requires new apps and app updates to target Android 16 / API 36 or higher from 2026-08-31. This is conditional on Play submission and must be rechecked before release; it does not approve a minSdk or media permission choice.
- These are planned checks and policy notes only. Build, emulator/device permission tests and Play declaration review remain **NOT RUN**.

## 8. Video editor candidate verification (CAND-013; Pending)

For any approved local video editor, run every edit/export with network disabled. Compare editor preview with the exported file. Test trim boundaries, crop/rotation metadata, resize/resolution, text/image overlays, filters, audio removal/processing, format conversion, progress, cancellation, failures, low storage, low memory, process interruption, battery/thermal load and codec/HDR support. Verify output on more than one player and confirm the original source file remains unchanged.

Do not rely on MP4 edit-list trimming as secure deletion of excluded frames: test whether other players honour the edit list or expose pre-roll content. Speed-change export, split/join and multi-track music mix are NOT assumed supported until validated. All checks remain NOT RUN until a specific editor scope is approved and implementation exists.

## 9. Requested image-tool verification (not yet approved for implementation)

For the conventional manual editor, see the separate CAND-012 acceptance matrix above and [Photo Editing Pipeline research](research/PHOTO_EDITING_PIPELINE.md). Keep these local Bitmap/Canvas-style controls distinct from model inference.

For background removal, test small and high-quality model candidates on the target handset; inspect hair/fur/fine edges, transparent subjects, multiple objects, complex backgrounds, latency, cold load, peak RAM, GPU fallback, cancellation, thermal behaviour and saved alpha output. Verify processing in airplane mode after any approved model asset is present locally.

For CAND-022 model-based image enhancement, separate low-light, denoise, deblur and super-resolution tasks. Use before/after quality fixtures, prevent accidental original overwrite, measure output resolution/artifacts, memory, latency and battery. A low-light-only model must not be presented as general photo restoration.

For any optional model download, verify explicit user action, exact file size, checksum, licence, interrupted-download recovery, low-storage handling and offline use after download. These checks are NOT RUN until an exact feature/model is approved and implemented.

### CAND-021 — background removal (Requested/Pending)

| Candidate check | Required observable behaviour | Verification method | Status |
|---|---|---|---|
| Model provenance | Exact model revision, weight/source licence, attribution and redistribution rights are known before packaging or download. | Inspect pinned model card, upstream licence text, file SHA-256 and dependency notices. | NOT RUN |
| Device baseline | Performance claims identify exact handset, RAM, Android build/API and accelerator; Pixel-only results are not reused as target-device evidence. | Record device/build/available RAM/GPU and benchmark the same model revision on the physical target. | NOT RUN |
| Subject and edge quality | Hair, fur, thin wires, transparent subjects, multiple subjects, low-contrast subjects, motion blur and busy backgrounds produce acceptable masks without severe halos or missing regions. | Labelled varied-image set; inspect alpha overlays at 100% and against light/dark/checkerboard backgrounds; record false removal/retention. | NOT RUN |
| Alpha and output | The selected export path preserves alpha where promised; opaque formats flatten only with an explicit user-visible background choice. | Reopen the output in independent image viewers; inspect alpha channel, MIME/extension agreement and edge pixels. | NOT RUN |
| Source preservation | Background removal never edits the source in place; Cancel/failure leaves source bytes and metadata unchanged. | Hash and metadata comparison before/after success, cancel, process kill and failure. | NOT RUN |
| Bounded memory and responsiveness | Decode/inference/mask/composite work is bounded, cancellable and off the main thread; no unbounded full-resolution tensor/bitmap copies. | Profile largest approved input, rapid cancel, repeated jobs, low-memory state and app background/foreground. | NOT RUN |
| Accelerator fallback | Unsupported GPU/runtime/model ops result in a safe CPU route only when that model/runtime supports it; otherwise the feature is clearly unavailable. | Force GPU failure and CPU selection; inspect execution path, output parity and error state on supported devices. | NOT RUN |
| Offline and network isolation | With model and runtime already available locally, removal works in airplane mode and no image/metadata leaves the device. | Network-disabled end-to-end test, merged-manifest/dependency audit and runtime traffic inspection. | NOT RUN |

### CAND-022 — model-assisted enhancement (Requested/Pending)

| Candidate check | Required observable behaviour | Verification method | Status |
|---|---|---|---|
| Task-specific scope | Low-light, denoise, deblur and super-resolution are separate named operations; an operation is never marketed as a universal enhancer unless independently demonstrated. | Match the selected model's documented training/task/output to UI label and approved requirement. | NOT RUN |
| Quality fixtures | Each task has representative input fixtures and a pre-agreed visual acceptance threshold; metrics support but do not replace visual inspection. | Blind before/after review plus task-appropriate objective measures; include dark scenes, noise, motion blur and low-resolution sources as relevant. | NOT RUN |
| Resolution and artifacts | Output dimensions, scaling factor and any model-generated detail are disclosed; avoid claiming recovered ground truth. | Compare source/output dimensions; inspect crops, textures, edges, faces, text, ringing, oversmoothing and invented-looking detail. | NOT RUN |
| Source preservation | Model inference and Save Copy do not modify the original; failed/cancelled inference or export leaves the source intact. | Source hash and metadata comparison across success/cancel/low-storage/process-death cases. | NOT RUN |
| Bounded processing | Preprocessing, tiled/whole-image inference, output composition and export have measured peak RAM, latency, heat and battery use. | Profile multiple resolutions on the target and lower-capability device; stress repeated runs and thermal throttling. | NOT RUN |
| Runtime/model compatibility | Exact model revision and LiteRT version work on supported API/device combinations; unsupported accelerators fail safely. | Build/device matrix, operator coverage, cold/warm load, GPU/CPU output comparison and runtime absence tests. | NOT RUN |
| Offline/no remote inference | With model/runtime installed, all selected enhancement operations work with Wi-Fi/mobile data disabled; no hosted API or upload exists. | Airplane-mode tests; manifest/dependency/runtime-traffic audit. | NOT RUN |

### Optional model-pack delivery gate (applies to CAND-021/022)

| Candidate check | Required observable behaviour | Verification method | Status |
|---|---|---|---|
| Explicit delivery consent | No model is downloaded, updated or replaced automatically; user sees exact size, source and storage use before a deliberate action. | Clean-install/no-model, deny/cancel, explicit download and reconnect scenarios. | NOT RUN |
| Integrity and recovery | Model is verified against a pinned SHA-256 before loading; interrupted/partial files are never treated as valid models. | Corrupt checksum, interrupted transfer, low storage and process death; verify safe retry/cleanup. | NOT RUN |
| Model removal | User can remove optional packs without deleting originals or making the core gallery unusable. | Delete model pack; relaunch and verify gallery plus remaining models. | NOT RUN |


### CAND-012 — conventional offline photo editor (Pending)

CAND-012 covers the editor workflow and manual, non-ML transformations. It does not approve CAND-021 background-removal inference or CAND-022 model-based enhancement. All checks below are planned only.

| Candidate check | Required observable behaviour | Verification method | Status |
|---|---|---|---|
| Source preservation | Opening, previewing, changing controls, Reset, Cancel and failed Save never modify the source file. | Hash source bytes and compare source metadata before/after every path. | NOT RUN |
| Non-destructive session | Edit parameters are applied to preview/output without re-encoding or mutating the source after every slider move. | Inspect edit-session model and trace rapid control updates; verify preview and final transform order match. | NOT RUN |
| Crop/rotate geometry | Crop stays within image bounds; supported rotations and any approved straighten operation preserve intended orientation and alignment. | Test portrait/landscape, all EXIF orientations, edge/corner crops, 90/180/270 degree rotation and preview/export alignment. | NOT RUN |
| Colour/filter fidelity | Basic brightness/exposure-like, contrast, saturation/colour and approved filters render predictably without claiming RAW recovery or general ML restoration. | Compare a labelled fixture set with neutral, dark, bright, skin-tone and high-saturation images; inspect clipping, banding and colour shifts. | NOT RUN |
| Preview decoding | Editor preview uses a screen-sized decode; decoding and export run off the main thread; obsolete preview renders are cancelled. | Source review, StrictMode/frame trace, fast slider changes and high-resolution fixtures. | NOT RUN |
| Bounded memory | Preview/export does not retain unbounded full-resolution bitmap copies or repeatedly decode full source for each control change. | Android Studio Memory Profiler with large images, repeated open/cancel/export and low-memory devices. | NOT RUN |
| New-copy export | Save creates a distinct destination item and leaves original bytes/metadata unchanged; overwrite is not the default. | Compare URIs, source hash and output content after Save Copy. | NOT RUN |
| Atomic publication | On API 29+, output is written with MediaStore IS_PENDING=1 and published only after successful completion; failed partial outputs are not shown as complete. | Cancel, kill process, fill storage and inject write errors; inspect pending row and cleanup behaviour. | NOT RUN |
| Export format/alpha | Output MIME type, extension and encoded bytes agree; JPEG transparency is flattened deliberately; PNG alpha is retained where supported. | Test JPEG, PNG and supported WebP lossy/lossless output with opaque and transparent fixtures. | NOT RUN |
| EXIF/privacy | Export metadata follows an explicit allowlist; GPS is not silently copied; orientation tags and exported pixels agree. | Read output EXIF and pixel orientation for each fixture; verify GPS and unapproved tags are absent. | NOT RUN |
| Permission/storage failures | Revoked source access, provider failure, low storage, cancellation or process interruption never damages the original and reports an accurate failure. | Revoke permission/eject volume/fill storage during preview/export; reopen source and inspect pending destination. | NOT RUN |
| Offline/no integration | Editor, preview and Save Copy work without network and do not add an AI API, network client or unapproved permission. | Airplane-mode test; inspect merged manifest, dependency graph and runtime traffic. | NOT RUN |
| Unsupported media | Unsupported/corrupt/RAW/HDR or too-large images fail gracefully; the source remains available to the gallery. | Test representative device-generated formats and damaged fixtures on supported API/device matrix. | NOT RUN |

For technical detail and export risks, see [Photo Editing Pipeline research](research/PHOTO_EDITING_PIPELINE.md). Exact controls, crop ratios, output-format defaults, quality settings, metadata allowlist, minSdk fallback and editor UX remain Pending. CAND-012 has not been approved; every test remains NOT RUN.

## 10. Timeline, Albums and Sorting candidates (CAND-001/CAND-002/CAND-003; Pending)

| Candidate check | Required observable behaviour | Verification method | Status |
|---|---|---|---|
| Current permission scope | Timeline, album counts, covers and favourites show only media currently accessible, including selected/partial access; revocation/reselection is reflected after resume. | Grant full/partial/deny; change in Settings; resume and compare with MediaStore query results. | NOT RUN |
| Timeline date precedence | Valid DATE_TAKEN is used as capture time; missing/invalid DATE_TAKEN falls back to DATE_ADDED with seconds/milliseconds handled correctly; DATE_MODIFIED is not mislabelled as capture date. | Seed files with known EXIF/capture/add/modified dates; include zero/null and differing timestamps; compare displayed order and labels. | NOT RUN |
| Timeline grouping | Photo and video records share one normalised model and appear in correct local-day/month groups without changing original metadata. | Mix photos/videos across date boundaries, timezone changes and missing EXIF offsets; inspect grouping and source metadata. | NOT RUN |
| Folder/album identity | Same display names under different paths or volumes remain separate; counts and cover items match visible accessible content. | Seed duplicate Camera/Download names under distinct paths and volumes; test partial access and removed media. | NOT RUN |
| Scoped-storage collection choice | Other apps' visible photos/videos are queried via their appropriate MediaStore collections, not assumed available from MediaStore.Files. | Inspect query URIs, selected collections and results under scoped storage. | NOT RUN |
| Media cache version/rebuild | A changed MediaStore version at process startup causes a full reconciliation; old cached entries cannot override current permission visibility. | Simulate/recreate a MediaStore version change and compare the rebuilt index with current visible MediaStore rows. | NOT RUN |
| Incremental change detection | When R Extensions 1+ generation APIs are available, added/modified records can be reconciled incrementally only after confirming the MediaStore version is unchanged; fallback devices still work without these APIs. | Run API/extension availability matrix; add, edit and remove media; compare generation-based results with a full query. | NOT RUN |
| Collection change observer | ContentObserver notifications are coalesced into fresh queries; rapid batches do not freeze UI, duplicate items or expose inaccessible rows. | Add/rename/delete media from another app while Leaf Gallery is foregrounded; inspect refresh behaviour and permission scope. | NOT RUN |
| Downloads SAF boundary | Another app's Downloads item is not assumed accessible through photo/video permissions; a separately approved Downloads flow requests SAF access and handles cancel/revoke. | Test a third-party Download URI with no SAF grant, then user-selected SAF grant, cancellation and revoked access. | NOT RUN |
| Favourites | Mark/unmark persists locally after restart, does not modify original media and never synchronises/uploads. Stale/moved/inaccessible records do not attach to another file. | Restart app, compare original file hash/metadata, disable network, move/delete/revoke media and reconcile. | NOT RUN |
| Sort choices | Approved sort orders work in both directions with consistent units, locale-aware names and deterministic tie-breaks. | Test equal dates/names/sizes, mixed media types, locale changes and repeated refreshes. | NOT RUN |
| Performance | Large media sets use bounded/paged MediaStore queries, cancellable right-sized thumbnails, stable lazy-grid keys, bounded decode concurrency and permission-safe cache invalidation. | Large seeded library; profiler/frame trace; verify cancellation, stale-result rejection, peak native/Java memory, low-memory process reclaim and slow/removable storage. See [Local Gallery Performance research](research/LOCAL_GALLERY_PERFORMANCE.md). | NOT RUN |

All rows above are planned tests, not completed results. Product decisions (home view, exact groupings, folder hierarchy, virtual albums, sort defaults and per-view preferences) remain open in [research](research/ALBUMS_TIMELINE_SORTING.md).

## 11. Offline local search candidate verification (CAND-004; Pending)

| Candidate check | Required observable behaviour | Verification method | Status |
|---|---|---|---|
| Metadata-only search scope | Free text matches only approved MediaStore metadata fields; no OCR, face/person, object/scene, semantic, GPS or transcript search is silently included. | Inspect query projection, code/dependencies and fixtures; search filenames with network disabled. | NOT RUN |
| Search field coverage | Approved filename/title, Photos/Videos, dates, folder, size, dimensions and video-duration filters work with missing/null metadata handled safely. | Seed mixed image/video fixtures with known/missing metadata; verify each filter and combined filters. | NOT RUN |
| Query input safety | User text is passed with placeholders and selectionArgs; no user-provided text is concatenated into SQL. | Source review and test strings containing quotes, wildcard characters, SQL-like text and Unicode. | NOT RUN |
| Current permission scope | Results reflect only currently accessible full/selected media; revocation/reselection removes inaccessible matches, including cached results. | Full/partial/denied/revoked scenarios; compare results to current MediaStore query. | NOT RUN |
| Search refresh | Added/renamed/deleted/moved media and MediaStore resync events refresh the result set without stale duplicates. | Change media from another app while search is open; test resume, ContentObserver and version-refresh paths. | NOT RUN |
| Responsive search | Queries are off-main-thread, cancellable and paginated; obsolete query results cannot overwrite newer results. | Rapidly type/change filters, close screen mid-query and test a large seeded library with profiler/frame trace. | NOT RUN |
| Privacy / no history | Search terms and filenames are absent from logs/telemetry/network traffic; history is not persisted unless separately approved. | Inspect source/logcat/dependencies/network traffic and app data after process restart. | NOT RUN |
| Offline / no extra service | Search works in airplane mode and does not add INTERNET permission, backend or AI API. | Disable network; inspect merged manifest, dependencies, runtime traffic and source. | NOT RUN |
| Index/dependency restraint | Basic search works without AppSearch/Room/database unless measured performance evidence and a separate decision approve one. | Inspect Gradle dependency graph and architecture notes; compare measured direct-query performance before considering an index. | NOT RUN |

All checks are planned, not completed. Exact search entry point, matching modes, filter list, search-history policy and performance target remain open in [Offline Local Search research](research/LOCAL_SEARCH.md).

## 12. Duplicate and similar media candidate verification (CAND-005; Pending)

| Candidate check | Required observable behaviour | Verification method | Status |
|---|---|---|---|
| Exact photo/video copies | Different filenames with identical bytes are grouped; same filename/size with different bytes is not enough to claim a duplicate. | Seed identical byte copies and collision cases with different contents; compare SHA-256 and optional stream equality. | NOT RUN |
| Streaming and bounded memory | Whole-file hash uses streaming SHA-256, never loads entire large media into memory; streams/descriptors close on success/failure/cancel. | Hash large test videos; inspect allocation/profile and resource closure; cancel mid-stream. | NOT RUN |
| Candidate prefilter | Equal byte size is used only as a cheap exact-hash candidate filter; unequal-size items are not incorrectly declared byte duplicates and may remain eligible for visual comparison. | Seed equal/unequal-size media fixtures and verify the exact and visual pipelines independently. | NOT RUN |
| Photo perceptual similarity | Resized/recompressed/minor-adjustment copies can be suggested, while unrelated similar scenes/burst frames do not exceed accepted false-positive limits. | Label a target-device test set; calculate precision/recall across threshold settings; include crop/rotation/EXIF/burst fixtures. | NOT RUN |
| Confidence labels | Exact SHA-256 matches and perceptual near-matches are shown as different categories; visual matches are never labelled confirmed exact duplicates. | UI/content review and test fixtures with known exact and near-duplicate pairs. | NOT RUN |
| Video duplicate scope | Exact video byte copies work; any frame-based similarity is separately opt-in/feature-gated, cancellable and labelled possible similarity. | Seed copies, remuxed/transcoded files, trimmed clips, shared intro frames, short clips and varied codecs. | NOT RUN |
| Current permission scope | Scan results include only currently accessible permitted items; permission revocation/reselection removes inaccessible media from prior results/cache. | Full/partial/denied/revoked access; compare visible scan results to MediaStore. | NOT RUN |
| Scan control/performance | Scan is user-initiated, cancellable, progress-reporting and does not block UI or create unacceptable battery/thermal/memory impact. | Large seeded library, cancel/pause tests, Android profiler/frame trace and target/lower-capability device testing. | NOT RUN |
| Media integrity / no deletion | Scan and review never edit, move, overwrite or delete originals; unreadable/changed/ejected media are skipped safely. | Compare original hashes/metadata before and after scans; revoke permission/eject storage mid-scan. | NOT RUN |
| Privacy / offline operation | Hashes, filenames, URIs and results never leave the device or appear in logs; no network, AI API or unapproved permission/dependency. | Airplane-mode test; inspect source, merged manifest, dependency graph, logs and runtime traffic. | NOT RUN |
| Cache safety | Any approved cache is app-private, clearable and invalidated on content/volume/permission changes; no database is added without Phase 3 approval. | Change media, permissions and mounted volumes; restart and compare cached results with a fresh scan. | NOT RUN |

All rows are planned tests, not completed results. First-release choice (exact duplicates only vs near-duplicate photos), video frame analysis, cache policy, scan scope and review UX remain open in [Duplicate Detection research](research/DUPLICATE_DETECTION.md).

## 13. Local gallery performance, photo viewer and video playback (CAND-010/CAND-011; Pending)

All checks in this section are planned only. CAND-010 and CAND-011 remain Pending; this section does not approve either feature or any new dependency.

| Candidate check | Required observable behaviour | Verification method | Status |
|---|---|---|---|
| MediaStore query thread | Queries do not block the main thread; projections are explicit; Cursors close; current permission scope is applied to every query. | Source review, StrictMode/profile trace and full/partial/denied/revoked permission scenarios. | NOT RUN |
| Paging and deterministic order | Only bounded pages are requested where supported; sort order has stable tie-breaks; collection changes invalidate old pages instead of appending inconsistent offset results. | Seed a large library; add/delete/move items between page requests; verify no duplicate/omitted/stale rows after refresh. | NOT RUN |
| Query cancellation | Obsolete query work is cancelled and cannot overwrite results for a newer filter, page, screen or permission generation. | Rapidly change filters, navigate away, revoke access and cancel mid-query while tracing UI responsiveness. | NOT RUN |
| Thumbnail sizing | Grid/album tiles use preview-sized thumbnails (API 29+ `loadThumbnail` where available), not full-resolution source decodes. | Inspect decode requests and memory profile using high-resolution source photos; test any pre-29 fallback if minSdk requires it. | NOT RUN |
| Bounded thumbnail work | Decode concurrency and cache size are bounded; fast scroll cancels/reuses work without incorrect recycled-cell images or OOM. | Fast-scroll large library on target and low-memory devices; profile native/Java peak memory and decoder concurrency. | NOT RUN |
| Cache permission safety | Permission reduction, URI grant expiry, MediaStore change and volume removal invalidate affected metadata/thumbnails; no stale content appears. | Full-to-partial-to-denied transitions, URI reopen failures, external rename/delete and volume unmount; compare with fresh MediaStore results. | NOT RUN |
| Compose collection stability | Lazy list/grid uses stable unique saveable keys and appropriate item content types; it does not compose the entire library or use list position as identity. | Compose UI test, source review and frame trace while items are inserted/removed during scrolling. | NOT RUN |
| CAND-010 viewer permission/integrity | Viewer opens only a currently accessible item; navigation never switches to another item after list mutation; original bytes/metadata remain unchanged. | Open item, change permissions or delete/move it externally, navigate back/next and compare source hash/metadata. | NOT RUN |
| CAND-010 zoom and details | Approved zoom/pan works smoothly; metadata details show only approved fields, with no unapproved unredacted EXIF location. | Touch/accessibility gesture tests, orientation/large-resolution fixtures and permission/location disclosure review. | NOT RUN |
| CAND-011 local playback | Video plays from current local content URI with network disabled; playback errors are recoverable and no hosted stream/source is used. | Airplane-mode playback; inspect source/dependency/manifest and runtime traffic; test corrupt and inaccessible URIs. | NOT RUN |
| CAND-011 controls | Approved play/pause/seek/playback-speed controls reflect actual player state and do not modify the source file. | Control-state tests, seek boundaries, speed transitions, compare source hash/metadata before and after. | NOT RUN |
| CAND-011 lifecycle/decoder release | Player is prepared only while viewer is foreground/visible and released when the viewer closes/stops; no unused decoder is retained. | Navigate repeatedly between grid/viewer; background/resume; inspect player lifecycle and decoder/memory profile. | NOT RUN |
| Background playback boundary | No foreground playback service/media notification is added unless background playback is separately approved. | Manifest/service/dependency review and test that the agreed in-app playback policy is followed. | NOT RUN |
| Device format coverage | Supported phone-recorded codecs, profiles, resolutions, frame rates, rotation metadata and HDR paths play without falsely claiming unsupported formats. | Format fixture matrix on the eventual supported Android/device matrix; test decode failure messages and thermal load. | NOT RUN |
| Performance budgets | Startup, first-thumbnail, scroll frame pacing, query latency, memory and playback startup are measured before any numeric SLO is set. | Android Studio Profiler/Memory Profiler and frame/system traces on the target and a lower-capability device. | NOT RUN |

Detailed technical notes are in [Local Gallery Performance research](research/LOCAL_GALLERY_PERFORMANCE.md). Exact viewer fields, zoom bounds, playback speed values, loop/playlist controls and background behaviour remain product decisions. No performance threshold or dependency has been approved.

## 14. Hidden Album candidate verification (CAND-006; Pending)

| Candidate check | Required observable behaviour | Verification method | Status |
|---|---|---|---|
| Visibility-only hide | Hide/unhide changes only Leaf Gallery's local marker; source bytes, file name, directory, EXIF and MediaStore flags remain unchanged. | Compare original hash/metadata and MediaStore state before/after hide and unhide. | NOT RUN |
| Ordinary surfaces | Hidden items are omitted from every approved normal surface (timeline, albums/counts, search, favourites, duplicate results, memories/categories/widgets) and appear in the Hidden Album view only. | Seed hidden and visible media; compare each screen/filter/result against the approved hidden-state set. | NOT RUN |
| No global scanner side effects | The feature does not create/delete `.nomedia` or misuse IS_PENDING/IS_TRASHED/IS_FAVORITE to hide items. | Source and file-system review; inspect MediaStore flags and directory contents before/after. | NOT RUN |
| Honest security disclosure | UI/help explains originals remain shared and may be visible to other galleries, file managers or apps with media permission; no encryption/PIN/biometric promise is made. | Copy review, test another gallery/file manager and verify the disclosed limitation. | NOT RUN |
| Hidden index privacy | Minimal hidden metadata stays app-private and is excluded from cloud backup; no media copy, thumbnail cache or full path is stored unnecessarily. | Inspect storage location, backup rules and app data; validate backup exclusion. | NOT RUN |
| Uninstall/reinstall | App uninstall removes the local hidden-state marker/index but leaves shared original media intact; reinstall does not falsely claim restored hidden state. | Hide sample media, uninstall/reinstall, compare original and verify behaviour/disclosure. | NOT RUN |
| Current permission scope | Hidden Album only displays currently accessible items; partial/revoked access cannot reveal cached title, thumbnail or content. | Full/partial/denied/revoked access tests and current MediaStore comparison. | NOT RUN |
| Media identity reconciliation | Moved/renamed/reindexed/deleted/volume-removed items cannot cause a marker to hide an unrelated file. | Move/rename/recreate same IDs where testable; simulate stale records and compare secondary metadata fingerprints. | NOT RUN |
| Failed marker write | Storage/I/O failure does not change original media and does not report successful hiding. | Inject write failure, low-storage and corrupt-index scenarios. | NOT RUN |
| Offline operation | Hide, unhide and view Hidden Album work without network; no Internet/AI/network integration is added. | Airplane-mode run; inspect merged manifest, dependencies and runtime traffic. | NOT RUN |

All rows are planned tests, not completed results. Navigation visibility, batch hide/unhide, Undo timing, stale-marker cleanup and optional access confirmation remain open in [Hidden Album research](research/HIDDEN_ALBUM.md).

## 15. File operations candidate verification (CAND-009; Pending)

| Candidate check | Required observable behaviour | Verification method | Status |
|---|---|---|---|
| Current access and ownership | Operations act only on currently accessible media; own and other-app-owned items follow the correct version-specific consent flow. | Test Leaf Gallery-created and Camera/WhatsApp-created items across full, selected/partial, denied and revoked access. | NOT RUN |
| Rename integrity | Rename changes only the intended name; file bytes remain unchanged, extension policy is consistent, collisions never overwrite and returned/new URIs are refreshed. | Compare hashes before/after; test Unicode, invalid characters, extension, duplicate names and SAF providers returning a new URI. | NOT RUN |
| Move safety | Native MediaStore/SAF move is used only when supported and authorized; an unsupported move never silently deletes the source. | Test same-volume folders, removable/cross-volume destinations, provider flags, API 29/30+ consent and simulated failure. | NOT RUN |
| Copy integrity | Copy is streamed with bounded memory; source remains unchanged; no incomplete destination is published; collisions do not overwrite. | Copy small/large photos and long videos; compare source/destination hashes where byte-exact; cancel, kill process, fill storage and disconnect destination. | NOT RUN |
| Copy publication and cleanup | MediaStore destination remains pending until complete; failed writes remove only the partial destination created by Leaf Gallery when safe. | Inspect IS_PENDING and visible gallery state throughout success, cancellation, failure and process interruption. | NOT RUN |
| SAF capabilities and grants | Copy/move/rename/delete are offered only when provider flags support them; revoked grants and unsupported providers fail safely. | Test documents providers with each capability combination, expired/revoked tree grants, null URI returns and provider disconnect. | NOT RUN |
| Sharing privacy | Share uses content:// URI, correct MIME and temporary read grant; no file:// path or unrelated media is exposed. | Test single/multiple Sharesheet handoff, ClipData grants, chooser cancel, recipient read, app-private FileProvider scope and URI lifetime. | NOT RUN |
| User-directed external handoff | Nothing is shared until user selects Share and chooses a target; Leaf Gallery itself performs no automatic upload/network request. | Inspect intents, source/dependencies/manifest and runtime traffic; exercise with network disabled. | NOT RUN |
| Trash vs permanent delete | UI distinguishes CAND-008 trash from permanent delete; system consent denial/cancel preserves source; no auto-empty. | Test Android 11+ createTrashRequest/createDeleteRequest and supported older-API/SAF paths; verify provider state after each result. | NOT RUN |
| Batch and partial failure | Multi-item actions show per-item results; one denied/unavailable item does not cause false all-success status. | Batch mixed-owned, stale, unsupported and valid items; deny prompt and disconnect destination partway. | NOT RUN |
| Hidden/vault exclusion | Hidden Album and Private Vault media do not enter ordinary bulk selection/share destinations by default. | Seed hidden/vault/visible content and inspect picker, search, duplicate, share and bulk-operation selection. | NOT RUN |
| Offline/no broad permission | Core operations run offline; no new network permission/client, AI API, MANAGE_MEDIA or MANAGE_EXTERNAL_STORAGE is added by convenience. | Inspect merged manifest and dependency graph; disable network; capture runtime traffic and audit permission requests. | NOT RUN |

All checks are planned, not completed. Destination scope, batch UX, name collisions, metadata preservation, move fallback, share privacy and Delete/CAND-008 relationship remain open in [File Operations research](research/FILE_OPERATIONS.md).
## 16. Release evidence checklist

- [ ] Supported Android/device matrix.
- [ ] Clean-install permission tests.
- [ ] Full/partial/denied/revoked permission results.
- [ ] Offline core-feature results.
- [ ] Merged manifest/permission list.
- [ ] Dependency/SBOM and licence review.
- [ ] API-key/secret scan.
- [ ] All-provider no-AI-API source/binary/network audit.
- [ ] No upload/cloud-backup audit.
- [ ] Build/lint/unit/instrumentation evidence.
- [ ] APK/AAB hash and measured sizes.
- [ ] Physical-device installation and smoke-test.

## 17. Current execution status

No Android source tree or release artifact exists in the inspected repository. Therefore every runtime/build criterion is **NOT RUN**, not PASS. This is a verification plan, not proof that the app has already passed.


## 18. Smart Delete candidate verification (CAND-023; Pending)

The stable acceptance IDs SD-01 through SD-14 below are the source-of-truth test IDs for CAND-023 and are mirrored by the concise list in [Smart Delete research](research/SMART_DELETE.md). These are planned tests only. All statuses remain NOT RUN.

| ID | Required observable behaviour | Verification method and required scenarios | Status |
|---|---|---|---|
| SD-01 | Smart Delete starts only after an intentional user action. It never launches on a timer, automatically or as a side effect of ordinary browsing. | Navigation audit; cold launch; app resume; notification/background/worker audit. Verify no scheduled cleanup entry point exists. | NOT RUN |
| SD-02 | Each card shows one currently accessible photo only; the aspect ratio is preserved and the progress/total matches the current eligible query. Partial/selected access is described accurately and never presented as the full device library. | Compare rendered deck/count with MediaStore under full, selected/partial, denied, revoked, empty and mixed-media states. Verify videos and inaccessible URIs never inflate the photo count. | NOT RUN |
| SD-03 | Right swipe and visible Keep control record Keep/Skip without altering original bytes, metadata, EXIF, location data or provider state. | SHA-256 and metadata comparison before/after gesture and button paths; verify no trash/write/move/rename API is called. Repeat after pause/resume. | NOT RUN |
| SD-04 | Left swipe and visible Mark for review control only add a local queue decision. No original file or MediaStore state changes during triage. | Instrument MediaStore/provider/file calls during single, rapid, repeated and boundary swipes; assert zero trash/delete/move/rename mutations. | NOT RUN |
| SD-05 | Undo reverses the most recent accepted decision and restores the intended card/deck state without duplicating or skipping an item. | Test Keep then Undo, Mark then Undo, consecutive Undo limits, rapid swipes, double taps, image-load delay and deck beginning/end. | NOT RUN |
| SD-06 | The separate review queue lists all pending items, allows opening/inspection and unmarking, and accurately updates the count. No OS removal request is created merely by opening or editing the queue. | Compare queue identity/order/count against the recorded decisions; inspect and unmark each item; exit/reopen according to the owner-approved session policy; instrument OS request creation. | NOT RUN |
| SD-07 | A distinct in-app confirmation occurs after queue review and before the Android system consent flow. It presents the exact eligible item count and a clear Recently Deleted action. | Test empty queue, one item, many items, user backs out, repeated taps and stale entries. Verify no system request is prepared/launched before the final in-app action. | NOT RUN |
| SD-08 | On API 30+, eligible items are moved to system trash only through MediaStore.createTrashRequest and Android's user confirmation. Successful results are re-queried and reconciled with CAND-008. | API 30+ tests for valid/invalid/mixed-ownership items, system prompt approval, provider response and re-query; verify actual IS_TRASHED state and restore path. | NOT RUN |
| SD-09 | Cancellation, denial, unavailable system UI, provider failure and partial outcomes never produce false success or remove unrelated media. | Cancel and deny system prompt; inject SecurityException, missing URI, provider failure and mixed valid/stale queue; compare per-item provider state and queue result. | NOT RUN |
| SD-10 | Permission changes, selected/partial access changes, stale URIs, external move/delete and storage-volume removal never cause an unintended item to be targeted. | Android 14+ selected-photo reselection/revocation; revoke in Settings; resume app; externally move/delete one item; detach volume; verify every queue URI/identity immediately before commit and skip inaccessible items. | NOT RUN |
| SD-11 | Hidden Album, Private Vault, inaccessible and already-trashed media are excluded from the ordinary Smart Delete deck and queue by default. | Seed visible, hidden, vault, inaccessible and trashed fixtures; compare deck and queue against eligibility filters; ensure cached thumbnails do not leak excluded items. | NOT RUN |
| SD-12 | All triage and review actions work offline with no AI/API calls, uploads, analytics, ads, telemetry or network dependency. | Airplane-mode cold start and complete triage/queue flow; inspect merged manifest, dependencies, source/binary and runtime network capture. | NOT RUN |
| SD-13 | Gestures have equivalent visible controls; TalkBack communicates item position/action/progress without exposing sensitive filenames by default; text scaling, accessible touch targets and reduced-motion behaviour are supported. | TalkBack traversal/action test; keyboard/switch/accessibility semantics where supported; font/display scale; touch target review; reduced-motion setting and contrast review. | NOT RUN |
| SD-14 | Session exit, process death, orientation change, low storage and app restart recover safely according to the owner-approved persistence policy. If persistence is not approved, no false “resume” promise is shown. | Kill/restart during deck, queue and confirmation; rotate; simulate storage pressure; regrant/revoke access; verify no duplicate decisions and no stale media target. | NOT RUN |

### Owner-decision-dependent design checks (not acceptance until approved)

The following choices are tracked in [Smart Delete Owner Decision Brief](SMART_DELETE_OWNER_DECISIONS.md). Do not treat a proposed default as a selected product requirement. Once the owner accepts/revises a choice, add its exact observable requirement and verification fixture before Phase 2 sign-off.

| Owner decision | Conditional verification to define after approval |
|---|---|
| SD-OD-01 Media type | If videos are approved, add playback/thumbnail, duration, codec, resume and video-specific review tests; otherwise verify videos never enter the deck. |
| SD-OD-02 Library scope | Test exactly the approved MediaStore collection/permission scope and honest full-versus-selected library labels. |
| SD-OD-03 Filters | If filters are approved, validate each filter against provider metadata and ensure switching filters does not lose or duplicate decisions. |
| SD-OD-04 Ordering | Test the approved date precedence, stable tie-break and behaviour when timestamps are missing or changed. |
| SD-OD-05 Favourites/protected groups | Test the explicit include/exclude/warning policy while always enforcing Hidden Album, Vault and inaccessible-media exclusions unless separately approved. |
| SD-OD-06 Pause/resume | Test the approved persistence lifetime, backup exclusion, process-death recovery and permission revalidation. |
| SD-OD-07 Queue commit | Test approved single/batch semantics, Android request-size limits, mixed success and per-item result reconciliation. |
| SD-OD-08 Storage estimate | If enabled, compare displayed estimates with actual provider size semantics and disclose uncertainty; otherwise verify it is absent. |
| SD-OD-09 Older Android | If a fallback is proposed, require a separate CAND-008 threat/data-loss/storage/uninstall review and copy-integrity tests before enabling removal. |
| SD-OD-10 SAF scope | If SAF is approved, test provider capability flags, persistable URI grants, permission revocation and source-preserving behaviour. |
| SD-OD-11 Priority | Trace the approved stage into release scope and ensure implementation remains blocked until all phase gates are satisfied. |

CAND-023 remains a Phase 1 research candidate. No Android implementation exists in the inspected repository; build, lint, unit, UI, permission, offline, destructive-action and device checks are all NOT RUN. See [Smart Delete research](research/SMART_DELETE.md), [Recently Deleted and Trash research](research/RECENTLY_DELETED_AND_TRASH.md), and the [Smart Delete Owner Decision Brief](SMART_DELETE_OWNER_DECISIONS.md).
