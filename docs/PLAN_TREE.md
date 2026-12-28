# MARK 34 — Leaf Gallery Plan Tree

**Updated:** 2026-12-28  
**Status:** Phase 0 `[COMPLETE]` · Phase 1 `[IN PROGRESS]` · Phases 2–6 `[LOCKED / NOT STARTED]`  
**Note:** Status badges reflect verified repository state only. No Android source/Gradle exists yet; all build, lint, test, privacy-binary and device checks remain **`NOT RUN`**.

```text
MARK 34 — LEAF GALLERY
│
├── PHASE 0 — Repository & Documentation Baseline [COMPLETE]
│   ├── Project isolation (Leaf Gallery only; separate from MARK 32 / Class Hub) [COMPLETE]
│   ├── Governance baseline (AGENTS.md, PROJECT_SAFETY_RULES.md, MARK-UNIVERSAL-CHANGE-CONTROL.md) [COMPLETE]
│   └── Canonical docs/CHANGELOG.md & initial docs/ + prompts/ structure [COMPLETE]
│
├── PHASE 1 — Requirements Discovery & Approval [IN PROGRESS]
│   ├── P1.1 Lock confirmed requirements & constraints (FR-001..FR-010, NFR-001, UI-001) [CONFIRMED]
│   ├── P1.2 Capture feature ideas as Pending/Requested candidates (CAND-001..CAND-023) [DOCUMENTED — PENDING]
│   ├── P1.3 Define behaviour, safety boundaries & edge cases [RESEARCH COMPLETE]
│   ├── P1.4 Define Android media permission/access model [RESEARCH COMPLETE — DECISIONS OPEN]
│   │   └── Android 13–16 partial/reselection + Play target API 36 research [UPDATED 2026-12-26; PH1-D01/D02/D12 OPEN]
│   ├── P1.5 Assess local feasibility, privacy, dependencies and size [RESEARCH COMPLETE — APPROVAL PENDING]
│   │   ├── On-device image/video tools (CAND-013, CAND-021, CAND-022) [RESEARCH COMPLETE — PENDING]
│   │   ├── Private Vault threat model, key recovery & app-private storage (CAND-007) [RESEARCH COMPLETE — SECURITY GATE]
│   │   ├── Recently Deleted, MediaStore trash/restore & permanent-delete protection (CAND-008) [RESEARCH COMPLETE — PENDING]
│   │   ├── Timeline, albums/folders, favourites and sorting (CAND-001/002/003) [RESEARCH COMPLETE — PENDING]
│   │   ├── Offline local metadata search (CAND-004) [RESEARCH COMPLETE — PENDING]
│   │   ├── Duplicate/similar media detection (CAND-005) [RESEARCH COMPLETE — PENDING]
│   │   ├── Hidden Album visibility & non-security boundary (CAND-006) [RESEARCH COMPLETE — PENDING]
│   │   ├── File actions: MediaStore/SAF ownership, consent, copy/move/share/delete (CAND-009) [RESEARCH COMPLETE — PENDING]
│   │   ├── Smart Delete swipe triage, Undo, review queue & system-trash safety (CAND-023) [RESEARCH COMPLETE — PENDING]
│   │   ├── Local gallery performance, thumbnails, lazy grid & video playback lifecycle (CAND-010/011) [RESEARCH COMPLETE — PENDING]
│   │   └── Platform-first non-destructive offline photo editing/export (CAND-012) [RESEARCH COMPLETE — PENDING]
│   ├── Blueprint, Trees & AI Studio Prompt Kit [DOCUMENTATION READY — NOT IMPLEMENTATION APPROVAL]
│   │   ├── Complete tree suite (FILE_TREE, WORK_TREE, PLAN_TREE, PROMPT_TREE, FEATURE_TOOL_TREE) [READY]
│   │   ├── AI Studio Blueprint (docs/AI_STUDIO_BLUEPRINT.md) [READY]
│   │   └── Expanded prompt kit (prompts/00..10 incl. Super Prompt, Tool Prompts & Sticky Liquid Glass UI) [READY]
│   ├── Phase 1 gap analysis & proposed release staging [READY FOR OWNER REVIEW]
│   │   └── Smart Delete Owner Decision Brief: SD-OD-01 through SD-OD-11 [OWNER DECISION PENDING]
│   ├── P1.6 Prioritize P0/P1/P2/Security-Gate/Out-of-Scope & resolve PH1-D01..PH1-D13 [OWNER DECISION PENDING]
│   ├── P1.7 Obtain explicit first-release owner sign-off [OWNER DECISION PENDING]
│   └── Testability deliverables
│       └── Draft Acceptance Criteria & verification matrix (SD-01..SD-14 + FR/CAND checks) [DRAFT — ALL NOT RUN]
│
├── PHASE 2 — Product & UX Design [LOCKED — AFTER PHASE 1]
│   ├── Navigation graph & approved screen inventory [NOT STARTED]
│   ├── iPhone-inspired calm, simple-yet-refined Sticky Liquid Glass UI system [DIRECTION REFINED; TOKENS NOT APPROVED]
│   │   └── Sticky translucent top bar, detached bottom glass capsule pill, sticky date headers, frosted sheets & blur fallback
│   ├── User journeys & wireframes for approved screens [NOT STARTED]
│   └── Permission, partial-access, empty, loading, error & destructive-action states [NOT STARTED]
│
├── PHASE 3 — Technical Architecture [LOCKED — AFTER PHASE 2]
│   ├── Kotlin + Jetpack Compose (single Activity, single module; no Rust/NDK in v1) [RECOMMENDED — NOT LOCKED]
│   ├── minSdk / targetSdk (API 36+ if Play) / compileSdk & package confirmation [OPEN]
│   ├── MediaStore/ContentResolver, permission lifecycle & backup/D2D exclusion rules [NOT STARTED]
│   └── Minimal dependency, zero-network, privacy & app-size review (no DB by default) [NOT STARTED]
│
├── PHASE 4 — Approved Feature Implementation [LOCKED — AFTER PHASE 3]
│   ├── Wave 0–1: Permission onboarding & core local media browse/view/playback [NOT RUN]
│   ├── Wave 2–3: Approved P1 organization, conventional editor & file operations [NOT RUN]
│   ├── Wave 4–5: Approved P2 Recently Deleted, Smart Delete, duplicates & Hidden Album [NOT RUN]
│   └── Wave 6: CAND-007 Private Vault [SEPARATE SECURITY GATE — NOT RUN]
│
├── PHASE 5 — Quality, Privacy & Compatibility [NOT STARTED]
│   ├── Clean Gradle build, lint, unit & instrumentation tests [NOT RUN]
│   ├── Android 13–16 permission, partial-access & revocation matrix [NOT RUN]
│   ├── Offline/airplane-mode, zero-key & all-provider no-AI-API audit [NOT RUN]
│   ├── Sticky Liquid Glass blur/fallback, performance, memory & TalkBack checks [NOT RUN]
│   ├── Verify all applicable docs/ACCEPTANCE_CRITERIA.md items [NOT RUN]
│   └── R8/resource shrinking, measured APK/AAB size & physical-device testing [NOT RUN]
│
└── PHASE 6 — Release [NOT STARTED]
    ├── Version, Play declarations (if applicable) & signing review [NOT RUN]
    ├── Optimized signed artifact (APK/AAB) [NOT RUN]
    ├── Install exact tested APK on physical device & smoke-test [NOT RUN]
    └── SHA-256 checksum, measured size, docs/CHANGELOG.md & owner approval [NOT RUN]
```

