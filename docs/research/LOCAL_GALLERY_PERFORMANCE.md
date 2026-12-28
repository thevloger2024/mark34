# Local Gallery Performance and Media Playback — Android Research

**Project:** MARK 34 / Leaf Gallery  
**Research checked:** 2026-12-26  
**Status:** Technical discovery only. CAND-010 (viewer) and CAND-011 (video player) remain Pending. No dependency, cache, database, player service, screen or implementation is approved.

## 1. Purpose and boundaries

A photo/video gallery can appear correct with a small test library yet fail on a device containing thousands of items, high-resolution photos, long videos, removable storage or revoked media permissions. This research records a platform-first approach for keeping scrolling, previews, queries and in-app video playback responsive without silently increasing app size or privacy scope.

Non-negotiable boundaries:
- Query and render only media currently accessible under the live Android permission/URI-grant state.
- Keep all core gallery and playback operations local/offline. No network source, hosted processing, AI API, upload or analytics.
- Preserve original photos/videos during browsing, zoom and playback.
- Do not add a database, image-loading library, paging library, background service or player dependency until Phase 3 dependency/size review.
- Treat every cache as an optimization, never as permission to display media that is no longer accessible.

## 2. MediaStore query and paging strategy

### Query shape

- Use the appropriate Images and Video MediaStore collections through `ContentResolver`; do not query the full-resolution bytes just to populate a grid.
- Supply an explicit projection containing only columns used by the current screen (for example row ID, display name, MIME type, size, required date fields, dimensions and video duration).
- Build media URIs from the collection and row ID; keep the volume identity where relevant. Do not build raw filesystem paths from `RELATIVE_PATH`.
- Run queries away from the main/UI thread, close each Cursor deterministically, cache column indices once per Cursor, and use placeholders plus `selectionArgs` for user filters.
- Use `CancellationSignal` for provider queries when available; cancel obsolete work when the screen/filter/permission scope changes. A cancelled or failed query must not publish a partial list as a completed result.
- Sort deterministically. Use the approved primary sort column and a stable unique tie-breaker so equal timestamps do not reorder unpredictably between pages.

### Bounded page loading

Android's `ContentResolver` structured query arguments include `QUERY_ARG_LIMIT` and `QUERY_ARG_OFFSET` (API 26+), and the Bundle-based query overload supports cancellation. Use bounded pages where the selected API level and provider support them. Do not assume a newer overload exists on a lower minSdk. If the final support range includes pre-26 devices, document and test an explicit compatibility path before implementation.

Offset paging can become inconsistent when records are inserted, removed or reordered between page requests. On a MediaStore observer event, volume change, permission change or version reconciliation:
1. Cancel in-flight page/thumbnail tasks for the old result generation.
2. Re-query the current accessible collection and refresh the first visible page.
3. Do not append stale pages from the prior generation to the new list.
4. Reconcile identities before keeping any scroll/selection state.

The generation/version strategy already researched for CAND-001/002/003 remains the cache reconciliation mechanism; do not add Room/AppSearch merely to implement simple page loading.

## 3. Thumbnail and bitmap handling

### Grid and album previews

- Use `ContentResolver.loadThumbnail(contentUri, requestedSize, cancellationSignal)` on API 29+ when supported. Request a preview sized for its actual UI surface; do not decode the original full-resolution image for every grid cell.
- If the final minSdk is below API 29, choose and test a separate downsampled compatibility path. Do not assume a MediaStore thumbnail API or third-party image library is automatically approved.
- A full 4000 × 3000 ARGB_8888 bitmap is roughly 45.8 MiB of pixel storage before decoder/surface/cache overhead. A few concurrent full-resolution decodes can therefore exhaust memory on a modest device.
- Bound simultaneous thumbnail work. Do not dispatch one decode task per row in an unbounded executor. Cancel requests when a grid cell leaves the active result generation or its URI is no longer accessible.
- Keep placeholders and error states cheap. A corrupt, missing or revoked item should not crash a whole page or leave a stale image in a recycled cell.

