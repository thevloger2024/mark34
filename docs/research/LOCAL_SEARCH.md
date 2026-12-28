# Offline Local Search — Android Research

**Project:** MARK 34 / Leaf Gallery  
**Research checked:** 2026-12-17  
**Candidate:** CAND-004  
**Status:** Technical discovery only; CAND-004 remains Pending. No search UI, first-release scope, permission, dependency, database or app-code approval is implied.

## 1. Goal and hard boundaries

Assess a fast, useful search experience for photos and videos already visible to Leaf Gallery.

- Search is local and works with Wi-Fi/mobile data disabled.
- Search results must be limited to the media currently accessible under the active full or selected/partial permission state.
- No account, backend, cloud index, upload, analytics, AI API, remote AI, API key or network request.
- The initial candidate is metadata search, not image understanding. Do not inspect every image/video's pixels or audio just to make search work.
- No new Android permission is needed for ordinary filename/type/date/size/dimension/duration metadata search beyond the approved gallery media-access model.

## 2. Candidate searchable fields

Use only values available from the permitted MediaStore record and approved local app metadata.

| Search/filter | Candidate source | Notes |
|---|---|---|
| Filename | `DISPLAY_NAME` | Main free-text field; partial match behaviour and Unicode/case policy require testing. |
| Media title | `TITLE` where populated | Optional; many records may not have a useful title. |
| File type | `MIME_TYPE` and image/video collection | Provide Photos, Videos and optional format filters; do not rely only on filename extension. |
| Capture date | `DATE_TAKEN` | Milliseconds; use the CAND-001 capture-date precedence and fallback rules. |
| Added / modified date | `DATE_ADDED`, `DATE_MODIFIED` | Seconds; label these as Added/Modified rather than pretending they are capture dates. |
| File size | `SIZE` | Bytes; allow greater-than/less-than or simple size bands only if approved. |
| Dimensions | `WIDTH`, `HEIGHT`, optionally `RESOLUTION` | Use for image/video resolution filters; may be absent or zero. |
| Video duration | `DURATION` | Milliseconds; video-only filter, with unknown duration handled safely. |
| Folder / album | `VOLUME_NAME` + `RELATIVE_PATH` and provider bucket metadata | Reuse CAND-002 identity rules; never use display name alone or create a raw filesystem path. |
| Local favourite | App-local marker, only if CAND-003 is approved | Not a MediaStore search field; do not add a persistence store during this research. |

Do not include EXIF GPS, contact/person identity, face identity, audio transcript or other sensitive/derived content in the first metadata-search candidate. Location access can require additional permission and explicit consent.

## 3. Suggested search behaviour (not yet approved)

A simple initial search surface could offer:

1. A free-text field that matches filename and optionally provider title.
2. Quick media filters: All, Photos, Videos.
3. Date range filter.
4. Folder/album filter, using the approved CAND-002 folder identity.
5. Optional advanced filters for file size, dimensions/resolution and video duration.

Combine active filters predictably (normally AND between filter groups). The user should be able to clear the query, clear individual filters and reset all filters. The result should expose a clear no-results state and the active filter summary. Recent-search suggestions are not required for the basic candidate.

Potential matching modes (prefix, contains, exact) and whether query tokens must all match remain open product decisions. Do not promise consistent OEM-provider collation without device tests; normalize strings for any app-side comparison and test multilingual filenames.

## 4. Safe Android query strategy

