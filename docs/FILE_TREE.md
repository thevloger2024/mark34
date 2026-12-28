# MARK 34 — Leaf Gallery File Tree

**Project:** Leaf Gallery — MARK 34  
**Repository:** `thevloger2024/mark34`  
**Updated:** 2026-12-28  
**Status:** Documentation-only repository. Zero Android source, manifest or Gradle files exist yet.

This document separates (1) the actual documentation repository tree, (2) the canonical planned Android Kotlin/Compose source tree (**proposal only — not approved implementation scope**), and (3) the recommended phase-by-phase file creation order for Google AI Studio once Phases 1–3 are explicitly approved.

---

## 1. Actual Current Repository Tree

All entries below reflect the real `thevloger2024/mark34` layout on branch `docs/mark34-complete-blueprint-20261228` (including the documentation/prompt files added in this batch). **No Android app source, `build.gradle.kts`, `settings.gradle.kts` or `AndroidManifest.xml` exists yet.**

```text
mark34/
├── AGENTS.md                              # Contributor instructions and hard boundaries
├── MARK-UNIVERSAL-CHANGE-CONTROL.md       # Repository-wide change-control & PR batching rules
├── PROJECT_SAFETY_RULES.md                # Privacy, network, media-safety & release gates
├── README.md                              # Project entry point and navigation index
├── docs/
│   ├── ACCEPTANCE_CRITERIA.md             # Draft verification matrix (all runtime checks NOT RUN)
│   ├── AI_STUDIO_BLUEPRINT.md             # [New in batch] Full AI Studio build & architecture blueprint
│   ├── CHANGELOG.md                       # Sole canonical append-only audit register
│   ├── DECISIONS.md                       # Decision log (D-001..D-030 historical + batch additions)
│   ├── FEATURE_BACKLOG.md                 # Pending/Requested candidates (CAND-001..CAND-023)
│   ├── FEATURE_FEASIBILITY.md             # High-level local/offline feasibility notes
│   ├── FEATURE_TOOL_TREE.md               # [New in batch] FR → CAND → API → research → AC dependency tree
│   ├── FILE_TREE.md                       # This file (actual vs planned Android tree)
│   ├── MASTER_PLAN.md                     # Canonical project plan and phase roadmap
│   ├── PHASE_1_GAP_ANALYSIS.md            # Open owner decisions (PH1-D01..PH1-D13) & proposed staging
│   ├── PHASE_1_PLAN.md                    # Phase 1 discovery checklist and exit criteria
│   ├── PLAN_TREE.md                       # Visual phase/gate tree (Phase 0..Phase 6)
│   ├── PRODUCT_REQUIREMENTS.md            # Confirmed baseline (FR-001..FR-010, NFR-001, UI-001)
│   ├── PROJECT_RULES.md                   # Detailed policy rules (Sections A..Q)
│   ├── PROMPT_TREE.md                     # Google AI Studio prompt hierarchy & execution tracks
│   ├── SMART_DELETE_OWNER_DECISIONS.md    # Owner decision brief (SD-OD-01..SD-OD-11; PENDING)
│   ├── WORK_TREE.md                       # [New in batch] Git worktree, WBS & AI Studio handoff workflow
│   ├── decisions/
│   │   ├── TECH_STACK.md                  # Kotlin + Compose vs Rust/NDK assessment
│   │   └── UI_DESIGN_SYSTEM.md            # Liquid Glass visual direction & fallback rules
│   └── research/
│       ├── ALBUMS_TIMELINE_SORTING.md     # CAND-001/002/003 technical research
│       ├── ANDROID_MEDIA_ACCESS.md        # API 33–36 permissions & Play target API research
│       ├── DUPLICATE_DETECTION.md         # CAND-005 SHA-256 & perceptual-hash research
│       ├── FILE_OPERATIONS.md             # CAND-009 MediaStore/SAF operations research
│       ├── HIDDEN_ALBUM.md                # CAND-006 visibility-only marker research
│       ├── LOCAL_GALLERY_PERFORMANCE.md   # CAND-010/011 paging, thumbnail & lifecycle research
│       ├── LOCAL_SEARCH.md                # CAND-004 offline metadata search research
│       ├── ON_DEVICE_IMAGE_TOOLS.md       # CAND-021/022 on-device ML model/size research
│       ├── PHOTO_EDITING_PIPELINE.md      # CAND-012 non-ML photo editor research
│       ├── PRIVATE_VAULT_SECURITY.md      # CAND-007 Keystore, Biometric & streaming crypto research
│       ├── RECENTLY_DELETED_AND_TRASH.md  # CAND-008 MediaStore trash & fallback research
│       ├── SMART_DELETE.md                # CAND-023 swipe triage & safety research
│       └── VIDEO_EDITING_TOOLS.md         # CAND-013 Media3 Transformer research
└── prompts/
    ├── README.md                          # Prompt index and gate reminder
    ├── 00_MASTER_CONTEXT.md               # Root identity and absolute no-AI-API invariants
    ├── 01_READ_ONLY_PROJECT_AUDIT.md      # Inspect-only audit prompt
    ├── 02_ANDROID_BASELINE.md             # Minimal Kotlin/Compose baseline shell prompt
    ├── 03_FEATURE_IMPLEMENTATION_TEMPLATE.md # Single approved FR implementation template
    ├── 04_LOCAL_PRIVACY_AUDIT.md          # All-provider AI API, network & permission audit
    ├── 05_TESTING_AND_RELEASE_AUDIT.md    # Build, lint, test, offline & device audit
    ├── 06_SIZE_OPTIMIZATION.md            # R8, shrinking & measured APK/AAB size prompt
    ├── 07_AI_STUDIO_SUPER_PROMPT.md       # [New in batch] Full master build prompt (post-approval)
    ├── 08_TOOL_BUILD_PROMPTS.md           # [New in batch] Phased per-tool/feature prompts (post-approval)
    ├── 09_STICKY_LIQUID_GLASS_UI_PROMPT.md # [New in batch] Calm iPhone-inspired Sticky Liquid Glass UI prompt
    └── 10_COMMANDS_AND_RULES.md           # [New in batch] Gradle/ADB/audit command playbook & rules
```

