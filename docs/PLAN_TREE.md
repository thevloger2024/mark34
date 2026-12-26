# MARK 34 — Leaf Gallery Plan Tree

```text
MARK 34 — LEAF GALLERY
│
├── PHASE 0 — Repository & Documentation Baseline [COMPLETE]
│
├── PHASE 1 — Requirements Discovery & Approval [IN PROGRESS]
│   ├── P1.1 Lock requirements and project constraints
│   ├── P1.2 Capture ideas as Pending candidates
│   ├── P1.3 Define behaviour and edge cases
│   ├── P1.4 Define Android media permission/access model
│   │   └── Android 13–16 partial/reselection + Play target API 36 research [UPDATED; product choices pending]
│   ├── P1.5 Assess local feasibility, privacy, dependencies and size
│   │   ├── On-device image/video tools
│   │   ├── Private Vault threat model, key recovery and app-private storage
│   │   ├── Recently Deleted, MediaStore trash/restore and permanent-delete protection
│   │   ├── Timeline, albums/folders, favourites and sorting
│   │   ├── Offline local metadata search (CAND-004)
│   │   ├── Duplicate/similar media detection (CAND-005)
│   │   ├── Hidden Album visibility and privacy boundary (CAND-006)
│   │   ├── File actions: MediaStore/SAF ownership, consent, copy/move/share/delete (CAND-009)
│   │   └── Smart Delete swipe triage, Undo, review queue and system-trash safety (CAND-023; Pending)
│   │   ├── Local gallery performance, thumbnails, lazy grid and video playback lifecycle (CAND-010/011 research)
│   │   └── Platform-first non-destructive offline photo editing/export (CAND-012 research)
│   ├── Phase 1 gap analysis and proposed release staging [READY FOR OWNER REVIEW]
│   │   └── Smart Delete Owner Decision Brief: SD-OD-01 through SD-OD-11 [OWNER REVIEW PENDING]
│   ├── P1.6 Prioritize P0/P1/P2/out-of-scope [OWNER DECISION PENDING]
│   ├── P1.7 Obtain first-release approval
│   └── Testability deliverables
│       └── Acceptance criteria and verification matrix
│
├── PHASE 2 — Product & UX Design [AFTER PHASE 1]
│   ├── Navigation/screen inventory
│   ├── Liquid Glass visual system, blur fallback and accessibility
│   ├── User journeys/wireframes
│   └── Permission/empty/loading/error states
│
├── PHASE 3 — Technical Architecture
│   ├── Kotlin + Jetpack Compose
│   ├── MediaStore/ContentResolver and permissions
│   ├── Local-only data lifecycle
│   └── Minimal dependency/privacy/size decisions
│
├── PHASE 4 — Approved Feature Implementation
│   ├── Permission onboarding
│   ├── Local media browse/view
│   └── Approved built-in tools
│
├── PHASE 5 — Quality, Privacy & Compatibility
│   ├── Build/lint/unit/instrumentation
│   ├── Permission and partial-access matrix
│   ├── Offline/no-AI-API audit
│   ├── Performance/crash tests
│   ├── Verify acceptance criteria
│   └── APK/AAB size and physical-device test
│
└── PHASE 6 — Release
    ├── Version/signing review
    ├── Optimized artifact
    ├── Install exact APK and smoke-test
    └── Checksum, size and user approval
```

## Gate rules

Phase 1 approval before Phase 2; Phase 2 approval before Phase 3; architecture approval before coding. Phase 4 implements approved FR IDs. Phase 5 supplies evidence against the acceptance criteria. Phase 6 requires physical-device verification and user approval.

Current: Phase 1 research and gap analysis are prepared; PH1-D01 through PH1-D13 and first-release sign-off remain open. The gap-analysis priorities are proposals only.
Current: Phase 1 research and gap analysis are prepared, including refreshed Android 13–16 media access, local-gallery performance/playback and CAND-012 photo-editing guidance. PH1-D01 through PH1-D12 and first-release sign-off remain open. CAND-010/011/012 and all proposed priorities remain Pending.
