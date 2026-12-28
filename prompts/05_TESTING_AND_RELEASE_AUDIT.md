# 05 — TESTING, ACCEPTANCE & RELEASE AUDIT

Verify **only** the approved **Leaf Gallery (MARK 34)** scope against [`../docs/ACCEPTANCE_CRITERIA.md`](../docs/ACCEPTANCE_CRITERIA.md).

> **HONEST REPORTING RULE:** Every single check must be labeled **`PASS` / `FAIL` / `BLOCKED` / `NOT RUN`** with exact command + brief evidence. **NEVER** mark a planned or unavailable test `PASS`. **NEVER** claim release readiness until the exact signed/tested APK is installed and smoke-tested on a physical phone.

## 1. Automated Build, Static & Test Checks
Run available Gradle tasks (see [`10_COMMANDS_AND_RULES.md`](10_COMMANDS_AND_RULES.md)):
- Clean compile, Kotlin compilation, Android Lint, debug APK build, release (R8) APK build (if configured).
- Unit tests (`testDebugUnitTest`) and instrumentation / Compose UI tests (`connectedDebugAndroidTest` if device/emulator attached).
- Static scans: all-provider no-AI-API ban, zero secrets, merged manifest permissions, cloud + D2D backup rules, zero Rust/NDK/C++/JNI.

## 2. Mandatory Runtime Verification Matrix
Test every area applicable to the approved scope:
1. **Clean install & onboarding (`FR-001`, `FR-002`):** no auto-prompt on cold start; clear purpose copy; user-triggered permission/picker launch.
2. **Android 13–16 permission & lifecycle matrix:**
   - API ≤ 32 (if in `minSdk`): legacy `READ_EXTERNAL_STORAGE`.
   - API 33 (Android 13): images-only must NOT show videos; videos-only must NOT show images.
   - API 34–35 (Android 14–15): full, selected/partial (`READ_MEDIA_VISUAL_USER_SELECTED`), reselection, denial, Settings revocation, and app-resume refresh.
   - API 36 (Android 16, target API 36+): preselected app-owned media deselected by user → Leaf Gallery must immediately purge stale rows/counts/thumbnails.
   - Empty library vs partial subset vs denied state copy must be distinct and honest.
3. **Offline / Airplane-mode check (`FR-003`, `FR-009`, `FR-010`):** cold start and exercise every approved gallery & tool flow with Wi-Fi and mobile data **disabled**. Confirm zero crashes and zero network traffic.
4. **Sticky Liquid Glass UI & Accessibility (`UI-001`):**
   - Sticky top bar collapses smoothly; floating bottom capsule pill clears bottom grid items; sticky day/month headers stay readable over bright and dark photos; frosted bottom sheets render crisply.
   - **Blur-free fallback:** verify visual coherence and legibility when blur is unsupported/disabled (API < 31 or reduced-effects).
   - Verify **zero** per-tile blur inside scrolling `LazyVerticalGrid`.
   - Scroll jank/frame pacing, peak RAM, thermal behavior on target phone **and** lower-capability device.
   - Font scaling, display size, 48dp+ touch targets, TalkBack semantics (no sensitive filenames spoken unintentionally where restricted), reduced motion, and high-contrast destructive labels.
5. **Tool-specific acceptance checks (only for approved features):**
   - **Timeline / Albums / Favourites (`CAND-001`–`003`):** `DATE_TAKEN` (ms) vs `DATE_ADDED` (s), volume + `RELATIVE_PATH` identity, deterministic ties, permission-scoped counts, ContentObserver refresh, local-only favourites.
   - **Viewer & Video Player (`CAND-010`, `CAND-011`):** zoom/pan, orientation, no unredacted EXIF GPS, foreground-only player released on stop/close, no background playback service.
   - **Offline Search (`CAND-004`):** SQL-injection-safe quotes/wildcards/Unicode, cancellable rapid typing, no persisted history, no logged search text.
   - **Photo Editor (`CAND-012`):** source SHA-256 unchanged, Save Copy via `IS_PENDING=1`, JPEG/PNG/WebP alpha/MIME agreement, GPS stripped, low-storage/cancel cleanup.
   - **File Ops (`CAND-009`):** copy integrity/streaming, no silent overwrite, ownership consent, SAF capability flags, no silent Move → copy+delete, Sharesheet `content://` only.
   - **Recently Deleted (`CAND-008`):** API 30+ `createTrashRequest`, `MATCH_ONLY`, restore, real `DATE_EXPIRES` display, separate `createDeleteRequest`; pre-API-30 copy+verify+delete safety if implemented.
   - **Smart Delete (`CAND-023`, `SD-01`–`SD-14`):** verify all 14 IDs individually — intentional entry, 1-photo deck, zero-mutation right/left swipes, Undo, inspect/unmark queue, distinct in-app confirm **before** `createTrashRequest`, cancel/partial failure handling, stale URI re-check, hidden/vault/trashed exclusion, offline, TalkBack, and process death recovery.
   - **Duplicates (`CAND-005`):** exact streaming SHA-256 vs pHash/dHash separation, cancel mid-scan, no auto-delete, no large-video OOM.
   - **Hidden Album (`CAND-006`):** visibility-only disclosure, originals untouched, zero `.nomedia`, excluded from all normal surfaces, D2D/cloud backup excluded.
   - **Private Vault (`CAND-007`, if gated-approved):** ciphertext inspection, Keystore security level, API 28/29 vs 30+ auth, fail-closed key invalidation, `FLAG_SECURE`, zero plaintext cache, D2D/cloud exclusion, recovery export test.
6. **Edge & stress conditions:** large library (thousands of items), huge files/long videos, corrupt/unsupported media, low storage, permission revocation mid-operation, process death, orientation change, removable volume eject.

## 3. Hard Guardrails During Testing
- **Never** add an AI API, `INTERNET` permission, Firebase, analytics, or mock cloud service to make a test pass.
- **Never** alter package name, signing identity, or delete user personal media.
- Record **device model, Android API level, RAM, build variant, and APK SHA-256**.

## 4. Required Output Report
1. Environment card (device/emulator, API level, RAM, build variant, network state).
2. Table: **`Check / ID | Command or Steps | Status (PASS / FAIL / BLOCKED / NOT RUN) | Evidence / Notes`**.
3. Bugs/regressions found (severity + reproduction steps) and exact release blockers.
4. Clear verdict: **`RELEASE-BLOCKED`** or **`READY FOR OWNER PHYSICAL-DEVICE SIGN-OFF`** (never self-approve release).