- Query the correct `MediaStore.Images` and `MediaStore.Video` collections under the current permission state. Do not use `MediaStore.Files` as a shortcut to expose inaccessible media.
- Request an explicit projection containing only fields needed for results; avoid asking the provider for every column.
- Use `ContentResolver` with parameterized selection placeholders and `selectionArgs`. Never concatenate user-supplied query text into a SQL selection clause. Android explicitly warns that direct user input in the selection string can create SQL injection risk.
- On APIs/providers where structured query `Bundle` arguments are supported, prefer the structured query contract; maintain a compatible fallback for the supported Android range.
- Search and metadata filtering must run off the main thread. Use a cancellation signal or equivalent cancellation when the query changes, the screen closes or permissions change.
- Coalesce/debounce rapid keystrokes so each keystroke does not trigger an unbounded full-library scan. The exact delay is a UX/performance decision, not fixed here.
- Paginate/bound results and load thumbnails lazily. Do not decode full-resolution media for metadata search.
- If provider-side partial-name search or sorting differs across OEMs, apply a normalized local comparison to the bounded result set and test it on real devices. Keep the query semantics consistent across image and video collections.
- Re-check current access before displaying cached matches. MediaStore version, observer and optional generation refresh rules from the Albums/Timeline research apply; a cached search index must never reveal media after permission revocation or selected-media reselection.
- If CAND-006 Hidden Album is approved, apply its local visibility filter to search results too; hidden items must not leak into ordinary search suggestions or results. The dedicated Hidden Album view may use a separately scoped query.

## 5. Do we need AppSearch or a database?

**Initial recommendation: no separate search index for basic metadata search.**

MediaStore already indexes core metadata, and its collections can be queried directly. For the simple filename/date/type/size/dimension/duration filters described here, an extra index would duplicate media metadata and add invalidation, storage, privacy and dependency work.

Android AppSearch is a genuine on-device full-text indexing/search option:
- `LocalStorage` maintains an app-specific index in the app data directory.
- `PlatformStorage` and `PlayServicesStorage` use system/Play-services storage and can support wider/system-surface or cross-app data-sharing scenarios subject to visibility controls.
- AppSearch supports indexed documents, paged results, filtering and relevance ranking, but requires schema/index lifecycle and resynchronization with MediaStore permissions and changes.

If a future benchmark proves direct MediaStore queries insufficient, evaluate AppSearch `LocalStorage` only as a separate Phase 3 decision. Do not use the system-wide or Play-services index for private gallery metadata without a separate privacy review. Do not add AppSearch, Room, SQLite or another dependency during Phase 1.

## 6. Privacy and sensitive-data handling

- Query text and filenames can themselves be sensitive. Do not send them to logs, analytics, crash reports, external intents or any network service.
- Do not retain search history by default. If a history feature is later requested, keep it on-device, make it clearable and separately approve its retention/lifecycle.
- Do not build or persist a duplicate index of every filename/path unless a measured performance need justifies it.
- Do not index full filesystem paths. Use the volume/folder metadata already approved for display and disambiguation.
- Do not request `ACCESS_MEDIA_LOCATION` merely to improve search; GPS search is out of initial scope.
- Ensure cached results and thumbnails are removed/reconciled when their media becomes inaccessible.
- Offline mode is the normal execution path; connected mode must not create search traffic.

## 7. Outside this candidate

The following are not part of simple metadata search and need separate approval/research:
- Search by objects/scenes/people/faces or semantic descriptions.
- OCR or text recognition inside photographs/screenshots.
- Speech recognition or indexing video audio/transcripts.
- Reverse-image search, cloud image search or external web search.
- Search by EXIF GPS/location.
- Duplicate/similarity search, which belongs to CAND-005.
- Automatic category labels beyond the separately tracked CAND-016.

Any on-device ML proposal must be researched separately for model licence, asset size, RAM, CPU/GPU, battery, offline behaviour and target-device compatibility. No hosted AI API is permitted under any circumstances.

## 8. Performance and reliability checklist

- Keep the UI responsive with a large library; queries, cursors and filtering run off the main thread.
- Cancel obsolete searches and ignore late results from an older query.
- Paginate long result sets and lazy-load thumbnails.
- Handle null/empty title, malformed filename, Unicode, mixed case, emoji, uncommon extensions, duplicate names and missing metadata.
- Apply date units correctly and preserve capture/added/modified distinctions.
- Test simultaneous Photos + Videos search with consistent result semantics.
- Test full, selected/partial, denied and revoked permission; no cached inaccessible item may remain visible.
- Test media changes while search is open and on app resume.
- Test no-network use and inspect merged manifest/dependencies/runtime traffic for zero Internet/API/AI search calls.
- Test memory/latency on a large seeded library and the target POCO handset before setting performance promises.