### Cache rules

- Prefer the platform thumbnail path first. Begin with a bounded in-memory thumbnail cache only if profiling shows it is needed.
- A disk thumbnail cache is optional and requires measured benefit, a size/eviction policy, app-private storage, backup exclusion and explicit invalidation rules. No cache/database dependency is approved by this research.
- Cache keys must distinguish media identity, storage volume and requested thumbnail dimensions; stale URI reuse or equal row IDs on different volumes must not cross-display content.
- Invalidate relevant cached rows/thumbnails after permission revocation or selection changes, MediaStore version change, external rename/move/delete, storage unmount and failed URI reopen.
- Never log filenames, content URIs, file paths, thumbnail bytes or private metadata. No thumbnail or cache upload is allowed.

### Compose list/grid guidance

- Use a lazy layout for large collections; do not compose the complete library into a single static Column/Row.
- Supply stable, unique, Bundle-saveable item keys, not list indices or `hashCode()`. The key should distinguish volume + media identity where required.
- Supply `contentType` for different item structures (for example photo versus video tile) when the lazy layout contains heterogeneous content.
- Avoid repeated O(N) lookups such as `list.indexOf(item)` inside each item composition. Keep shared state and provider lookups out of per-cell repeated work.

These are performance rules, not a final screen layout or a dependency choice.

## 4. Full-screen photo viewer — CAND-010 (Pending)

Candidate behaviour worth validating once the feature is approved:
- Open only a media URI that is currently accessible; if opening fails after a permission change or external delete, show an unavailable state and do not show an old cached preview as if it were live content.
- Decode/render at the resolution required by the visible screen and zoom level. Do not preload every full-resolution neighbour in a swipe sequence.
- Zoom/pan must remain bounded to the viewer viewport, respond to touch/accessibility input and avoid repeatedly decoding the full source on each gesture.
- Previous/next navigation must use the current accessible result set and stable media identities; a background collection change must not cause the viewer to silently switch to a different file.
- Details should be limited to approved, available metadata. Unredacted EXIF location needs a separate product decision and Android permission; it is not assumed by this research.
- Viewing/zooming must not rewrite EXIF, rotate or recompress the original.

Exact zoom limits, details fields, swipe behaviour, navigation origin and screen controls remain product/UX decisions.

## 5. In-app video playback — CAND-011 (Pending)

### Platform player candidate

Android's current media guidance recommends Jetpack Media3 for new media playback use cases. Media3's `Player` interface covers play, pause, seek, current position, playlist navigation and playback properties such as speed. ExoPlayer is its default player implementation.

For a future local gallery player:
- Resolve and play the currently accessible local `content://` media URI. Do not add an internet/streaming data source for this feature.
- Create/prepare the player only while its viewing UI is foreground/visible; release it when the viewer is closed or the relevant UI lifecycle stops. Video decoders are limited device resources.
- Keep at most the player instances actually needed by the active viewer. Do not create a player per grid thumbnail or leave a hidden player holding a decoder.
- Configure audio-focus and “audio output became noisy” behaviour deliberately; test speaker/headphone/Bluetooth route changes.
- Preserve the source file; playback, seeking and speed changes must not modify media bytes or metadata.
- Test actual codecs, profiles, variable frame rate, portrait/landscape rotation metadata, HDR, corrupt/truncated files, long/high-resolution videos and provider read failures on the final device matrix.

A foreground-service/MediaSession background playback architecture is intended for playback that continues when the app is not in the foreground. Background playback is not part of the present gallery candidate. Do not add a service, media notification, background-playback permission or battery exemption unless the owner separately approves that user-facing requirement.

### Playback controls still open

CAND-011 lists player controls and playback speed, but exact control layout, supported speed values, repeat/loop behaviour, playlist/next-previous behaviour, subtitle/audio-track controls and whether playback pauses on app backgrounding are not yet approved. Verify the chosen controls against the supported media formats; do not promise unsupported codecs or features.

## 6. Performance test and measurement plan

