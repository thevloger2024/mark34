# MARK 34 — Change Log

All dates ISO format; latest entry first.

## 2026-12-15 — User clarified absolute AI API prohibition

- **Actor:** ChatGPT (GitHub-connected documentation workflow).
- **Repository:** `thevloger2024/mark34`, branch `main`.
- **Clarification:** No AI API of any provider is allowed. Explicit examples: Gemini, OpenAI, Claude, Groq, OpenRouter, Hugging Face Inference API and any hosted/remote AI inference endpoint.
- **Distinction:** Google AI Studio can be used to generate source code during development, but the installed app must not call AI APIs or send user media to remote AI.
- **Documents updated:** README, master plan, Phase 1 plan, product requirements, project rules, decisions and feature backlog.
- **Checks:** Existing content and file SHAs fetched before updates. Final files must be fetched again to verify.
- **Build/lint/tests:** NOT RUN — documentation-only changes; no Android implementation was built.
- **Status:** Product constraint recorded; feature discovery remains in progress.

## 2026-12-15 — Phase 1 planning package
- Created the initial requirements discovery plan, file tree/plan tree/prompt tree package and Google AI Studio prompt templates.
- Recorded Kotlin + Jetpack Compose recommendation and no-Rust/NDK first-release decision.
- Build/lint/tests NOT RUN because the work was documentation-only.
