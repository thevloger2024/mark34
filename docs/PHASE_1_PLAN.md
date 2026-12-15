# MARK 34 — Phase 1: Requirements Discovery & Planning

**Project:** Leaf Gallery  
**Project ID:** MARK 34  
**Status:** Planning package ready; discovery in progress  
**Created / updated:** 2026-12-15  
**Repository branch:** `main`

## 1. Phase objective

Convert all user ideas into a complete, unambiguous, testable first-release scope for Leaf Gallery before UI design or Android implementation.

Phase 1 is planning and requirements discovery only. It does not authorize app coding, dependency installation, manifest changes, UI implementation, API integration or release work.

## 2. Confirmed baseline

| ID | Confirmed requirement | Acceptance direction |
|---|---|---|
| FR-001 | Ask for suitable permission to access local photos and videos. | Permission is requested appropriately for the OS and user can decline or limit access. |
| FR-002 | Display the photos/videos the user has allowed. | Only accessible media is shown; empty, denied and partial-access states are clear. |
| FR-003 | Core gallery operates on local phone storage. | Core browsing works without a server/account or network. |
| FR-004 | No login or sign-up. | No authentication flow/backend exists. |
| FR-005 | No cloud backup and no automatic media upload. | No media backup/upload service is included. |
| FR-006 | No API keys and no external/remote API dependency in the installed app. | No app secrets, Gemini API calls, Firebase AI Logic calls, remote API clients or server-dependent feature paths. |
| FR-007 | Approved user tools/features are built into Leaf Gallery and process locally/offline. | Core approved feature paths remain usable with network disabled; no mandatory third-party companion app/service. |
| NFR-001 | Keep app install size as small as practical. | Dependency/resource/model size is reviewed; release size is measured and reported before sign-off. |

The AI Studio website uses AI to generate code during development; that does not authorize the installed Leaf Gallery app to call Gemini or another remote service at runtime.

## 3. Hard technical/product constraints

### 3.1 No keys, APIs or network services
- No raw API keys, OAuth client secrets or service credentials in source code, resources, Gradle files or APK.
- No Gemini API, Firebase AI Logic, Firebase App Check, Firestore, Firebase Authentication, cloud storage, remote AI endpoints or server functions in the installed app.
- No analytics, ads, telemetry, crash-upload SDKs or third-party network SDKs by default.
- Do not declare Android `INTERNET` permission or add network clients unless the user explicitly approves an exception.
- Use local Android APIs and on-device algorithms for approved features.

### 3.2 Built-in and offline feature behaviour
- Features must be part of the Leaf Gallery app; they must not require an external API key, paid account, website or cloud service to function.
- Android platform capabilities (MediaStore, ContentResolver, system permission UI, system biometric prompt, system sharesheet) may be used where approved; these are OS facilities, not remote APIs.
- If a feature needs an ML model, record model size, runtime, hardware compatibility, battery and storage costs before approval.
- Do not silently download a model or bundle a large model. The user must approve that trade-off.
- Do not promise AI features that cannot reasonably run locally on the supported devices.

### 3.3 Minimum size
- Minimize libraries and transitive dependencies.
- Prefer Android platform APIs and small AndroidX libraries where practical.
- Avoid unnecessary image/font/video assets, duplicate resources, dynamic frameworks and native binaries.
- No Rust/NDK code in the AI Studio first-release workflow.
- Enable R8 code shrinking, minification and resource shrinking in the tested release build, using the correct DSL for the generated Android Gradle Plugin version.
- Measure debug APK and release APK/AAB; report both size and what they contain.
- Do not invent a fixed MB target before there is a real baseline artifact. Agree a target after the first minimal native build is measured.
- If distributing through Play, assess Android App Bundle device-specific delivery; do not confuse AAB size with installed APK size.

## 4. Workstreams and outputs

### P1.1 — Lock identity and existing requirements
- Confirm Leaf Gallery / MARK 34.
- Preserve FR-001 through FR-005.
- Add and preserve FR-006, FR-007 and NFR-001.
- Keep the repository isolated from every other MARK project.
- Output: a stable baseline and project guardrails.