After minSdk, target-device and feature scope are agreed, create a repeatable local fixture library with small, medium and large item counts, including high-resolution images, mixed photo/video types, long videos, missing metadata and removable-volume cases.

Measure separately:
- Cold app start and first useful grid content.
- Time to first visible thumbnail, thumbnail cache hit/miss, cancellation completion and fast-scroll correctness.
- MediaStore first-page and later-page query duration (median and tail latency); query work must not block the UI.
- Scroll frame pacing/jank while thumbnails are loaded and after returning from the viewer.
- Peak Java and native memory, bitmap allocations, concurrent decode count and low-memory/process-reclaim behaviour.
- Video first-frame time, seek response, playback stability, decoder release on viewer close, battery and thermal behaviour.
- Results with full, selected/partial and revoked permission states, with network disabled, and after another app adds/moves/deletes media.

Use Android Studio Profiler/Memory Profiler and frame/system traces on the eventual target handset and at least one lower-capability supported device. Store fixture definitions and benchmark results without private user media or filenames. Choose numeric performance budgets only after the supported device class and user-facing scope are approved; do not invent an MB, millisecond or FPS target without a measured baseline.

## 7. Decisions deliberately not made

- Coil/Glide or another image loader: evaluate only if the platform thumbnail path plus a minimal implementation is insufficient; compare Compose integration, licence, transitive dependencies, APK impact, cache privacy and maintenance.
- Paging 3, Room, AppSearch or custom media index: do not add for simple MediaStore paging without profiling evidence and Phase 3 approval.
- Thumbnail disk cache and prefetch window: choose only after permission-safe invalidation and device profiling.
- Media3 version/modules: check current stable version and generated Gradle/Kotlin compatibility at Phase 3; add only needed modules and measure release size.
- Background playback: not implied by in-app video playback.
- Exact CAND-010/CAND-011 UX and all release priorities: remain Pending.

## 8. Official references checked 2026-12-26

