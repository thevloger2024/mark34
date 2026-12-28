# MARK 34 — Smart Delete Owner Decision Brief

**Feature:** CAND-023 — Smart Delete  
**Project:** Leaf Gallery / MARK 34  
**Updated:** 2026-12-26  
**Status:** OWNER REVIEW REQUIRED — proposed defaults only; no product choice in this brief is approved.  
**Phase:** 1 — Requirements Discovery & Approval

## 1. Why this brief exists

The Smart Delete research and safety flow are documented in [Smart Delete swipe triage research](research/SMART_DELETE.md). This brief turns the remaining product choices into a small, reviewable set of recommendations so Phase 2 UX can be designed from confirmed requirements rather than assumptions.

This is not implementation approval. CAND-023 remains Pending. No Android source, screen, permission, manifest, Gradle file, dependency, database, background worker, media item or release configuration may be changed under this brief.

## 2. Behaviour already captured from the request

- The user intentionally opens a dedicated Smart Delete page when they have time.
- Show one photo at a time in a full-screen/proportional viewer.
- Swipe right = Keep / Skip. The original remains unchanged.
- Swipe left = Mark for review only. It adds the photo to a local pending-removal queue; it does not delete, trash, move or mutate the original.
- Provide visible Keep and Mark for review controls, progress, and Undo.
- A separate review screen lists every queued photo and allows inspection and unmarking.
- A distinct in-app confirmation must precede the Android system confirmation.
- Eligible items go to Recently Deleted / system trash, never directly to permanent deletion.
- All decisions and queue state stay local. No AI scoring, AI API, upload, account, analytics, ads or telemetry.

## 3. Recommended first-slice defaults — all require owner approval

| ID | Decision to make | Recommended first-slice default | Why / guardrail |
|---|---|---|---|
| SD-OD-01 | Media type | Photos/images only. Exclude videos from the first slice. | Matches the requested photo-by-photo flow and avoids video-specific playback/thumbnail edge cases. |
| SD-OD-02 | Library scope | All photos currently accessible to Leaf Gallery through MediaStore; no album/date filter in the first slice. | Keeps the first flow predictable. With Android 14+ selected/partial access, state clearly that the deck contains only the photos currently granted to the app. |
| SD-OD-03 | Filters | No month, screenshot, folder or album filters in the first slice. | These can be added later without complicating the initial scope or implying the whole device is visible. |
| SD-OD-04 | Review order | Newest first, using valid capture time and a documented fallback to date-added; stable tie-break so the same session does not jump unpredictably. | Familiar chronological order and consistent with the gallery timeline research. Do not use random order. |
| SD-OD-05 | Favourites and protected groups | Exclude Hidden Album, Private Vault, inaccessible and already-trashed items. If CAND-003 Favourites is later approved, exclude app-favourited items by default and offer a clear opt-in to include them. Until then, do not infer or invent a favourites system. | Prevents private/protected content from appearing and reduces accidental removal of explicitly favourited items. |
| SD-OD-06 | Pause / resume | Save only the local session decisions and queue references, then offer Resume when Smart Delete is reopened. No cloud sync. Revalidate all URI/access grants before continuing or committing. Storage mechanism and backup exclusion belong to Phase 3 architecture approval. | Supports the “open when there is time” use case while preventing stale references from targeting the wrong media. |
| SD-OD-07 | Queue commit | Allow the user to inspect/unmark each queued photo, then submit the remaining eligible queue as one deliberate batch after a count summary and in-app confirmation. Handle platform/provider limits and partial outcomes safely. | Avoids repeated prompts while ensuring a swipe never equals consent. Re-query MediaStore after the system result and report actual outcomes. |
| SD-OD-08 | Storage-saved estimate | Omit from the first slice. | Provider-backed, compressed or shared media sizes may make the displayed estimate misleading. Revisit only if exact, defensible sizing is available. |
| SD-OD-09 | Older Android | Use Android's MediaStore trash request on API 30+ only. On older versions, disable the final removal action until a separate CAND-008 fallback is approved and verified. | No silent delete, app-managed delete or permanent-delete substitute. |
| SD-OD-10 | SAF / document providers | Do not include SAF-only documents or Downloads items in the first slice. | Keep this workflow limited to the photo library and avoid mixing separate provider permissions and semantics. |
| SD-OD-11 | Priority | Keep the current P2 recommendation, subject to owner choice and CAND-008 compatibility approval. | The queue-to-trash integration is destructive-action-adjacent and needs permission, platform and device verification. Priority is not approval. |

