# MARK 34 — Smart Delete Swipe Triage

**Project:** Leaf Gallery / MARK 34  
**Candidate:** CAND-023 — Smart Delete  
**Status:** Phase 1 research and planning only. CAND-023 remains Pending; this document is not approval to implement or release the feature.  
**Platform direction:** Native Android, Kotlin + Jetpack Compose; local/offline only.

## 1. Product goal

Add a dedicated, intentionally opened **Smart Delete** page for people who want to spend a little time reviewing their photo library one item at a time. Each currently accessible photo is shown large/full-screen. The user makes a quick keep-or-remove decision with a horizontal swipe, then reviews every proposed removal before any Android trash operation is requested.

The experience is a review assistant, not an automatic cleaner. It must never silently delete, permanently delete, upload, classify through a cloud service, or act on media outside the user's current permission scope.

## 2. Competitor and interaction research

The interaction pattern is commonly described as Tinder-style photo swiping or swipe-based photo triage:

- **Google Photos:** an Android Authority APK teardown described an experimental swipe-cleanup interface with a full-screen card, left/right decisions and a follow-up review step. This is evidence of a reported prototype/teardown, not proof that the feature shipped to every Google Photos user.
- **Pixder (Google Play listing, updated 6 Nov 2026):** its listing describes left-swipe marking for deletion, right-swipe keeping and up-swipe favouriting; visible buttons; Undo; a review queue where items can be sent back to the deck; month or screenshot scopes; and remembered progress. It states that nothing is deleted while swiping, and describes a later trash action with system confirmation. The up-swipe favourite gesture is not part of the Leaf Gallery request and is excluded unless the owner asks for it.

**Google Photos / Google One reports:** Android Authority also documented a Tinder-like swipe-cleanup UI in APK teardowns in 2025, including left/right card decisions, review counts and a final review screen. Those reports describe experimental/in-progress UI and are not a guarantee that every Google Photos user has the feature.

**Research conclusion:**

References:
Pixder additionally suggests two optional Phase 2 UX ideas worth evaluating: month or screenshot review scopes, and resumable progress. Neither is approved as a default or implementation requirement yet.
- Google Photos prototype/teardown reporting: https://www.androidauthority.com/google-photos-tinder-swipe-left-right-3589872/
- Pixder: https://play.google.com/store/apps/details?id=com.cumulus.pixder
- Google One swipe-cleanup report: https://www.androidauthority.com/google-one-swipe-ui-for-cleanup-3614669/

## 3. Proposed user journey

1. The user deliberately opens the separate **Smart Delete** page. Do not launch it automatically, schedule it, or interrupt ordinary gallery browsing.
2. Explain the current review scope and show the number of photos actually accessible to Leaf Gallery. Under selected/partial access, label the scope honestly; never imply that the entire phone library is included.
3. Show one photo at a time in a full-screen viewer/card. Preserve the photo's aspect ratio and allow a closer look/zoom. Show progress such as reviewed / remaining, without exposing inaccessible items.
4. **Swipe right = Keep / Skip.** Record the item as kept for this session; leave the original photo and its metadata unchanged.
5. **Swipe left = Mark for review / Delete Queue.** Add the item to a local pending-removal queue only. Do not call MediaStore trash/delete APIs and do not mutate the original during the gesture.
6. Offer a visible Undo action for the previous decision and visible Keep / Mark for review buttons as accessible alternatives to gestures. Avoid relying on color or motion alone to communicate a decision.
7. At the end, show a separate review screen containing every queued photo, a total count and (where reliably available) an estimated storage amount. Let the user open an item and remove it from the queue. Clearly distinguish "marked for review" from "deleted".
8. Only after the user selects an explicit action such as **Move selected to Recently Deleted**, request Android system confirmation for the supported MediaStore trash operation. Re-query the provider and report the actual result, including user cancellation or provider failures.
9. Once confirmed, refresh the gallery and connect the result to the existing CAND-008 Recently Deleted / Restore workflow. Smart Delete must not provide a one-tap permanent-delete path.

## 4. Scope proposal and open product choices

**Initial scope proposal:** photos only, because the request describes photos. Video triage is a separate open decision and must not be silently included.

