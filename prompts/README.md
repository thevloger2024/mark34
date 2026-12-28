# Leaf Gallery — Google AI Studio Prompt Kit

**Project:** MARK 34  
**App:** Leaf Gallery (proposed package `com.leafgallery.app`, confirm against generated project)  
**Stack:** Native Kotlin + Jetpack Compose (single Activity, single app module; no Rust/NDK/C++/JNI in first release)  
**UI Direction:** iPhone Photos–inspired calm, simple-yet-refined **Sticky Liquid Glass UI** (see [`../docs/decisions/UI_DESIGN_SYSTEM.md`](../docs/decisions/UI_DESIGN_SYSTEM.md) and [`09_STICKY_LIQUID_GLASS_UI_PROMPT.md`](09_STICKY_LIQUID_GLASS_UI_PROMPT.md))  
**Runtime:** Offline-first local media gallery; **ZERO AI API of any provider**, **ZERO `INTERNET` permission by default**

> **PHASE GATE WARNING:** MARK 34 is currently in **Phase 1 (Requirements Discovery & Approval)**. All `CAND-001`–`CAND-023` items, `PH1-D01`–`PH1-D13`, and `SD-OD-01`–`SD-OD-11` remain **PENDING / unapproved**, and all Android build/runtime checks are **`NOT RUN`** (no Android source tree exists yet). Do **not** run build/implementation prompts (`02`, `03`, `07`, `08`, `09`) until the owner explicitly approves the target phase scope in `docs/`.

---

## Complete Prompt Index (`00`–`10`)

| Order | File | Mode | Purpose |
|---|---|---|---|
| `00` | [`00_MASTER_CONTEXT.md`](00_MASTER_CONTEXT.md) | Context / Guardrail | Permanent identity, zero-AI-API ban, privacy, permissions, Sticky Liquid Glass UI direction, and phase-gate rules. Paste **first** in every new AI Studio session. |
| `01` | [`01_READ_ONLY_PROJECT_AUDIT.md`](01_READ_ONLY_PROJECT_AUDIT.md) | Read-Only Audit | Inspect project tree, Gradle, manifest permissions, dependencies, secrets, AI APIs, D2D backup rules, and diffs without editing any file. |
| `02` | [`02_ANDROID_BASELINE.md`](02_ANDROID_BASELINE.md) | Build (Phase-Gated) | Generate only the minimal single-Activity Kotlin/Compose shell, theme tokens, and permission-safe onboarding foundation after Phase 1–3 approval. |
| `03` | [`03_FEATURE_IMPLEMENTATION_TEMPLATE.md`](03_FEATURE_IMPLEMENTATION_TEMPLATE.md) | Build (Phase-Gated) | Reusable template to implement **exactly one** approved requirement (`FR-XXX` or approved `CAND-XXX`) at a time. |
| `04` | [`04_LOCAL_PRIVACY_AUDIT.md`](04_LOCAL_PRIVACY_AUDIT.md) | Read-Only Audit | Deep audit for all-provider AI APIs, network/Firebase/telemetry, secrets, Android 13–16 media access, EXIF GPS privacy, Hidden vs Vault boundaries, D2D backup exclusion, and Trash safety. |
| `05` | [`05_TESTING_AND_RELEASE_AUDIT.md`](05_TESTING_AND_RELEASE_AUDIT.md) | Verification Audit | Gradle build, lint, unit/UI tests, offline airplane-mode tests, Android 13–16 permission/deselection matrix, Smart Delete `SD-01`–`14`, physical-device checks, and honest `PASS`/`FAIL`/`BLOCKED`/`NOT RUN` report. |
| `06` | [`06_SIZE_OPTIMIZATION.md`](06_SIZE_OPTIMIZATION.md) | Optimization | Measure first, then shrink APK/AAB with R8/resource optimization, dependency/asset cleanup, and Sticky Liquid Glass zero-library blur without losing approved behavior. |
| `07` | [`07_AI_STUDIO_SUPER_PROMPT.md`](07_AI_STUDIO_SUPER_PROMPT.md) | **Flagship Super Prompt** | Self-contained master prompt for Google AI Studio Android Build mode: hard rules, Sticky Liquid Glass UI contract, exact Kotlin file map, tool-by-tool specs, phase-gated build order, self-audit, and output report format. |
| `08` | [`08_TOOL_BUILD_PROMPTS.md`](08_TOOL_BUILD_PROMPTS.md) | Modular Build Prompts | 11 self-contained copy-paste prompts covering every tool/feature (core onboarding, timeline/albums, viewer/player, search, photo editor, file ops, trash, Smart Delete, duplicates, Hidden Album, plus gated optional specs). |
| `09` | [`09_STICKY_LIQUID_GLASS_UI_PROMPT.md`](09_STICKY_LIQUID_GLASS_UI_PROMPT.md) | UI Design System Prompt | Dedicated Jetpack Compose prompt for the calm, iPhone Photos–inspired Sticky Liquid Glass design system: tokens, sticky chrome, capsule nav, motion, blur-vs-fallback contract, accessibility, and strict scroll performance rules. |
| `10` | [`10_COMMANDS_AND_RULES.md`](10_COMMANDS_AND_RULES.md) | Command Reference | Practical copy-paste card: AI Studio Do/Never-Do rules, `./gradlew` commands (post-scaffold), `adb` offline/permission/memory commands, static `rg`/`grep` audit commands, and Git PR/CHANGELOG workflow. |

