# MARK 34 — File Operations Research (CAND-009)

**Project:** Leaf Gallery | **ID:** MARK 34
**Research checked:** 2026-12-17
**Status:** Technical discovery only. CAND-009 remains Pending; no feature is approved for implementation.
**Scope:** User-initiated Move, Copy, Rename, Share and Delete for currently accessible local photos/videos. This is a gallery-media workflow, not a general-purpose file manager.

## 1. Product and safety boundary

- Every action must begin from an explicit user selection and must show the target and likely effect before any original is changed.
- Operate only on items that are currently accessible under the active full/selected/partial media permission state or a current user-granted SAF URI. Never use stale cached rows to act on media that is no longer accessible.
- Preserve the source by default. Copy never removes the source. A cross-provider or cross-volume Move that cannot be completed by a provider-native operation must not silently become copy-then-delete.
- Never overwrite a destination item by default. Detect name collisions and require an explicit, understandable resolution; the final suffix/rename UX remains a product decision.
- Treat multi-select as a collection of individual outcomes. A partial failure must be shown honestly; never report the entire batch as successful when some items were denied, skipped or failed.
- Execute file I/O off the main thread, with progress for long copies, cancellation where safe, bounded memory and clear storage/permission/provider error states.
- Re-query the relevant provider after a successful operation. Update/remove stale UI rows only after provider confirmation; a rename or SAF operation may return a new URI/document ID.
- Keep Hidden Album and Private Vault items out of ordinary bulk actions by default. Explicit actions from a dedicated protected surface require separate UX/security approval. Never expose decrypted vault bytes through an ordinary share cache.
- All core actions operate locally/offline. A user-launched Android Sharesheet can pass a selected item to another app; that is an explicit user-directed transfer, not automatic upload by Leaf Gallery. The receiving app may independently use its own network.
- No AI API, backend, account, analytics, telemetry, cloud backup, automatic upload, network client or INTERNET permission is needed for these platform flows.

## 2. Android access models

### 2.1 MediaStore shared photos and videos

- Use the appropriate Images or Video collection and a content URI for each currently accessible item. Do not build raw filesystem paths from RELATIVE_PATH.
- On Android 10 (API 29) and later, an app can update media items that it owns without storage-related permission. Android documents changing DISPLAY_NAME or RELATIVE_PATH through ContentResolver.update(); changing RELATIVE_PATH can move the file on disk.
- Under scoped storage, an app ordinarily cannot modify media contributed by another app without user authorization. Android 10 provides the RecoverableSecurityException user-action flow for an item. Android 11+ provides MediaStore.createWriteRequest() to request write access for a selected group.
- Do not assume a write grant or provider operation succeeds. Handle denial, cancellation, SecurityException, missing item, read-only volume and provider errors; re-query after success.
- API 29+ RELATIVE_PATH is an organisational MediaStore field, not a path to concatenate with File APIs. A target folder/volume and supported media collection must be validated.

### 2.2 Storage Access Framework (SAF) documents

- Use SAF when the user must select a destination or when media is outside the ordinary photo/video collection, such as another app's Downloads/document or a provider-managed location.
- DocumentsContract exposes provider operations, but they are capability-based: inspect document flags such as FLAG_SUPPORTS_COPY, FLAG_SUPPORTS_MOVE, FLAG_SUPPORTS_RENAME and FLAG_SUPPORTS_DELETE before offering an operation.
- DocumentsContract.copyDocument() and moveDocument() are available from API 24; renameDocument() from API 21. A provider may return null or throw when the operation cannot be completed. Do not assume all OEM, cloud, removable-storage or third-party providers support the same capabilities.
- DocumentsContract.renameDocument() can return a different document URI when the provider changes the document ID. Replace the cached URI with the returned one and re-query the parent.
- SAF URI access is granted by the user's picker action. Persist a tree grant only when the product needs ongoing access and the returned flags permit it; gracefully handle revoked grants and provider unavailability.
- If a provider lacks a native copy capability but allows create/read/write, a stream-copy fallback may be evaluated. It must be cancellable, bounded-memory and preserve the source. If the output cannot be verified, remove only the incomplete destination created by Leaf Gallery and leave the original untouched.

