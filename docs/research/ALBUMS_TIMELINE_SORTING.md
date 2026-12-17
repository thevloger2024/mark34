# Albums, Timeline and Sorting — Android Research

**Project:** MARK 34 / Leaf Gallery  
**Research checked:** 2026-12-17  
**Status:** Technical discovery only; CAND-001, CAND-002 and CAND-003 remain Pending. No UI, permission, dependency or app-code approval is implied.

## 1. Goal and boundaries

Assess an offline gallery experience that combines photos and videos in a date-based timeline, groups local media into albums/folders, and offers favourites plus useful sort orders.

All data remains on the phone. The feature must not use an account, cloud index, backend, upload, analytics, AI API or network request. Results must be limited to media the user has actually granted Leaf Gallery permission to see.

## 2. Android media data source

- Use Android `MediaStore` through `ContentResolver`; query image and video collections with the permission model appropriate to the supported Android version.
- Do not use `MediaStore.Files` as a shortcut for a full third-party gallery under scoped storage. Android documentation says that, when scoped storage is enabled, this collection shows only photos, videos and audio created by the app; other apps' media should be queried from the appropriate Images and Video collections.
- On Android 10/API 29 and newer, `MediaStore.VOLUME_EXTERNAL` provides a merged view of media across currently attached external storage volumes. A volume-specific query can instead use the volume names returned by `MediaStore.getExternalVolumeNames()`. Older versions need the legacy collection URI path.
- Query only columns needed for each screen: row ID, display name, MIME type, size, capture/add/modified timestamps, dimensions, duration where relevant, and folder/bucket metadata where available. Use the resulting content URI to open media.
- Never build a filesystem path by concatenating `RELATIVE_PATH`; Android says this column is for organisational display/grouping. Use `ContentResolver` URI/file-descriptor APIs to read media.
- Re-check access and query the current visible collection on app resume. With Android 14+ selected-media access, a user's permission may cover only some photos/videos and may change in Settings. A cached full-library list must not be treated as authoritative.
- Treat cached MediaStore metadata as a performance aid, never as the source of truth for visible access. At process startup, compare the stored MediaStore `getVersion()` with the current version; if it changed, perform a full rescan/reconciliation. Android documents that ordinary app-side inserts do not necessarily change this version.
- Where the runtime exposes MediaStore generation APIs (R Extensions 1+), `getGeneration()` plus `GENERATION_ADDED` / `GENERATION_MODIFIED` can support incremental change detection. Check version first; if the version changed, assume generation values reset and full-sync. This is an optional optimization, not a minimum-SDK requirement.

## 3. Timeline and date grouping — CAND-001

### Proposed date precedence

1. Use a valid `DATE_TAKEN` value as the capture-time candidate. Android documents this as milliseconds since the Unix epoch and says it is indexed from media metadata/EXIF.
2. If capture time is unavailable/invalid, use `DATE_ADDED` as a fallback, converting its seconds value to milliseconds only at the boundary where the app needs a common timestamp unit.
3. Keep `DATE_MODIFIED` separate. It means the file's last-modified time, not necessarily when the photo/video was captured. It may be exposed as its own sort option, but should not silently replace capture time.
4. If no trustworthy date is available, show an explicit undated/unknown group or label rather than inventing a capture date from the filename.

Do not mix timestamp units. Keep the raw source and selected date basis in the in-memory media model so formatting and sorting cannot accidentally treat seconds as milliseconds.

### Proposed presentation

- One combined Photos + Videos timeline, with visible media-type filters.
- Group by the device's local calendar day, with month/year navigation or headings.
- Newest capture date first is a sensible proposed default, but remains Pending until the user approves it.
- Preserve original timestamps; date grouping is presentation only and must not rewrite EXIF or file metadata.
- If EXIF has no reliable offset information, avoid claiming that the displayed local day is the definitive original camera timezone. Android's DATE_TAKEN documentation notes that both the original date and offset tags are needed for reliable epoch interpretation.

## 4. Albums and folders — CAND-002

Two related but different groupings should be kept clear:

- **Folder album:** media stored under a real shared-storage directory. On API 29+, use `RELATIVE_PATH` for the displayed organisational path, combined with the storage-volume identity.
- **Provider bucket:** `BUCKET_ID` and `BUCKET_DISPLAY_NAME` can provide a first-level cluster of related media. The display name alone is not a unique folder identity.

### Grouping safeguards

- Never group solely by folder display name. For example, two different paths can both end in `Camera`; removable storage can also contain a folder with the same name as internal shared storage.
- Proposed grouping key: storage volume + normalized relative directory path where available. On older Android versions, use a compatibility-specific provider bucket/path strategy and verify it on actual devices.
- Show enough path context to disambiguate duplicate album names, without displaying raw absolute filesystem paths.
- Album counts, thumbnails and contents must be computed only from currently accessible media. A partial-permission state must not imply that the album's count is the entire device count.
- Keep virtual collections such as Favourites separate from actual folders. Do not create or move folders just to make virtual albums.
- The MediaStore index may not represent empty folders. Folder browsing should be based on visible indexed media unless a separately approved SAF workflow is introduced.
- Do not promise that a normal photo/video permission exposes every file in `Downloads`. Accessing another app's item in `MediaStore.Downloads` requires the user-mediated Storage Access Framework flow; include Downloads as a curated album only if that separate document-access UX is approved.
- Album cover selection (most recent item vs user-selected cover), folder hiding/exclusion, recursive subfolder rules and virtual albums beyond Favourites remain open.

## 5. Favourites and sorting — CAND-003

### Favourites

