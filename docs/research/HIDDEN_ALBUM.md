# Hidden Album — Android Research

**Project:** MARK 34 / Leaf Gallery  
**Candidate:** CAND-006  
**Research checked:** 2026-12-17  
**Status:** Requirements discovery only. CAND-006 remains Pending; no UI, app lock, permission, database, dependency, manifest or source-code change is approved.

## 1. Exact meaning and security boundary

The proposed **Hidden Album** is an in-app visibility filter only:

- Selected items disappear from Leaf Gallery's ordinary Timeline, Albums, Search, Favourites, Memories, categories, duplicate-review results and other normal browsing surfaces.
- The items remain visible in a separate Hidden Album screen inside Leaf Gallery.
- Hiding/unhiding changes only Leaf Gallery's local visibility metadata. It does not move, rename, copy, encrypt, trash, delete or rewrite the original photo/video.
- No additional Android media permission is needed beyond the approved gallery access model.
- The feature must work fully offline. No account, cloud service, API key, network call or AI API is involved.

**This is not secure storage.** The original media remains in shared storage and can still be visible to other gallery apps, file managers, device-transfer/USB access and apps that already have permission to read it. Anyone who can open Leaf Gallery may be able to enter Hidden Album and unhide an item. Do not advertise it as encrypted, private vault, PIN-protected or biometric-protected.

The separate CAND-007 Private Vault is the candidate for authenticated encrypted app-private storage. Do not blend its threat model or promised security into CAND-006.

## 2. Recommended local-only data model (architecture proposal)

The simplest design is an app-local hidden-item marker associated with each permitted MediaStore item. This is metadata about a shared file, not a replacement copy of the media.

Candidate identity fields:
- MediaStore collection/media type (Images or Video).
- Storage volume name.
- MediaStore row ID / content URI.
- A small validation fingerprint from available metadata (for example MIME type, byte size and a modified/content-generation marker) to detect an ID that now points to a different item.

Do not rely on a display name, filename, folder name or row ID alone as a permanent identity. Media can be moved, renamed, rescanned, restored or moved between volumes; IDs/URIs may change. On each refresh, re-resolve and validate the current accessible record before applying hidden status. If identity cannot be matched confidently, do not hide an unrelated file; mark the record stale for safe reconciliation.

Persist only the minimum hidden-item identifiers/validation metadata needed. The exact persistence implementation belongs to Phase 3:
- Candidate: small app-private file/metadata store in internal storage.
- Because the product rule forbids cloud backup, use a no-backup location or explicit backup exclusions for this state. Do not silently place hidden-item metadata in default-backed-up app preferences/database.
- Do not add Room, DataStore or another library during research.
- Do not store photo/video bytes, thumbnails or full filesystem paths in the hidden-state index.

Android documents that app-specific internal storage is sandboxed from other apps and removed when the app is uninstalled. If the index is lost on uninstall, the original shared photos/videos remain untouched; after reinstall they may appear in normal Leaf Gallery views because the local hidden-state markers are gone. Make this limitation clear if this candidate is implemented.

## 3. Why common Android hiding tricks are not suitable

### Do not create or remove `.nomedia` as this feature's hide toggle

Android documents `.nomedia` (MediaStore.MEDIA_IGNORE_FILENAME) as a marker that tells the media scanner to ignore media in the containing directory and its subdirectories. This is directory-wide, affects media scanning beyond Leaf Gallery, and can hide unrelated files stored in that folder from other gallery/music apps. It also does not encrypt the files or protect access through file managers. A per-item app-local visibility marker is safer for the proposed in-app-only feature.

Do not create a shared folder or move media merely to apply a `.nomedia` marker.

### Do not misuse MediaStore state flags

- `IS_PENDING` means an item is still being inserted by its owner; other apps cannot open it until it is published. It is not a supported hidden-album flag.
- `IS_TRASHED` marks media as trashed with system expiry/restore semantics. It belongs to the separate Recently Deleted candidate CAND-008, not Hidden Album.
- `IS_FAVORITE` represents a user's media favourite flag in MediaStore, not an app-private hide marker.