## 3. Operation-by-operation design

### 3.1 Rename

1. Show a rename sheet with the current display name and preserved file extension by default.
2. Validate empty names, illegal/provider-rejected characters, path separators, trailing dots/spaces, length constraints and collision with an existing item in the same destination.
3. For media owned by Leaf Gallery, use a MediaStore metadata update. For other apps' media, obtain the platform user approval required for the Android version before writing.
4. For SAF documents, call renameDocument() only when the document advertises rename support. Use the URI returned by the provider; never continue using a potentially stale URI.
5. Re-query and verify the resulting display name and item identity. Do not decode/re-encode media or change image/video bytes merely to rename it.

**Open decisions:** exact extension-edit policy, duplicate-name prompt/suffix strategy, batch rename support and Undo behaviour.

### 3.2 Move

1. Let the user choose a destination folder/volume and preview the source and destination.
2. For supported MediaStore items, prefer the platform metadata update to RELATIVE_PATH (with required user authorization for items owned by other apps). This is a provider-level move, not a hidden path-based filesystem shortcut.
3. For SAF, use DocumentsContract.moveDocument() only when the source advertises FLAG_SUPPORTS_MOVE and the provider reports success.
4. A cross-volume or cross-provider move may require copy plus deletion. Do not perform that destructive fallback automatically. A separately approved workflow must copy, verify the destination, then ask for a distinct system/user deletion authorization for the source; otherwise report Move as unsupported and offer the non-destructive Copy action.
5. After success, re-query both source and destination, reconcile folder/album counts and refresh affected timeline rows. If the operation fails or the result is uncertain, do not delete or hide the source.

**Open decisions:** supported destination roots, removable-volume support, cross-volume policy, folder creation UX, and whether any verified copy-then-delete flow is permitted.

### 3.3 Copy

1. Keep the source unchanged. Show the destination and collision resolution before starting.
2. Prefer provider-native copy when SAF advertises FLAG_SUPPORTS_COPY. Otherwise consider a stream copy through ContentResolver input/output streams or file descriptors; do not load an entire photo/video into RAM.
3. For a new MediaStore item on API 29+, insert it as app-owned pending media using IS_PENDING=1, write the complete stream, close/flush it, validate byte count and available integrity checks, then publish by setting IS_PENDING=0. IS_PENDING is only for an incomplete new write; never use it as a hidden-album flag.
4. For a SAF destination, create the document only if the directory advertises create support. Stream bytes to it and check provider errors. Clean up only a partial destination that Leaf Gallery created when safe; never modify the source on failure.
5. Handle cancellation, insufficient space, source read failure, destination write failure, storage removal, duplicate names, process death and provider disconnect. A failed/partial copy must not appear as a completed gallery item.
6. Byte-copying preserves embedded media bytes when the provider copy is exact, but provider-derived dates, folder metadata and MediaStore columns can differ. Metadata preservation rules need a separate test and product decision.

**Open decisions:** default destination, copy naming/suffix rules, metadata/date preservation, cross-volume support, and whether post-copy integrity verification is a mandatory checksum/read-back for all file sizes.

### 3.4 Share

- For a selected media URI, use Android's Sharesheet with ACTION_SEND for one item or ACTION_SEND_MULTIPLE for multiple items, an accurate MIME type and a content:// URI.
- Grant temporary read access with Intent.FLAG_GRANT_READ_URI_PERMISSION; include ClipData for multi-item grants where required. Do not use Uri.fromFile(), file:// URIs, raw paths or broad storage permission as a sharing mechanism.
- For an app-private file that must be shared, FileProvider can expose a narrowly configured content URI; do not create a public or whole-storage path grant. No FileProvider setup or manifest provider is approved yet.
- Present the system chooser only after the user selects Share. The chosen recipient app receives the selected content; Leaf Gallery must not upload it itself or silently share additional media.
- Hidden Album and Private Vault content are excluded from normal share selection by default. Sharing hidden/vault items, especially any decrypted vault stream, requires a separately approved security and temporary-file design.

**Open decisions:** share format/MIME fallback, multiple-selection limit, metadata/EXIF stripping (default not assumed), vault sharing prohibition or explicit export, and exact hidden-item interaction.

