# MARK 34 — Leaf Gallery Work Tree

**Project:** Leaf Gallery — MARK 34  
**Repository:** `thevloger2024/mark34`  
**Updated:** 2026-12-28  
**Governance:** Follows [`MARK-UNIVERSAL-CHANGE-CONTROL.md`](../MARK-UNIVERSAL-CHANGE-CONTROL.md), [`PROJECT_SAFETY_RULES.md`](../PROJECT_SAFETY_RULES.md), and [`AGENTS.md`](../AGENTS.md).

This document defines **how work is branched, staged, sequenced, reviewed and handed off** between documentation planning, Google AI Studio Android generation, local verification, and pull-request integration. All Phase 2–6 implementation and runtime steps remain **NOT STARTED / NOT RUN**.

---

## 1. Git Worktree & Branching Tree

`main` is the protected baseline branch. Never push directly to `main`, never force-push, and never commit raw AI Studio ZIP exports, local caches, signing material or private media into the repository.

```text
thevloger2024/mark34 (single isolated repository — never mix with other MARK projects)
│
├── main [PROTECTED — reviewed PR merges only]
│   └── Baseline documentation, canonical docs/CHANGELOG.md, approved code after Phase 4+
│
├── Active coherent batch branch (one consolidated branch + one PR per batch)
│   ├── docs/mark34-complete-blueprint-20261228   [CURRENT — docs/trees/blueprint/prompts only]
│   ├── feat/leaf-p0-baseline-YYYYMMDD            [FUTURE — after Phase 1, 2 & 3 sign-off]
│   ├── feat/leaf-p1-organization-YYYYMMDD        [FUTURE — after P1 scope approval]
│   ├── feat/leaf-p1-editor-fileops-YYYYMMDD      [FUTURE — after PH1-D06/D09 approval]
│   ├── feat/leaf-p2-trash-smartdelete-YYYYMMDD   [FUTURE — after CAND-008 & SD-OD-01..11 approval]
│   ├── feat/leaf-p2-duplicates-hidden-YYYYMMDD   [FUTURE — after CAND-005/006 & PH1-D10 approval]
│   └── sec/leaf-vault-YYYYMMDD                   [GATED — separate threat-model & crypto review]
│
└── Local Staging Area [OUTSIDE active Git repo / NEVER committed raw]
    └── ../mark34-staging/
        ├── aistudio-export-YYYYMMDD.zip          # Raw ZIP downloaded from AI Studio Build mode
        ├── unpacked-export/                      # Extracted project inspected before copying
        └── diff-notes/                           # Manifest, dependency, permission & file-diff review
```

### Branching & PR batching rules
1. **One consolidated branch and PR per coherent batch.** Reuse an existing open PR covering the same scope instead of opening duplicates.
2. **Never open one PR per file** or push tiny unreviewed commits piecemeal.
3. **Repository isolation:** A GitHub PR belongs to `thevloger2024/mark34` only; never import MARK 32 / Class Hub files or span repositories.
4. **Preserve canonical docs:** `docs/` and `prompts/` are authoritative. When importing AI Studio output, copy only reviewed Android files into the agreed app folder without overwriting `docs/`, `prompts/` or root governance files.
5. **Append-only audit register:** Before opening/merging the consolidated PR, append exactly one complete `MARK34-YYYYMMDD-NN` entry to `docs/CHANGELOG.md` listing every added, modified and deleted path.

---

## 2. Operational Work Breakdown Structure (WBS)

Every phase has an explicit **Entry Gate** and **Exit Gate**. Work in a later phase must not start until the preceding exit gate is satisfied with recorded owner approval or test evidence.