- Favourites should be a Leaf Gallery-local marker; favouriting must not move, rename, edit or rewrite the original media.
- Store the marker in app-local persistent storage only. No cloud sync, backup service or network request.
- Keep the persistent identity tied to the correct media volume/provider record and reconcile it when the app refreshes. If an item was deleted, moved, became inaccessible or its provider identity changed, do not attach the favourite to an unrelated item; show/reconcile stale entries safely.
- The exact local persistence technology is a Phase 3 architecture decision. Do not add Room, DataStore or another dependency during research.

### Candidate sort choices

- Capture date: newest / oldest.
- Date added: newest / oldest.
- File name: A–Z / Z–A, using locale-aware comparison.
- File size: largest / smallest.
- Last modified: newest / oldest.
- Album name: A–Z / Z–A.
- Favourites: use the selected sort, rather than implying that favourite status itself has a chronological order.

Android's structured `ContentResolver.QUERY_ARG_SORT_COLUMNS` and `QUERY_ARG_SORT_DIRECTION` can express provider-side sorting; multiple sort columns provide tie-break order. For a combined image+video timeline, the data layer must still ensure both media types use the same date basis and deterministic ordering. Where provider-side sort support differs, apply the same comparator locally to a bounded/paged result set.

Every sort should have a deterministic tie-breaker (for example, volume + row ID) so items do not jump unpredictably when timestamps or names are equal. Manual drag-and-drop ordering is not included in this research candidate.

### Remembering sort choices

A proposed behaviour is to remember the last selected sort for each main view (Timeline, Albums, Favourites) in app-local preferences. Whether sort direction is global or per-view is still open.

## 6. Performance, refresh and reliability

- Run MediaStore queries off the main/UI thread; close cursors promptly.
- Project only needed metadata, paginate large libraries, and load thumbnails lazily rather than decoding every full-size image into memory.
- Merge image/video results with the same normalised model and units before timeline grouping.
- A `ContentObserver` on the relevant MediaStore collection URI can signal that the library may have changed; debounce/coalesce notifications and schedule a fresh permission-aware query rather than trusting a notification as a complete change record.
- At process startup, use `MediaStore.getVersion()` to detect substantial index resets and trigger a full reconciliation when it differs from the last synced version. For supported R Extensions 1+ runtimes, generation values can optionally identify added/modified records after confirming the version is unchanged.
- Refresh after permission changes, app resume, media move/rename/delete, volume attach/eject and relevant write/restore actions.
- Do not persist a long-lived assumption that the user's media access is unchanged. Permission revocation or selected-media reselection must remove inaccessible items from visible results and album counts.
- Test duplicate names across folders/volumes, missing dates, invalid dates, equal sort keys, large libraries, slow storage, removable storage and rapid media changes.

## 7. Open product decisions

These remain questions for later approval; none is silently decided here:

1. Is the default home view a combined Timeline, Albums, or another screen?
2. Should timeline sections be daily only, or have month/year navigation?
3. Does Albums show only real folders, or also curated virtual albums such as Screenshots, Videos and Downloads?
4. Should nested folders be flattened into albums or shown hierarchically?
5. Which sort choices are essential in the first release, and what is the default?
6. Should each view remember its own sort order?
7. Should Favourites be available in the first release, and what happens when a favourite becomes inaccessible?
8. What is the minimum Android version, and does the first release need removable-storage support?

## 8. Verification checklist for later implementation

- [ ] Full, selected/partial, denied and revoked media access never leaks inaccessible items.
- [ ] Images and videos appear in one correctly ordered timeline without timestamp-unit errors.
- [ ] DATE_TAKEN is preferred when valid; DATE_ADDED fallback is clearly distinguished; DATE_MODIFIED is not mistaken for capture date.
- [ ] Day/month headings use the device locale and calendar; timezone edge cases are covered.
- [ ] Same-named folders on different paths and volumes remain separate.
- [ ] Album thumbnails and counts match only currently accessible contents.
- [ ] Favourites survive process/app restart locally and never modify original media.
- [ ] Removed, moved or inaccessible favourite records are reconciled without attaching to another file.
- [ ] Each sort order works in both directions and remains deterministic for equal values.
- [ ] Paging, lazy thumbnails and large-library browsing do not block the UI or cause memory spikes.
- [ ] Offline mode works; manifest/dependency/runtime inspection confirms no internet/API/AI call was added.

## 9. Official Android references

1. MediaStore media columns — DATE_ADDED, DATE_MODIFIED, DATE_TAKEN, RELATIVE_PATH and bucket metadata: https://developer.android.com/reference/android/provider/MediaStore.MediaColumns
2. MediaStore — external volume names, merged external volume and generation/version metadata: https://developer.android.com/reference/android/provider/MediaStore
3. Access media files from shared storage — Images/Video collections, scoped storage and MediaStore.Files limitations: https://developer.android.com/training/data-storage/shared/media
4. ContentResolver — structured sort columns and sort direction: https://developer.android.com/reference/android/content/ContentResolver
5. Android 14 selected/partial photo and video access: https://developer.android.com/about/versions/14/changes/partial-photo-video-access
6. MediaStore version and generation-based change detection: https://developer.android.com/training/data-storage/shared/media and https://developer.android.com/reference/android/provider/MediaStore
7. ContentResolver ContentObserver registration: https://developer.android.com/reference/android/content/ContentResolver
8. Accessing another app's Downloads items with SAF: https://developer.android.com/training/data-storage/shared/media

---
**Conclusion:** Android provides a viable, offline, dependency-light foundation for all three candidates. CAND-001, CAND-002 and CAND-003 remain Pending. No first-release priority, UI layout, permission change, library, database or Android source code was approved or added by this research.