## 9. Open product decisions

1. Is the search entry point on the main screen, toolbar or a dedicated page?
2. Does free text search only filenames, or filenames plus available media title?
3. Which quick and advanced filters belong in the first release?
4. Should Photos and Videos be searched together by default?
5. Are prefix, contains and exact matching all required?
6. Is search history entirely omitted initially, or can users explicitly enable local history?
7. Are Downloads, audio, documents and removable volumes excluded, or offered only through separately approved SAF/media flows?
8. What Android version/device matrix must be supported, and what large-library performance target should be measured?

## 10. Verification checklist for later implementation

- [ ] Search works with network disabled and does not add INTERNET permission or a network client.
- [ ] Free-text matches only the approved metadata fields and handles multilingual filenames consistently.
- [ ] Photos/Videos/type/date/size/dimension/duration/folder filters (only those approved) compose predictably.
- [ ] Search results contain only current accessible MediaStore records under full/partial permission.
- [ ] Permission revocation/reselection and stale media changes immediately invalidate or refresh affected matches.
- [ ] User input is passed using selection placeholders/selectionArgs; no raw user value is concatenated into SQL.
- [ ] Queries are off-main-thread, cancellable, paginated and use explicit projections.
- [ ] Large-library tests show no UI stalls or full-resolution bitmap decoding.
- [ ] Query terms, filenames and paths never appear in logs or telemetry.
- [ ] Search history is not persisted unless separately approved, and any approved history can be cleared.
- [ ] No OCR, face/person, object, GPS, transcript or semantic search is silently bundled into CAND-004.
- [ ] APK/dependency review confirms no unnecessary AppSearch/database library was added.

## 11. Official references

1. MediaStore shared media access, collections, permissions, Downloads/SAF boundary and MediaStore cache updates: https://developer.android.com/training/data-storage/shared/media
2. MediaStore columns such as DISPLAY_NAME, TITLE, MIME_TYPE, SIZE, WIDTH, HEIGHT, DURATION, RELATIVE_PATH and VOLUME_NAME: https://developer.android.com/reference/android/provider/MediaStore.MediaColumns
3. ContentResolver query, explicit projection, placeholders, selectionArgs and cancellation: https://developer.android.com/reference/android/content/ContentResolver
4. ContentResolver structured query argument contract: https://developer.android.com/reference/android/content/ContentProvider
5. Android AppSearch capabilities and LocalStorage / PlatformStorage / PlayServicesStorage distinctions: https://developer.android.com/develop/ui/views/search/appsearch
6. Android 14 selected/partial photo and video access: https://developer.android.com/about/versions/14/changes/partial-photo-video-access

---
**Conclusion:** CAND-004 is technically feasible as an offline, metadata-only feature using Android platform queries. A separate local full-text index may be evaluated only if measured results justify it. CAND-004 remains Pending; no UI, new permission, database, library, AI feature or implementation was approved.

## Google AI Studio Implementation Contract

> **Status:** Planning contract only — `CAND-004` remains **Pending**. Cross-references: [Acceptance Criteria](../ACCEPTANCE_CRITERIA.md), [AI Studio Blueprint](../AI_STUDIO_BLUEPRINT.md), [File Tree](../FILE_TREE.md).

### 1. Target Kotlin files (`com.leafgallery.app`)
- `ui/screens/SearchScreen.kt`
- `ui/components/StickyGlassTopBar.kt`, `ui/components/FloatingGlassNavBar.kt`, `ui/components/MediaGridTile.kt`, `ui/components/EmptyStateView.kt`, `ui/components/PermissionStateCard.kt`
- `domain/usecase/LocalSearchMatcher.kt`
- `domain/model/MediaItem.kt`, `domain/model/SortOrder.kt`
- `data/media/MediaStoreDataSource.kt`, `data/media/ThumbnailLoader.kt`
- `data/local/FavouritesStore.kt` (optional filter if `CAND-003` approved), `data/local/HiddenMarkersStore.kt` (exclusion filter if `CAND-006` approved)
- `util/DateFormatter.kt`, `util/FileSizeFormatter.kt`, `util/BlurCapability.kt`

