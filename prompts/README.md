# Leaf Gallery — Google AI Studio Prompts

**Project:** MARK 34  
**App:** Leaf Gallery  
**Stack:** Kotlin + Jetpack Compose  
**Runtime:** Local/offline; no AI API of any provider.

Read `00_MASTER_CONTEXT.md` first. Use implementation prompts only after their phase gates are approved.

| Order | File | Purpose |
|---|---|---|
| 00 | `00_MASTER_CONTEXT.md` | Permanent identity and no-AI-API rules. |
| 01 | `01_READ_ONLY_PROJECT_AUDIT.md` | Inspect without editing. |
| 02 | `02_ANDROID_BASELINE.md` | Minimal native shell after approval. |
| 03 | `03_FEATURE_IMPLEMENTATION_TEMPLATE.md` | One approved requirement at a time. |
| 04 | `04_LOCAL_PRIVACY_AUDIT.md` | AI API, network, permission and data-flow audit. |
| 05 | `05_TESTING_AND_RELEASE_AUDIT.md` | Build, tests, offline and device verification. |
| 06 | `06_SIZE_OPTIMIZATION.md` | R8 and measured artifact-size optimization. |

No prompt may add an AI API, remote AI inference, API key, network service or unapproved model. Do not run implementation prompts while Phase 1 is still open.
