# MARK 34 — Phase 1 Gap Analysis and Proposed First-Release Baseline

**Project:** Leaf Gallery / MARK 34  
**Updated:** 2026-12-26  
**Status:** Working proposal for owner review — NOT an approval to implement features.  
**Phase:** 1 — Requirements Discovery & Approval

## 1. Purpose and boundary

This document converts the existing Phase 1 research into an actionable list of remaining decisions. It is a planning aid, not a replacement for the Master Plan, Product Requirements, Feature Backlog, Decisions or Acceptance Criteria.

The project owner asked that the work already in progress continue. This batch therefore advances requirements discovery only. Every feature candidate remains in its existing Pending/Requested state until the owner explicitly confirms its scope.

**No Android source, UI, permissions, Gradle files, dependencies, model files, database, signing configuration, APK or user media are changed by this proposal.** Phase 1 does not authorize implementation.

## 2. Current verified position

| Area | Current evidence | Status |
|---|---|---|
| Product identity | Leaf Gallery, MARK 34; separate from MARK 32 and other MARK projects | Confirmed |
| Core purpose | Native Android gallery for user-permitted local photos/videos | Confirmed direction |
| Runtime privacy | No AI API, account, cloud backup, automatic upload, analytics, ads or telemetry | Confirmed |
| Network | Online + offline operating direction; exact connected-mode functions unspecified; no INTERNET permission/client by default | Partially defined |
| Stack | Kotlin + Jetpack Compose; one Activity/one app module proposed for first release | Recommended stack |
| UI direction | iPhone-inspired calm, simple-yet-refined Sticky Liquid Glass UI (adaptive blur + crisp fallback, no cluttered modern styling) | Visual direction confirmed (`D-019`/`D-031`); final screen tokens remain Phase 2 |
| Android media access | MediaStore/ContentResolver; API 33 granular permissions; API 34+ partial/reselection; Android 16/API 36 app-owned-media behaviour; 2026 Play target API policy | Research refreshed 2026-12-26; PH1-D01 full-vs-selected, PH1-D02 minSdk/device range and PH1-D12 distribution remain pending |
| Feature feasibility | Research exists for image tools, conventional offline photo editor, video editing, timeline, folders, search, duplicates, Hidden Album, Vault, Trash, file operations and local gallery performance | Research complete; release scope pending; CAND-010/011/012 remain Pending |
| Acceptance criteria | Draft verification matrix exists | Drafted; all runtime/build checks NOT RUN |
| Android implementation | No Android source tree, Gradle build or manifest in the repository tree | Not started |

Phase 0 is complete. Phase 1 remains in progress. Phases 2–6 have not started.

## 3. Work that can be treated as research-complete

The following technical discovery is already recorded and does not need to be repeated before the owner reviews the requirements:

- Android media permission and MediaStore/ContentResolver access, including API 33 granular image/video permissions, API 34+ selected/partial/reselection, Android 16/API 36 app-owned-media deselection and the current Google Play target API rule (refreshed 2026-12-26).
- Large-library performance and playback lifecycle risks for CAND-010/CAND-011, documented as research only; candidates remain Pending and no library/player dependency is selected.
- Kotlin + Compose versus Rust/NDK and the AI Studio handoff considerations.
- Refreshed CAND-021/022 model inventory, licences, sizes and task boundaries; current LiteRT CompiledModel/Play-services path, NNAPI deprecation and exact-target-device benchmark gates (research only; no model/runtime selected).
- CAND-012 conventional non-ML photo editing: preview-sized decode, transform/color-matrix feasibility, EXIF/orientation safeguards and atomic new-copy export (refreshed 2026-12-26).
- Local video editing feasibility and Media3 Transformer risks.
- Liquid Glass design direction and accessibility/performance fallbacks.
- Timeline, folders/albums, favourites and sorting.
- Offline metadata-only search and parameterized query safety.
- Exact duplicate hashing and optional perceptual-photo similarity.
- Hidden Album visibility semantics and its difference from an encrypted Vault.
- Private Vault encryption, Keystore, authentication, key invalidation, backup/device-transfer and recovery risks.
- Recently Deleted, system trash, actual expiry and older-Android fallback risks.
- MediaStore/SAF ownership, consent, copy/move/rename/share/delete safeguards.
- Local gallery performance: bounded/cancellable queries, API-aware thumbnails, memory/cache safety, Compose lazy item identity and foreground-only video player lifecycle (refreshed 2026-12-26).
- Conventional CAND-012 photo editing pipeline; no model or image library was selected. The overlap between current CAND-012 and CAND-022 wording remains an open backlog cleanup item.

