# MARK 34 — Google AI Studio Prompt Tree

**Updated:** 2026-12-28  
**Status:** Prompt templates ready for **post-approval** use. Phase 1 remains `IN PROGRESS`; using or reading a prompt does **not** approve features, permissions, dependencies or implementation.

---

## 1. Prompt Hierarchy (`prompts/00` – `prompts/10`)

```text
PROMPT ROOT — 00_MASTER_CONTEXT.md  [Always apply first; immutable identity & no-AI-API rules]
│
├── PRE-FLIGHT & GOVERNANCE CHECKPOINT
│   ├── 01_READ_ONLY_PROJECT_AUDIT.md        # Inspect repo/project only; zero edits
│   └── 10_COMMANDS_AND_RULES.md             # Gradle/ADB/audit command playbook & hard guardrails
│
├── BUILD TRACK A — Single Comprehensive Master Prompt [Post Phase 1–3 approval]
│   └── 07_AI_STUDIO_SUPER_PROMPT.md         # Full blueprint build prompt for clean baseline + approved scope
│       └── References 09_STICKY_LIQUID_GLASS_UI_PROMPT.md for UI tokens/chrome
│
├── BUILD TRACK B — Phased Incremental Tool Prompts [Recommended controlled path]
│   ├── 02_ANDROID_BASELINE.md               # Wave 0: Minimal Kotlin/Compose shell (zero INTERNET, zero AI)
│   ├── 09_STICKY_LIQUID_GLASS_UI_PROMPT.md  # Calm iPhone-inspired Sticky Liquid Glass theme & sticky chrome
│   ├── 08_TOOL_BUILD_PROMPTS.md             # Wave-by-wave prompts per approved gallery tool/screen
│   └── 03_FEATURE_IMPLEMENTATION_TEMPLATE.md # Generic single-approved-FR template for custom additions
│
└── MANDATORY AUDIT & OPTIMIZATION CHECKPOINTS [After every major wave & before release]
    ├── 04_LOCAL_PRIVACY_AUDIT.md            # All-provider AI API, network, INTERNET, key & permission audit
    ├── 05_TESTING_AND_RELEASE_AUDIT.md      # Build, lint, unit/UI, offline, API 33–36 & device verification
    └── 06_SIZE_OPTIMIZATION.md              # R8, resource shrinking & measured APK/AAB size baseline
```

---

## 2. Execution Tracks: Super Prompt vs Phased Tool Prompts

Choose **one** build track after Phase 1 (`PH1-D01`–`PH1-D13`, `SD-OD-01`–`SD-OD-11`), Phase 2 (Sticky Liquid Glass UX) and Phase 3 (architecture/SDK) approvals are signed off. **Both tracks require the exact same pre-flight and mandatory audit checkpoints.**

| Stage | Track A — Super Prompt (Faster bootstrap) | Track B — Phased Tool Prompts (Safest / Recommended) | Mandatory Gate |
|---|---|---|---|
| **0. Context** | `00_MASTER_CONTEXT.md` | `00_MASTER_CONTEXT.md` | Always paste/attach first |
| **1. Pre-flight** | `01_READ_ONLY_PROJECT_AUDIT.md` | `01_READ_ONLY_PROJECT_AUDIT.md` | Zero edits; confirm state & package |
| **2. Shell & UI** | `07_AI_STUDIO_SUPER_PROMPT.md` *(specify ONLY approved FRs)* | `02_ANDROID_BASELINE.md` → `09_STICKY_LIQUID_GLASS_UI_PROMPT.md` | Confirm Kotlin/Compose, no `INTERNET`, calm Sticky Liquid Glass |
| **3. Checkpoint** | `04_LOCAL_PRIVACY_AUDIT.md` + `10_COMMANDS_AND_RULES.md` | `04_LOCAL_PRIVACY_AUDIT.md` + `10_COMMANDS_AND_RULES.md` | Zero AI APIs, zero keys, clean manifest |
| **4. Features** | Remaining approved slices via `08_TOOL_BUILD_PROMPTS.md` or `03` | One wave/tool at a time via `08_TOOL_BUILD_PROMPTS.md` (or `03`) | Never enable unapproved `CAND-*` or `[GATED]` Vault |
| **5. Privacy Gate** | `04_LOCAL_PRIVACY_AUDIT.md` | `04_LOCAL_PRIVACY_AUDIT.md` after each major wave | Repeat after any dependency/manifest/storage change |
| **6. Test Gate** | `05_TESTING_AND_RELEASE_AUDIT.md` | `05_TESTING_AND_RELEASE_AUDIT.md` | Build, lint, offline, API 33–36 permissions, device (`PASS`/`FAIL`/`NOT RUN`) |
| **7. Size Gate** | `06_SIZE_OPTIMIZATION.md` | `06_SIZE_OPTIMIZATION.md` | R8 + measured APK/AAB sizes before release |
| **8. Handoff** | Export → stage outside repo → diff → `CHANGELOG.md` → PR | Same (see [Work Tree](WORK_TREE.md)) | Owner review required before merge/release |