### 3.5 Delete

- Delete must never be a one-tap ambiguous action. The UI must clearly distinguish Move to Recently Deleted/Trash from Delete permanently.
- If CAND-008 is approved, Android 11+ shared-media trash uses MediaStore.createTrashRequest() and its system consent. Restore and retention remain governed by CAND-008, including actual provider expiry.
- Permanent deletion of shared MediaStore items on Android 11+ uses createDeleteRequest() and the Android system consent prompt. Add an in-app irreversible-action explanation before presenting that system request.
- On Android 10, other-app item deletion may require handling RecoverableSecurityException; older versions, SAF documents and non-MediaStore items need their own permission/provider handling. Do not infer silent deletion support.
- For SAF documents, call DocumentsContract.deleteDocument() only when FLAG_SUPPORTS_DELETE is present and after the user's clear delete action. Provider deletion is not the same as MediaStore trash.
- A denied/cancelled system prompt leaves the source as-is. After any delete request, re-query and verify the item is gone or trashed before reporting completion.
- Do not request MANAGE_MEDIA or MANAGE_EXTERNAL_STORAGE merely to bypass user confirmations. Do not auto-empty trash on low storage or use hidden/private markers as substitutes for deletion.

**Boundary:** Recently Deleted, restore, trash expiry and permanent-delete safeguards are primarily CAND-008. CAND-009 defines the gallery action entry point and must not invent a competing trash implementation.

## 4. Permission and privacy checklist

- Respect current full/selected/partial media access. A previous read permission does not imply write/delete authority.
- Android 10+ items owned by Leaf Gallery and items contributed by other apps have different write/delete paths. Test both ownership classes.
- On Android 11+, use user-facing per-operation or selected-group system consent for write/trash/delete. Do not add MANAGE_MEDIA as a convenience shortcut.
- SAF must be explicitly user-mediated and scoped to the selected URI/tree. Do not request broad all-files access.
- No new permission, provider, URI grant, manifest entry, FileProvider, dependency or database is selected during Phase 1.
- Do not retain a share grant longer than needed or expose source filesystem paths in UI, logs or intents.
- Never include inaccessible, trashed, hidden or vault items in routine bulk actions. Revalidate identity and permission just before mutation.
- Search strings, filenames, source/destination paths and media metadata must not be logged or transmitted.

## 5. Failure handling and data integrity

| Failure case | Required safe behaviour |
|---|---|
| User denies/cancels system consent | Make no mutation; retain original; explain that the action was cancelled. |
| Stale URI or revoked media permission | Stop; re-query current accessible items; never act on a reused/stale row identity. |
| Name collision | Do not overwrite; ask for a different name or use a clearly disclosed non-destructive suffix policy after approval. |
| Copy interrupted / low storage | Do not publish partial output; keep source; clean up only owned partial destination where safe. |
| Move capability absent | Do not simulate a destructive move; report unsupported or offer Copy separately. |
| Provider returns null / throws | Report failure/unsupported; re-query source and destination before deciding final state. |
| Batch partially fails | Show success/failure per item; never claim all succeeded. |
| App/process stops during operation | Reconcile source/destination on next launch; do not infer success from a started operation. |
| Destination volume disconnects | Stop writes safely; keep source intact; remove only incomplete owned destination if safe. |
| Share target cannot read URI | Show chooser/recipient error; do not fall back to file:// or broad storage access. |

## 6. Target-device verification plan

Run all tests on the user's POCO M6 5G / Android 15 and at least one lower-capability supported Android device after implementation and API range selection:

- MediaStore items created by Leaf Gallery versus items created by Camera, WhatsApp and another gallery app.
- Full access, Android 14+ selected/partial access, denied/revoked permission, app resume and stale URI cases.
- API 29 RecoverableSecurityException paths and API 30+ createWriteRequest/createDeleteRequest/createTrashRequest system prompts; older supported API fallback.
- Rename with extension preservation, Unicode, invalid characters, duplicate names and provider URI re-issue.
- Move within same folder, between folders, different storage volumes, removable storage and SAF providers that do/do not advertise move support.
- Copy small photo, large photo and long video; bounded memory; storage-full; cancellation; interrupted writes; corrupted/truncated output; duplicate filenames; source hash unchanged.
- SAF Copy/Move/Rename/Delete support flags, unsupported provider, provider disconnect and revoked persisted URI permission.
- Single and multiple share, MIME type, temporary URI read permission, chooser cancellation, target app access and no raw file path.
- Trash versus permanent deletion, in-app confirmation, system prompt cancellation/denial, restore path and actual provider state.
- Hidden Album and Private Vault exclusion from ordinary bulk selection and normal sharing.
- Network disabled: operations remain local; merged manifest contains no newly added network permission/client; runtime traffic shows no Leaf Gallery upload/API path.