“Research complete” means a technical study is documented. It does not mean that the feature is approved, implemented, tested or release-ready.

## 4. Proposed engineering baseline

These are recommended defaults for discussion. They do not change the confirmed requirements or authorize code.

| Topic | Proposed default | Why / boundary |
|---|---|---|
| App architecture | Kotlin + Jetpack Compose; one Activity and one app module initially | Matches the selected native Android/AI Studio direction; avoid extra architecture until justified |
| Media source | MediaStore Images and Video collections through ContentResolver | Uses Android's shared-media model; respect current full/selected/partial permission |
| Permission principle | Request only access needed for the eventual full-gallery or selected-only scope; re-check permissions and MediaStore results on resume | Android 14+ partial access and Android 16 app-owned-media deselection can make previously visible items inaccessible |
| SDK policy | Keep minSdk, targetSdk and compileSdk separate; no value is chosen here | The current Google Play target API rule (new apps/updates) is API 36+ from 2026-08-31; this does not make minSdk API 36 |
| File paths | Use content URIs and provider APIs; never construct raw paths from RELATIVE_PATH | Avoid scoped-storage and stale-path errors |
| Network | Keep INTERNET permission and network clients absent in the first baseline | “Works online and offline” can mean local features continue to work in either condition; connected-only features need a named owner-approved purpose |
| AI | No hosted AI API of any provider, remote inference or media upload | Absolute project constraint |
| Local data | Start without Room/AppSearch or a separate media index | Add a database/index only after a measured requirement and Phase 3 approval |
| Search | Start with permitted MediaStore metadata only; no saved history by default | Keeps search local and avoids duplicate sensitive indexes |
| Duplicate scan | Exact file matching with streaming SHA-256 as the conservative first option | Near-duplicate photo thresholds need labelled device tests; video-frame similarity is expensive |
| Image editing | Consider conventional non-ML adjustments before adding a model | Basic crop/rotate/light/colour tools have lower size and device risk |
| Background removal | Do not select a model until quality, licence, storage, RAM and target-device performance are measured | Research contains both a small/quality-limited option and a much larger model |
| Private Vault | Defer implementation until threat model, key lifecycle, recovery and device compatibility are approved | Security-critical; not equivalent to Hidden Album |
| Hidden Album | If approved, make it visibility-only and disclose that shared originals remain visible to other apps | Never describe it as encryption or secure storage |
| Recently Deleted | Prefer Android's user-confirmed MediaStore trash/restore on supported versions; defer app-managed older-version fallback until separately approved | Avoid unsafe copy/delete and uninstallation data-loss surprises |
| File operations | Use ownership-aware MediaStore/SAF APIs, provider capability checks and system consent | No silent overwrite, unsupported Move fallback or permanent deletion |
| App size | Measure actual release APK/AAB before setting an MB target | No reliable build baseline exists yet |
| Gallery performance | Start with MediaStore + platform thumbnails, bounded query/decode work and lazy Compose layouts; evaluate optional libraries only after profiling | Avoid full-resolution grid decodes, stale cached media and unnecessary dependencies; choose numeric budgets on the actual target device |
| Photo editing | Prefer a platform-first Bitmap/Canvas/Matrix/ColorMatrix pipeline, preview-sized decode and Save Copy; keep source immutable | Lower dependency/model cost than on-device ML, but final export memory, format fidelity, EXIF orientation and metadata privacy still require device tests |
| Video playback | Candidate: local foreground playback with lifecycle-bound Media3 player; release decoder when viewer closes | No background service, streaming module, or playback UX is approved; verify release size and codec compatibility in Phase 3 |

## 5. Suggested first-release staging — not approved

This is a conservative proposal to help prioritize the 23 backlog candidates. It does not change any CAND status.

### Proposed P0 — a usable local gallery foundation

- Permission onboarding for the selected Android support range, including denial and selected/partial access.
- Browse permitted local photos and videos.
- Full-screen photo viewing and local video playback.
- Basic media details where Android exposes them.
- Clear empty, loading, unavailable-media and permission states.
- Core operation with the network disabled; no AI API, upload, account or cloud dependency.

### Proposed P1 — everyday gallery organization

- CAND-001 Timeline, CAND-002 Albums/Folders and CAND-003 Favourites/Sorting after their exact UI/defaults are approved.
- CAND-004 offline metadata search with only the approved searchable fields.
- Basic non-destructive photo adjustments.
- Selected sharing/copy/rename/move actions only after the exact destination, ownership and consent rules are approved.

