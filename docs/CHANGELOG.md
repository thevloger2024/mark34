# MARK 34 — Change Log

All dates use ISO format; latest entry first.

## 2026-12-15 — Phase 1 local feasibility and permission research

- **Actor:** ChatGPT (GitHub-connected documentation workflow).
- **Repository:** `thevloger2024/mark34`, branch `main`.
- **Changes:** Added a preliminary local feature feasibility matrix; expanded Android media research with full/partial access, MediaStore, Photo Picker and Google Play policy; linked research in Phase 1, master plan and file tree; recorded permission-policy decision.
- **Policy note:** Full gallery apps may need READ_MEDIA_IMAGES/VIDEO, but Google Play requires a declaration explaining why Photo Picker is insufficient. No MANAGE_EXTERNAL_STORAGE for a normal gallery.
- **Implementation scope:** Documentation only; no Android code, manifest, dependency, signing, deployment or workflow changes.
- **Build/lint/tests:** NOT RUN — no app source implementation.
- **Status:** Research groundwork completed; user feature discovery and first-release approval remain open.

## 2026-12-15 — Absolute AI API prohibition

- **Actor:** ChatGPT.
- **User clarification:** No AI API from any provider, including Gemini, OpenAI, Claude, Groq, OpenRouter, Hugging Face Inference and hosted AI endpoints.
- **Documents updated:** README, master plan, Phase 1, product requirements, project rules, decisions, feature backlog and all AI Studio prompts.
- **Build/lint/tests:** NOT RUN — documentation-only changes; no app source was built.

## 2026-12-15 — Phase 1 planning package

- Created Phase 1 workstreams, file tree, plan tree, prompt tree, technology assessment and AI Studio prompts.
- Recorded Kotlin + Jetpack Compose recommendation and no Rust/NDK first-release decision.
- Build/lint/tests NOT RUN because this was planning/documentation work.
