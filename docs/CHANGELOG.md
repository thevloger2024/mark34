# MARK 34 — Change Log

All dates use ISO format; latest entry first.

## 2026-12-15 — Phase 1 planning and research package finalized

- **Actor:** ChatGPT (GitHub-connected documentation workflow).
- **Repository:** `thevloger2024/mark34`, branch `main`.
- **User constraints:** no AI API from any provider, no keys, no remote AI, no cloud backup or upload, in-built/offline approved features and minimum practical app size.
- **Documents prepared:** Phase 1 plan, file tree, plan tree, prompt tree, feature feasibility matrix, Kotlin/Rust/AI Studio assessment, Android media permission/Play policy research and seven AI Studio prompt files.
- **Prompt audit:** master context, read-only audit, Android baseline, feature implementation, local privacy, testing and size prompts all explicitly prohibit any provider's AI API.
- **Technical research:** Kotlin + Jetpack Compose recommended for Google AI Studio native Android. No Rust/NDK in first release. Current Google docs differ on Android GitHub export; verify UI and retain ZIP fallback.
- **Permission research:** Android 14 selected/partial media access and Google Play photo/video permission declaration requirements are documented.
- **Files changed:** README; docs/MASTER_PLAN.md; docs/PHASE_1_PLAN.md; docs/PRODUCT_REQUIREMENTS.md; docs/PROJECT_RULES.md; docs/DECISIONS.md; docs/FEATURE_BACKLOG.md; docs/FILE_TREE.md; docs/PLAN_TREE.md; docs/PROMPT_TREE.md; docs/FEATURE_FEASIBILITY.md; docs/decisions/TECH_STACK.md; docs/research/ANDROID_MEDIA_ACCESS.md; docs/CHANGELOG.md; prompts/README.md and prompts/00–06.
- **Checks:** GitHub files/tree fetched and checked after changes.
- **Build/lint/tests:** NOT RUN — this milestone is documentation/research only and has not created Android source code.
- **Status:** Planning package ready; user feature discovery and first-release sign-off remain open.

## 2026-12-15 — Absolute AI API prohibition
- User clarified that no AI API of any provider is allowed.
- Explicitly updated requirements, project rules, decisions, backlog and AI Studio prompts.
- No Android source changes; build/lint/tests NOT RUN.
