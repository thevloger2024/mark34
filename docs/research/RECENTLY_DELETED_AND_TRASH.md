# MARK 34 — Recently Deleted, Restore and Permanent Delete Protection

**Project:** Leaf Gallery / MARK 34  
**Date:** 2026-12-17  
**Status:** Phase 1 research only. CAND-008 remains Pending; this document is not implementation approval.

## 1. Product goal

Provide a built-in, local/offline recovery area for photos and videos deleted from Leaf Gallery, with a separate and deliberate permanent-delete action. The feature should reduce accidental data loss, clearly show what can be restored and when system expiry may occur, and never upload media.

## 2. Android 11+ native MediaStore trash

Android 11 (API 30) introduced MediaStore trash operations:
- `MediaStore.createTrashRequest(contentResolver, uris, true)` creates a system confirmation request to move selected media into trash. The action is completed only after the user approves the system prompt.
- Querying with `MediaStore.QUERY_ARG_MATCH_TRASHED` and `MATCH_ONLY` can retrieve only trashed items; normal MediaStore queries filter trashed items by default.
- Restore uses the trash state transition back to false. The app can use the same trash request with `value=false` and must handle user cancellation/denial.
- `MediaStore.createDeleteRequest(contentResolver, uris)` creates a separate system confirmation request for permanent deletion. Do not treat an in-app tap as sufficient permission to permanently remove shared media.
- Android's official API notes that requests show the user a confirmation prompt. Leaf Gallery should not request the special `MANAGE_MEDIA` permission merely to bypass those confirmations.

No cloud or network service is needed for these operations.

## 3. System retention and expiry

- MediaStore provides `DATE_EXPIRES` for trashed items. Android documents the default trashed expiration as typically 30 days.
- Expired items are automatically deleted after their expiry time, typically during a subsequent device idle period.
- This is a system/provider behaviour, not a guaranteed fixed Leaf Gallery timer. The UI should read and display each item's actual `DATE_EXPIRES` when available; never hard-code "exactly 30 days" for all devices.
- If the provider gives no expiry value, show that the expiry date is unavailable rather than inventing one.
- Restore availability must be refreshed from MediaStore; items may disappear if another app, the user or the OS removes them.

## 4. Older Android versions and non-MediaStore files

The same MediaStore trash flag/request workflow is not available on Android versions before API 30. A compatible fallback is a separately managed, app-local trash area, but it is materially different from system trash:
1. Copy/stream the file into app-private storage, retain required metadata and original location information.
2. Verify the copied bytes (for example, by size and a cryptographic checksum) before treating the copy as recoverable.
3. Request/obtain the required system authorization to remove the original; never silently delete it.
4. If copy, verification, storage capacity or deletion authorization fails, leave the original untouched and explain the result.
5. Restore by writing a new file to the recorded destination or a user-chosen folder through an appropriate user-controlled storage flow; handle name conflicts.
6. Make the app-uninstall/data-loss consequence clear: app-private trash can be deleted on uninstall and it duplicates file storage.

For documents or files outside MediaStore, use a user-selected Storage Access Framework document/tree URI when appropriate. SAF is user-mediated access and is not a universal replacement for the photo/video MediaStore trash API. Do not request `MANAGE_EXTERNAL_STORAGE` as a shortcut for a normal gallery.

## 5. Suggested user experience (candidate, not approved)

- A "Recently Deleted" screen shows thumbnail, filename, media type, original location/folder if known, deleted date and expiry date/status when supplied by the provider.
- Restore is a clear action, available for each item and for a deliberately selected group where the platform supports it.
- Permanent Delete is visually and operationally separate from Restore.
- Before permanent deletion, show the number and names/thumbnails of selected items, approximate storage impact where known, and an unmistakable "cannot be undone" confirmation. Then invoke Android's system confirmation for shared MediaStore items.
- A short Undo action after moving items to trash may be provided only while restoration is still possible; it must not pretend to reverse a completed permanent delete.
- Empty Bin is a separate destructive action with an explicit count and confirmation; it must never be the default action or run automatically without the user-approved retention policy.
- The screen follows the user's Liquid Glass visual direction but destructive actions use high-contrast labels/icons and clear warnings, not translucent styling alone.

## 6. Safety rules