---

## 2. Planned Android Kotlin/Compose Source Tree (Proposal Only)

**Proposed package:** `com.leafgallery.app` *(confirm against the actual package generated by Google AI Studio before refactoring; do not assume or rename blindly).*

**Stage-tag legend (proposals only — none are approved implementation scope while Phase 1 is IN PROGRESS):**
- `[P0-prop]` — Proposed core local gallery foundation (permissions, local browse, basic viewing/playback, calm Sticky Liquid Glass base chrome, settings/empty states).
- `[P1-prop]` — Proposed everyday organization & non-ML editing (timeline, albums, favourites/sorting, offline metadata search, conventional photo editor, approved file ops).
- `[P2-prop]` — Proposed advanced tools & higher-risk workflows (Recently Deleted, Smart Delete swipe triage, duplicate review, Hidden Album).
- `[GATED]` — Separate security/architecture approval gate required before creating any file (Private Vault `CAND-007`).

> **Empty-folder rule:** Create only files/packages required for the currently approved phase. Do **not** scaffold empty folders or stub out `[GATED]`/`[P2-prop]` classes before their approval gates pass.

```text
LeafGallery-Android/                                # Generated project root (one app module)
├── settings.gradle.kts                             # Gradle project & repository config [P0-prop]
├── build.gradle.kts                                # Top-level AGP/Kotlin/Compose plugin versions [P0-prop]
├── gradle.properties                               # JVM/AndroidX/Compose build flags [P0-prop]
├── gradlew / gradlew.bat                           # Gradle wrapper scripts [P0-prop]
├── gradle/wrapper/                                 # Wrapper JAR & version properties [P0-prop]
└── app/
    ├── build.gradle.kts                            # App module config, minimal deps, R8 release shrinking [P0-prop]
    ├── proguard-rules.pro                          # Minimal keep rules reviewed for R8 [P0-prop]
    └── src/
        ├── main/
        │   ├── AndroidManifest.xml                 # Least-privilege media perms; NO INTERNET by default [P0-prop]
        │   ├── java/com/leafgallery/app/           # (Confirm generated package name first)
        │   │   ├── MainActivity.kt                 # Single Activity host; edge-to-edge & resume recheck [P0-prop]
        │   │   ├── LeafGalleryApp.kt               # Lightweight Application class; zero SDK/network init [P0-prop]
        │   │   │
        │   │   ├── ui/theme/                       # Calm iPhone-inspired Sticky Liquid Glass tokens (UI-001)
        │   │   │   ├── GlassTokens.kt              # Translucent surface, tint, hairline, blur & motion tokens [P0-prop]
        │   │   │   ├── GlassTheme.kt               # Light/dark Material3 + Liquid Glass theme wrapper [P0-prop]
        │   │   │   ├── GlassTypography.kt          # Calm, legible type scale supporting font scaling [P0-prop]
        │   │   │   └── GlassShapes.kt              # Capsule pill, rounded sheet & tile corner radii [P0-prop]
        │   │   │
        │   │   ├── ui/components/                  # Reusable sticky chrome & accessible UI primitives
        │   │   │   ├── StickyGlassTopBar.kt        # Sticky floating translucent top bar with scroll collapse [P0-prop]
        │   │   │   ├── FloatingGlassNavBar.kt      # Detached floating bottom capsule pill navigation [P0-prop]
        │   │   │   ├── StickyDateHeader.kt         # Sticky day/month section header over scrolling grid [P1-prop]
        │   │   │   ├── StickyActionBar.kt          # Contextual sticky action capsule for selection/review [P1-prop]
        │   │   │   ├── GlassSurface.kt             # Adaptive frosted surface with crisp tint/gradient fallback [P0-prop]
        │   │   │   ├── GlassBottomSheet.kt         # Frosted modal sheet with high-contrast scrim & drag handle [P0-prop]
        │   │   │   ├── MediaGridTile.kt            # Right-sized thumbnail tile; zero per-tile scrolling blur [P0-prop]
        │   │   │   ├── PermissionStateCard.kt      # Honest full/selected/denied/revoked prompt & reselect CTA [P0-prop]
        │   │   │   ├── EmptyStateView.kt           # Calm empty/unavailable state distinguishing no-access vs empty [P0-prop]
        │   │   │   └── ConfirmActionSheet.kt       # High-contrast irreversible/destructive confirmation sheet [P2-prop]
        │   │   │
        │   │   ├── ui/navigation/
        │   │   │   ├── LeafDestinations.kt         # Type-safe route definitions for approved screens only [P0-prop]
        │   │   │   └── LeafNavHost.kt              # Single Compose NavHost with bottom-pill clearance [P0-prop]
        │   │   │
        │   │   ├── ui/screens/
        │   │   │   ├── OnboardingScreen.kt         # First-run privacy notice & OS-aware media permission ask [P0-prop]
        │   │   │   ├── TimelineScreen.kt           # Combined local photo/video grid with sticky date headers [P1-prop]
        │   │   │   ├── AlbumsScreen.kt             # Real folder/bucket album cards with accessible counts [P1-prop]
        │   │   │   ├── AlbumDetailScreen.kt        # Scoped album media grid with sort & selection actions [P1-prop]
        │   │   │   ├── SearchScreen.kt             # Offline metadata-only search & filter chips (no history) [P1-prop]
        │   │   │   ├── PhotoViewerScreen.kt        # Full-screen photo zoom/pan, details sheet & actions [P0-prop]
        │   │   │   ├── VideoPlayerScreen.kt        # Foreground-only local video player (lifecycle-released) [P0-prop]
        │   │   │   ├── PhotoEditorScreen.kt        # Conventional non-ML crop/rotate/light/colour Save Copy UI [P1-prop]
        │   │   │   ├── SmartDeleteScreen.kt        # Full-screen photo swipe triage + visible Keep/Mark/Undo [P2-prop]
        │   │   │   ├── SmartDeleteQueueScreen.kt   # Pending-removal review queue before OS trash confirmation [P2-prop]
        │   │   │   ├── RecentlyDeletedScreen.kt    # Trashed items, actual DATE_EXPIRES, restore & delete UI [P2-prop]
        │   │   │   ├── DuplicateReviewScreen.kt    # Exact SHA-256 vs visual-match review-only groups [P2-prop]
        │   │   │   ├── HiddenAlbumScreen.kt        # Visibility-only hidden items with honest non-security copy [P2-prop]
        │   │   │   ├── PrivateVaultScreen.kt       # Biometric-gated encrypted vault UI (security-gated) [GATED]
        │   │   │   └── SettingsScreen.kt           # Permissions, reduced-effects toggle, privacy & about [P0-prop]
        │   │   │
        │   │   ├── data/media/                     # Shared MediaStore/ContentResolver access (no raw paths)
        │   │   │   ├── MediaStoreDataSource.kt     # Explicit-projection, bounded, cancellable Images/Video queries [P0-prop]
        │   │   │   ├── MediaIdentityValidator.kt   # Revalidates URI access, volume & metadata before mutation [P0-prop]
        │   │   │   ├── MediaChangeObserver.kt      # Coalesced ContentObserver & MediaStore version sync [P0-prop]
        │   │   │   ├── ThumbnailLoader.kt          # Bounded API-aware thumbnail decode & permission-safe cache [P0-prop]
        │   │   │   ├── MediaFileOperations.kt      # Ownership-aware rename, move, stream-copy & content-URI share [P1-prop]
        │   │   │   └── MediaTrashManager.kt        # API 30+ createTrashRequest/restore/delete & DATE_EXPIRES reader [P2-prop]
        │   │   │
        │   │   ├── data/local/                     # App-private minimal local state (backup-excluded as needed)
        │   │   │   ├── FavouritesStore.kt          # Local favourite item markers without mutating originals [P1-prop]
        │   │   │   ├── HiddenMarkersStore.kt       # App-private visibility-only markers (no .nomedia usage) [P2-prop]
        │   │   │   ├── SmartDeleteSessionStore.kt  # Optional local triage session/queue state if SD-OD-06 approved [P2-prop]
        │   │   │   ├── PreferencesStore.kt         # Lightweight UI/sort/reduced-effects local preferences [P0-prop]
        │   │   │   └── VaultStorageManager.kt      # Keystore + streaming AEAD encrypted storage (security-gated) [GATED]
        │   │   │
        │   │   ├── domain/model/                   # Pure Kotlin immutable domain types
        │   │   │   ├── MediaItem.kt                # Normalized photo/video record with explicit timestamp units [P0-prop]
        │   │   │   ├── Album.kt                    # Volume + RELATIVE_PATH keyed folder/bucket summary [P1-prop]
        │   │   │   ├── SortOrder.kt                # Deterministic sort enums & direction tie-breaks [P1-prop]
        │   │   │   ├── EditSession.kt              # Non-destructive manual edit parameters (crop/rotate/colour) [P1-prop]
        │   │   │   ├── DuplicateGroup.kt           # Exact-SHA256 vs perceptual-similarity labelled group model [P2-prop]
        │   │   │   └── TriageDecision.kt           # Smart Delete Keep/Mark/Undo decision state model [P2-prop]
        │   │   │
        │   │   ├── domain/usecase/                 # Pure Kotlin offline logic & pipelines
        │   │   │   ├── TimelineGrouper.kt          # DATE_TAKEN/DATE_ADDED precedence & local day/month buckets [P1-prop]
        │   │   │   ├── DuplicateHasher.kt          # Equal-size prefilter + cancellable streaming SHA-256 [P2-prop]
        │   │   │   ├── PerceptualHasher.kt         # Optional local pHash/dHash near-duplicate scorer (calibrated) [P2-prop]
        │   │   │   ├── PhotoEditPipeline.kt        # Platform Bitmap/Canvas/Matrix/ColorMatrix & IS_PENDING export [P1-prop]
        │   │   │   └── LocalSearchMatcher.kt       # Safe parameterized metadata filter builder (no SQL concat) [P1-prop]
        │   │   │
        │   │   ├── permissions/                    # Android 13–16 granular/partial permission handling
        │   │   │   ├── MediaPermissionState.kt     # Sealed state: Unknown, Denied, PartialSelected, FullGranted [P0-prop]
        │   │   │   ├── MediaPermissionManager.kt   # API-aware request, resume recheck & reselection launcher [P0-prop]
        │   │   │   └── SafContractHelper.kt        # Optional SAF tree/document grants & capability flag checks [P1-prop]
        │   │   │
        │   │   └── util/                           # Small platform utilities (zero third-party bloat)
        │   │       ├── DateFormatter.kt            # Locale-aware date formatting keeping ms vs s explicit [P0-prop]
        │   │       ├── FileSizeFormatter.kt        # Human-readable byte size formatting [P0-prop]
        │   │       ├── HashUtils.kt                # Streaming SHA-256 helper via platform MessageDigest [P2-prop]
        │   │       └── BlurCapability.kt           # Runtime API/device blur probe & reduced-effects fallback [P0-prop]
        │   │
        │   └── res/
        │       ├── values/                         # Strings, calm light/dark base colors, themes
        │       └── xml/                            # backup_rules.xml & data_extraction_rules.xml (strict exclusions)
        ├── test/                                   # JVM unit tests (date units, grouper, matcher, hash, triage)
        └── androidTest/                            # Instrumented permission, MediaStore, UI & offline tests
```