### Proposed P2 — advanced tools and higher-risk workflows
- CAND-023 Smart Delete full-screen photo triage (right = Keep/Skip; left = mark for review only; Undo and final reviewed queue before system trash). Candidate staging and exact scope remain an owner decision. Proposed staging is P2 because it depends on CAND-008 and destructive-action/permission/device verification; this is a recommendation, not owner approval.

- CAND-005 near-duplicate photo review and any video-frame similarity extension.
- CAND-006 Hidden Album, with the non-security disclosure and all-surface filtering.
- CAND-008 Recently Deleted, including the supported Android range and retention/fallback policy.
- CAND-013 advanced video editing, collage/slideshow, memories, widgets and smart categories.
- CAND-021 background removal and CAND-022 model-based enhancement only after model/device/size validation. CAND-012 conventional manual editing remains a separate pending candidate.

### Separate security gate

CAND-007 Private Vault should not be bundled into the first implementation batch until the owner approves its threat model, authenticator policy, minimum Android compatibility, Keystore fallback, encrypted streaming, backup/device-transfer exclusions, recovery export and original-file policy.

If the owner wants a different priority order, the backlog and acceptance criteria must be updated before implementation.

## 6. Owner decisions still needed to close Phase 1

| Decision ID | Required decision | Suggested starting point | Blocks |
|---|---|---|---|
| PH1-D01 | Full device gallery or user-selected media only? | Full gallery fits the product direction, but broad access triggers the Play declaration review; Photo Picker-only means a selected-item experience rather than continuous full-library browsing | Permission model, gallery promises and Play declaration |
| PH1-D02 | Minimum Android version and supported device matrix | Choose minSdk from actual device targets and required features; do not confuse it with targetSdk. If submitting to Google Play on 2026-12-26, the current new-app/update target requirement is API 36+ | Manifest, permissions, APIs and compatibility |
| PH1-D03 | First-release media scope | Photos and videos only; use SAF only for separately approved document/Downloads flows | Media queries and screens |
| PH1-D04 | First-release P0/P1/P2 list | Review the staged proposal in Section 5 | Phase 1 sign-off |
| PH1-D05 | What does “online mode” actually do? | No online-only function in the first release; keep all gallery tools local/offline | INTERNET permission and network architecture |
| PH1-D06 | Which image adjustments are required? | Start with crop, rotate, brightness/exposure, contrast and colour; decide advanced tools separately | Editor scope and acceptance tests |
| PH1-D07 | Background-removal quality/model delivery and CAND-022 enhancement task/model scope | Decide background-removal quality, task list (low-light/denoise/deblur/upscale), model licence, runtime, package/download size, exact handset limits and delivery policy | Model, storage, runtime and any model-download network exception |
| PH1-D08 | Recently Deleted scope and retention | Prefer system trash where supported; do not promise a fixed 30-day period; defer older-Android fallback unless approved | Delete/restore UX and data-loss policy |
| PH1-D09 | File-operation scope | Select the required actions and destinations individually; retain source-preserving copy and explicit consent | MediaStore/SAF flows |
| PH1-D10 | Hidden Album versus Private Vault | Keep them separate; Hidden Album is not security; Vault gets a separate threat-model approval | Privacy wording and security architecture |
| PH1-D11 | Timeline, Albums and Search defaults | Decide home screen, grouping, folder hierarchy, filters, matching and history | Phase 2 screen design |
| PH1-D13 | Smart Delete scope and safety flow | Review [Smart Delete Owner Decision Brief](SMART_DELETE_OWNER_DECISIONS.md) and explicitly accept/revise SD-OD-01 through SD-OD-11: media type, accessible MediaStore scope, filters, sort order, favourites/protected groups, pause/resume, batch queue commit, storage estimate, API 30+ trash boundary, SAF scope and priority. All recommended defaults remain proposals until the owner decides. | Phase 2 UX, CAND-008 integration and acceptance approval |
| PH1-D12 | Distribution target | Decide Google Play, private APK distribution or both. For Play new-app/update submissions, current target API is 36+ from 2026-08-31; re-check at submission | Permission declarations, signing and release checks |

The target handset mentioned in the repository research is a test target, not by itself a complete Android compatibility matrix. The minimum supported API (minSdk) and distribution route must still be selected. A Google Play targetSdk requirement does not force minSdk to the same API level.

### Platform-policy facts checked 2026-12-26

- Android 13 / API 33 introduced separate `READ_MEDIA_IMAGES` and `READ_MEDIA_VIDEO` permissions for apps targeting API 33+.
- Android 14 / API 34 introduced Selected Photos Access; a custom gallery picker must explicitly handle partial access/reselection and `READ_MEDIA_VISUAL_USER_SELECTED`.
- On Android 16 / API 36, when the app targets API 36+, app-owned media can be preselected in the selected-media dialog but users may deselect it, revoking access.
- Google Play requires API 36+ for new app and app-update submissions from 2026-08-31. This applies to Play submission, not the minimum Android version on a user's phone.