Never alter these flags to simulate hiding.

## 4. Proposed behaviour and user journey (not approved yet)

1. From an ordinary media item or multi-selection, user chooses **Hide from Leaf Gallery**.
2. Leaf Gallery records the local hidden marker only after validating that the item is currently accessible.
3. The item disappears from every normal Leaf Gallery surface after the next consistent data refresh.
4. An Undo action may be offered immediately after hiding. Exact duration/interaction remains a Phase 2 UX decision.
5. The user opens a separate Hidden Album section and sees currently accessible, validated hidden items.
6. From that section, user selects **Unhide**. The local marker is removed and the item returns to its ordinary views after refresh.
7. If an item is deleted externally, moved, renamed, becomes inaccessible or its MediaStore identity changes, show no stale thumbnail/content; reconcile the marker without ever attaching it to an unrelated file.

The Hidden Album is not proposed to require a PIN, pattern, fingerprint, face authentication or a separate lock. Those requirements would be a different security feature and need explicit approval. An OS-level screen lock is not a Leaf Gallery encryption feature.

## 5. Surfaces that must respect hidden state

If CAND-006 is approved, the visibility filter must be consistently applied to:
- Timeline and date groups (CAND-001).
- Physical-folder and virtual albums/counts/covers (CAND-002).
- Favourites and normal sort lists (CAND-003).
- Metadata search and filter results (CAND-004).
- Exact-duplicate and near-duplicate scan results (CAND-005).
- Smart categories, Memories/stories, widgets and other future normal gallery suggestions.
- Default recent/last-viewed surfaces and ordinary in-app media pickers.

Only the explicit Hidden Album flow should show hidden content inside Leaf Gallery. Do not claim to suppress operating-system sharesheet suggestions or hide media from other apps, because the shared original remains in place.

## 6. Permissions, refresh and failure handling

- Use only the existing, approved photo/video media access. No new permission or broad all-files access is needed just to mark an item hidden.
- Hidden Album contents must be bounded to items that remain accessible under current full/selected/partial permission. Do not expose a cached title, thumbnail or media URI after access is revoked.
- If media access is partial, describe Hidden Album as showing hidden items Leaf Gallery can currently access—not every hidden item on the phone.
- Reconcile on app resume, permission changes, media move/rename/delete, MediaStore ContentObserver notification, MediaStore version/generation update and volume attach/eject, following existing media refresh research.
- If local metadata write fails (low storage, corruption or I/O error), do not pretend the item was hidden. Leave the original unchanged and show a recoverable error.
- If the app is uninstalled, app-private hidden markers are removed with app data; shared original media are not deleted by this feature.
- Do not sync hidden markers, file names, thumbnails or other metadata to cloud or another device.

## 7. Privacy and threat-model disclosure

The implementation UI and help text must explain:
- Hidden means hidden only from normal Leaf Gallery views.
- The original file is still in shared storage.
- Other gallery apps, file managers, USB/MTP access and apps with media permission may still see/read it.
- Leaf Gallery does not encrypt it or require authentication to open Hidden Album unless a separate, explicitly approved lock feature is later added.
- Uninstall/reinstall can reset the app-local hidden list while leaving original media intact.

Never promise protection against someone who can use the unlocked device, another gallery app or a privileged/file-access tool. Recommend CAND-007 rather than overstating this feature for users who need real confidentiality.

## 8. Dependencies and app-size

- The visibility filter can be implemented with normal Kotlin collection/query filtering and app-local metadata.
- No ML model, OCR, encryption library, biometric library, native code, OpenCV or network service is required for CAND-006.
- No new database or persistence dependency is approved at this stage.
- Ensure hiding does not force full-resolution bitmap decoding or re-scan the entire library synchronously.
- Measure the eventual implementation against large-library performance and memory requirements.

## 9. Open product decisions

