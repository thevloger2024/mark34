# MARK 34 — Architecture and Product Decisions

This file records decisions and important audit facts. New decisions must be appended with a date and status.

## D-001 — Official product identity

- **Date:** 2026-12-15
- **Decision:** The official app name is **Leaf Gallery**.
- **Project ID:** MARK 34.
- **Status:** Locked by user.

## D-002 — Local-first media handling

- **Date:** 2026-12-15
- **Decision:** The app works with media stored on the user's Android device.
- **User constraints:** No login/sign-up, no cloud backup, and no automatic upload of personal media.
- **Status:** Confirmed requirement.
- **Implementation implication:** The core browsing experience must not depend on a remote account or cloud media service.

## D-003 — Build workspace

- **Date:** 2026-12-15
- **Decision:** Google AI Studio is the user's chosen environment for building the Android app.
- **Status:** Confirmed direction.
- **Open detail:** Exact native project structure, language, UI toolkit and build workflow remain to be inspected and decided.

## D-004 — Ideas from existing Gallery apps are not automatically approved

- **Date:** 2026-12-15
- **Decision:** Google Photos, Samsung Gallery, Apple Photos, vivo Albums, Xiaomi Gallery and POCO Gallery are reference products. Their features may inform the backlog but are not requirements until the user approves them.
- **Status:** Active.

## D-005 — GitHub repository identity audit

- **Date:** 2026-12-15
- **Observed facts:** The user first shared a URL ending in `mark32.git`. Later, `thevloger2024/mark34` resolved successfully. GitHub returned repository ID `1497761562` for the `mark34` lookup; the earlier `mark32` lookup also returned that same ID. The original root tree contained only `README.md`, whose entire content was `# mark32`.
- **Action:** Following the user's instruction to add the plan under the MARK 34 rules, this repository is being documented as **MARK 34 — Leaf Gallery**. The README title is corrected and this audit trail is retained.
- **Caution:** The repository history suggests a rename from mark32 to mark34. This does not authorise importing or mixing any MARK 32 project requirements or code. Keep this repository scoped only to Leaf Gallery.
- **Status:** Audit observation recorded; user can clarify repository history later.

## D-006 — Android media access must account for partial access

- **Date:** 2026-12-15
- **Decision:** Permission handling must be designed for current Android media-access rules, including user-selected/partial photo and video access on Android 14 and later.
- **Status:** Technical constraint; implementation details to be validated against the final target SDK and Android compatibility matrix.
- **Reference:** [Android Developers — Grant partial access to photos and videos](https://developer.android.com/about/versions/14/changes/partial-photo-video-access).

## D-007 — Phase 1 approval gate

- **Date:** 2026-12-15
- **Decision:** Phase 1 is requirements discovery and scope approval only. UI design and app implementation must not be declared started by writing this plan. Every new feature idea stays Pending until explicitly approved by the user.
- **Status:** Active project gate.
- **Exit condition:** first-release requirements have behaviour and acceptance criteria; permission/privacy/data-lifecycle decisions are recorded; priorities/exclusions and open risks are visible; user explicitly approves the first-release scope.