1. Android Developers — [Access media files from shared storage](https://developer.android.com/training/data-storage/shared/media)
2. Android Developers — [ContentResolver API reference](https://developer.android.com/reference/android/content/ContentResolver)
3. Android Developers — [Compose performance best practices](https://developer.android.com/develop/ui/compose/performance/bestpractices)
4. Android Developers — [Bitmaps and memory](https://developer.android.com/topic/performance/memory/guide/bitmaps)
5. Android Developers — [Create a basic media player app using Media3 ExoPlayer](https://developer.android.com/media/implement/playback-app)
6. Android Developers — [Media3 ExoPlayer](https://developer.android.com/media/media3/exoplayer)

Research is not app implementation, and all runtime/performance checks remain NOT RUN.

## Google AI Studio Implementation Contract

> **Status:** Planning contract only — `CAND-010` and `CAND-011` remain **Pending**. Cross-references: [Acceptance Criteria](../ACCEPTANCE_CRITERIA.md), [AI Studio Blueprint](../AI_STUDIO_BLUEPRINT.md), [File Tree](../FILE_TREE.md).

### 1. Target Kotlin files (`com.leafgallery.app`)
- `ui/screens/PhotoViewerScreen.kt`, `ui/screens/VideoPlayerScreen.kt`
- `ui/components/StickyGlassTopBar.kt`, `ui/components/StickyActionBar.kt`, `ui/components/MediaGridTile.kt`, `ui/components/GlassBottomSheet.kt`, `ui/components/EmptyStateView.kt`
- `data/media/MediaStoreDataSource.kt`, `data/media/ThumbnailLoader.kt`, `data/media/MediaChangeObserver.kt`, `data/media/MediaIdentityValidator.kt`
- `domain/model/MediaItem.kt`
- `util/DateFormatter.kt`, `util/FileSizeFormatter.kt`, `util/BlurCapability.kt`

### 2. Android platform APIs & API-level guards
- **Paged MediaStore queries:** `ContentResolver.query(uri, projection, Bundle, CancellationSignal)` with `QUERY_ARG_LIMIT` / `QUERY_ARG_OFFSET` (`Build.VERSION.SDK_INT >= Build.VERSION_CODES.O` / API 26; document compatibility path if `minSdk < 26`).
- **Thumbnails:** `ContentResolver.loadThumbnail(uri, size, cancellationSignal)` (`Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q` / API 29; bounded downsampled decode fallback if `minSdk < 29`).
- **Photo viewer decode:** `ImageDecoder` (API 28+) scaled to visible viewport/zoom with worker-thread decode; downsampled fallback if `minSdk < 28`.
- **Video playback:** Jetpack Media3 `ExoPlayer` / `Player` candidate (local `content://` data source only; do NOT add until Phase 3 dependency/size review approves exact version/modules). Handle `AudioManager` focus and `ACTION_AUDIO_BECOMING_NOISY`.
- **Compose lazy layouts:** stable unique saveable keys (`volume + mediaType + rowId`) and `contentType` for heterogeneous tiles.

### 3. Runtime flow
**Happy path:**
1. Grid screens request bounded pages on `Dispatchers.IO` with explicit projections and deterministic tie-breaks; close every `Cursor` immediately.
2. `ThumbnailLoader` fetches right-sized thumbnails with bounded concurrency and keys caches by `volume + mediaIdentity + requestedSize`.
3. Opening `PhotoViewerScreen` validates the URI, decodes at screen-appropriate size, supports bounded zoom/pan, and uses stable identity-based previous/next navigation (details sheet shows approved fields only).
4. Opening `VideoPlayerScreen` prepares a single local player instance when foreground/visible, supports play/pause/seek/approved speed controls, and pauses/releases the decoder on stop/close.

**Failure / Permission-revoked / Offline path:**
1. On `ContentObserver` event, permission change, or volume unmount, cancel in-flight query/thumbnail tasks for the old generation; never append stale pages to refreshed results.
2. On denied/revoked/corrupt/unreadable URI in viewer or player, show a calm unavailable state without exposing stale cached previews or switching silently to another item.
3. On low memory/process reclaim, trim optional in-memory thumbnail cache and recover without crash.
4. Keep browsing, zoom, and local video playback 100% offline with zero streaming data sources.

### 4. Feature-specific hard prohibitions
- Do NOT decode full-resolution bitmaps (e.g. 4000×3000 ARGB_8888) for grid/album thumbnails.
- Do NOT blur per-tile inside scrolling `LazyVerticalGrid`.
- Do NOT create a video player instance per thumbnail or leave hidden decoders alive.
- Do NOT add a foreground playback service, `MediaSession` background service, or media notification unless separately approved.
- Do NOT display unredacted EXIF GPS location by default without approved permission/consent.
- Do NOT use list indices or `hashCode()` as Compose lazy keys.
- Do NOT add Coil/Glide, Paging 3, Room, AppSearch, or unapproved Media3 network/streaming modules.
- Do NOT log filenames, content URIs, paths, or thumbnail bytes.

### 5. Sticky Liquid Glass UI touchpoints
- **`StickyGlassTopBar` & `StickyActionBar`**: auto-hiding/calm translucent overlay chrome inside `PhotoViewerScreen` and `VideoPlayerScreen` that fades smoothly on tap (media-first).
- **`GlassBottomSheet`**: frosted metadata/details sheet (approved fields only, zero unredacted GPS).
- **`MediaGridTile`**: clean zero-blur rounded media tile with crisp subtle video duration badge.
- **Blur-free fallback**: via `BlurCapability`, use crisp translucent tint/gradient scrims for legibility over bright or dark media.

### 6. Acceptance criteria cross-link
- [../ACCEPTANCE_CRITERIA.md](../ACCEPTANCE_CRITERIA.md): Section 1 (`FR-001`, `FR-002`, `FR-003`, `FR-009`, `FR-010`, `NFR-001`), Section 4 (`UI-001`), Section 13 (`CAND-010` / `CAND-011` table).
- **Execution status:** `NOT RUN` (no Android source/build exists yet).

