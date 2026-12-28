# MARK 34 — Leaf Gallery Master Plan

**Product:** Leaf Gallery (locked) | **ID:** MARK 34  
**Platform:** Native Android | **Build environment:** Google AI Studio  
**Stack:** Kotlin + Jetpack Compose  
**Runtime:** Dual online/offline direction; core gallery and approved local tools operate offline; no AI API of any provider.

## 1. Goal

A reliable, lightweight gallery for local photos/videos. No login, cloud backup, automatic upload, API keys, AI APIs or remote runtime dependency.

## 2. Non-negotiable principles

- No AI API from any provider: Gemini, OpenAI, Claude, Groq, OpenRouter, Hugging Face or other hosted AI services.
- No remote AI processing, backend, API keys or credentials.
- No cloud backup, account, automatic upload, analytics, ads or telemetry.
- No INTERNET permission/network client by default.
- Support both online and offline operating conditions; the core gallery and every approved local feature run offline.
- Built-in photo enhancement and background removal are requested, preferably offline and processed on-device only.
- Exact online-only functions remain open; they must be named non-AI features and separately approved.
- On-device ML requires model/device/size/licence assessment; no model is selected yet.
- Liquid Glass-inspired UI is the user-confirmed visual direction, with accessible low-cost fallbacks.
- Private Vault / Hidden Photos / biometric lock and Recently Deleted / Restore / Permanent Delete Protection are requirements-discovery candidates; encryption/recovery and trash expiry/platform fallback risks must be resolved before approval.
- Minimize dependencies/assets; keep package size small.
- Kotlin + Compose in AI Studio; no Rust/NDK in the first release.
- MARK 34 remains isolated from every other MARK project.

## 3. Phases

### Phase 0 — Repository/docs baseline
- [x] Verify repository and inspect original files.
- [x] Establish rules and documentation.

### Phase 1 — Requirements discovery
- [x] Record local media/no-login/no-cloud requirements.
- [x] Record no AI API of any provider.
- [x] Record offline and minimum-size constraints.
- [x] Prepare Phase 1 plan, file tree, plan tree and prompt tree.
- [x] Research Kotlin vs Rust / AI Studio.
- [x] Research Android media permissions and Play photo/video permission policy.
- [x] Refresh Android 13–16 full/partial/reselection behaviour and Google Play target API 36 requirement as of 2026-12-26 (research only; access mode, minSdk and distribution remain owner decisions).
- [x] Research local gallery paging, thumbnails, bitmap memory, Compose lazy-grid performance and in-app video player lifecycle (documentation only; dependencies and CAND-010/011 remain Pending).
- [x] Research a platform-first, non-destructive offline photo editor pipeline for CAND-012; editor scope and dependencies remain Pending.
- [x] Prepare preliminary local feature feasibility matrix.
- [x] Draft acceptance criteria and verification matrix for confirmed requirements.
- [x] Capture dual online/offline direction and on-device image enhancement/background-removal requests.
- [x] Research candidate image models, licences, sizes and device-verification limits.
- [x] Refresh CAND-021/022 research with U²-Netp/U²-Net/ORMBG, task-specific enhancement candidates, current LiteRT CompiledModel/Play-services runtime guidance and NNAPI deprecation (research only; no model, runtime or dependency selected).
- [x] Research built-in offline video editing options, codec/trim risks and dependency evaluation.
- [x] Record Liquid Glass UI direction and research Android blur fallbacks/performance.
- [x] Capture owner UI refinement: iPhone-inspired calm, simple-yet-refined Sticky Liquid Glass UI direction (`D-031`; final tokens and screens remain Phase 2).
- [x] Research private vault storage, Keystore, biometric authentication and recovery risks.
- [x] Extend CAND-007 research for authenticated encryption, authenticator API compatibility, hardware security levels, streaming large files, backup/D2D exclusion and recovery-export risks (CAND-007 remains Pending).
- [x] Research Recently Deleted, MediaStore trash/restore, expiry metadata and older-Android fallback risks.
- [x] Research timeline/date fields, folder/album grouping, provider sorting and local favourites feasibility (CAND-001/002/003; all remain Pending).
- [x] Research offline metadata search fields, safe ContentResolver query patterns, AppSearch trade-offs and search privacy (CAND-004 remains Pending).
- [x] Research exact duplicate hashing, photo perceptual hashes, safe review behaviour and video-similarity trade-offs (CAND-005 remains Pending).
- [x] Research app-local Hidden Album visibility markers, .nomedia/MediaStore-flag risks, backup exclusion and Private Vault distinction (CAND-006 remains Pending).
- [x] Research CAND-009 MediaStore ownership/consent, SAF provider capabilities, safe copy/move/rename, content-URI sharing and trash/permanent-delete boundaries (CAND-009 remains Pending).
- [x] Research CAND-023 Smart Delete swipe triage, review queue, undo and Android system-trash safety (CAND-023 remains Pending; implementation not approved).
- [x] Prepare the [Smart Delete Owner Decision Brief](SMART_DELETE_OWNER_DECISIONS.md) with eleven non-binding defaults for explicit owner review.
- [x] Prepare a Phase 1 gap analysis and non-binding proposed first-release staging for owner review.
- [x] Add complete documentation/blueprint suite: [Work Tree](WORK_TREE.md), [Feature & Tool Tree](FEATURE_TOOL_TREE.md), [AI Studio Blueprint](AI_STUDIO_BLUEPRINT.md), and prompt kit `prompts/07`–`10` (`D-032`; documentation only — zero feature, permission, or code approvals implied).
- [ ] Resolve the owner decisions and confirm the exact first-release P0/P1/P2 scope; do not infer approval from the proposal.
- [ ] Capture remaining user ideas and define exact online-only functions.
- [ ] Define enhancement operations, background-removal quality and model/package size/delivery.
- [ ] Define exact behaviours and acceptance criteria for each approved first-release feature.
- [ ] Resolve media types/actions and permission edge cases.
- [ ] Decide Recently Deleted source scope, system expiry display, old-Android fallback, retention and permanent-delete confirmation.
- [ ] Prioritize P0/P1/P2.
- [ ] Obtain first-release approval.

