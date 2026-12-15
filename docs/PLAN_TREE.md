# MARK 34 — Leaf Gallery Plan Tree

```text
MARK 34 — LEAF GALLERY
│
├── PHASE 0 — Repository & Documentation Baseline [COMPLETE]
│   ├── Verify repository and main branch
│   ├── Inspect existing files
│   ├── Record repository identity history
│   └── Establish docs and project rules
│
├── PHASE 1 — Requirements Discovery & Approval [IN PROGRESS]
│   ├── P1.1 Lock product identity and requirements
│   │   ├── Local photos/videos
│   │   ├── No login, cloud backup or automatic upload
│   │   ├── No API keys/secrets
│   │   ├── No AI API from ANY provider
│   │   ├── Built-in/offline approved features
│   │   └── Minimum practical app size
│   ├── P1.2 Capture user ideas as Pending candidates
│   ├── P1.3 Define behaviour, flows and edge cases
│   ├── P1.4 Define Android media permissions and coverage
│   ├── P1.5 Assess local implementation/dependencies/model size
│   ├── P1.6 Prioritize P0/P1/P2/out of scope
│   └── P1.7 Obtain first-release approval
│
├── PHASE 2 — Product & UX Design [AFTER PHASE 1]
│   ├── Navigation and screen inventory
│   ├── User journeys and wireframes
│   ├── Loading/empty/denied/partial/error states
│   └── Accessibility/responsive review
│
├── PHASE 3 — Technical Architecture
│   ├── Kotlin + Jetpack Compose
│   ├── Single Activity / single app module
│   ├── MediaStore + ContentResolver
│   ├── Version-aware permissions
│   ├── Local-only state and data
│   ├── Minimal dependencies
│   └── Manifest/API/network and size review
│
├── PHASE 4 — Approved Implementation
│   ├── Permission onboarding
│   ├── Local media browsing/viewing
│   ├── Approved built-in tools
│   └── Offline/error handling
│
├── PHASE 5 — Quality & Privacy
│   ├── Build/lint/unit/instrumentation tests
│   ├── Permission and partial-access matrix
│   ├── Network-disabled / no-AI-API audit
│   ├── Performance/memory/crash tests
│   └── APK/AAB size measurement and device smoke test
│
└── PHASE 6 — Release
    ├── Version/signing review
    ├── Optimized release artifact
    ├── Install and test exact APK
    └── Checksum, size and user approval
```

## Gate rules

Phase 1 sign-off is required before Phase 2; Phase 2 approval before Phase 3; architecture approval before coding. Phase 4 implements only approved FR IDs. Phase 5 must prove offline behaviour, no AI API calls, reliability and measured size. Phase 6 requires the exact installed artifact and user approval.

**Current:** Phase 1 plan is ready; user feature discovery and first-release sign-off remain open.
