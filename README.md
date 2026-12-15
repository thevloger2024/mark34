# 🍃 Leaf Gallery

**Project ID:** MARK 34  
**Platform:** Native Android  
**Official name:** Leaf Gallery (locked)  
**Build environment:** Google AI Studio Android Build mode  
**Recommended stack:** Kotlin + Jetpack Compose  
**Repository:** https://github.com/thevloger2024/mark34  
**Branch:** `main`  
**Current stage:** Phase 1 — Requirements discovery and approval

A lightweight, privacy-first Android gallery for browsing and managing photos and videos stored on the user's device.

## Confirmed requirements

1. Request the appropriate permission for local photos/videos.
2. Display the local media the user has allowed.
3. Core app features operate on the user's phone.
4. No login or sign-up.
5. No cloud backup and no automatic upload.
6. No API keys or credentials in the installed app.
7. **No AI API of any provider**: Gemini, OpenAI, Claude, Groq, OpenRouter, Hugging Face Inference API or any other hosted AI inference/service API.
8. Approved features must be built into the app and operate locally/offline.
9. Keep the app size as small as practical.

Any on-device ML feature is a separate candidate. It must not call an AI API, and its model size, RAM, CPU/GPU, battery, licensing and supported-device costs must be assessed before approval.

## Non-negotiable rules

- No remote AI inference, remote APIs, backend, Firebase services, analytics, ads, telemetry or automatic upload in the installed app.
- No Gemini/OpenAI/Claude/other AI API keys, tokens or secrets.
- No INTERNET permission or network client by default. Any proposed exception requires explicit user approval and a recorded decision.
- AI Studio may use its model to generate code during development; this does not permit the installed app to call an AI service.
- Use Kotlin + Jetpack Compose for the AI Studio native Android workflow. No Rust/NDK in the first release.
- Prefer Android platform APIs; keep dependencies, resources, assets and bundled models minimal.
- Do not modify any other MARK project or its workflows.
- Inspect docs before changing files. Document all meaningful changes.
- Build, lint, test and verify offline behaviour before making release claims.

## Phase 1 planning package

- [Phase 1 plan](docs/PHASE_1_PLAN.md)
- [File tree](docs/FILE_TREE.md)
- [Plan tree](docs/PLAN_TREE.md)
- [Prompt tree](docs/PROMPT_TREE.md)
- [AI Studio prompts](prompts/README.md)
- [Kotlin / Rust / AI Studio assessment](docs/decisions/TECH_STACK.md)

## Main documents

- [Master plan](docs/MASTER_PLAN.md)
- [Product requirements](docs/PRODUCT_REQUIREMENTS.md)
- [Feature backlog](docs/FEATURE_BACKLOG.md)
- [Project rules](docs/PROJECT_RULES.md)
- [Decisions](docs/DECISIONS.md)
- [Change log](docs/CHANGELOG.md)
- [Android media access research](docs/research/ANDROID_MEDIA_ACCESS.md)

## Current status

Phase 0 documentation baseline is established. Phase 1 plan and guardrails are prepared; the user is still collecting and approving the first-release features. No Android implementation or build/test result is claimed.

## Google AI Studio workflow note

Google's Android announcement of 19 May 2026 describes handing a native Android project to Android Studio through ZIP download or direct GitHub export. A separate Android-specific help page has also described ZIP-only export. Verify the options shown in the user's current AI Studio Android UI before transfer; use reviewed ZIP import as fallback. See [TECH_STACK.md](docs/decisions/TECH_STACK.md).

## Repository identity audit

During initial checks, GitHub returned the same repository ID (**1497761562**) for earlier `mark32` and later `mark34` lookups; the original README was `# mark32`. This repository is being documented as MARK 34 / Leaf Gallery under the user's current instruction. Do not import MARK 32 code or requirements.