- No one-tap permanent deletion from gallery thumbnails or bulk-selection screens.
- Trashing and permanent deletion are different actions and must be labelled differently.
- Never report "deleted" until MediaStore/system or fallback operation confirms completion.
- If the system confirmation is cancelled/denied, the item remains in its prior state and the UI refreshes from MediaStore.
- Do not automatically empty the bin because of low storage. Warn the user and let them choose.
- Protect against stale URIs, permissions changing, storage removal, duplicate filenames and other apps modifying/deleting the same item.
- No media content, metadata or thumbnails leave the phone.
- All core trash, restore and permanent-delete flows must work with network disabled.

## 7. Open decisions before implementation

- Supported Android minimum version and whether Android 10 and below need an app-managed fallback.
- Whether Recently Deleted lists only media moved to trash by Leaf Gallery or all visible MediaStore trashed items.
- Whether fallback trash should retain files forever, use a user-configurable period or propose a 30-day period. No automatic fallback purge is approved yet.
- Whether the default deletion action is "Move to Recently Deleted" for all supported media, and how unsupported providers/files are handled.
- Whether the user wants a second in-app confirmation, biometric confirmation for permanent delete, or system confirmation alone.
- Behaviour when an item is missing, storage is removed, permissions are revoked, or the app is uninstalled.
- How much extra storage app-managed fallback may consume and whether oversized videos should be excluded or refused safely.

## 8. Required verification

- Android 11+ trash/restore/permanent delete prompts: approve, cancel, deny and retry.
- Verify normal gallery queries exclude trashed items; Recently Deleted queries include only the intended trashed state.
- Read the actual expiry field and test near-expiry/missing-expiry/unavailable-item cases.
- Test Android versions below API 30 using the proposed app-managed copy/verify/delete/restore fallback.
- Simulate low storage, interrupted copy, corrupted copy, checksum mismatch, duplicate filenames, removable storage, revoked permission and app process death.
- Verify original bytes remain unchanged until the recoverable copy is verified and user-authorized removal is completed.
- Verify restore result and output file in another gallery/file manager.
- Verify permanent deletion requires explicit in-app intent plus system authorization where applicable.
- Run all flows offline and inspect network traffic for zero uploads.

All checks remain NOT RUN until an exact scope is approved and code exists.

## 9. Official references

- MediaStore API — `createTrashRequest`, `createDeleteRequest`, trashed-item query and restore concepts: https://developer.android.com/reference/android/provider/MediaStore
- MediaStore columns — `IS_TRASHED` and `DATE_EXPIRES` including typical trash expiry: https://developer.android.com/reference/android/provider/MediaStore.MediaColumns
- Access media files — deleting, recoverable user consent, trash/delete requests and media management: https://developer.android.com/training/data-storage/shared/media
- Storage Access Framework — user-selected documents and persistent document storage: https://developer.android.com/training/data-storage/shared/documents-files


## Smart Delete integration boundary (CAND-023; Pending)

Smart Delete may send only an explicitly reviewed and user-confirmed queue into the system-trash flow above. A swipe itself must never call a trash/delete API. On API 30+, use the PendingIntent + Android system-consent sequence and verify provider state after the activity result. Smart Delete must not invoke permanent-delete. On older Android versions, do not use a destructive fallback until the CAND-008 app-managed policy has been separately approved, implemented and verified. See [Smart Delete swipe triage research](SMART_DELETE.md). CAND-023 remains Pending.

## Google AI Studio Implementation Contract

> **Status:** Planning contract only — `CAND-008` remains **Pending**. Cross-references: [Acceptance Criteria](../ACCEPTANCE_CRITERIA.md), [AI Studio Blueprint](../AI_STUDIO_BLUEPRINT.md), [File Tree](../FILE_TREE.md).

### 1. Target Kotlin files (`com.leafgallery.app`)
- `ui/screens/RecentlyDeletedScreen.kt`
- `ui/components/StickyGlassTopBar.kt`, `ui/components/StickyActionBar.kt`, `ui/components/ConfirmActionSheet.kt`, `ui/components/MediaGridTile.kt`, `ui/components/EmptyStateView.kt`, `ui/components/PermissionStateCard.kt`
- `data/media/MediaTrashManager.kt`, `data/media/MediaStoreDataSource.kt`, `data/media/MediaIdentityValidator.kt`
- `domain/model/MediaItem.kt`
- `util/DateFormatter.kt`, `util/FileSizeFormatter.kt`, `util/BlurCapability.kt`