Still requiring owner decision:
- Whether a session reviews all currently accessible photos or a chosen album, folder or date range.
- Whether the initial order is newest-first, oldest-first, random or user-selectable.
- Whether favourites are excluded, shown with an extra warning or included normally.
- Whether a session can be paused and resumed after leaving/restarting the app, and how much local progress is retained.
- Whether queued removal can be applied to one photo at a time or as a batch.
- Whether storage savings are shown, and how to communicate estimates for cloud/provider/compressed media.
- Video support, supported Android range and behaviour on Android versions without MediaStore trash.
- Whether the first release includes only photos visible through full/partial MediaStore access or also user-selected SAF items. SAF documents should not be silently mixed into the gallery queue.

These choices must become explicit requirements before Phase 2 UX sign-off.

## 5. Android platform and deletion safety

- Use the Images MediaStore collection / ContentResolver for the proposed photo-only baseline. Query off the main thread, paginate large libraries and load thumbnails efficiently. Include only items currently accessible to the app.
- Re-check media permission and selected-photo access after app resume and before final queue execution. Android's Selected Photos Access guidance says to query MediaStore with ContentResolver rather than rely on stale cached library data, refresh onResume and treat selected-item URI access as temporary. If a queued item is no longer accessible, remove it from the actionable queue and explain the changed count. Reference: https://developer.android.com/about/versions/14/changes/partial-photo-video-access.
- On Android 11 / API 30 and later, MediaStore.createTrashRequest(ContentResolver, collectionOfUris, true) returns a PendingIntent. Launching its IntentSender displays Android system consent. The operation completes before the activity result is delivered; treat RESULT_OK as approval and then re-query MediaStore to verify actual state. The prompt covers the requested media set, including items for which the app may already have write access. Smart Delete may create the request only after the user has inspected and confirmed the queue in-app.
- The Android system trash request is not permanent deletion. Permanent deletion is a separate API/system-consent flow and is outside Smart Delete.
- Connect successful trash operations to CAND-008. MediaStore.MediaColumns.DATE_EXPIRES is a read-only Unix timestamp in seconds; Android documents the default trashed expiry as typically 30 days, but expiry is provider/system-managed and expired items may be removed during a subsequent device-idle period. Read the actual value where available; do not promise exact retention.
- Do not request MANAGE_MEDIA or MANAGE_EXTERNAL_STORAGE to bypass Android confirmation.
- On Android versions before API 30, the same MediaStore trash request is unavailable. The older-version app-managed fallback documented by CAND-008 remains unresolved. Until a separately approved, tested copy-and-verify fallback exists, disable the final removal action on unsupported versions and explain the limitation. Never replace it with silent or permanent deletion.
- When system confirmation is cancelled/denied, leave all items in the library, do not clear queue entries as though deletion succeeded, and refresh actual provider state.

## 6. Privacy, offline and architecture boundaries

- Process all browsing, decisions, queue state and deletion locally. The feature works with network disabled.
- No login, cloud backup, upload, online classification, AI API, analytics, ads, telemetry or network permission/client.
- No face recognition, object recognition or AI-based "bad photo" judgement is implied. The feature only helps the user make manual decisions.
- Exclude inaccessible, trashed, hidden-album and Private Vault items from the ordinary Smart Delete list unless a separately approved design explicitly integrates them. Never surface private/vault content by default.
- Keep only the minimum session/queue state needed. Its persistence, encryption, backup exclusion and lifecycle must be decided in Phase 3. Do not add Room, SQLite, another database, dependency or background worker during Phase 1.
- Preserve original bytes, filename, EXIF and location metadata for items marked Keep. A left-swipe decision itself must not change the source file.
- Avoid logging media URIs, filenames, paths, thumbnails, content or queue details.

## 7. Accessibility and interaction details

- Support TalkBack announcements for current item position, action result and remaining count without reading sensitive filenames by default.
- Provide large visible Keep and Mark for review controls, undo, pause/exit and a review-queue entry point; gestures are optional shortcuts.
- Respect system font/display scaling for labels and controls; keep actionable touch targets accessible.
- Provide restrained motion and a reduced-motion-friendly transition. Do not make swipe animation the only feedback.
- Handle rapid repeated swipes, interrupted image loads, orientation changes, process death, permission revocation and media removal without applying an unintended action.
- Do not auto-advance until the user's gesture/button action is accepted; prevent duplicate decisions from double taps or stale callbacks.