### 2. Android platform APIs & API-level guards
- `ContentResolver.query()` against `MediaStore.Images.Media` and `MediaStore.Video.Media` with explicit projection, `?` selection placeholders, `selectionArgs`, and `CancellationSignal`.
- Structured query `Bundle` arguments (`QUERY_ARG_SQL_SELECTION`, `QUERY_ARG_SQL_SELECTION_ARGS`, `QUERY_ARG_LIMIT`, `QUERY_ARG_OFFSET` on API 26+; provide compatible selection overload below API 26 if `minSdk < 26`).
- `VOLUME_NAME` + `RELATIVE_PATH` (`Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q` / API 29; bucket fallback below API 29) for folder filter disambiguation.
- Normalized Unicode/case-insensitive Kotlin matching in `LocalSearchMatcher` for bounded result sets where OEM collation varies.

### 3. Runtime flow
**Happy path:**
1. User enters query text and/or selects quick filters (`All` / `Photos` / `Videos`, date range, folder, optional size/dimensions/duration) on `SearchScreen`.
2. Debounce rapid keystrokes and cancel any previous `CancellationSignal`/coroutine job before starting the new search.
3. Run parameterized MediaStore queries on `Dispatchers.IO` against Images and Video collections using only currently accessible permissions.
4. Combine active filter groups predictably (`AND`), normalize timestamps (`DATE_TAKEN` ms vs `DATE_ADDED`/`DATE_MODIFIED` s), and exclude `HiddenMarkersStore` items (`CAND-006` if enabled).
5. Return paginated, deterministically sorted results with an active filter summary and clear **Reset filters** control.

**Failure / Permission-revoked / Offline path:**
1. If user input contains quotes, SQL wildcards (`%`, `_`), or Unicode/emoji, treat strictly as literal bound arguments in `selectionArgs` / safe escaping — never crash or inject SQL.
2. On screen close, permission revocation, or selected-media reselection, cancel in-flight queries and drop stale matches immediately.
3. On zero matches, render `EmptyStateView` distinguishing no matches from denied/partial permission.
4. Perform 100% locally in airplane mode; connected mode must generate zero search traffic.

### 4. Feature-specific hard prohibitions
- Do NOT concatenate user query text into a SQL `selection` string.
- Do NOT query `MediaStore.Files` to bypass scoped-storage boundaries.
- Do NOT include OCR, face/person search, object/scene labels, semantic search, audio transcripts, or EXIF GPS search in `CAND-004`.
- Do NOT log search terms, filenames, URIs, or paths.
- Do NOT persist search history by default (requires separate approval + clearable UX).
- Do NOT add AppSearch (`PlatformStorage`/`PlayServicesStorage`/`LocalStorage`), Room, SQLite, network clients, or AI APIs without Phase 3 approval.

### 5. Sticky Liquid Glass UI touchpoints
- **`StickyGlassTopBar`**: pinned translucent search capsule with clear (`X`) button, honest active filter chips row beneath it, and crisp readable contrast over scrolled results.
- **`FloatingGlassNavBar`**: detached floating glass bottom capsule pill consistent with top-level gallery navigation.
- **`EmptyStateView` & `PermissionStateCard`**: calm frosted state cards with generous whitespace and clear Reset action.
- **Blur-free fallback**: via `BlurCapability`, degrade gracefully to crisp translucent tint/gradient chrome; never blur per-tile inside scrolling result grids.

### 6. Acceptance criteria cross-link
- [../ACCEPTANCE_CRITERIA.md](../ACCEPTANCE_CRITERIA.md): Section 1 (`FR-001`, `FR-002`, `FR-003`, `FR-009`, `FR-010`), Section 4 (`UI-001`), Section 11 (`CAND-004` table).
- **Execution status:** `NOT RUN` (no Android source/build exists yet).