### 2. Android platform APIs & API-level guards
- **API 30+ (Android 11+) native trash:**
  - `MediaStore.createTrashRequest(contentResolver, uris, true)` → launch returned `PendingIntent` via `IntentSenderRequest` for system user confirmation.
  - Query trashed items using `MediaStore.QUERY_ARG_MATCH_TRASHED` = `MediaStore.MATCH_ONLY` (ordinary queries exclude trashed items by default).
  - Restore using `MediaStore.createTrashRequest(contentResolver, uris, false)`.
  - Permanent delete using `MediaStore.createDeleteRequest(contentResolver, uris)` (always separate from trash/restore).
  - Read `MediaStore.MediaColumns.DATE_EXPIRES` (Unix seconds, provider-managed) per item.
- **Pre-API 30 (`Build.VERSION.SDK_INT < Build.VERSION_CODES.R`):** no native `createTrashRequest`. An app-managed fallback (app-private copy → checksum/read-back verify → authorized original deletion → restore with collision check) is **unresolved** and must NOT be enabled silently.
- **SAF documents:** user-mediated `DocumentsContract` URI/tree; not a replacement for MediaStore trash.

### 3. Runtime flow
**Happy path:**
1. Trash requests enter `MediaTrashManager` from explicit user action (or confirmed `CAND-023` queue review); launch API 30+ `PendingIntent` system consent and re-query MediaStore on `RESULT_OK`.
2. `RecentlyDeletedScreen` queries `MATCH_ONLY`, reads actual `DATE_EXPIRES` per item (displaying "Expiry unavailable" when null/missing), and renders thumbnail, name, type, and original folder if known.
3. **Restore:** launch `createTrashRequest(uris, false)`, re-query provider, and verify restored items return to ordinary gallery views.
4. **Permanent Delete / Empty Bin:** show high-contrast in-app irreversible confirmation with exact item count and approximate size → launch `createDeleteRequest(uris)` system confirmation → re-query before reporting completion.

**Failure / Permission-revoked / Offline path:**
1. On user cancel/denial of system consent, leave items in their prior state, re-query MediaStore, and never report false success.
2. On expired/externally removed/moved items, stale URIs, revoked permission, or unmounted volume, refresh safely without crashing.
3. On low storage, **never** auto-empty Recently Deleted; warn the user and let them decide.
4. Keep trash, restore, and permanent-delete flows 100% offline.

### 4. Feature-specific hard prohibitions
- Do NOT request `MANAGE_MEDIA` or `MANAGE_EXTERNAL_STORAGE` to bypass Android confirmation prompts.
- Do NOT hard-code an exact "30 days remaining" promise — always read `DATE_EXPIRES` per item.
- Do NOT provide one-tap permanent deletion from gallery thumbnails, bulk select, or Smart Delete.
- Do NOT auto-empty Recently Deleted on low storage or on a background timer.
- Do NOT silently delete originals on pre-API 30 without an approved, verified copy-and-checksum fallback.
- Do NOT upload media/metadata or add `INTERNET` permission.

### 5. Sticky Liquid Glass UI touchpoints
- **`StickyGlassTopBar`**: calm translucent bar with item count, honest expiry note, and separate **Empty Bin** action (high-contrast destructive cue, never default).
- **`StickyActionBar`**: pinned frosted bottom capsule when items are selected, clearly separating **Restore** from high-contrast **Delete permanently**.
- **`ConfirmActionSheet`**: unmistakable opaque/high-contrast irreversible-action warning sheet (never rely on translucent tint or colour alone for destructive actions).
- **Blur-free fallback**: via `BlurCapability`, use crisp translucent tint/gradient surfaces; never blur per-tile inside scrolling grids.

### 6. Acceptance criteria cross-link
- [../ACCEPTANCE_CRITERIA.md](../ACCEPTANCE_CRITERIA.md): Section 1 (`FR-001`, `FR-002`, `FR-003`, `FR-009`, `FR-010`), Section 4 (`UI-001`), Section 6 (`CAND-008` checklist).
- **Execution status:** `NOT RUN` (no Android source/build exists yet).