```text
MARK 34 OPERATIONAL WBS
│
├── PHASE 0 — Repository & Documentation Baseline [COMPLETE]
│   ├── Entry Gate: Repository initialized and isolated as Leaf Gallery (MARK 34)
│   ├── Work Packages: Governance rules, safety rules, change control, initial docs & prompt skeleton
│   └── Exit Gate: Baseline committed on main; docs/CHANGELOG.md active [SATISFIED]
│
├── PHASE 1 — Requirements Discovery & Approval [IN PROGRESS]
│   ├── Entry Gate: Phase 0 complete
│   ├── Work Packages:
│   │   ├── WP-1.1  Confirm baseline requirements (FR-001..FR-010, NFR-001, UI-001) [CONFIRMED]
│   │   ├── WP-1.2  Technical research suite (13 docs under docs/research/) [RESEARCH COMPLETE]
│   │   ├── WP-1.3  Gap analysis, Trees, AI Studio Blueprint & Prompt Kit 00–10 [DOCS READY]
│   │   ├── WP-1.4  Resolve PH1-D01..PH1-D13 (incl. SD-OD-01..SD-OD-11) [OWNER DECISION PENDING]
│   │   └── WP-1.5  Freeze P0/P1/P2/Security-Gate scope & CAND-012 vs CAND-022 split [PENDING]
│   └── Exit Gate: Explicit owner sign-off on PH1-D01..PH1-D13, SD-OD-01..SD-OD-11 & first-release scope
│
├── PHASE 2 — Product & UX Design [LOCKED — AFTER PHASE 1]
│   ├── Entry Gate: Phase 1 Exit Gate signed off
│   ├── Work Packages:
│   │   ├── WP-2.1  Navigation graph & approved screen inventory
│   │   ├── WP-2.2  iPhone-inspired calm Sticky Liquid Glass tokens, blur radius & fallback spec
│   │   ├── WP-2.3  Wireframes for approved screens (permission/empty/loading/error/destructive)
│   │   └── WP-2.4  Accessibility spec (contrast over photos, TalkBack, font scaling, reduced motion)
│   └── Exit Gate: Owner approves UI tokens, screen flows, copy honesty & fallback rules
│
├── PHASE 3 — Technical Architecture [LOCKED — AFTER PHASE 2]
│   ├── Entry Gate: Phase 2 Exit Gate signed off
│   ├── Work Packages:
│   │   ├── WP-3.1  Confirm minSdk / targetSdk (API 36+ if Play) / compileSdk & package name
│   │   ├── WP-3.2  Confirm Kotlin + Compose versions, minimal dependency list & zero-network boundary
│   │   ├── WP-3.3  Confirm local storage design (no DB by default), backup/D2D exclusion XML rules
│   │   └── WP-3.4  Approve Smart Delete session policy & separate CAND-007 security design if selected
│   └── Exit Gate: Written architecture approval in docs/DECISIONS.md before coding begins
│
├── PHASE 4 — Approved Feature Implementation [LOCKED — AFTER PHASE 3]
│   ├── Entry Gate: Phase 3 Exit Gate signed off + prompts/00 & 01 verified
│   ├── Work Packages (see Wave 0..6 in docs/FILE_TREE.md):
│   │   ├── WP-4.0  Baseline shell & Sticky Liquid Glass core surfaces (Wave 0) [NOT RUN]
│   │   ├── WP-4.1  Core P0 permissions, MediaStore browse, viewer & video playback (Wave 1) [NOT RUN]
│   │   ├── WP-4.2  P1 timeline, albums, favourites/sort & offline search (Wave 2) [NOT RUN]
│   │   ├── WP-4.3  P1 conventional photo editor & approved file operations (Wave 3) [NOT RUN]
│   │   ├── WP-4.4  P2 Recently Deleted & Smart Delete swipe triage (Wave 4) [NOT RUN]
│   │   ├── WP-4.5  P2 duplicates & Hidden Album (Wave 5) [NOT RUN]
│   │   └── WP-4.6  Private Vault (Wave 6 — separate Security Gate only) [GATED / NOT RUN]
│   └── Exit Gate: Only approved FRs implemented; each wave passes privacy & build checks
│
├── PHASE 5 — Quality, Privacy & Compatibility [NOT STARTED]
│   ├── Entry Gate: Target release wave(s) implemented on feature branch
│   ├── Work Packages:
│   │   ├── WP-5.1  Clean Gradle build, lint, unit tests & instrumented tests [NOT RUN]
│   │   ├── WP-5.2  Android 13–16 permission matrix (full/partial/reselect/revoke/resume) [NOT RUN]
│   │   ├── WP-5.3  All-provider no-AI-API, zero-key, zero-INTERNET & offline airplane-mode audit [NOT RUN]
│   │   ├── WP-5.4  Sticky Liquid Glass scroll/blur/fallback, thermal, memory & TalkBack audit [NOT RUN]
│   │   ├── WP-5.5  R8 shrinking, resource optimization & measured APK/AAB size baseline [NOT RUN]
│   │   └── WP-5.6  Physical target-handset + lower-capability device testing [NOT RUN]
│   └── Exit Gate: All applicable ACCEPTANCE_CRITERIA.md items evidenced honestly (zero blocking FAIL)
│
└── PHASE 6 — Release [NOT STARTED]
    ├── Entry Gate: Phase 5 Exit Gate passed + explicit owner release approval
    ├── Work Packages:
    │   ├── WP-6.1  Version code/name, Play declaration check (if Play) & signing review [NOT RUN]
    │   ├── WP-6.2  Generate optimized signed APK/AAB & record SHA-256 + exact sizes [NOT RUN]
    │   ├── WP-6.3  Install exact release artifact on physical device & smoke-test [NOT RUN]
    │   └── WP-6.4  Final docs/CHANGELOG.md record, PR merge & release archive [NOT RUN]
    └── Exit Gate: Owner sign-off on exact tested artifact checksum and release notes
```

