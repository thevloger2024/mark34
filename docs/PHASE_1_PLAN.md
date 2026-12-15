# MARK 34 — Phase 1: Requirements Discovery Plan

**Project:** Leaf Gallery  
**Project ID:** MARK 34  
**Status:** Plan ready — execution in progress  
**Branch:** `main`  
**Created:** 2026-12-15

## 1. Purpose

Turn the user's ideas into a complete, unambiguous, privacy-aware and testable first-release scope for Leaf Gallery before UI design or Android implementation begins.

Phase 1 is a discovery and decision phase. It does not authorize coding, dependency installation, permission-manifest changes, UI implementation or release work.

## 2. Inputs and confirmed baseline

The following five requirements are already confirmed and must remain intact:

| ID | Confirmed requirement | Phase 1 treatment |
|---|---|---|
| FR-001 | Ask for appropriate permission to access local photos and videos. | Define permission timing, explanation and denial/partial-access behaviour. |
| FR-002 | Show the local photos and videos the user has allowed the app to access. | Define which media is shown and how it is browsed. |
| FR-003 | Core gallery operation uses the user's phone/local storage. | Preserve local-first operation and offline core browsing. |
| FR-004 | No login or sign-up. | Exclude account/authentication flows. |
| FR-005 | No cloud backup and no automatic media upload; media remains on the phone. | Treat as a hard privacy boundary unless the user explicitly changes it. |

Ideas learned from Google Photos, Samsung Gallery, Apple Photos, vivo Albums, Xiaomi Gallery and POCO Gallery remain candidates only. Research or competitor presence does not equal user approval.

## 3. Phase 1 workstreams

### P1.1 — Lock the current baseline
- Reconfirm the five existing requirements and their meaning.
- Preserve the official app name Leaf Gallery and project ID MARK 34.
- Confirm that Google AI Studio is the intended app-building workspace.
- Keep MARK 34 isolated from every other MARK repository and workflow.
- Record unresolved repository-history questions without importing another MARK project's code or plans.

**Output:** stable starting requirements and project boundaries.

### P1.2 — Collect user feature ideas incrementally
- Accept the user's ideas one at a time in the order supplied.
- Give every idea a temporary candidate ID (CAND-xxx).
- Record the feature in `docs/FEATURE_BACKLOG.md` as Pending until approved.
- Do not ask the user to repeat information already provided.
- Ask at most one clarification when a feature cannot be specified safely or unambiguously.
- Keep the conversation moving; do not turn each idea into an unnecessary questionnaire.

**Output:** a complete backlog of user-requested feature candidates.

### P1.3 — Define exact behaviour and edge cases
For each candidate selected for discussion, capture:

1. **Purpose:** what problem the feature solves.
2. **Entry point:** where the user opens it.
3. **Happy path:** exact steps and expected result.
4. **Controls:** available actions and selection behaviour.
5. **Media scope:** photos, videos, both, or a defined subset.
6. **Failure/edge cases:** empty state, unavailable file, unsupported format, permission denied, partial media access, interrupted action, low storage and app restart where relevant.
7. **Data impact:** whether it reads, creates, edits, copies, moves or deletes files.
8. **Undo/recovery:** whether the action can be undone and for how long.
9. **Privacy impact:** what data is read, stored, processed or exposed.
10. **Acceptance criteria:** observable conditions that can later be tested.

**Output:** feature descriptions that are precise enough to design and test.

### P1.4 — Define Android media access and compatibility expectations
- Decide whether first launch should explain access before requesting Android permission.
- Define the expected experience for full access, selected/partial access, denial and later permission revocation.
- Decide whether the user needs an in-app way to reselect or manage permitted media.
- Identify the Android versions/devices the user wants supported; do not guess the support range.
- Decide the expected handling of images, videos, screenshots, downloads and other folders.
- Record any media formats or file types that must be supported or explicitly excluded.
- Keep implementation aligned with current Android storage/media APIs; do not assume broad all-files access is necessary.

**Output:** user-approved media-access behaviour plus a list of technical questions for Phase 3.

### P1.5 — Check local-only privacy and data lifecycle
For every proposed feature, ask:

- Can it operate fully on-device?
- Does it require INTERNET permission, a remote API, cloud processing, telemetry, ads or analytics?
- Does it create local thumbnails, indexes, databases, caches or temporary files?
- Are those local files covered by Android app backup behaviour?
- Does it modify the original photo/video or create a separate edited copy?
- What happens when the app is uninstalled, app data is cleared, or the original media is deleted elsewhere?
- Does any user-initiated share/export action need to be included?

No feature that automatically uploads media or introduces cloud backup may enter scope under the current requirements. Any proposed change to this boundary requires explicit user approval and a recorded decision.

**Output:** local-only/privacy review notes and unresolved risks.

### P1.6 — Prioritize and define the first release
After behaviour and risks are understood, classify each approved candidate:

| Priority | Meaning |
|---|---|
| P0 — First release essential | Without this, the initial gallery is incomplete or violates a confirmed requirement. |
| P1 — Important | Valuable for the first release if feasible without destabilizing P0. |
| P2 — Later | Useful enhancement after the core gallery is stable. |
| Out of scope | Not included in the current product/release scope. |

- Priority is a planning decision, not automatic approval.
- Avoid adding every competitor feature to the first release.
- Keep local-first privacy and reliable basic browsing ahead of optional AI or editing features.
- Record dependencies and release blockers.
- Mark unapproved or undecided items as Pending rather than silently assigning them to P0.

