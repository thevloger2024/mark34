# MARK 34 — Leaf Gallery Master Plan

**Status:** Planning baseline  
**Product name:** Leaf Gallery (locked)  
**Platform:** Native Android  
**Build environment:** Google AI Studio Android Build mode  
**Recommended stack:** Kotlin + Jetpack Compose  
**Runtime design:** Local-only, offline, no API keys or remote APIs.

## 1. Goal

Build a reliable, lightweight Android gallery for photos and videos stored on the user's phone. No login, sign-up, cloud backup, automatic uploads, API keys or server dependency.

## 2. Non-negotiable principles

1. Local-first, offline core operation.
2. No API keys, remote APIs, server calls or runtime Gemini/Firebase integrations.
3. Approved tools/features built into Leaf Gallery and processed locally.
4. Minimal dependencies, assets, bundled models and package size.
5. Kotlin + Jetpack Compose in Google AI Studio.
6. No Rust/NDK in the AI Studio first release.
7. MARK 34 isolation; no other MARK project or workflow changes.
8. User approval before features and phase transitions.
9. Verified builds, tests, privacy audit and measured size before release claims.

## 3. Delivery phases

### Phase 0 — Repository and documentation baseline
- [x] Verify repository and main branch.
- [x] Inspect original tree and record repository identity history.
- [x] Establish documentation and project guardrails.

### Phase 1 — Requirements discovery and planning
Detailed package:
- [Phase 1 plan](PHASE_1_PLAN.md)
- [File tree](FILE_TREE.md)
- [Plan tree](PLAN_TREE.md)
- [Prompt tree](PROMPT_TREE.md)
- [Technology assessment](decisions/TECH_STACK.md)
- [Google AI Studio prompts](../prompts/README.md)

- [x] Record local media, no-login and no-cloud requirements.
- [x] Record zero API keys/remote APIs, built-in/offline features and minimum-size constraints.
- [x] Research Kotlin vs Rust and AI Studio Android capabilities.
- [x] Prepare file tree, plan tree and prompt tree.
- [ ] Capture remaining user ideas incrementally.
- [ ] Define exact behaviour, user flows and acceptance criteria.
- [ ] Finalize media types and file actions.
- [ ] Resolve permission, partial-access and revocation behaviour.
- [ ] Assess offline feasibility and size impact of each proposed feature.
- [ ] Prioritize P0/P1/P2/out of scope.
- [ ] Obtain explicit first-release approval.

**Exit condition:** approved first-release scope with measurable requirements, permission/privacy behaviour, API/network prohibition, size strategy and documented risks.

### Phase 2 — Product and UX design
- [ ] Navigation map and screen inventory.
- [ ] User flows for approved P0 features.
- [ ] Wireframes and visual system.
- [ ] Empty, loading, denied, partial-access and error states.
- [ ] Accessibility and responsive design review.
- [ ] User approval.

### Phase 3 — Technical architecture
- [ ] Inspect the generated native Android project.
- [ ] Confirm supported Android versions and SDK levels.
- [ ] Kotlin/Compose, single Activity and single app module.
- [ ] MediaStore/ContentResolver and permission-state design.
- [ ] Local-only data model and lifecycle.
- [ ] Minimal dependency review.
- [ ] Manifest/network/API privacy gate.
- [ ] R8/size baseline and release configuration.
- [ ] User approval.

### Phase 4 — Core implementation
Only approved requirements may be implemented:
- [ ] Permission onboarding.
- [ ] Local media browsing.
- [ ] Approved photo/video views and actions.
- [ ] Approved built-in tools.
- [ ] Offline and failure-state handling.

### Phase 5 — Quality, privacy and compatibility
- [ ] Build, lint, unit and instrumentation tests.
- [ ] Permission/partial-access tests across supported Android versions.
- [ ] Offline test with network disabled.
- [ ] API-key, remote API, SDK and manifest audit.
- [ ] Performance, memory, crash and ANR tests.
- [ ] APK/AAB size report.
- [ ] Real-device smoke test.

### Phase 6 — Release
- [ ] App identity/version/signing review.
- [ ] Optimized release artifact.
- [ ] Install and test the exact APK.
- [ ] Record artifact hash and measured sizes.
- [ ] User release approval.

## 4. Current release boundary

Confirmed: local media access/display, no login, no cloud backup/automatic upload, no API keys or remote APIs, built-in/offline approved features and minimum practical size.

Other gallery/editor/AI/private-vault ideas remain candidates until individually approved. A large on-device ML model requires a separate size/performance decision.

## 5. Risks

| Risk | Mitigation |
|---|---|
| Partial media permissions | Implement Android-version-aware access; refresh on resume. |
| Advanced AI needs large models | Assess each model's size/performance and get approval before bundling. |
| AI Studio may configure Firebase | Explicitly prohibit Firebase/Gemini runtime integration and audit generated files. |
| App size grows through dependencies/assets | Keep a dependency inventory and measure release artifacts. |
| Rust complicates AI Studio workflow | Use Kotlin/Compose; no NDK in first release. |
| Android ZIP/GitHub workflow differs | Use reviewed ZIP export and controlled repository transfer. |
| Project confusion | Preserve MARK 34 repository boundary and audit note. |

## 6. Reporting rules

Every milestone reports changed paths, commit SHA, dependency/permission changes, build/lint/test results, network/API audit, APK/AAB size where measured, limitations and next gate. Never report planned work as completed.
