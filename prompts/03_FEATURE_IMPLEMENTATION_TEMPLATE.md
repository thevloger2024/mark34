# 03 — ONE APPROVED FEATURE IMPLEMENTATION TEMPLATE

Implement **exactly ONE** owner-approved Leaf Gallery requirement or feature. Do not add a second feature, refactor unrelated screens, or expand scope.

---

## Feature Contract (Fill Every Field Before Pasting)
- **Requirement / Candidate ID:** `[FR-XXX or approved CAND-XXX]`
- **Approved feature title:** `[TITLE]`
- **Authoritative spec / research doc:** `[e.g., ../docs/research/LOCAL_SEARCH.md]`
- **Approved behavior & acceptance criteria:** `[PASTE EXACT APPROVED ROWS FROM ../docs/ACCEPTANCE_CRITERIA.md]`
- **Target Kotlin files (from [`../docs/FILE_TREE.md`](../docs/FILE_TREE.md)):** `[LIST EXACT FILES]`
- **Explicitly OUT OF SCOPE:** `[LIST EVERYTHING NOT TO BUILD]`
- **Owner approval recorded in:** `[docs/DECISIONS.md ref / date]`

---

## Non-Negotiable Rules
1. **Read first:** inspect existing code, [`../docs/AI_STUDIO_BLUEPRINT.md`](../docs/AI_STUDIO_BLUEPRINT.md), [`../docs/decisions/UI_DESIGN_SYSTEM.md`](../docs/decisions/UI_DESIGN_SYSTEM.md), and the feature's research doc before editing.
2. **Minimal diff:** make the smallest coherent change inside the single-module Kotlin + Jetpack Compose project. Preserve package identity, signing, user data, and unrelated workflows.
3. **ZERO AI API from any provider:** no Gemini, OpenAI, Claude, Groq, OpenRouter, Hugging Face Inference, Firebase AI Logic, remote embeddings, or hosted inference.
4. **Offline-first & zero network:** no `INTERNET` permission, no HTTP client, no API keys/secrets, no Firebase, no backend, no login, no cloud backup, no analytics, no ads, no telemetry.
5. **No native code / unapproved deps:** no Rust/NDK/C++/JNI; do not add any dependency, database, or ML model without written justification (necessity, licence, APK size, transitive deps, network behavior) and owner approval.
6. **Android 13–16 media safety:**
   - Operate only on currently permitted MediaStore/SAF items; never trust stale cached IDs/URIs.
   - Handle full, selected/partial (`READ_MEDIA_VISUAL_USER_SELECTED`), denied, revoked, and Android 16 app-owned deselection states; refresh on resume.
   - Never use `MANAGE_EXTERNAL_STORAGE`, `MANAGE_MEDIA`, unapproved `ACCESS_MEDIA_LOCATION`, `.nomedia` as a per-item toggle, raw paths from `RELATIVE_PATH`, `file://` URIs, or SQL string concatenation.
7. **Privacy & data safety:**
   - Never log filenames, URIs, paths, search terms, EXIF/GPS data, hashes, thumbnails, or private media.
   - Do not expose or silently copy unredacted EXIF GPS metadata.
   - Ensure any new app-private store is excluded from **both** cloud backup and D2D transfer.
   - Preserve originals by default; never silently delete/move/overwrite media; distinguish Trash (`IS_TRASHED` / `DATE_EXPIRES`) from Permanent Delete.
8. **Sticky Liquid Glass UI alignment:** reuse `GlassSurface.kt`, `StickyGlassTopBar.kt`, `FloatingGlassNavBar.kt`, `StickyDateHeader.kt`, `StickyActionBar.kt`, and `GlassBottomSheet.kt`. Calm, iPhone Photos–inspired, uncluttered, smooth 180–280ms motion. **No per-tile blur inside scrolling `LazyVerticalGrid`.** Maintain crisp tint/gradient fallback, high-contrast destructive labels, TalkBack labels, and 48dp+ touch targets.
9. **Tests included:** add/update focused unit and/or Compose UI tests for the approved acceptance criteria (including offline, permission-revoked, and failure paths).

## Required Output Report
- **Changed paths** (added / modified / deleted)
- **Dependencies changed** (must be `NONE` unless approved)
- **Manifest / permission / backup-rule changes**
- **Local storage & original-media effects** (confirm originals preserved unless approved)
- **All-provider AI API / network / secret / logging audit**
- **Verification table:** exact command/check | `PASS` / `FAIL` / `BLOCKED` / `NOT RUN` | brief evidence
- **Limitations, risks & recommended next step** (do not mark release-ready)