**Exit:** testable first-release scope and explicit user approval.

### Phase 2 — Product/UX
- [ ] Navigation/screens, user flows and wireframes.
- [ ] Liquid Glass visual system, adaptive blur and accessible/performance fallbacks.
- [ ] Permission/empty/loading/error states.
- [ ] Accessibility/responsive review.
- [ ] User approval.

### Phase 3 — Architecture
- [ ] Kotlin/Compose single Activity/module.
- [ ] MediaStore/ContentResolver and permission model.
- [ ] Local data lifecycle.
- [ ] Minimal dependency and privacy audit.
- [ ] Release optimization and size baseline.
- [ ] User approval.

### Phase 4 — Implementation
- [ ] Permission onboarding.
- [ ] Local media browse/view.
- [ ] Approved tools only.
- [ ] Offline/error handling.

### Phase 5 — Quality/privacy
- [ ] Build, lint, unit and device tests.
- [ ] Permission/partial-access matrix.
- [ ] Network-disabled and no-AI-API audit.
- [ ] Performance/crash tests.
- [ ] APK/AAB size measure.
- [ ] Verify release against [Acceptance Criteria](ACCEPTANCE_CRITERIA.md).
- [ ] Real-device verification.

### Phase 6 — Release
- [ ] Identity/signing/version check.
- [ ] Optimized artifact.
- [ ] Install/test exact APK.
- [ ] Checksum/size and user approval.

## 4. Planning documents

- [Phase 1 plan](PHASE_1_PLAN.md)
- [Phase 1 gap analysis and proposed baseline](PHASE_1_GAP_ANALYSIS.md)
- [Acceptance criteria](ACCEPTANCE_CRITERIA.md)
- [File tree](FILE_TREE.md)
- [Plan tree](PLAN_TREE.md)
- [Prompt tree](PROMPT_TREE.md)
- [Work tree](WORK_TREE.md)
- [Feature & Tool tree](FEATURE_TOOL_TREE.md)
- [AI Studio blueprint](AI_STUDIO_BLUEPRINT.md)
- [Feature feasibility](FEATURE_FEASIBILITY.md)
- [On-device image tools research](research/ON_DEVICE_IMAGE_TOOLS.md)
- [Built-in offline video tools research](research/VIDEO_EDITING_TOOLS.md)
- [Private Vault security research](research/PRIVATE_VAULT_SECURITY.md)
- [Recently Deleted and Trash research](research/RECENTLY_DELETED_AND_TRASH.md)
- [Albums, Timeline and Sorting research](research/ALBUMS_TIMELINE_SORTING.md)
- [Local Gallery Performance research](research/LOCAL_GALLERY_PERFORMANCE.md)
- [Photo Editing Pipeline research](research/PHOTO_EDITING_PIPELINE.md)
- [Offline Local Search research](research/LOCAL_SEARCH.md)
- [Duplicate Detection research](research/DUPLICATE_DETECTION.md)
- [Hidden Album research](research/HIDDEN_ALBUM.md)
- [File Operations research](research/FILE_OPERATIONS.md)
- [Smart Delete swipe triage research](research/SMART_DELETE.md)
- [Smart Delete Owner Decision Brief](SMART_DELETE_OWNER_DECISIONS.md)
- [Liquid Glass UI design system](decisions/UI_DESIGN_SYSTEM.md)
- [AI Studio prompts](../prompts/README.md)
  - [AI Studio super prompt](../prompts/07_AI_STUDIO_SUPER_PROMPT.md)
  - [Tool build prompts](../prompts/08_TOOL_BUILD_PROMPTS.md)
  - [Sticky Liquid Glass UI prompt](../prompts/09_STICKY_LIQUID_GLASS_UI_PROMPT.md)
  - [Commands and rules](../prompts/10_COMMANDS_AND_RULES.md)
- [Technology assessment](decisions/TECH_STACK.md)

## 5. Reporting

Report changed files/commit, dependency/manifest changes, no-AI-API/network audit, build/lint/tests, measured size and limitations. Never state a planned task is complete.


## 6. Universal change-control and consolidated PR rule — 2026-12-19

Follow root `MARK-UNIVERSAL-CHANGE-CONTROL.md` for every MARK 34 requirement, plan/backlog/decision, source/UI, media permission, file operation, test, dependency, build, configuration, signing, release and deployment change. The existing `docs/CHANGELOG.md` remains the sole active append-only audit register. Each coherent batch records requester/actor/IST time, reason, before/after behavior, affected feature/screen, exact files, PASS/FAIL/NOT RUN checks, branch/commit/PR, deployment/artifact status, approval, rollback and remaining risks. Related implementation, plan, acceptance tests and log entry must be grouped in one PR; reuse a matching open PR. Do not open PRs per file or tiny fix. A single GitHub PR cannot span independent repositories. Preserve pending first-release approvals, offline/no-network-by-default, no AI API, no login/cloud backup/upload and native Android safety gates.
