# 02 — MINIMAL ANDROID BASELINE (PHASE-GATED)

> **GATE:** Paste this prompt **ONLY AFTER** the owner explicitly approves **Phase 1 first-release scope** (`PH1-D01`–`PH1-D13`), **Phase 2 UX** (including Sticky Liquid Glass tokens), and **Phase 3 architecture** in `docs/`. Do **not** run while Phase 1 is open.

Create only the minimal native **Leaf Gallery** foundation inside the existing Google AI Studio Android project, matching [`../docs/FILE_TREE.md`](../docs/FILE_TREE.md) and [`../docs/AI_STUDIO_BLUEPRINT.md`](../docs/AI_STUDIO_BLUEPRINT.md).

## Allowed Scope (Minimal Shell Only)
Create only what is required for the approved baseline:
1. `MainActivity.kt` (single edge-to-edge Activity) & `LeafGalleryApp.kt` (minimal Application class, zero SDK init / zero network).
2. `ui/theme/`: `GlassTokens.kt`, `GlassTheme.kt`, `GlassTypography.kt`, `GlassShapes.kt` — calm **iPhone Photos–inspired Sticky Liquid Glass** light/dark tokens (see [`../docs/decisions/UI_DESIGN_SYSTEM.md`](../docs/decisions/UI_DESIGN_SYSTEM.md)).
3. `ui/components/`: `GlassSurface.kt`, `StickyGlassTopBar.kt`, `FloatingGlassNavBar.kt`, `PermissionStateCard.kt`, `EmptyStateView.kt` (bounded adaptive blur on chrome only + crisp tint/gradient fallback; **zero** per-tile blur).
4. `ui/navigation/`: `LeafDestinations.kt`, `LeafNavHost.kt` (only routes for approved P0 screens).
5. `permissions/`: `MediaPermissionState.kt`, `MediaPermissionManager.kt` (Android 13–16 aware: full, selected/partial, denied, resume refresh, and API 36 app-owned deselection handling).
6. `util/`: `BlurCapability.kt`, `DateFormatter.kt`, `FileSizeFormatter.kt`.
7. Backup/D2D exclusion XML (`data_extraction_rules.xml` & `full_backup_content.xml`) excluding app-private stores and caches from **both** cloud backup and device-to-device transfer.
8. Minimal `OnboardingScreen.kt` (pre-prompt explanation + explicit user button to grant/select access; never auto-prompt on cold start) and placeholder/approved shell state.

## Strict Prohibitions
- **Kotlin + Jetpack Compose only.** Single Activity, single app module. **NO Rust/NDK/C/C++/JNI.**
- **ZERO AI API from ANY provider:** Gemini, OpenAI, Anthropic Claude, Groq, OpenRouter, Hugging Face Inference, Firebase AI Logic, or any hosted/remote AI endpoint.
- **NO API keys, tokens, secrets, Firebase, backend, external API, or server.**
- **NO `INTERNET` permission or runtime network client.**
- **NO login, cloud backup, analytics, ads, telemetry, or crash-upload SDK.**
- **NO broad storage access:** no `MANAGE_EXTERNAL_STORAGE`, no `MANAGE_MEDIA`, no unapproved `ACCESS_MEDIA_LOCATION`.
- **NO unapproved libraries/assets:** no Room, AppSearch, OpenCV, third-party blur library, demo media, bundled custom fonts, or ML models.
- **NO unapproved feature screens:** do NOT implement Private Vault (`CAND-007`), Hidden Album (`CAND-006`), Smart Delete (`CAND-023`), Duplicate Detection (`CAND-005`), Photo Editor (`CAND-012`), Video Editor (`CAND-013`), or BG Removal/Enhancement (`CAND-021`/`022`) unless explicitly approved in the owner's filled-in scope below.
- Preserve existing package identity, signing config, Gradle wrapper, and user data.

## Required Owner Scope Input (Fill Before Running)
- **Approved `minSdk` / `targetSdk` / `compileSdk`:** `[FILL — keep all three separate]`
- **Approved package name:** `[com.leafgallery.app or generated package]`
- **Approved access model (`PH1-D01`):** `[Full MediaStore / Photo Picker-only / Hybrid]`
- **Approved P0 shell tabs/routes:** `[FILL]`

## Required Output Report
1. Exact files added / modified (mapped to [`../docs/FILE_TREE.md`](../docs/FILE_TREE.md)).
2. Dependencies added + justification (necessity, licence, size, network behavior).
3. Complete `AndroidManifest.xml` permissions + cloud/D2D backup exclusion summary.
4. Explicit AI API / network / secret / logging audit.
5. Exact Gradle/lint/test commands and honest `PASS` / `FAIL` / `BLOCKED` / `NOT RUN` results.
6. Measured APK size (only if actually built) and known limitations. Do **not** claim release readiness.