### P1.2 — Collect feature ideas incrementally
- Capture each idea in `docs/FEATURE_BACKLOG.md` with a CAND ID.
- Default status is Pending.
- Do not promote competitor research or an assistant suggestion into an approved requirement.
- Output: complete candidate inventory.

### P1.3 — Define exact user-visible behaviour
For every proposed feature define purpose, entry point, workflow, controls, media type, local file changes, failure/empty states, undo/recovery, privacy, offline behaviour and measurable acceptance criteria.

### P1.4 — Define media access and Android compatibility
- Decide first-run permission explanation and request timing.
- Define full access, selected/partial access, denial, revocation, app resume and re-selection.
- Decide included folders/media types and unsupported formats.
- Select supported Android versions and device classes.
- Output: an approved permission/media-access specification.

### P1.5 — Review offline/local implementation feasibility
For each proposed feature check:
- Does Android expose a built-in API or can the operation be implemented with small local code?
- Does it require a library? What size and transitive dependencies does it add?
- Does it need an on-device ML model? What size, RAM, CPU/GPU and battery cost?
- Does it add Internet permission or any remote call?
- What temporary files, thumbnails, indexes, metadata or caches are created?
- Does it modify originals or create a copy?
- Is it compatible with the user's phone and supported Android range?

Output: local feasibility, dependencies, size impact and risks.

### P1.6 — Prioritize first release
- P0: essential for the first usable gallery or confirmed rules.
- P1: important if stable and size/privacy compatible.
- P2: later enhancement.
- Out of scope: explicitly excluded.
- Priority is not approval; user confirmation is still required.
- Output: proposed first-release scope and exclusions.

### P1.7 — Final review and user sign-off
- Confirm each P0 requirement, behaviour and acceptance criterion.
- Confirm API/network prohibition and offline behaviour.
- Confirm the size strategy and any model decisions.
- Record open questions and known limitations.
- Obtain the user's explicit approval before Phase 2.

Output: approved scope handoff.

## 5. Required requirement record

Every approved FR must record: ID, feature name, user value, behaviour, start point, media scope, permission requirements, local data effects, offline/API implications, dependencies, size impact, edge cases, priority, status and acceptance criteria.

## 6. Questions that remain open

These are collected one at a time as the user gives ideas; they are not an instruction to stop and ask the user a large questionnaire.

- Media types: photos, videos, GIF, RAW, screenshots, downloads and formats.
- Main navigation: Photos, Videos, Albums/Folders and other views.
- Sorting, grouping and search behaviour.
- File actions: favorite, move, copy, rename, share, hide, delete and restore.
- Photo/video editor scope and non-destructive editing expectations.
- Private vault requirements and threat model.
- Local search / AI feature expectations and model-size trade-offs.
- Target Android versions, devices and tablet support.
- First release size target after measuring a base APK.
- Whether system sharesheet is allowed for user-initiated sharing.

## 7. Phase 1 completion checklist

- [ ] All user ideas captured and status-marked.
- [ ] Confirmed FRs and candidates are kept separate.
- [ ] No-key/no-remote-API/offline constraints have measurable checks.
- [ ] All P0 features have behaviour and acceptance criteria.
- [ ] Permission, partial-access, denial and revocation paths defined.
- [ ] Media types and file actions defined.
- [ ] Local-only implementation, dependencies and size impact reviewed.
- [ ] AI/ML model trade-offs documented; no large model silently included.
- [ ] P0/P1/P2/Out-of-scope scope is agreed.
- [ ] Open risks and compatibility assumptions documented.
- [ ] User explicitly approves first-release scope.

**Phase status remains In Progress until all required items are complete and the user signs off.**

## 8. Handoff
After sign-off:
- Phase 2 produces navigation, screen inventory, user flows, wireframes and UI state designs.
- Phase 3 confirms the native project structure, Android SDK range, MediaStore permission implementation, dependency list and build/size approach.
- Implementation begins only after the relevant phase gates are approved.

## 9. Linked planning artefacts
- [File Tree](FILE_TREE.md)
- [Plan Tree](PLAN_TREE.md)
- [Prompt Tree](PROMPT_TREE.md)
- [Google AI Studio prompts](../prompts/README.md)
- [Technology research](decisions/TECH_STACK.md)

**Current state:** Plan and planning artefacts are ready; user feature discovery and approval are not complete.
