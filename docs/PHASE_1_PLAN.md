# MARK 34 — Phase 1: Requirements Discovery & Planning

**Project:** Leaf Gallery  
**ID:** MARK 34  
**Status:** Plan ready; requirements discovery in progress  
**Updated:** 2026-12-15

## 1. Purpose

Turn all user ideas into a precise, privacy-aware, lightweight and testable first-release scope before UI design and implementation. Phase 1 is planning only; it does not authorize app coding.

## 2. Confirmed requirements and constraints

| ID | Requirement | Status |
|---|---|---|
| FR-001 | Request appropriate permission for local photos and videos. | Confirmed |
| FR-002 | Display local photos/videos that the user permits. | Confirmed |
| FR-003 | Core gallery operation uses the phone's local storage. | Confirmed |
| FR-004 | No login or sign-up. | Confirmed |
| FR-005 | No cloud backup or automatic media upload. | Confirmed |
| FR-006 | No API keys or secrets in the installed app. | Confirmed |
| FR-007 | No AI API of any provider, including Gemini, OpenAI, Claude, Groq, OpenRouter, Hugging Face Inference API or hosted/remote AI services. | Confirmed |
| FR-008 | No remote AI inference, cloud AI processing or mandatory backend. | Confirmed |
| FR-009 | Approved app features must be built in and work locally/offline. | Confirmed |
| NFR-001 | Keep the application size as small as practical. | Confirmed |

AI Studio may use its own model to generate code during development. The finished app must not call any AI API or send user media to a remote AI service.

## 3. Hard constraints

### 3.1 AI API ban
- No Gemini API, OpenAI API, Anthropic Claude API, Groq API, OpenRouter or other hosted AI inference/service APIs.
- No remote generative AI, image understanding, embeddings, face recognition, semantic search or cloud AI endpoint.
- No API keys, bearer tokens, credentials or secrets for AI services.
- Firebase AI Logic is also excluded: it makes remote model calls even when a raw API key is not embedded in the app.
- AI features, if any, must use local algorithms or approved on-device models. Model size and device impact must be disclosed before approval.

### 3.2 No backend/cloud dependency
- No login, signup, cloud backup, automatic upload or server dependency.
- No Firebase Auth, Firestore, Cloud Storage, remote config, analytics, ads, telemetry or crash-upload SDKs.
- No INTERNET permission or network client by default. Any exception requires explicit user approval and documented decision.
- Do not send photos, videos, thumbnails, metadata or prompts off-device.

### 3.3 In-built/offline operation
- Every approved feature must be part of Leaf Gallery and must work locally without API keys, a paid subscription, remote service or a mandatory companion app.
- Android platform facilities such as MediaStore, ContentResolver, system permission dialogs, biometric prompt and sharesheet are allowed where approved.
- A local ML model is not a remote AI API, but may greatly increase size/RAM/battery use. Evaluate before inclusion.

### 3.4 Small app size
- Minimize dependencies, transitive packages, fonts, assets and native binaries.
- Prefer Android platform APIs when practical.
- Do not bundle or download large ML models without user approval.
- Use release R8/code/resource optimization compatible with the generated Android Gradle Plugin version.
- Measure the actual release artifact; do not invent an MB target before the first baseline build.

## 4. Workstreams

### P1.1 — Lock identity and baseline
Preserve Leaf Gallery / MARK 34, the original five requirements, AI API prohibition, offline rule and size goal. Keep other MARK projects untouched.

### P1.2 — Collect user ideas
Record each idea in `FEATURE_BACKLOG.md` with a CAND ID and Pending status. Competitor research is not approval.

### P1.3 — Define feature behaviour
For each proposed feature capture purpose, entry point, steps, controls, media scope, read/write/delete effects, undo/recovery, error cases, permission needs, offline feasibility, model/dependency size, privacy and testable acceptance criteria.

### P1.4 — Define media access
Resolve full/selected/partial access, denial, re-selection, permission revocation, app resume, folders, file types, media formats and supported Android versions. Use Android-supported media APIs; do not request broad all-files access without an approved need.

### P1.5 — Local implementation and size review
For every feature decide whether it can be implemented with platform APIs, small local algorithms or a local ML model. Record dependencies, licences, network behaviour, package size, RAM, CPU/GPU, battery and device support. Stop any feature requiring an AI API.

### P1.6 — Prioritize
- P0: essential for a usable first gallery.
- P1: important if stable and compatible with privacy/size.
- P2: later enhancement.
- Out of scope: excluded from current release.

Priority is not user approval. Pending ideas must remain Pending.

### P1.7 — Sign-off
Review the first-release scope with the user. Confirm every P0 behaviour, acceptance criterion, privacy condition and known trade-off. Obtain explicit approval before Phase 2.

## 5. Requirement template

Each approved FR must include: ID, name, user value, exact behaviour, entry point, media scope, permissions, local data effects, offline/API status, dependencies/model size, edge cases, priority, approval status and acceptance criteria.

## 6. Open discovery topics

- Supported media types and folders.
- Photos/Videos tabs, timeline, albums and sorting.
- Search and organization methods.
- Rename/move/copy/share/delete/restore actions.
- Photo/video editing scope.
- Hidden album/private vault and security expectations.
- On-device AI candidates and model size trade-offs.
- Android version/device support.
- First-release APK size target after a minimal baseline is measured.

These will be collected incrementally; this is not a mandatory questionnaire.

## 7. Exit checklist

- [ ] All user ideas captured.
- [ ] Confirmed requirements separated from candidates.
- [ ] P0 features have exact behaviours and acceptance criteria.
- [ ] Permission and media edge cases defined.
- [ ] No-AI-API/no-cloud/offline rules have measurable checks.
- [ ] Local implementation and model/dependency impact documented.
- [ ] App size strategy and target agreed from measured baseline.
- [ ] P0/P1/P2/out-of-scope approved.
- [ ] Open risks and technical dependencies recorded.
- [ ] User explicitly approves first-release scope.

**If any required item is open, Phase 1 remains In Progress.**

## 8. Handoff

After sign-off, Phase 2 may design navigation, screen inventory, user flows, wireframes, accessibility and error/permission states. App implementation remains gated behind Phase 3 architecture approval.

## 9. Planning links

- [File tree](FILE_TREE.md)
- [Plan tree](PLAN_TREE.md)
- [Prompt tree](PROMPT_TREE.md)
- [Google AI Studio prompt library](../prompts/README.md)
- [Kotlin/Rust and AI Studio assessment](decisions/TECH_STACK.md)

Current state: Plan ready; feature discovery and user sign-off remain incomplete.
