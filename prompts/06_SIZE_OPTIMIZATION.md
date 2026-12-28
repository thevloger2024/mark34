# 06 — MEASURED APP SIZE OPTIMIZATION

Optimize the **Leaf Gallery (MARK 34)** release artifact while preserving every approved feature, privacy guarantee, and the **Sticky Liquid Glass** visual quality.

> **MEASURE FIRST, NEVER GUESS.** Record actual byte sizes before and after every change. Never invent a target MB number before a measured baseline exists (`NFR-001`).

## 1. Baseline Measurement (Before Any Edit)
Measure and record:
- Debug APK size (bytes / MiB)
- Release APK size (bytes / MiB) — per-ABI if split, or universal
- Release AAB size (bytes / MiB)
- Estimated installed / download size (APK Analyzer / `bundletool`, if available)
- Breakdown of largest contributors:
  - `classes*.dex` (code & Compose/AndroidX footprint)
  - `resources.arsc` & `res/` (drawables, fonts, unused locales)
  - `assets/` (confirm zero demo photos/videos and zero unapproved ML models)
  - `lib/` (confirm **zero** Rust/NDK/C++/JNI `.so` libraries in the first release)
  - `META-INF/` / duplicate resources

## 2. Safe Optimization Rules
1. **Kotlin + Jetpack Compose only.** Zero Rust/NDK/C++/JNI.
2. **Zero AI APIs / network / Firebase / secrets / analytics / ads.** Never add cloud offloading to "save size".
3. **Zero large bundled ML models** unless a specific model (`CAND-021`/`CAND-022`) received explicit owner size/licence/device approval. If a gated model is approved later, evaluate Play services LiteRT runtime savings (note Play services availability caveat) and optional user-initiated model packs.
4. **R8 & resource shrinking:** enable `isMinifyEnabled = true` and `isShrinkResources = true` (using the exact DSL supported by the project's actual AGP version) for release builds. Maintain minimal, verified `proguard-rules.pro` keep rules for Compose, Android entry points, and any approved serialization/reflection.
5. **Zero heavy UI/blur/image bloat:** keep the **Sticky Liquid Glass UI** dependency-free using native Compose surfaces + bounded `RenderEffect` (API 31+) + crisp tint/gradient fallback — do **not** add third-party blur SDKs, bloated icon packs, or bundled custom font families unless justified. Prefer Material vector icons (only icons actually used) and system typography.
6. **Dependency pruning:** remove **only** proven unused direct/transitive dependencies after inspecting `./gradlew :app:dependencies --configuration releaseRuntimeClasspath`. Never remove security, permission, backup-exclusion, or accessibility safeguards.
7. **Media & locale hygiene:** keep `resConfigs` / locale filtering strictly aligned with approved languages; compress any unavoidable raster assets to WebP (keep vectors where crisp); confirm zero sample/demo media.
8. **Verify no regressions:** after optimizing, rebuild release APK/AAB, run unit/lint/UI tests, confirm R8 did not strip needed classes/backup rules/Compose state, and re-verify offline + Sticky Liquid Glass rendering (see [`05_TESTING_AND_RELEASE_AUDIT.md`](05_TESTING_AND_RELEASE_AUDIT.md)).

## 3. Required Output Report
- Table: **`Artifact | Before (bytes / MiB) | After (bytes / MiB) | Saved (bytes / %)`** (mark unavailable measurements `NOT RUN`).
- Exact list of dependencies, resources, or Gradle settings changed + rationale.
- Top 5 remaining size contributors.
- R8/proguard keep rules added/modified and why.
- Build, lint, test, and smoke-test results (`PASS` / `FAIL` / `BLOCKED` / `NOT RUN`).
- Confirm zero AI APIs, zero `INTERNET` permission, zero secrets, and zero feature regressions.