> **When to pick Track A vs Track B:** Use **Track A (`07`)** only when starting a fresh AI Studio Android project for an already-approved baseline scope and immediately follow it with `04` + `05` audits. Use **Track B (`02` → `09` → `08`/`03`)** for controlled wave-by-wave delivery, reviewing diffs and keeping commits small and auditable (preferred for production quality and privacy assurance).

---

## 3. Non-Negotiable Rules Embedded in Every Prompt

- **Zero AI API from any provider:** No Gemini, OpenAI, Anthropic Claude, Groq, OpenRouter, Hugging Face Inference API, Firebase AI Logic or any hosted/remote AI inference endpoint.
- **Zero credentials or remote services:** No API keys, tokens, secrets, login/signup, backend, Firebase, cloud backup, automatic media upload, analytics, ads or telemetry.
- **Zero `INTERNET` permission by default:** No network client or downloader unless a specific non-AI online feature is explicitly documented and owner-approved.
- **Offline-first & local:** Approved core gallery and built-in tools run entirely locally on-device with network disabled.
- **Stack & size discipline:** Native Kotlin + Jetpack Compose only; **no Rust/NDK/JNI in the first release**; minimal dependencies; no unapproved ML models or large assets.
- **Refined UI direction:** Calm, simple-yet-refined iPhone-inspired **Sticky Liquid Glass UI** (sticky translucent top bar, detached bottom glass capsule pill, sticky day/month headers, frosted sheets, smooth adaptive blur with crisp tint/gradient fallback — NOT loud/neon/cluttered).
- **Safety & honesty:** Preserve user originals, never mislabel Hidden Album as encryption, never auto-delete on swipe, report exact changed files/dependencies/permissions and honest `PASS` / `FAIL` / `NOT RUN` results.

---

## 4. Complete Prompt Index (`prompts/00` – `prompts/10`)

- [Prompts README](../prompts/README.md)
- [00 — Master Context](../prompts/00_MASTER_CONTEXT.md)
- [01 — Read-Only Project Audit](../prompts/01_READ_ONLY_PROJECT_AUDIT.md)
- [02 — Android Baseline](../prompts/02_ANDROID_BASELINE.md)
- [03 — Feature Implementation Template](../prompts/03_FEATURE_IMPLEMENTATION_TEMPLATE.md)
- [04 — Local Privacy Audit](../prompts/04_LOCAL_PRIVACY_AUDIT.md)
- [05 — Testing & Release Audit](../prompts/05_TESTING_AND_RELEASE_AUDIT.md)
- [06 — Size Optimization](../prompts/06_SIZE_OPTIMIZATION.md)
- [07 — AI Studio Super Prompt](../prompts/07_AI_STUDIO_SUPER_PROMPT.md)
- [08 — Phased Tool Build Prompts](../prompts/08_TOOL_BUILD_PROMPTS.md)
- [09 — Sticky Liquid Glass UI Prompt](../prompts/09_STICKY_LIQUID_GLASS_UI_PROMPT.md)
- [10 — Commands & Rules Playbook](../prompts/10_COMMANDS_AND_RULES.md)

## 5. Related documents

- [AI Studio Blueprint](AI_STUDIO_BLUEPRINT.md)
- [Work Tree](WORK_TREE.md)
- [File Tree](FILE_TREE.md)
- [Plan Tree](PLAN_TREE.md)
- [Feature & Tool Dependency Tree](FEATURE_TOOL_TREE.md)
