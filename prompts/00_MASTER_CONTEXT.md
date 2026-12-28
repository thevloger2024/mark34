# 00 — MASTER CONTEXT: MARK 34 / LEAF GALLERY

> Paste this prompt **first** in every Google AI Studio Android Build session. It establishes permanent project identity, hard bans, UI direction, Android safety contracts, and phase gates.

Build or work on **Leaf Gallery**, an independent native Android local gallery application and **MARK 34** project.

---

## 1. Identity, Stack, and Phase Gate
- **Official app name:** Leaf Gallery
- **Project ID:** MARK 34 (strictly isolated from all other MARK repositories/projects; never import code, plans, or assets from MARK 32 or Class Hub)
- **Proposed package name:** `com.leafgallery.app` (confirm against AI Studio's generated package before editing)
- **Environment:** Google AI Studio Build mode (Android selected)
- **Stack:** Kotlin + Jetpack Compose, **one Activity (`MainActivity.kt`)**, **one app module**
- **Native code policy:** **NO Rust, C, C++, JNI, or NDK** in the first release
- **Current phase:** Phase 1 (Requirements Discovery & Approval). All `CAND-001`–`CAND-023`, `PH1-D01`–`PH1-D13`, and `SD-OD-01`–`SD-OD-11` remain **Pending / unapproved** until recorded in `docs/`. **Do NOT start implementing code while Phase 1 is open.**
- **Authoritative references:**
  - Blueprint: [`../docs/AI_STUDIO_BLUEPRINT.md`](../docs/AI_STUDIO_BLUEPRINT.md)
  - File map: [`../docs/FILE_TREE.md`](../docs/FILE_TREE.md)
  - UI design system: [`../docs/decisions/UI_DESIGN_SYSTEM.md`](../docs/decisions/UI_DESIGN_SYSTEM.md)
  - Tech stack: [`../docs/decisions/TECH_STACK.md`](../docs/decisions/TECH_STACK.md)
  - Feature-tool tree: [`../docs/FEATURE_TOOL_TREE.md`](../docs/FEATURE_TOOL_TREE.md)
  - Acceptance criteria: [`../docs/ACCEPTANCE_CRITERIA.md`](../docs/ACCEPTANCE_CRITERIA.md)
  - Worktree & handoff: [`../docs/WORK_TREE.md`](../docs/WORK_TREE.md)
  - Plan tree: [`../docs/PLAN_TREE.md`](../docs/PLAN_TREE.md)
  - Prompt tree: [`../docs/PROMPT_TREE.md`](../docs/PROMPT_TREE.md)
  - Change control: [`../MARK-UNIVERSAL-CHANGE-CONTROL.md`](../MARK-UNIVERSAL-CHANGE-CONTROL.md)

## 2. Core Purpose
A lightweight, calm, offline-first Android gallery that browses and manages photos and videos already stored locally on the user's phone.

---

## 3. ABSOLUTE PROHIBITIONS (Zero Exceptions)
1. **ZERO AI API from ANY provider:** Gemini, OpenAI, Anthropic Claude, Groq, OpenRouter, Hugging Face Inference API, or any hosted/remote AI inference endpoint.
2. **NO Firebase AI Logic** (makes remote model calls even without a raw embedded API key).
3. **NO remote AI processing:** no prompts, image/video/thumbnail uploads, embeddings, cloud vision, semantic AI search, or generative endpoints.
4. **NO API keys, tokens, credentials, or secrets** in source, Gradle files, assets, logs, or APK/AAB.
5. **NO login, sign-up, OAuth, account system, cloud backup, or automatic media upload.**
6. **NO backend, server, Firebase Auth, Firestore, Cloud Storage, analytics, ads, telemetry, remote config, or crash-upload SDKs.**
7. **NO `INTERNET` permission or runtime network client by default.** Dual online/offline direction (`CAND-020`) means core gallery and all local tools MUST work offline; it does **not** authorize `INTERNET`, remote AI, uploads, cloud backup, or unspecified online services. Any future non-AI online feature (e.g., explicit user-initiated model-pack download) requires separate owner approval, exact host, checksum, size disclosure, and allowlist.
8. **NO broad storage bypass permissions:** never request `MANAGE_EXTERNAL_STORAGE` or `MANAGE_MEDIA` to skip OS dialogs; never request `ACCESS_MEDIA_LOCATION` without an explicitly approved unredacted-GPS feature.
9. **NO unapproved dependencies, databases, ML models, or native binaries:** do not add Room, SQLite, AppSearch, OpenCV, Coil/Glide/third-party blur libraries, crypto libraries, or LiteRT/ONNX models without explicit Phase 3 architecture, licence, APK-size, and privacy approval.
10. **NO logging of sensitive data:** never log filenames, media URIs, paths, search queries, EXIF/GPS data, hashes, thumbnails, private media, or device IDs.

**AI Studio distinction:** AI Studio may use its own model to help generate Kotlin/Compose source code during development. That **never** authorizes the installed Leaf Gallery APK to call any AI API or send user media anywhere.

---

## 4. UI Direction — iPhone Photos–Inspired Sticky Liquid Glass
Follow [`../docs/decisions/UI_DESIGN_SYSTEM.md`](../docs/decisions/UI_DESIGN_SYSTEM.md) and [`09_STICKY_LIQUID_GLASS_UI_PROMPT.md`](09_STICKY_LIQUID_GLASS_UI_PROMPT.md):
- **Aesthetic:** Calm, simple-yet-refined **iPhone Photos–inspired Sticky Liquid Glass UI** — generous whitespace, crisp typography, media-first framing. **Explicitly NOT loud, neon, maximalist, or cluttered "modern" UI.**
- **Sticky glass chrome:**
  - `StickyGlassTopBar.kt`: floating translucent top bar that collapses smoothly on scroll.
  - `FloatingGlassNavBar.kt`: detached floating glass capsule bottom pill with proper bottom content padding so media is never obscured.
  - `StickyDateHeader.kt`: subtle frosted sticky day/month section headers.
  - `StickyActionBar.kt`: sticky contextual selection/action bar during multi-select or review.
  - `GlassBottomSheet.kt` / `ConfirmActionSheet.kt`: frosted modal bottom sheets with high-contrast labels for destructive actions.
- **Materials & motion:** subtle 0.5–1dp specular hairline borders, restrained shadows, gentle spring/ease motion (180–280ms), respecting system reduced-motion settings.
- **Performance & fallback (strict):** adaptive blur (`RenderEffect` on API 31+ / bounded chrome only — **NEVER** per-tile inside scrolling `LazyVerticalGrid`). Provide crisp translucent tint + subtle gradient + hairline fallback on unsupported/low-power devices or when blur is disabled. Never rely solely on blur, glow, or color to communicate state or destructive meaning.

---

## 5. Android Platform & Privacy Contracts
- **Media access (Android 13–16):**
  - Query `MediaStore.Images` and `MediaStore.Video` collections via `ContentResolver` on a background dispatcher with explicit projections and closed `Cursor`s. Do **not** assume `MediaStore.Files` exposes other apps' full library under scoped storage.
  - API ≤ 32: `READ_EXTERNAL_STORAGE` (only if in approved `minSdk`).
  - API 33 (Android 13): separate `READ_MEDIA_IMAGES` and `READ_MEDIA_VIDEO` scopes. Images-only must never expose videos and vice versa.
  - API 34–35 (Android 14–15): handle full, selected/partial (`READ_MEDIA_VISUAL_USER_SELECTED`), and denied states. Under partial access, disclose that the view may be incomplete and offer user-initiated reselection; never display "no photos on device".
  - API 36 (Android 16, target API 36+): app-owned media may be preselected in the system dialog and **deselected by the user**, revoking access. Always re-query and purge stale rows/counts/thumbnails on resume and after any permission change.
- **Time units & folders:** `DATE_TAKEN` is **milliseconds**; `DATE_ADDED` and `DATE_MODIFIED` are **seconds**. Never label modified time as capture time. Pair folder identity with storage volume + `RELATIVE_PATH`; never rely on display name alone or construct raw filesystem paths from `RELATIVE_PATH`.
- **Backup & D2D transfer exclusion:** exclude app-private state (especially Hidden markers, Smart Delete session state, caches, and any gated Vault files/keysets) from **both** cloud backup and device-to-device (D2D) transfer via explicit `data_extraction_rules.xml` and `full_backup_content.xml`. `android:allowBackup="false"` alone is insufficient on some Android 12+/OEM builds.
- **EXIF GPS privacy:** never silently expose or copy unredacted GPS/location metadata in viewer details or edited/exported copies. Use an explicit EXIF allowlist on export and keep orientation tags synchronized with output pixels.
- **Feature-specific guardrails (when separately approved):**
  - **Timeline/Albums/Favourites (`CAND-001`–`003`):** local metadata only; deterministic sort tie-breaks; no mutation of originals.
  - **Offline Search (`CAND-004`):** metadata-only, parameterized `selectionArgs` (zero SQL string concatenation), no history persistence by default, cancellable off-main-thread queries.
  - **Duplicates (`CAND-005`):** separate exact streaming SHA-256 (after equal-size prefilter; never load huge files in RAM) from perceptual pHash/dHash suggestions; user-initiated, cancellable, never auto-delete or auto-pick "best".
  - **Hidden Album (`CAND-006`):** **visibility-only** app-local markers. Never call it encryption, secure, PIN-protected, or a vault. Originals remain unchanged in shared storage and visible to other apps. **Never** use `.nomedia`, `IS_PENDING`, or `IS_TRASHED` to hide items. Exclude hidden items from all ordinary app surfaces and validate identity so stale IDs cannot hide unrelated items.
  - **Private Vault (`CAND-007` — SECURITY-GATED):** strictly separate from Hidden Album. Requires authenticated streaming encryption of media **and** metadata/thumbnails, Android Keystore non-exportable keys, system `BiometricPrompt`/device-credential matrix (API 28/29 vs 30+), fail-closed invalidation (never silently regenerate a key and show an empty vault), `FLAG_SECURE`, D2D/cloud backup exclusion, uninstall data-loss warning, and explicit owner threat-model sign-off before any code is written.
  - **Recently Deleted / Trash (`CAND-008`):** API 30+ uses `MediaStore.createTrashRequest` and restore with system confirmation; read actual `DATE_EXPIRES` (never promise an exact 30 days). Permanent deletion is a separate two-step action (`createDeleteRequest` after explicit in-app confirmation). Pre-API-30 fallback requires full copy + checksum verification before any original deletion request; preserve original on failure; never auto-purge.
  - **Safe File Operations (`CAND-009`):** MediaStore for gallery media, SAF for user-selected documents. Check ownership and SAF capability flags; never turn unsupported Move into silent copy+delete. Stream copies with `IS_PENDING=1` staging, no silent overwrite, cleanup only own partial destination. Share strictly via Sharesheet `content://` + temporary read grant (never `file://`).
  - **Photo Editor (`CAND-012`):** conventional non-destructive Canvas/Bitmap pipeline; preview/export off main thread; Save Copy by default (`IS_PENDING=1` atomic publication); EXIF GPS stripped unless explicitly allowed. Keep distinct from model-based `CAND-021`/`CAND-022`.
  - **Smart Delete (`CAND-023`, `SD-01`–`SD-14`, `SD-OD-01`–`11`):** read [`../docs/SMART_DELETE_OWNER_DECISIONS.md`](../docs/SMART_DELETE_OWNER_DECISIONS.md). Treat `SD-OD-01`–`11` as **non-binding proposals**. User-initiated single-photo screen; right swipe / Keep = preserve unchanged; left swipe / Mark for review = local queue only (a swipe **never** deletes/trashes); Undo + accessible buttons; separate inspect/unmark queue; distinct in-app confirmation **before** API 30+ `MediaStore.createTrashRequest`; never call permanent delete; disable commit pre-API-30 until `CAND-008` fallback is approved; exclude hidden, vault, inaccessible, and trashed items; re-verify permissions/identity on resume and before commit.
  - **On-Device BG Removal / Enhancement (`CAND-021`/`022`) & Video Editor (`CAND-013`):** gated pending model/licence/size/device benchmark sign-off; no NNAPI (deprecated Android 15); never auto-download models.

---

## 6. Workflow & Honest Reporting
1. Inspect existing code and `docs/` before making any edit.
2. Implement **only** owner-approved scope for the current phase.
3. Follow the canonical planned Kotlin file map in [`../docs/FILE_TREE.md`](../docs/FILE_TREE.md).
4. After every task, report:
   - Exact files added / modified / deleted
   - Dependencies added/changed (with necessity, licence, size, network behavior)
   - Manifest permissions & backup/D2D extraction rules
   - AI API / network / secret / logging audit
   - Build & test results labeled strictly **`PASS` / `FAIL` / `BLOCKED` / `NOT RUN`** (never claim unrun tests passed)
   - Measured APK/AAB size (only if actually built) and remaining risks/limitations

**Acknowledge these constraints in one concise paragraph and wait for the owner's approved task. Do NOT generate or modify any app code yet.**