## 4. Safety rules that should not be weakened

1. A swipe only records a decision. It must never call trash/delete/move/rename APIs.
2. Keep/Skip preserves the original bytes and metadata.
3. Left swipe means “Mark for review”, not “Delete now”.
4. The queue is inspectable and each item can be unmarked before the commit.
5. The in-app confirmation and Android system prompt are separate steps. If the user cancels or denies, retain the media and accurately preserve/report the queue state.
6. Re-check permission, selected/partial access and URI identity on resume and immediately before commit. Skip stale or inaccessible entries; never substitute a different item.
7. Use system trash / Recently Deleted on supported Android versions. Never invoke permanent delete from Smart Delete and never promise an exact retention period.
8. Exclude Hidden Album, Private Vault and already-trashed content by default. Do not surface those items through another entry point.
9. No broad storage permission, INTERNET permission, new dependency, database or background worker is approved by this plan.
10. Keep the entire feature local and usable offline.

## 5. Suggested first-slice journey

1. User opens Smart Delete from an explicit gallery action.
2. Intro/scope panel explains the current accessible photo count and selected/partial-access limitation.
3. A single photo appears full-screen, with progress and visible Keep / Mark for review actions.
4. Right swipe or Keep records Keep/Skip. Left swipe or Mark for review adds the item to the local queue. Undo reverses the most recent decision.
5. Pause/exit retains the local session if SD-OD-06 is approved.
6. The user opens the queue, inspects each item and unmarks anything they no longer want included.
7. A summary shows the final count. The user deliberately chooses the Recently Deleted action.
8. Leaf Gallery validates current access and media identity, requests Android system consent, then re-queries MediaStore and reports actual success, cancellation or failure.
9. The result appears in the CAND-008 Recently Deleted flow. Permanent deletion remains a separate, out-of-scope action.

## 6. Approval checklist

The owner should explicitly accept, reject or revise SD-OD-01 through SD-OD-11. The recommended defaults must not be treated as selected merely because they are documented here.

| Item | Owner status |
|---|---|
| SD-OD-01 through SD-OD-11 | PENDING — no explicit decision recorded |
| CAND-023 scope approval | PENDING |
| CAND-008 compatibility / fallback approval | PENDING |
| Phase 1 overall sign-off (PH1-D01 through PH1-D13 and other project gates) | PENDING |
| Phase 2 UX authorization | NOT GRANTED |

A decision on CAND-023 alone does not close Phase 1. The other Phase 1 decisions and first-release approval remain required.

## 7. After approval — gated sequence

1. Record the owner's exact choices in docs/DECISIONS.md, docs/PRODUCT_REQUIREMENTS.md, docs/FEATURE_BACKLOG.md and docs/ACCEPTANCE_CRITERIA.md.
2. Update the Master Plan and Phase 1 exit checklist only for choices actually approved.
3. Once the complete Phase 1 scope is approved, create Phase 2 navigation, screen inventory, wireframes and accessibility/error-state designs.
4. Do not implement until Phase 2 and Phase 3 have their own approvals.

## 8. Related documents

- [Smart Delete research](research/SMART_DELETE.md)
- [Recently Deleted / Trash research](research/RECENTLY_DELETED_AND_TRASH.md)
- [Phase 1 gap analysis](PHASE_1_GAP_ANALYSIS.md)
- [Phase 1 plan](PHASE_1_PLAN.md)
- [Acceptance criteria](ACCEPTANCE_CRITERIA.md)
- [Feature backlog](FEATURE_BACKLOG.md)
- [Feature & Tool Tree](FEATURE_TOOL_TREE.md)
- [AI Studio Blueprint](AI_STUDIO_BLUEPRINT.md)
- [Tool Build Prompts](../prompts/08_TOOL_BUILD_PROMPTS.md) — prompt template only; NOT approval of `CAND-023` or `SD-OD-01`–`11`, which all remain **PENDING**.
- [Project rules](PROJECT_RULES.md)

---
**Verification:** Documentation proposal only. Android build, lint, unit, UI, permission, offline, destructive-action and physical-device checks are NOT RUN; the repository currently has no Android source/build to test.