1. Should Hidden Album be visible as a labelled destination in navigation or behind a less prominent in-app entry point?
2. Is batch hide/unhide required in the first release?
3. Should an Undo action appear after hiding, and for how long?
4. Should hidden items be excluded from every normal surface including Search, Favourites, Duplicates, Memories and widgets? Research recommendation: yes.
5. Should the feature have any optional access confirmation, or remain intentionally unlocked and clearly labelled as non-secure?
6. How should stale markers be shown/cleared after a media move, restore, volume change or permission regrant?
7. Should hidden state reset on app reinstall (proposed consequence of local-only/no-backup state), or is a separate user-controlled local export/recovery feature wanted?
8. Should any specific shared folders be excluded from hiding? No such policy is assumed.

## 10. Verification checklist for later implementation

- [ ] Hiding an item changes only Leaf Gallery's local marker; original bytes, filename, directory, EXIF and MediaStore state remain unchanged.
- [ ] Hidden items disappear from all approved ordinary app surfaces and appear only in the Hidden Album within Leaf Gallery.
- [ ] Unhide restores visibility to ordinary views without moving or rewriting the source file.
- [ ] `.nomedia`, IS_PENDING and IS_TRASHED are not modified to implement hiding.
- [ ] Other gallery apps and file managers can still see the original, and the app disclosure accurately explains this.
- [ ] Hidden Album shows only items currently accessible under full/partial permission; revocation/reselection never leaks cached media.
- [ ] Moved, renamed, deleted, re-indexed or volume-removed items cannot cause an old marker to hide an unrelated item.
- [ ] Failed metadata write leaves source media untouched and does not report false success.
- [ ] Local hidden-state metadata is excluded from cloud backup and telemetry; uninstall/reinstall behaviour matches the disclosed policy.
- [ ] Search, favourites, duplicate scan, memories, category and widget surfaces use the same hidden-state filter.
- [ ] Offline operation works and no INTERNET permission/API/AI/network path is added.
- [ ] Large libraries remain responsive; metadata filtering runs off the main thread and no full-resolution decode is required.
- [ ] User help text clearly distinguishes Hidden Album from Private Vault/encrypted storage.

## 11. Official Android references

1. `MediaStore.MEDIA_IGNORE_FILENAME` / `.nomedia`: https://developer.android.com/reference/android/provider/MediaStore#MEDIA_IGNORE_FILENAME
2. `MediaStore.MediaColumns.IS_PENDING`: https://developer.android.com/reference/android/provider/MediaStore.MediaColumns#IS_PENDING
3. `MediaStore.MediaColumns.IS_TRASHED`: https://developer.android.com/reference/android/provider/MediaStore.MediaColumns#IS_TRASHED
4. `MediaStore.MediaColumns.IS_FAVORITE`: https://developer.android.com/reference/android/provider/MediaStore.MediaColumns#IS_FAVORITE
5. App-specific internal storage, app sandbox and uninstall behaviour: https://developer.android.com/training/data-storage/app-specific
6. Android Auto Backup rules, include/exclude and no-backup locations: https://developer.android.com/identity/data/autobackup
7. Android data storage guidance for private app data: https://developer.android.com/privacy-and-security/security-best-practices

---
**Conclusion:** CAND-006 is feasible as an app-local visibility filter with no file mutation and no extra media permission. The feature must clearly disclose its non-secure nature; `.nomedia` and MediaStore pending/trash flags are not suitable substitutes. CAND-006 remains Pending; no UI, app lock, storage dependency, manifest change or app source code was approved.

## Google AI Studio Implementation Contract

> **Status:** Planning contract only — `CAND-006` remains **Pending**. Cross-references: [Acceptance Criteria](../ACCEPTANCE_CRITERIA.md), [AI Studio Blueprint](../AI_STUDIO_BLUEPRINT.md), [File Tree](../FILE_TREE.md).

### 1. Target Kotlin files (`com.leafgallery.app`)
- `ui/screens/HiddenAlbumScreen.kt`
- `ui/components/StickyGlassTopBar.kt`, `ui/components/StickyActionBar.kt`, `ui/components/ConfirmActionSheet.kt`, `ui/components/EmptyStateView.kt`, `ui/components/PermissionStateCard.kt`
- `data/local/HiddenMarkersStore.kt`
- `data/media/MediaStoreDataSource.kt`, `data/media/MediaIdentityValidator.kt`
- `domain/model/MediaItem.kt`
- `util/BlurCapability.kt`