---

## 3. Phase-by-Phase File Creation Order for Google AI Studio

Do **not** generate all 62 files in a single unreviewed dump. After Phase 1 (`PH1-D01`–`PH1-D13`), Phase 2 (Sticky Liquid Glass UX tokens/screens), and Phase 3 (architecture/SDK/dependency) approvals are explicitly recorded, create files in the following gated waves:

| Wave | Trigger / Gate | Files created | Audit checkpoint |
|---|---|---|---|
| **Wave 0 — Baseline shell** | Phase 1–3 approved; `00` + `01` run | Gradle files, `AndroidManifest.xml`, `proguard-rules.pro`, `res/`, `LeafGalleryApp.kt`, `MainActivity.kt`, `BlurCapability.kt`, `GlassTokens.kt`, `GlassTheme.kt`, `GlassTypography.kt`, `GlassShapes.kt`, `GlassSurface.kt`, `LeafDestinations.kt`, `LeafNavHost.kt` | Verify zero `INTERNET`, zero AI SDK/keys, clean compile (`prompts/04`) |
| **Wave 1 — Core P0 gallery** | Wave 0 compiles cleanly | `MediaPermissionState.kt`, `MediaPermissionManager.kt`, `MediaItem.kt`, `DateFormatter.kt`, `FileSizeFormatter.kt`, `MediaStoreDataSource.kt`, `MediaIdentityValidator.kt`, `MediaChangeObserver.kt`, `ThumbnailLoader.kt`, `PreferencesStore.kt`, `StickyGlassTopBar.kt`, `FloatingGlassNavBar.kt`, `GlassBottomSheet.kt`, `MediaGridTile.kt`, `PermissionStateCard.kt`, `EmptyStateView.kt`, `OnboardingScreen.kt`, `PhotoViewerScreen.kt`, `VideoPlayerScreen.kt`, `SettingsScreen.kt` | Test API 33/34/36 full/partial/denied/revoked + offline playback (`prompts/05`) |
| **Wave 2 — P1 organization** | Wave 1 passes checks + P1 scope approved | `Album.kt`, `SortOrder.kt`, `TimelineGrouper.kt`, `FavouritesStore.kt`, `LocalSearchMatcher.kt`, `StickyDateHeader.kt`, `StickyActionBar.kt`, `TimelineScreen.kt`, `AlbumsScreen.kt`, `AlbumDetailScreen.kt`, `SearchScreen.kt` | Verify `DATE_TAKEN`/`DATE_ADDED` units, volume-scoped folders, parameterized search, sticky headers |
| **Wave 3 — P1 editing & file ops** | Approved `PH1-D06` / `PH1-D09` | `EditSession.kt`, `PhotoEditPipeline.kt`, `PhotoEditorScreen.kt`, `SafContractHelper.kt`, `MediaFileOperations.kt` | Verify immutable originals, `IS_PENDING` Save Copy, EXIF allowlist, content-URI sharing |
| **Wave 4 — P2 trash & Smart Delete** | Approved `CAND-008`, `PH1-D08`, `PH1-D13` (`SD-OD-01`–`11`) | `ConfirmActionSheet.kt`, `MediaTrashManager.kt`, `RecentlyDeletedScreen.kt`, `TriageDecision.kt`, `SmartDeleteSessionStore.kt`, `SmartDeleteScreen.kt`, `SmartDeleteQueueScreen.kt` | Verify `SD-01`–`SD-14`, zero mutation on swipe, API 30+ system trash & real `DATE_EXPIRES` |
| **Wave 5 — P2 duplicates & Hidden** | Approved `CAND-005`, `CAND-006`, `PH1-D10` | `HashUtils.kt`, `DuplicateGroup.kt`, `DuplicateHasher.kt`, `PerceptualHasher.kt`, `DuplicateReviewScreen.kt`, `HiddenMarkersStore.kt`, `HiddenAlbumScreen.kt` | Verify exact vs visual labels, streaming memory cap, no `.nomedia`, honest non-security copy |
| **Wave 6 — Security-gated Vault** | Separate `CAND-007` threat-model & crypto sign-off | `VaultStorageManager.kt`, `PrivateVaultScreen.kt` | Full `CAND-007` security audit, Keystore/invalidation, backup/D2D exclusion, `FLAG_SECURE` |
| **Wave 7 — Release hardening** | Waves approved for target release pass Wave audits | `test/`, `androidTest/`, `proguard-rules.pro` tuning | `prompts/04` + `prompts/05` + `prompts/06` R8/size measurement & physical device install |

