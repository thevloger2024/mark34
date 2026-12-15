# 🍃 Leaf Gallery

**Project ID:** MARK 34  
**Platform:** Native Android  
**Official project name:** Leaf Gallery (locked)  
**Development workspace:** Google AI Studio — Android Build mode  
**Recommended stack:** Kotlin + Jetpack Compose  
**Repository:** https://github.com/thevloger2024/mark34  
**Default branch:** `main`  
**Current stage:** Phase 1 — Requirements discovery and planning

Leaf Gallery is a privacy-first local Android gallery for browsing and managing photos and videos already stored on the user's device.

## Confirmed product requirements and constraints

1. Ask for appropriate permission to access local photos and videos.
2. Display the local photos and videos that the user has allowed the app to access.
3. Core gallery features operate on-device/local storage.
4. No login or sign-up.
5. No cloud backup and no automatic media upload.
6. No API keys, no external/remote APIs and no server dependency in the installed app.
7. Approved tools and features must be built into the app and work locally/offline.
8. Keep the install size as small as practical; avoid unnecessary dependencies, assets and bundled ML models.

Only features explicitly approved by the user become product requirements. Competitor research is a source of candidates, not automatic approval.

## Non-negotiable project boundaries

- MARK 34 is Leaf Gallery and remains separate from every other MARK project.
- No other MARK repository, file, workflow, service or deployment may be modified.
- Preserve existing workflows and user data.
- Read existing documentation before editing.
- No raw API keys, Firebase AI Logic, Gemini API calls, Firestore, Firebase Authentication, cloud storage, remote AI processing, analytics, ads or telemetry in the installed app unless the user explicitly changes the product boundary.
- No Android INTERNET permission or network request in the app by default; any exception requires explicit user approval and a recorded decision.
- Do not bundle a large on-device AI model without documenting its size/runtime impact and getting approval.
- Run applicable build, lint, unit and device tests before claiming implementation or release is verified.
- Never make absolute security claims; verify actual permissions, storage, networking and dependencies.

## Phase 1 planning package

- [Phase 1 requirements discovery plan](docs/PHASE_1_PLAN.md)
- [File tree — current and planned](docs/FILE_TREE.md)
- [Plan tree](docs/PLAN_TREE.md)
- [Google AI Studio prompt tree](docs/PROMPT_TREE.md)
- [Prompts directory](prompts/README.md)
- [Kotlin / Rust / AI Studio architecture research](docs/decisions/TECH_STACK.md)

## Main documentation

- [Master plan](docs/MASTER_PLAN.md)
- [Product requirements](docs/PRODUCT_REQUIREMENTS.md)
- [Feature backlog — candidates, not approved](docs/FEATURE_BACKLOG.md)
- [Project rules](docs/PROJECT_RULES.md)
- [Architecture and product decisions](docs/DECISIONS.md)
- [Change log](docs/CHANGELOG.md)
- [Android media-access research](docs/research/ANDROID_MEDIA_ACCESS.md)

## Current status

Phase 0 documentation baseline is established. Phase 1's plan, file tree, plan tree and prompt tree are being prepared. Requirements discovery and first-release sign-off are still in progress. No Android implementation or build/test result is claimed.

## Google AI Studio workflow note

The native Android Build mode generates Kotlin/Jetpack Compose projects. Its Android-specific documentation currently describes ZIP project download and does not list NDK/native-code support or direct GitHub export for Android projects. The planned workflow is to generate/export the Android project ZIP, inspect it, then sync the reviewed files into this repository without overwriting unrelated documentation or workflows.

## Repository identity note

During the initial connection check, the repository URL/name changed from `mark32` to `mark34` while GitHub returned the same repository ID (**1497761562**); the only original file was a README containing `# mark32`. The repository is being documented as MARK 34 / Leaf Gallery under the user's current instruction. This audit note does not imply MARK 32 and MARK 34 are the same project.
