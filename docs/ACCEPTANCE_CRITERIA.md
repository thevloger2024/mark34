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

## 4. Liquid Glass UI verification (UI-001; design direction confirmed)

- Verify translucent glass surfaces, layered depth, restrained blur and fine edge highlights across approved screens.
- Verify a translucent tint/gradient fallback when blur is unsupported, disabled or too costly; the UI must remain visually coherent without blur.
- Measure scrolling/frame pacing, memory, battery and thermal impact on the target handset and a lower-capability device.
- Verify contrast over light/dark photos, text scaling, touch targets, focus/pressed/selected/error states and reduced-motion/reduced-effects behaviour.
- Confirm no control depends only on blur, glow or colour to communicate its state.
- Status: NOT RUN until Phase 2 design review and real-device tests.

## 5. Private Vault candidate verification (CAND-006/CAND-007; Pending)

- A visibility-only hidden album must not be labelled encrypted or secure.
- Verify vault media bytes, sensitive metadata and thumbnails are encrypted or protected; no plaintext copies remain in ordinary cache, external storage, logs, notifications or the normal media index.
- Verify key material is held by Android Keystore and key use is gated by the selected system biometric/device-credential policy.
- Test no hardware, no enrollment, unsupported authenticator, cancel, failed attempts, lockout, device credential fallback, app process death and re-authentication after background timeout.
- Test failed/interrupted import, low storage, corruption, integrity/read-back, key invalidation after biometric changes and the documented recovery path.
- Preserve the original media unless the user explicitly approves removal after a verified vault copy. Do not silently delete the original.
- Verify backup exclusion, uninstall/reinstall warning, device migration/recovery expectations and explicit encrypted export policy.
- Confirm offline operation and zero network transfer.
- Status: NOT RUN; exact threat model and recovery policy must be approved before implementation.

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

| Scenario | Expected result |
|---|---|
| Fresh install | No assumed access; explain and request at appropriate point. |
| Full media permission | Permitted local photos/videos appear. |
| Selected/partial permission | Only selected/accessible items appear. |
| Denied permission | No media exposed; no crash; clear explanation. |
| Permission changed in Settings | Recheck and refresh on resume. |
| Item becomes unavailable | Remove stale item or show clear unavailable state. |
| Empty library | Clear empty state; no crash. |

## 8. Video editor candidate verification (CAND-013; Pending)

For any approved local video editor, run every edit/export with network disabled. Compare editor preview with the exported file. Test trim boundaries, crop/rotation metadata, resize/resolution, text/image overlays, filters, audio removal/processing, format conversion, progress, cancellation, failures, low storage, low memory, process interruption, battery/thermal load and codec/HDR support. Verify output on more than one player and confirm the original source file remains unchanged.

Do not rely on MP4 edit-list trimming as secure deletion of excluded frames: test whether other players honour the edit list or expose pre-roll content. Speed-change export, split/join and multi-track music mix are NOT assumed supported until validated. All checks remain NOT RUN until a specific editor scope is approved and implementation exists.

## 9. Requested image-tool verification (not yet approved for implementation)

For background removal, test small and high-quality model candidates on the target handset; inspect hair/fur/fine edges, transparent subjects, multiple objects, complex backgrounds, latency, cold load, peak RAM, GPU fallback, cancellation, thermal behaviour and saved alpha output. Verify processing in airplane mode after any approved model asset is present locally.

For image enhancement, separate basic local adjustments from model-based low-light, denoise, deblur and super-resolution tasks. Use before/after quality fixtures, prevent accidental original overwrite, measure output resolution/artifacts, memory, latency and battery. A low-light-only model must not be presented as general photo restoration.

For any optional model download, verify explicit user action, exact file size, checksum, licence, interrupted-download recovery, low-storage handling and offline use after download. These checks are NOT RUN until an exact feature/model is approved and implemented.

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
| Performance | Large media sets paginate/load thumbnails without main-thread query/decoding stalls or excessive bitmap memory. | Large seeded library, profiler/frame trace, low-memory device and slow/removable storage checks. | NOT RUN |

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

## 12. Release evidence checklist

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

## 13. Current execution status

No Android source tree or release artifact exists in the inspected repository. Therefore every runtime/build criterion is **NOT RUN**, not PASS. This is a verification plan, not proof that the app has already passed.
