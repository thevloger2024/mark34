# MARK 34 — Leaf Gallery Master Plan

**Status:** Planning baseline  
**Owner direction:** Build an Android gallery app using Google AI Studio.  
**Product name:** Leaf Gallery (locked)

## 1. Goal

Create a reliable Android gallery app that displays the user's permitted local photos and videos while keeping media on the phone. No login, sign-up or cloud backup.

## 2. Project principles

1. **Local-first:** core gallery browsing must work with local device media and without a cloud account.
2. **Privacy by design:** request only necessary permissions; explain access; do not upload media automatically.
3. **No cross-project changes:** this repository is exclusively for MARK 34.
4. **No unapproved scope:** researched features remain candidates until the user confirms them.
5. **No workflow regression:** preserve existing project behaviour and avoid unrelated changes.
6. **Evidence-based completion:** do not call a phase complete without its evidence and checks.

## 3. Delivery phases

### Phase 0 — Repository and documentation baseline
- [x] Confirm the GitHub repository and default branch.
- [x] Inspect the existing repository tree and README.
- [x] Record repository identity history and correct the project documentation title.
- [x] Create the initial documentation structure.
- [ ] Confirm repository history with the owner if there is any uncertainty around its earlier MARK 32 name.

### Phase 1 — Requirements discovery
**Detailed plan:** [Phase 1 Requirements Discovery Plan](PHASE_1_PLAN.md)

- [x] Record the initial five confirmed requirements.
- [x] Create a structured Phase 1 work plan and requirement-record template.
- [ ] Collect the user's remaining feature ideas incrementally.
- [ ] Define exact behaviour, user flows and edge cases for each feature proposed for release.
- [ ] Resolve media types, browsing, album and file-action expectations.
- [ ] Define permission-denied, selected/partial-access, revocation and app-resume behaviour.
- [ ] Review local-only privacy, network, cache, app backup and data-lifecycle implications.
- [ ] Classify features as P0/P1/P2 or Out of scope, with user approval.
- [ ] Record dependencies, risks and unresolved questions.
- [ ] Get explicit user approval for the first-release scope.

**Exit condition:** all first-release requirements have clear acceptance criteria, privacy and permission behaviour is defined, priorities/exclusions are documented, open risks are visible, and the user explicitly approves the initial release scope.

### Phase 2 — Product and UX design
- [ ] Define navigation and primary screens from the approved Phase 1 scope.
- [ ] Define photo grid, video grid, albums and media details only if approved.
- [ ] Define loading, empty, permission-denied, partial-access and error states.
- [ ] Define accessibility, touch targets, responsive layouts and dark/light themes.
- [ ] Review the screen flow with the user before implementation.

**Exit condition:** screen map, key flows and design direction are approved.

### Phase 3 — Technical architecture
- [ ] Confirm the native Android project structure produced through Google AI Studio.
- [ ] Select language, UI toolkit, minimum SDK and target SDK based on project requirements.
- [ ] Design media discovery using Android-supported shared-media APIs.
- [ ] Design permission handling for supported Android versions, including partial access.
- [ ] Define thumbnail loading, pagination, caching and memory limits.
- [ ] Define a local-only data model; avoid introducing a remote backend.
- [ ] Audit dependencies for network calls, telemetry, ads and data collection.
- [ ] Define backup exclusions or explicit backup behaviour consistent with the no-cloud-backup requirement.

**Exit condition:** architecture and dependencies are documented and approved.

### Phase 4 — Core implementation
Implementation starts only after the first release scope and architecture are approved.
- [ ] Permission onboarding and permission-state handling.
- [ ] Local media indexing/querying.
- [ ] Photo and video browsing.
- [ ] Smooth thumbnail loading and full-screen viewing.
- [ ] Empty, error, denied and partial-access states.
- [ ] Implement only the additional features approved for the release.

### Phase 5 — Quality, privacy and compatibility
- [ ] Build succeeds.
- [ ] Lint/static checks pass or all remaining warnings are explained.
- [ ] Unit and instrumentation tests pass where applicable.
- [ ] Test clean install, upgrade, permission denial and permission changes.
- [ ] Test Android versions and real devices selected for the support matrix.
- [ ] Verify no automatic media upload or cloud backup.
- [ ] Review manifest permissions and third-party dependencies.
- [ ] Check performance with large photo/video libraries.
- [ ] Check crash-free navigation, rotation/configuration changes and app resume.

**Exit condition:** test evidence and privacy review are recorded; known limitations are documented.

### Phase 6 — Release preparation
- [ ] Confirm application ID, app label, versioning and signing approach.
- [ ] Build a release APK/AAB as appropriate.
- [ ] Install and smoke-test the exact release artifact.
- [ ] Record artifact version and checksum.
- [ ] Prepare release notes and known limitations.

**Exit condition:** user approves release after verification.

## 4. Initial release boundary

Confirmed: local photo/video permission, local media display, local-first operation, no login/sign-up, no cloud backup or automatic media upload.

Not confirmed: all other features. Refer to [Feature Backlog](FEATURE_BACKLOG.md); do not silently promote candidates into scope.

## 5. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Android permission behaviour differs by OS version | Implement and test version-aware permission handling; support partial/selected access. |
| Large libraries cause slow loading or memory pressure | Use paging, thumbnails, lifecycle-aware loading and profiling. |
| User revokes or changes media access while app is open | Re-check permissions and refresh media when the app resumes. |
| A dependency transmits data | Audit manifests, SDKs and network calls; remove unnecessary network-capable dependencies. |
| Documentation drift | Update the correct source-of-truth file and changelog in every project change. |
| Cross-MARK contamination | Work only in this repository and verify owner/repo/branch before every write. |

## 6. Status reporting format

Every milestone report must include:
- What changed (file paths and commit SHA).
- What was inspected.
- Build/lint/test results, or "not run" with a reason.
- Privacy/security checks completed and outstanding.
- Known blockers and next milestone.

Never report a planned task as completed.
