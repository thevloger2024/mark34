# MARK 34 — Leaf Gallery Master Plan

**Status:** Planning baseline  
**Product:** Leaf Gallery (locked)  
**Platform:** Native Android  
**Build environment:** Google AI Studio Android Build mode  
**Stack:** Kotlin + Jetpack Compose  
**Runtime:** Local-only, offline, no AI APIs.

## 1. Goal

Build a reliable, lightweight Android gallery for local photos/videos. No login, cloud backup, automatic uploads, API keys, AI APIs or server dependency.

## 2. Non-negotiable product rules

- No API keys, tokens or credentials in the APK.
- No AI API from any provider: Gemini, OpenAI, Claude, Groq, OpenRouter, Hugging Face Inference API or any other hosted AI service.
- No remote AI inference, cloud AI processing, server or external runtime API dependency.
- No login, sign-up, cloud backup or automatic media upload.
- No Firebase AI Logic, Firebase Auth, Firestore, Cloud Storage, analytics, ads or telemetry.
- No INTERNET permission or network client by default; any exception needs explicit approval.
- All approved features must be built into the app and work locally/offline.
- On-device ML is allowed only as a separately approved feature with a measured model/device/size impact.
- Keep the install size as small as practical.
- Use Kotlin + Jetpack Compose in AI Studio. No Rust/NDK in the first release.
- Keep MARK 34 separate; preserve every other MARK project's files and workflows.

## 3. Phases

### Phase 0 — Repository and documentation baseline
- [x] Verify repository and branch.
- [x] Inspect original tree.
- [x] Establish project documentation and boundaries.

### Phase 1 — Requirements discovery
- [x] Record local media, no-login and no-cloud requirements.
- [x] Record no API keys and no AI API of any provider.
- [x] Record in-built/offline feature rule and size objective.
- [x] Prepare Phase 1 plan, file tree, plan tree and prompt tree.
- [x] Research Kotlin vs Rust and the AI Studio Android workflow.
- [ ] Capture the user's remaining ideas.
- [ ] Define exact feature behaviour and acceptance criteria.
- [ ] Resolve media types, actions and permission edge cases.
- [ ] Assess offline feasibility, dependencies, model size and device requirements.
- [ ] Prioritize P0/P1/P2/out-of-scope.
- [ ] Obtain explicit first-release approval.

**Exit:** first-release requirements are testable, privacy and permission behaviour is clear, AI API ban is explicit, sizes/risks are understood, and the user approves scope.

### Phase 2 — Product and UX design
- [ ] Navigation and screen inventory.
- [ ] User flows for approved P0 features.
- [ ] Wireframes and visual system.
- [ ] Loading, empty, denied, partial-access and error states.
- [ ] Accessibility and responsive review.
- [ ] User approval.

### Phase 3 — Technical architecture
- [ ] Confirm SDK/support matrix and AI Studio export workflow.
- [ ] Kotlin/Compose, one Activity and one module.
- [ ] MediaStore/ContentResolver and permission-state design.
- [ ] Local-only data model.
- [ ] Minimal dependency review.
- [ ] API/network/manifest/SDK audit.
- [ ] Release optimization and measurable size baseline.
- [ ] User approval.

### Phase 4 — Approved implementation
- [ ] Permission onboarding.
- [ ] Local media browsing/viewing.
- [ ] Approved built-in local tools.
- [ ] Offline and failure-state handling.

### Phase 5 — Quality and privacy
- [ ] Build, lint, unit and instrumentation tests.
- [ ] Permission and partial-access matrix.
- [ ] Network-disabled operation test.
- [ ] AI API/key/backend/SDK audit.
- [ ] Performance, memory, crash and ANR tests.
- [ ] Measured APK/AAB size.
- [ ] Physical-device smoke test.

### Phase 6 — Release
- [ ] Identity/version/signing check.
- [ ] Optimized release artifact.
- [ ] Install and test exact APK.
- [ ] Record checksum and measured size.
- [ ] User release approval.

## 4. Planning artefacts

- [Phase 1 plan](PHASE_1_PLAN.md)
- [File tree](FILE_TREE.md)
- [Plan tree](PLAN_TREE.md)
- [Prompt tree](PROMPT_TREE.md)
- [Prompt library](../prompts/README.md)
- [Technical assessment](decisions/TECH_STACK.md)

## 5. Reporting

Every milestone must report changed paths, commit, dependencies, manifest permissions, AI API/network audit, build/lint/test evidence, measured artifact size and known limitations. Never report planned work as completed.