*Status of all waves:* **NOT STARTED** (`NOT RUN`).

---

## 4. Guardrails & Handoff

- **Absolute privacy:** Zero AI API from any provider, zero API keys/secrets, zero login/cloud/backup/upload/analytics/ads/telemetry, and **no `INTERNET` permission or network client by default**.
- **Stack discipline:** Kotlin + Jetpack Compose only; no Rust/NDK/JNI in the first release; offline-first; prefer platform APIs before adding dependencies.
- **UI direction:** Calm, simple-yet-refined iPhone-inspired **Sticky Liquid Glass UI** (sticky translucent top bar, detached floating bottom capsule pill, sticky date headers, frosted sheets, smooth adaptive blur with crisp tint/gradient fallback; never loud/neon/cluttered).
- **Handoff & staging:** Follow [Work Tree](WORK_TREE.md) and [AI Studio Blueprint](AI_STUDIO_BLUEPRINT.md). Stage AI Studio ZIP/exports outside the active source tree, inspect diffs and manifest/dependencies, preserve `docs/` and `prompts/`, and record completed batches in `docs/CHANGELOG.md`.

## 5. Related documents

- [Work Tree](WORK_TREE.md)
- [Plan Tree](PLAN_TREE.md)
- [Prompt Tree](PROMPT_TREE.md)
- [Feature & Tool Dependency Tree](FEATURE_TOOL_TREE.md)
- [AI Studio Blueprint](AI_STUDIO_BLUEPRINT.md)
- [Tech Stack Assessment](decisions/TECH_STACK.md)
- [UI Design System Direction](decisions/UI_DESIGN_SYSTEM.md)