All checks remain **NOT RUN** until the exact feature scope is approved and implemented.

## 7. Product decisions still open

1. Whether all five actions are required in the first release or should be prioritized separately.
2. Which media types are in scope: photos/videos only, or audio/document support through SAF as well.
3. Which destinations are allowed: gallery folders only, user-selected SAF folders, Downloads, removable storage or cross-volume.
4. Name collision strategy and extension editing policy.
5. Whether copy must verify with a full checksum/read-back for every file or use a measured size-sensitive policy.
6. Whether Move may offer a separate verified copy-then-system-delete fallback when native move is unsupported.
7. Whether Delete always enters CAND-008 Recently Deleted where available, and exact behaviour on older Android.
8. Whether batch operations are required and how partial success is shown.
9. Whether share metadata/EXIF is preserved or optionally stripped, and whether hidden/vault items can ever be shared.
10. Minimum Android API and Play distribution policy; no new permission is approved by this research.

## 8. Official Android references

1. Shared media, MediaStore ownership, update, RecoverableSecurityException and group consent: https://developer.android.com/training/data-storage/shared/media
2. MediaStore API and createWriteRequest/createTrashRequest/createDeleteRequest: https://developer.android.com/reference/android/provider/MediaStore
3. DocumentsContract copy/move/rename/delete and provider capability requirements: https://developer.android.com/reference/android/provider/DocumentsContract
4. Secure file sharing with content URIs and temporary read grants: https://developer.android.com/training/secure-file-sharing/share-file
5. AndroidX FileProvider reference for narrowly scoped app-private sharing: https://developer.android.com/reference/androidx/core/content/FileProvider

---

**Conclusion:** All five operations are technically possible through Android platform APIs, but their behaviour differs by media ownership, API level and provider capabilities. The safest baseline is copy-with-source-preservation, capability-checked move/rename, explicit Sharesheet transfer using content URIs, and a separately consented trash/permanent-delete path. CAND-009 remains Pending; no code, dependency, manifest permission, provider or first-release scope is approved.

## Google AI Studio Implementation Contract

> **Status:** Planning contract only — `CAND-009` remains **Pending**. Cross-references: [Acceptance Criteria](../ACCEPTANCE_CRITERIA.md), [AI Studio Blueprint](../AI_STUDIO_BLUEPRINT.md), [File Tree](../FILE_TREE.md).

### 1. Target Kotlin files (`com.leafgallery.app`)
- `data/media/MediaFileOperations.kt`, `data/media/MediaTrashManager.kt`, `data/media/MediaStoreDataSource.kt`, `data/media/MediaIdentityValidator.kt`
- `permissions/SafContractHelper.kt`, `permissions/MediaPermissionManager.kt`
- `ui/components/StickyActionBar.kt`, `ui/components/GlassBottomSheet.kt`, `ui/components/ConfirmActionSheet.kt`
- `domain/model/MediaItem.kt`, `util/FileSizeFormatter.kt`