**Output:** proposed first-release scope with priorities, exclusions and dependencies.

### P1.7 — Final review and Phase 1 sign-off
Review the requirements with the user and resolve material ambiguities. Update the source-of-truth documents, then ask for explicit approval of the first-release scope.

**Output:** approved Phase 1 handoff package for Phase 2.

## 4. Requirement record format

Every confirmed functional requirement must use this structure in `docs/PRODUCT_REQUIREMENTS.md`:

| Field | Required content |
|---|---|
| Requirement ID | Stable ID, e.g. FR-006 |
| Name | Short feature name |
| User value | Why it is needed |
| Behaviour | Exact expected behaviour |
| Trigger/entry point | How the user starts it |
| Media scope | Image/video/files covered |
| Permissions | Access required and fallback |
| Local data impact | Read/write/delete/cache effects |
| Network/privacy | Offline/local-only implications |
| Edge cases | Denial, empty, error, restore and interruption cases |
| Priority | P0/P1/P2/Out of scope |
| Status | Confirmed/Pending/Deferred/Rejected |
| Acceptance criteria | Testable expected results |
| Dependencies | Related requirements or platform constraints |

Candidate IDs remain in the backlog until the user approves the feature. Once approved, assign a stable FR ID and preserve the candidate-to-requirement link.

## 5. Questions that Phase 1 must resolve

These are discovery topics, not assumptions and not a form the user must complete all at once.

### Media and browsing
- Which media types should appear: photos, videos, GIFs, RAW images, screenshots, downloaded media or other formats?
- Should the app show all permitted media together or separate Photos and Videos views?
- What default ordering and date grouping does the user expect?
- Should folders/albums be visible, and should app-created albums be supported?

### Actions and file safety
- Which actions are needed: favorite, share, rename, move, copy, hide, delete, restore or edit?
- Should delete move media to a recycle bin or use Android's system deletion flow?
- How should permanent deletion and recovery be explained?
- Should edits preserve the original by default?

### Privacy
- Is a private vault required, or is ordinary hidden-album functionality sufficient?
- If private storage is required, what threat should it protect against and should biometric/device credential authentication be used?
- Should the app work with network access fully disabled?
- Are user-initiated sharing and export allowed while automatic uploads remain prohibited?

### Experience and performance
- Which screens and navigation style should be included in the first release?
- What should happen on first launch, no-media state, partial access and permission denial?
- What library size and device performance should be used for testing?
- Which accessibility, font-size, theme and language expectations matter?

### Platform
- Which Android versions and devices are in the intended support range?
- Should the app support phones only, or tablets too?
- What should the minimum supported screen size and orientation behaviour be?

Topics are resolved as the user's requirements are collected. Unanswered questions remain clearly marked Open.

## 6. Documentation updates required during Phase 1

| Document | What must be recorded |
|---|---|
| `docs/PRODUCT_REQUIREMENTS.md` | Approved requirements, IDs, exact behaviour and acceptance criteria. |
| `docs/FEATURE_BACKLOG.md` | New ideas, Pending/Approved/Deferred/Rejected status and source. |
| `docs/DECISIONS.md` | Important product, privacy, priority and compatibility decisions. |
| `docs/MASTER_PLAN.md` | Phase progress, blockers and exit status. |
| `docs/CHANGELOG.md` | What changed, why, responsible actor, checks and commit SHA. |

Do not create duplicate requirement or plan documents. Update these source-of-truth files and this Phase 1 plan.

## 7. Phase 1 exit checklist

Phase 1 is complete only when all applicable items below are true:

- [ ] All user-provided feature ideas have been captured or explicitly marked as awaiting detail.
- [ ] Confirmed requirements are separated from research candidates and assumptions.
- [ ] Every first-release requirement has clear behaviour and testable acceptance criteria.
- [ ] Permission denial, selected/partial access, revocation and re-entry behaviour are defined.
- [ ] Media types and browsing/organization expectations for the first release are defined.
- [ ] Delete/edit/move/share data-safety expectations are defined for the actions included.
- [ ] Local-only, no-login and no-cloud-backup boundaries are preserved.
- [ ] Network, data storage, app backup and dependency questions are documented.
- [ ] P0/P1/P2 and out-of-scope decisions are recorded.
- [ ] Open questions, technical risks and dependencies are visible.
- [ ] The user explicitly approves the first-release scope.
- [ ] All relevant GitHub documentation and change history are updated and verified.

**If any required item is unresolved, Phase 1 remains In Progress.**

## 8. Handoff to Phase 2

After user sign-off, Phase 2 may produce:
- Navigation map and screen inventory.
- User flows for first launch, browsing and every approved P0 action.
- Wireframes/UI direction.
- Loading, empty, denied, partial-access and error-state designs.
- Accessibility and responsive layout expectations.

Phase 2 does not start implementation. Technical architecture and Android implementation remain in later phases.

## 9. Current progress

- [x] Five original user requirements recorded.
- [x] Google AI Studio selected as the intended app-building workspace.
- [x] Privacy-first/local-only boundary recorded.
- [x] Feature-candidate backlog created from Gallery research.
- [ ] Remaining user ideas collected.
- [ ] First-release behaviour and edge cases defined.
- [ ] Priority and first-release scope approved.
- [ ] User sign-off received.

**Current Phase 1 status: Plan ready; discovery not yet complete.**