## 8. Candidate acceptance criteria (all NOT RUN)

| ID | Observable acceptance criterion | Verification |
|---|---|---|
| SD-01 | Smart Delete is opened only by an intentional user action from the app. | Navigate in/out and verify no automatic launch or scheduled background run. |
| SD-02 | Each card shows one currently accessible photo in a full-screen/proportional viewer; progress counts match the query scope. | Seed mixed media and partial-permission fixtures; compare shown items and counts to MediaStore. |
| SD-03 | Right swipe and visible Keep button preserve the source and record Keep/Skip. | Compare bytes, metadata and provider state before/after; test both paths. |
| SD-04 | Left swipe and visible Mark for review button only enqueue the item; no trash/delete API is called. | Instrument provider calls and assert zero mutations during triage. |
| SD-05 | Undo restores the previous decision and item order/state correctly. | Test repeated decisions, boundary cases, rapid gestures and session interruption. |
| SD-06 | Review queue lists every proposed removal; an item can be inspected and unmarked. | Verify queue count/list and removal from queue before commit. |
| SD-07 | No removal occurs until a distinct user confirmation and Android system prompt are approved. | Approve, cancel and deny; verify provider state after each outcome. |
| SD-08 | Successful removals enter Recently Deleted using the supported platform trash flow; permanent delete is never invoked. | Inspect API calls/provider state on API 30+; verify CAND-008 restore. |
| SD-09 | Permission changes, stale URIs, removed media and provider errors never affect an unintended item. | Revoke/partial-select, move/delete externally, remove volume and inject provider failures. |
| SD-10 | No inaccessible, hidden, vault or already-trashed item is shown by default. | Seed each category and compare UI to eligible MediaStore results. |
| SD-11 | All triage and review actions work offline with no network/AI/upload path. | Airplane-mode test, manifest/dependency/source audit and runtime network capture. |
| SD-12 | TalkBack and visible controls provide an equivalent non-gesture route; motion can be reduced. | Accessibility audit, TalkBack traversal and reduced-motion setting tests. |
| SD-13 | App exit/process death and media/permission changes recover safely without duplicate or stale decisions. | Pause/resume, kill/restart, permission change and media mutation tests. |
| SD-14 | Unsupported Android versions do not silently delete; the feature explains unavailable trash support until a CAND-008 fallback is approved. | Pre-API-30 device/emulator test and API-call audit. |

All checks remain **NOT RUN** because there is no Android app source/build in the inspected repository and CAND-023 is Pending.

## 9. Required owner decisions before implementation

1. Photos only for the first version, or include videos too?
2. Review all accessible photos or allow album/date filters?
3. What should the default order be?
4. Should session progress survive app restart?
5. Which minimum Android version is supported, and should Smart Delete be unavailable where safe system trash is unsupported?
6. Should the feature be staged as P1 or P2 for the first release?
7. Should the first deck offer month/screenshot scopes, or start with all currently accessible photos?
8. Should progress resume after app restart, or should the first version keep session-local progress? Persistent progress needs an approved local-state lifecycle and backup-exclusion design.
9. Should favourite photos be excluded, included normally or shown with a warning? No favourite gesture/action is included in the current request.

**Recommended safe starting point for review:** photos only; full-screen card; right = Keep/Skip; left = queue for review; visible buttons + Undo; separate queue review; API 30+ system trash confirmation; no permanent delete; defer older Android delete fallback and video support until separately resolved. This is a recommendation, not owner approval.

## 10. Official platform references

- Android MediaStore API: https://developer.android.com/reference/android/provider/MediaStore
- Android MediaStore columns (IS_TRASHED / DATE_EXPIRES): https://developer.android.com/reference/android/provider/MediaStore.MediaColumns
- Android selected/partial photo-video access: https://developer.android.com/about/versions/14/changes/partial-photo-video-access
- Android shared media storage and user confirmation flows: https://developer.android.com/training/data-storage/shared/media
- Leaf Gallery's existing delete/restore research: [Recently Deleted and Trash](RECENTLY_DELETED_AND_TRASH.md)
- Android media permissions and partial access: [Android Media Access](ANDROID_MEDIA_ACCESS.md)