Official source links and the full permission test matrix are recorded in [Android media access research](research/ANDROID_MEDIA_ACCESS.md) and [Acceptance Criteria](ACCEPTANCE_CRITERIA.md). These facts do not choose PH1-D01, PH1-D02 or PH1-D12.

## 7. Phase 1 exit conditions

Phase 1 can close only after all of the following are true:

- The owner has reviewed the staged first-release proposal and confirmed or replaced the P0/P1/P2 list.
- Full-gallery versus selected-media access and the minimum supported Android version are defined.
- Exact online-only functionality is named, or the first release is explicitly approved to have no online-only feature.
- CAND-012 exact photo editor controls, output format, EXIF metadata allowlist, memory/quality criteria and Save Copy UX are approved or explicitly deferred.
- CAND-021 background-removal and CAND-022 model-based enhancement scope, model choice/delivery and device/size limits are resolved or explicitly deferred.
- Required file actions, Recently Deleted policy and media-scope boundaries are defined.
- Vault and Hidden Album have separate, honest security expectations.
- Each approved first-release feature has a stable requirement ID and testable acceptance criteria.
- The permissions, privacy, dependency, model-size and rollback risks are recorded.
- For PH1-D13, the owner explicitly resolves SD-OD-01 through SD-OD-11 in the Smart Delete Owner Decision Brief; a recommendation is not approval.
- The owner explicitly approves the first-release scope.

A proposal or a completed research document cannot satisfy owner approval. Until the exit conditions are met, Phase 1 remains IN PROGRESS and Phase 2/3/4 must not start.

## 8. Next work sequence

1. Review this document and accept, reject or revise the proposed release stages and PH1-D01 through PH1-D13, using the [Smart Delete Owner Decision Brief](SMART_DELETE_OWNER_DECISIONS.md) for SD-OD-01 through SD-OD-11.
2. Update Product Requirements, Feature Backlog, Decisions and Acceptance Criteria with only the confirmed choices.
3. Update the Master Plan and mark Phase 1 exit items complete only when evidence/approval exists.
4. Start Phase 2 UX after explicit Phase 1 approval.
5. Start architecture and implementation only after their own approval gates.

## 9. Related source-of-truth documents

- [Master Plan](MASTER_PLAN.md)
- [Phase 1 Plan](PHASE_1_PLAN.md)
- [Product Requirements](PRODUCT_REQUIREMENTS.md)
- [Feature Backlog](FEATURE_BACKLOG.md)
- [Feature Feasibility](FEATURE_FEASIBILITY.md)
- [Acceptance Criteria](ACCEPTANCE_CRITERIA.md)
- [Android media access research](research/ANDROID_MEDIA_ACCESS.md)
- [On-device image tools research](research/ON_DEVICE_IMAGE_TOOLS.md)
- [Photo Editing Pipeline research](research/PHOTO_EDITING_PIPELINE.md)
- [Video editing research](research/VIDEO_EDITING_TOOLS.md)
- [Private Vault security research](research/PRIVATE_VAULT_SECURITY.md)
- [Recently Deleted research](research/RECENTLY_DELETED_AND_TRASH.md)
- [File operations research](research/FILE_OPERATIONS.md)
- [Smart Delete swipe triage research](research/SMART_DELETE.md)
- [Smart Delete Owner Decision Brief](SMART_DELETE_OWNER_DECISIONS.md)
- [Smart Delete acceptance criteria and verification matrix](ACCEPTANCE_CRITERIA.md#18-smart-delete-candidate-verification-cand-023-pending)
- [Work Tree](WORK_TREE.md)
- [Feature & Tool Tree](FEATURE_TOOL_TREE.md)
- [AI Studio Blueprint](AI_STUDIO_BLUEPRINT.md)
- [AI Studio Super Prompt](../prompts/07_AI_STUDIO_SUPER_PROMPT.md)
- [Tool Build Prompts](../prompts/08_TOOL_BUILD_PROMPTS.md)
- [Sticky Liquid Glass UI Prompt](../prompts/09_STICKY_LIQUID_GLASS_UI_PROMPT.md)
- [Commands and Rules](../prompts/10_COMMANDS_AND_RULES.md)

---
**Completion note:** This document advances Phase 1 planning only. All app/runtime/build checks remain NOT RUN; no feature is approved by this proposal.
