# 🍃 Leaf Gallery

**Project ID:** MARK 34  
**Platform:** Native Android  
**Official name:** Leaf Gallery (locked)  
**Build environment:** Google AI Studio Android Build mode  
**Recommended stack:** Kotlin + Jetpack Compose
**UI direction:** iPhone-inspired calm, simple-yet-refined Sticky Liquid Glass UI (adaptive blur + crisp fallback, no cluttered modern styling)
**Operating mode:** Online + offline direction; core gallery and approved local tools work offline  
**Repository:** https://github.com/thevloger2024/mark34  
**Branch:** `main`  
**Current stage:** Phase 1 — Requirements discovery and approval

A lightweight, privacy-first Android gallery for browsing and managing photos/videos stored on the user's device.

## Confirmed requirements

1. Request appropriate permission for local photos/videos.
2. Display the local media the user has allowed.
3. Core app features operate on the user's phone.
4. No login or sign-up.
5. No cloud backup and no automatic upload.
6. No API keys or credentials in the installed app.
7. No AI API of any provider: Gemini, OpenAI, Claude, Groq, OpenRouter, Hugging Face Inference or any other hosted AI endpoint.
8. Approved features are built into the app and operate locally/offline.
9. Keep app size as small as practical.
10. Support both online and offline use; core gallery and every approved local feature must remain usable offline.
11. Built-in photo enhancement and background removal are user-requested; prefer on-device/offline processing and never use an AI API.
12. Liquid Glass-inspired native Android UI is the confirmed visual direction, with accessible blur fallbacks.
13. Private Vault (CAND-007) is a pending encrypted-storage candidate using Android Keystore and system authentication; key recovery, API compatibility, backup/device-transfer exclusion and uninstall data-loss risks remain under research. It is separate from the visibility-only Hidden Album.
14. Recently Deleted / Restore / Permanent Delete Protection is a pending feature candidate; retention and older-Android fallback need review.
15. Timeline, Albums/Folders, Favourites and Sorting are researched candidates (CAND-001/002/003); exact UI and defaults remain Pending.
16. Offline metadata search (CAND-004) is researched; exact searchable fields, filters, match behaviour and history policy remain Pending.
17. Duplicate/near-duplicate media detection (CAND-005) is researched; scan scope, similarity thresholds, video analysis and review UX remain Pending.
18. Hidden Album (CAND-006) is researched as an app-local visibility filter only; it is not encryption or secure storage.
19. File operations (CAND-009) are researched for MediaStore/SAF ownership and consent, safe copy/move/rename, content-URI sharing and CAND-008 delete separation; exact scope remains Pending.
20. Smart Delete (CAND-023) is a Pending swipe-triage candidate: full-screen photos; right = Keep/Skip; left = mark for review only; Undo; separate queue review and Android system-trash confirmation. Month/screenshot scopes and progress resume are optional research ideas, not approved defaults.

The exact online-only features are still to be defined. Online connectivity does not authorize AI APIs, cloud processing, media uploads, accounts or backup. On-device models require licence, device, RAM, performance and size checks before selection.

## Non-negotiable rules

- No remote AI inference, backend, Firebase services, analytics, ads, telemetry or automatic upload.
- No AI API keys, tokens, secrets or hosted AI requests.
- No INTERNET permission or network client by default; any exception requires explicit user approval.
- AI Studio may generate code during development; the installed app must not call an AI service.
- Kotlin + Jetpack Compose for AI Studio native Android; no Rust/NDK in first release.
- Prefer Android platform APIs; minimize dependencies, resources, assets and models.
- Do not modify another MARK project or workflow.
- Inspect docs before editing; document meaningful changes.
- Build, lint, test and verify offline behaviour before release claims.

## Phase 1 planning package

