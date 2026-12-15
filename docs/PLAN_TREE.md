# MARK 34 — Leaf Gallery Plan Tree

```text
MARK 34 — LEAF GALLERY
│
├── PHASE 0 — Repository & Documentation Baseline [COMPLETED]
│   ├── Verify repository identity and main branch
│   ├── Inspect existing files
│   ├── Establish documentation and project rules
│   └── Preserve repository identity audit
│
├── PHASE 1 — Requirements Discovery & Approval [IN PROGRESS]
│   ├── P1.1 Lock existing requirements and constraints
│   │   ├── Local photo/video storage
│   │   ├── No login, signup, cloud backup or upload
│   │   ├── No API keys, remote APIs or runtime server
│   │   ├── Built-in and offline approved features
│   │   └── Minimum practical app size
│   ├── P1.2 Collect user ideas as pending candidates
│   ├── P1.3 Specify behaviour, flows and edge cases
│   ├── P1.4 Define Android permissions and media coverage
│   ├── P1.5 Assess offline feasibility, privacy, dependencies and size
│   ├── P1.6 Prioritize P0 / P1 / P2 / Out of scope
│   └── P1.7 Get explicit first-release approval
│
├── PHASE 2 — Product & UX Design [AFTER PHASE 1 SIGN-OFF]
│   ├── Navigation map and screen inventory
│   ├── User flows and wireframes
│   ├── Empty/loading/permission/error states
│   └── Accessibility and responsive layouts
│
├── PHASE 3 — Technical Architecture
│   ├── Kotlin + Jetpack Compose
│   ├── Single Activity / Single App Module
│   ├── MediaStore + ContentResolver
│   ├── Version-aware media permissions
│   ├── Local-only data model
│   ├── Minimal dependency/privacy review
│   └── Release-size baseline
│
├── PHASE 4 — Approved Feature Implementation
│   ├── Permission onboarding
│   ├── Local media browsing
│   ├── Approved viewing and file tools
│   └── Offline/error-state handling
│
├── PHASE 5 — Quality, Privacy & Compatibility
│   ├── Build / lint / unit / instrumentation tests
│   ├── Permission and partial-access matrix
│   ├── Offline and API/network audit
│   ├── Performance / crash / ANR tests
│   └── APK/AAB size and real-device test
│
└── PHASE 6 — Release Preparation
    ├── Identity, version and signing review
    ├── Optimized release artifact
    ├── Install exact APK and smoke-test
    └── Hash, release notes and user approval
```

## Gate rules

- Phase 1 sign-off is required before Phase 2.
- Phase 2 approval is required before Phase 3 is finalized.
- Phase 3 architecture approval is required before implementation.
- Phase 4 implements only approved requirements.
- Phase 5 proves quality, offline/privacy behaviour and size.
- Phase 6 is complete only after the exact artifact is installed and tested.

Current status: Phase 1 planning artifacts are ready; feature discovery and first-release approval remain in progress.