### 2. Android platform APIs & API-level guards
- App-private internal no-backup storage (`Context.noBackupFilesDir`) for minimal hidden-item markers; explicit cloud-backup and device-transfer exclusions (`android:dataExtractionRules` for API 31+ targets and `android:fullBackupContent` for API ≤ 30).
- Existing approved `MediaStore` Images/Video read permissions only (no additional permission).
- `MediaIdentityValidator` matching collection type + volume name + row ID/URI + lightweight metadata fingerprint (MIME type, byte size, modified/generation marker where supported).
- Note: Do NOT assume any API provides encryption or lock for Hidden Album — `BiometricPrompt` belongs strictly to `CAND-007` Private Vault.

### 3. Runtime flow
**Happy path:**
1. User selects currently accessible item(s) and taps **Hide from Leaf Gallery**.
2. Validate item identity and current access via `MediaIdentityValidator`.
3. Atomically write the minimal marker (no media bytes, thumbnails, or raw filesystem paths) into `HiddenMarkersStore` inside `noBackupFilesDir` on `Dispatchers.IO`.
4. Emit updated hidden-ID filter so the item disappears consistently from Timeline, Albums (counts/covers), Search, Favourites, Duplicate scans, Smart Delete, and widgets.
5. Offer optional Undo snackbar/banner (`GlassBottomSheet` or transient bar) if approved.
6. Opening `HiddenAlbumScreen` displays only currently accessible, validated hidden items with a clear honest disclosure banner ("Visibility filter only — not encrypted").
7. Tapping **Unhide** removes the local marker and refreshes ordinary views.

**Failure / Permission-revoked / Offline path:**
1. If local metadata write fails (low storage, I/O error, corrupt index), do NOT claim the item was hidden; leave original untouched and surface a recoverable error.
2. On denied/revoked access, remove inaccessible hidden items and cached thumbnails from `HiddenAlbumScreen` immediately; on partial access, clarify that only accessible hidden items are shown.
3. On external move/rename/delete/volume change where identity no longer matches confidently, never hide an unrelated item; flag/reconcile stale markers safely.
4. On uninstall/reinstall, local markers vanish while original shared media stay intact; keep behaviour 100% offline.

### 4. Feature-specific hard prohibitions
- Do NOT create, modify, or delete `.nomedia` files.
- Do NOT misuse `MediaStore.MediaColumns.IS_PENDING`, `IS_TRASHED`, or `IS_FAVORITE` to simulate hiding.
- Do NOT label Hidden Album as encrypted, vault, private, PIN-protected, or biometric-protected.
- Do NOT copy media bytes, store thumbnails, or store full filesystem paths in `HiddenMarkersStore`.
- Do NOT place hidden markers in default cloud-backed preferences or databases.
- Do NOT add Room, DataStore, crypto libraries, biometric libraries, or `INTERNET` permission for `CAND-006`.

### 5. Sticky Liquid Glass UI touchpoints
- **`StickyGlassTopBar`**: calm translucent header with item count and unobtrusive disclosure cue distinguishing Hidden Album from `CAND-007` Private Vault.
- **`StickyActionBar`**: pinned frosted bottom capsule for multi-select **Unhide**.
- **`EmptyStateView` & `ConfirmActionSheet`**: frosted glass card explaining that originals remain in shared storage and may be visible to other apps/file managers.
- **Blur-free fallback**: via `BlurCapability`, use crisp translucent tint/gradient surfaces; never blur per-tile inside scrolling grids.

### 6. Acceptance criteria cross-link
- [../ACCEPTANCE_CRITERIA.md](../ACCEPTANCE_CRITERIA.md): Section 1 (`FR-001`, `FR-002`, `FR-003`, `FR-009`, `FR-010`), Section 4 (`UI-001`), Section 14 (`CAND-006` table).
- **Execution status:** `NOT RUN` (no Android source/build exists yet).