- [Phase 1 plan](docs/PHASE_1_PLAN.md)
- [Phase 1 gap analysis and proposed first-release baseline](docs/PHASE_1_GAP_ANALYSIS.md)
- [File tree](docs/FILE_TREE.md)
- [Plan tree](docs/PLAN_TREE.md)
- [Prompt tree](docs/PROMPT_TREE.md)
- [Work tree](docs/WORK_TREE.md)
- [Feature & Tool tree](docs/FEATURE_TOOL_TREE.md)
- [AI Studio blueprint](docs/AI_STUDIO_BLUEPRINT.md)
- [Feature feasibility](docs/FEATURE_FEASIBILITY.md)
- [Local Gallery Performance research](docs/research/LOCAL_GALLERY_PERFORMANCE.md)
- [Photo Editing Pipeline research](docs/research/PHOTO_EDITING_PIPELINE.md)
- [Acceptance criteria and verification](docs/ACCEPTANCE_CRITERIA.md)
- [AI Studio prompts index](prompts/README.md)
  - [AI Studio super prompt](prompts/07_AI_STUDIO_SUPER_PROMPT.md)
  - [Tool build prompts](prompts/08_TOOL_BUILD_PROMPTS.md)
  - [Sticky Liquid Glass UI prompt](prompts/09_STICKY_LIQUID_GLASS_UI_PROMPT.md)
  - [Commands and rules](prompts/10_COMMANDS_AND_RULES.md)
- [Kotlin / Rust / AI Studio assessment](docs/decisions/TECH_STACK.md)

## Main documents

- [Master plan](docs/MASTER_PLAN.md)
- [Product requirements](docs/PRODUCT_REQUIREMENTS.md)
- [Feature backlog](docs/FEATURE_BACKLOG.md)
- [Project rules](docs/PROJECT_RULES.md)
- [Decisions](docs/DECISIONS.md)
- [Change log](docs/CHANGELOG.md)
- [Android media access research](docs/research/ANDROID_MEDIA_ACCESS.md)
- [Local Gallery Performance research](docs/research/LOCAL_GALLERY_PERFORMANCE.md)
- [Photo Editing Pipeline research](docs/research/PHOTO_EDITING_PIPELINE.md)
- [On-device image tools research](docs/research/ON_DEVICE_IMAGE_TOOLS.md)
- [Built-in offline video tools research](docs/research/VIDEO_EDITING_TOOLS.md)
- [Private Vault security research](docs/research/PRIVATE_VAULT_SECURITY.md)
- [Recently Deleted and Trash research](docs/research/RECENTLY_DELETED_AND_TRASH.md)
- [Albums, Timeline and Sorting research](docs/research/ALBUMS_TIMELINE_SORTING.md)
- [Offline Local Search research](docs/research/LOCAL_SEARCH.md)
- [Duplicate Detection research](docs/research/DUPLICATE_DETECTION.md)
- [Hidden Album research](docs/research/HIDDEN_ALBUM.md)
- [File Operations research](docs/research/FILE_OPERATIONS.md)
- [Smart Delete swipe triage research](docs/research/SMART_DELETE.md)
- [Liquid Glass UI design system](docs/decisions/UI_DESIGN_SYSTEM.md)

## Current status

Phase 0 documentation is established. Phase 1 planning and technical research are prepared; the proposed gap analysis is available for owner review, while remaining product decisions and first-release approval are in progress. Acceptance criteria are drafted, but app/runtime tests are NOT RUN because no Android implementation/build exists yet.

## Google AI Studio workflow

Google's Android announcement of 19 May 2026 describes ZIP download or direct GitHub export, while another Android-specific help page has described ZIP-only export. Verify the current Android Build UI; ZIP remains a fallback. See [TECH_STACK.md](docs/decisions/TECH_STACK.md).

## Repository identity audit

GitHub returned the same repository ID (**1497761562**) for earlier `mark32` and later `mark34` lookups; the original README was `# mark32`. This repository is documented as MARK 34 / Leaf Gallery under the user's current instruction. Do not import MARK 32 code or requirements.


## Mandatory contributor and change-control rules

Before any work, read [MARK-UNIVERSAL-CHANGE-CONTROL.md](MARK-UNIVERSAL-CHANGE-CONTROL.md), [AGENTS.md](AGENTS.md), [PROJECT_SAFETY_RULES.md](PROJECT_SAFETY_RULES.md), [Project Rules](docs/PROJECT_RULES.md) and the [Master Plan](docs/MASTER_PLAN.md). The single canonical append-only history for all MARK 34 changes is [docs/CHANGELOG.md](docs/CHANGELOG.md). Related changes must be batched into one PR per coherent repository/work batch; reuse an open matching PR rather than creating PRs per file/tiny change.