---

## Which Prompt to Paste When

| Situation | Use |
|---|---|
| Starting a brand-new Google AI Studio session | Paste [`00_MASTER_CONTEXT.md`](00_MASTER_CONTEXT.md) first (read-only acknowledgement only). |
| Inspecting an exported/existing Android project before changing anything | Paste [`01_READ_ONLY_PROJECT_AUDIT.md`](01_READ_ONLY_PROJECT_AUDIT.md). |
| Phase 1–3 approved; starting the complete Leaf Gallery build in AI Studio | Paste [`07_AI_STUDIO_SUPER_PROMPT.md`](07_AI_STUDIO_SUPER_PROMPT.md) (with approved scope explicitly filled in). |
| Phase 1–3 approved; creating only the minimal app shell first | Paste [`02_ANDROID_BASELINE.md`](02_ANDROID_BASELINE.md). |
| Building or refining only the Sticky Liquid Glass Compose UI layer | Paste [`09_STICKY_LIQUID_GLASS_UI_PROMPT.md`](09_STICKY_LIQUID_GLASS_UI_PROMPT.md). |
| Building one approved feature/tool cleanly without scope creep | Copy the matching section from [`08_TOOL_BUILD_PROMPTS.md`](08_TOOL_BUILD_PROMPTS.md) — or fill in [`03_FEATURE_IMPLEMENTATION_TEMPLATE.md`](03_FEATURE_IMPLEMENTATION_TEMPLATE.md). |
| Checking for hidden AI APIs, network leaks, secrets, GPS leaks, or unsafe deletes | Paste [`04_LOCAL_PRIVACY_AUDIT.md`](04_LOCAL_PRIVACY_AUDIT.md). |
| Preparing to test a build or verify acceptance criteria / physical phone | Paste [`05_TESTING_AND_RELEASE_AUDIT.md`](05_TESTING_AND_RELEASE_AUDIT.md). |
| Shrinking a verified build's APK/AAB size with measured evidence | Paste [`06_SIZE_OPTIMIZATION.md`](06_SIZE_OPTIMIZATION.md). |
| Running local checks, `adb` tests, static audits, or PR/CHANGELOG commands | Copy from [`10_COMMANDS_AND_RULES.md`](10_COMMANDS_AND_RULES.md). |

---

## Authoritative Repo Cross-Links

- Master blueprint: [`../docs/AI_STUDIO_BLUEPRINT.md`](../docs/AI_STUDIO_BLUEPRINT.md)
- Prompt execution tree: [`../docs/PROMPT_TREE.md`](../docs/PROMPT_TREE.md)
- File & planned Kotlin tree: [`../docs/FILE_TREE.md`](../docs/FILE_TREE.md)
- Worktree & handoff workflow: [`../docs/WORK_TREE.md`](../docs/WORK_TREE.md)
- Plan tree & phase gates: [`../docs/PLAN_TREE.md`](../docs/PLAN_TREE.md)
- Feature-to-tool dependency tree: [`../docs/FEATURE_TOOL_TREE.md`](../docs/FEATURE_TOOL_TREE.md)
- Sticky Liquid Glass UI system: [`../docs/decisions/UI_DESIGN_SYSTEM.md`](../docs/decisions/UI_DESIGN_SYSTEM.md)
- Tech stack & AI Studio guardrails: [`../docs/decisions/TECH_STACK.md`](../docs/decisions/TECH_STACK.md)
- Acceptance criteria & `SD-01`–`14`: [`../docs/ACCEPTANCE_CRITERIA.md`](../docs/ACCEPTANCE_CRITERIA.md)
- Smart Delete owner decisions: [`../docs/SMART_DELETE_OWNER_DECISIONS.md`](../docs/SMART_DELETE_OWNER_DECISIONS.md)
- Universal change control & PR rules: [`../MARK-UNIVERSAL-CHANGE-CONTROL.md`](../MARK-UNIVERSAL-CHANGE-CONTROL.md)

## Non-Negotiable Reminder

No prompt in this kit authorizes any AI API, remote inference, API key, backend, login, cloud backup, analytics, ads, telemetry, `INTERNET` permission by default, broad storage access (`MANAGE_EXTERNAL_STORAGE` / `MANAGE_MEDIA`), Rust/NDK/C++/JNI in the first release, unapproved ML models, or skipping Phase 1–3 approvals.