---

## 3. Google AI Studio Handoff Workflow Tree

Use this exact sequence whenever generating or updating Android code from Google AI Studio (note: verify whether GitHub export is available in the current AI Studio Android Build UI; ZIP export into `../mark34-staging/` is the safe fallback):

```text
AI STUDIO HANDOFF LOOP (per approved wave — never run before Phase 3 approval)
│
├── Step 1: Prepare Prompt
│   └── Combine prompts/00_MASTER_CONTEXT.md + selected wave prompt (02 / 03 / 07 / 08 / 09)
│       and paste ONLY the approved FR IDs, package name and exclusions.
│
├── Step 2: Generate & Export [NOT RUN]
│   ├── Path A (preferred safe fallback): Download ZIP → ../mark34-staging/aistudio-export-YYYYMMDD.zip
│   └── Path B (only if UI supports & target confirmed): Inspect AI Studio GitHub export diff on feature branch
│
├── Step 3: Stage & Diff Outside Active App Tree [NOT RUN]
│   ├── Unpack ZIP to ../mark34-staging/unpacked-export/
│   ├── Compare against existing app/ tree and docs/FILE_TREE.md
│   └── Reject stray demo media, AI SDKs, cloud configs, unused files or overwrites of docs/ & prompts/
│
├── Step 4: Privacy, Permission & Manifest Audit (prompts/04) [NOT RUN]
│   ├── Confirm ZERO INTERNET permission & ZERO network clients (unless explicitly approved)
│   ├── Confirm ZERO AI APIs (Gemini, OpenAI, Claude, Groq, OpenRouter, HF, Firebase AI Logic, etc.)
│   ├── Confirm ZERO API keys/secrets, login, analytics, ads, telemetry or Rust/NDK
│   └── Confirm backup_rules.xml / data_extraction_rules.xml & least-privilege media permissions
│
├── Step 5: Automated Build, Lint & Tests (prompts/05 & prompts/10) [NOT RUN]
│   ├── Clean Gradle assembleDebug, lintDebug, testDebugUnitTest
│   └── Instrumented / offline airplane-mode / permission-revocation tests
│
├── Step 6: Physical Device & UI Check [NOT RUN]
│   ├── Install built APK on target handset (+ lower-capability device where available)
│   ├── Check Sticky Liquid Glass blur/fallback, scroll smoothness, contrast & TalkBack
│   └── Measure debug/release APK/AAB sizes (prompts/06)
│
├── Step 7: Record Audit Trail
│   ├── Update authoritative plan/decision/AC docs with real PASS/FAIL/NOT RUN evidence
│   └── Append single coherent MARK34-YYYYMMDD-NN entry to docs/CHANGELOG.md
│
└── Step 8: Consolidated PR & Review Gate
    ├── Review full git diff (zero secrets, zero private media, zero unrelated edits)
    ├── Commit & push coherent batch branch → open/update ONE consolidated PR
    └── Merge to main only after required checks pass and owner approves
```

---

## 4. Operational Guardrails

- **No silent approvals:** Moving an item into a prompt, wave or tree file never converts a `Pending`/`Requested` candidate into approved scope.
- **Honest status reporting:** Report `PASS`, `FAIL`, `BLOCKED` or `NOT RUN` with concrete evidence; never claim a build or device test passed before running it.
- **AI Studio separation:** Gemini inside AI Studio assists *development-time code generation only*; the installed Leaf Gallery APK must never call Gemini or any hosted AI API.
- **Rollback discipline:** If an imported wave breaks privacy, permissions, or builds, discard the staged import or revert the wave commit on the feature branch; never rewrite `main` history or delete `docs/CHANGELOG.md` entries.

## 5. Related documents

- [Master Plan](MASTER_PLAN.md)
- [Plan Tree](PLAN_TREE.md)
- [File Tree](FILE_TREE.md)
- [Prompt Tree](PROMPT_TREE.md)
- [Feature & Tool Dependency Tree](FEATURE_TOOL_TREE.md)
- [AI Studio Blueprint](AI_STUDIO_BLUEPRINT.md)
- [Commands & Rules Playbook](../prompts/10_COMMANDS_AND_RULES.md)
- [Universal Change Control](../MARK-UNIVERSAL-CHANGE-CONTROL.md)
- [Project Safety Rules](../PROJECT_SAFETY_RULES.md)