## Gate rules

1. **Phase 1 → Phase 2:** Explicit owner approval of `PH1-D01`–`PH1-D13`, `SD-OD-01`–`SD-OD-11`, and the first-release P0/P1/P2 list.
2. **Phase 2 → Phase 3:** Approval of the screen inventory, wireframes, and calm Sticky Liquid Glass visual tokens/fallbacks.
3. **Phase 3 → Phase 4:** Approval of SDK levels, package name, architecture, storage/backup rules and dependency list before generating/writing Android code.
4. **Phase 4 → Phase 5 → Phase 6:** Only approved FR IDs implemented; Phase 5 supplies honest `PASS`/`FAIL`/`NOT RUN` evidence; Phase 6 requires physical-device verification and explicit owner release approval.

**Current snapshot (2026-12-28):** Phase 1 research, gap analysis, tree suite, AI Studio blueprint and prompt kit (`prompts/00`–`10`) are prepared. `PH1-D01`–`PH1-D13`, `SD-OD-01`–`SD-OD-11`, and first-release sign-off remain **open**. `CAND-001`–`CAND-023` remain **Pending/Requested**, and all build/runtime/device checks remain **`NOT RUN`**.

## Related documents & prompt kit

- **Trees:** [File Tree](FILE_TREE.md) · [Work Tree](WORK_TREE.md) · [Prompt Tree](PROMPT_TREE.md) · [Feature & Tool Dependency Tree](FEATURE_TOOL_TREE.md)
- **Plans & governance:** [Master Plan](MASTER_PLAN.md) · [Phase 1 Plan](PHASE_1_PLAN.md) · [Phase 1 Gap Analysis](PHASE_1_GAP_ANALYSIS.md) · [Smart Delete Owner Decisions](SMART_DELETE_OWNER_DECISIONS.md) · [Product Requirements](PRODUCT_REQUIREMENTS.md) · [Feature Backlog](FEATURE_BACKLOG.md) · [Acceptance Criteria](ACCEPTANCE_CRITERIA.md) · [Decisions](DECISIONS.md)
- **AI Studio blueprint & prompts:** [AI Studio Blueprint](AI_STUDIO_BLUEPRINT.md) · [Prompts README](../prompts/README.md) · [07 Super Prompt](../prompts/07_AI_STUDIO_SUPER_PROMPT.md) · [08 Tool Build Prompts](../prompts/08_TOOL_BUILD_PROMPTS.md) · [09 Sticky Liquid Glass UI Prompt](../prompts/09_STICKY_LIQUID_GLASS_UI_PROMPT.md) · [10 Commands & Rules](../prompts/10_COMMANDS_AND_RULES.md)