### 2. Android platform APIs & API-level guards
- **Rename / Move (MediaStore):** `ContentResolver.update(uri, ContentValues)` on `DISPLAY_NAME` / `RELATIVE_PATH` (API 29+ for owned items). Other-app items: `RecoverableSecurityException` (`Build.VERSION.SDK_INT == Build.VERSION_CODES.Q` / API 29) and `MediaStore.createWriteRequest()` (`Build.VERSION.SDK_INT >= Build.VERSION_CODES.R` / API 30+).
- **Copy (MediaStore):** API 29+ `IS_PENDING = 1` on insert → bounded stream copy via `ContentResolver.openInputStream`/`openOutputStream` → verify → update `IS_PENDING = 0`.
- **SAF operations:** `DocumentsContract.copyDocument()` / `moveDocument()` (API 24+), `renameDocument()` (API 21+, always adopt returned URI), `deleteDocument()` — always gated by `FLAG_SUPPORTS_COPY`, `FLAG_SUPPORTS_MOVE`, `FLAG_SUPPORTS_RENAME`, `FLAG_SUPPORTS_DELETE`.
- **Share:** `Intent.ACTION_SEND` / `ACTION_SEND_MULTIPLE` via Android Sharesheet with `content://` URI, accurate MIME type, `ClipData`, and `Intent.FLAG_GRANT_READ_URI_PERMISSION`.
- **Delete / Trash:** delegate shared-media trash & permanent delete to `MediaTrashManager` (`CAND-008`: `MediaStore.createTrashRequest()` / `createDeleteRequest()` on API 30+).

### 3. Runtime flow
**Happy path:**
1. User selects currently accessible item(s) (excluding Hidden/Vault items from ordinary bulk flows) and chooses Move, Copy, Rename, Share, or Delete.
2. Revalidate identity and current access via `MediaIdentityValidator` and `MediaPermissionManager` immediately before execution.
3. Show target sheet (`GlassBottomSheet` / `ConfirmActionSheet`) with collision check and clear effect description (distinguishing Trash vs Permanent Delete).
4. Execute I/O off the main thread (`Dispatchers.IO`) using bounded buffers, reporting progress and tracking per-item results for batches.
5. For API 30+ non-owned items, launch the system `IntentSender` from `createWriteRequest` / `createTrashRequest` / `createDeleteRequest` and wait for activity result.
6. Re-query source and destination providers after completion; replace any URI re-issued by `renameDocument()`.

**Failure / Permission-revoked / Offline path:**
1. On user cancel/denial of system consent, make zero mutations, preserve originals, and show cancelled feedback.
2. On name collision, refuse silent overwrite and prompt for resolution.
3. On copy interruption, low storage, or volume disconnect, leave source untouched and delete only the incomplete owned `IS_PENDING` destination when safe.
4. When `FLAG_SUPPORTS_MOVE` is absent or cross-volume move is unsupported, do NOT run destructive copy-then-delete; offer Copy separately.
5. For partial batch failures, display honest per-item status; never report false all-success.
6. Operate 100% offline (Sharesheet is a user-initiated OS handoff, not a Leaf Gallery upload).

### 4. Feature-specific hard prohibitions
- Do NOT use `Uri.fromFile()`, `file://` URIs, or raw filesystem paths built from `RELATIVE_PATH`.
- Do NOT silently overwrite existing destination files.
- Do NOT silently turn an unsupported Move into copy-then-delete.
- Do NOT use `IS_PENDING` as a hidden-album flag.
- Do NOT request `MANAGE_MEDIA`, `MANAGE_EXTERNAL_STORAGE`, or `INTERNET`.
- Do NOT add an unapproved `FileProvider` manifest entry or share decrypted Vault bytes through ordinary share caches.
- Do NOT log filenames, paths, URIs, or metadata.

### 5. Sticky Liquid Glass UI touchpoints
- **`StickyActionBar`**: pinned frosted bottom capsule appearing during multi-select with crisp, high-contrast action icons/labels (48dp+ targets).
- **`GlassBottomSheet`**: calm frosted rename / destination picker / copy-progress sheet with explicit Cancel control.
- **`ConfirmActionSheet`**: high-contrast confirmation sheet separating **Move to Recently Deleted** from **Delete permanently** (never translucent-only for destructive intent).
- **Blur-free fallback**: via `BlurCapability`, use crisp translucent tint/gradient surfaces with hairline edge borders.

### 6. Acceptance criteria cross-link
- [../ACCEPTANCE_CRITERIA.md](../ACCEPTANCE_CRITERIA.md): Section 1 (`FR-001`, `FR-002`, `FR-003`, `FR-009`, `FR-010`), Section 4 (`UI-001`), Section 15 (`CAND-009` table).
- **Execution status:** `NOT RUN` (no Android source/build exists yet).

