# 04 — PRIVACY, OFFLINE, PERMISSION & NO-AI-API AUDIT

> **STRICTLY READ ONLY.** Do NOT modify, delete, or fix any file during this audit.

Perform a rigorous, adversarial privacy, network, permission, data-safety, and **all-provider zero-AI-API** audit of the **Leaf Gallery (MARK 34)** codebase against [`../docs/PROJECT_RULES.md`](../docs/PROJECT_RULES.md) and [`../docs/ACCEPTANCE_CRITERIA.md`](../docs/ACCEPTANCE_CRITERIA.md).

## Mandatory Audit Checklist
1. **Zero AI API (All Providers):**
   - Scan source, Gradle, assets, strings, manifests, and merged dependencies for **Gemini, Google AI (`generativeai`), OpenAI, Anthropic Claude, Groq, OpenRouter, Hugging Face Inference API, Replicate, Mistral, Together, Fireworks, Cohere, Firebase AI Logic**, and any generic remote inference/embedding/vision/LLM endpoint.
   - Note: absence of a raw API key does **not** prove offline compliance (e.g., proxy/keyless SDK calls or Firebase AI Logic).
2. **Secrets & Credentials:**
   - Scan source, Gradle, `local.properties`, assets, and APK/AAB strings for API keys, tokens, client secrets, service accounts, or signing passwords. Report **path + type only** — NEVER print secret values.
3. **Network, Backend & Tracking Boundaries:**
   - Check merged `AndroidManifest.xml` for `INTERNET`, `ACCESS_NETWORK_STATE`, `FOREGROUND_SERVICE`, exported components, and `<queries>`.
   - Check for HTTP clients (`okhttp`, `retrofit`, `ktor`, `volley`, `HttpURLConnection`, `URL.openConnection`), `WebView`, Firebase (Auth, Firestore, Storage, Analytics, Crashlytics, Remote Config), ads, telemetry, or remote crash uploaders.
   - Confirm core gallery and every approved local tool function fully in **airplane mode**.
   - If any future non-AI model-pack download exists: verify explicit user trigger, exact pinned URL, file size disclosure, SHA-256 verification before load, interrupted-download cleanup, licence notice, and offline execution afterward.
4. **Android 13–16 Media Permissions & Stale Access:**
   - Verify least-privilege permissions (`READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO`, `READ_MEDIA_VISUAL_USER_SELECTED`, legacy `READ_EXTERNAL_STORAGE` only if `minSdk` ≤ 32).
   - Flag any `MANAGE_EXTERNAL_STORAGE`, `MANAGE_MEDIA`, or unapproved `ACCESS_MEDIA_LOCATION`.
   - Verify full vs selected/partial vs denied vs revoked handling, **Android 16 app-owned media deselection**, resume re-query, and stale cache/thumbnail purging.
   - Verify `MediaStore.Images` / `Video` queries use explicit projections, parameterized `selectionArgs` (zero SQL string concatenation), and closed `Cursor`s.
5. **Sensitive Logging & Metadata / EXIF GPS Privacy:**
   - Search logs (`Log.*`, `println`, Timber, exception messages) for filenames, URIs, paths, search queries, EXIF/GPS coordinates, hashes, or media metadata.
   - Verify viewer details and photo editor exports do **not** silently expose or copy unredacted EXIF GPS tags (explicit allowlist on export).
   - Verify search history is **not** persisted by default.
6. **Cloud Backup & Device-to-Device (D2D) Transfer Exclusion:**
   - Inspect `android:allowBackup`, `android:fullBackupContent`, and `android:dataExtractionRules` (Android 12+).
   - Confirm app-private files (`HiddenMarkersStore`, `SmartDeleteSessionStore`, `FavouritesStore`, caches, and any gated `VaultStorageManager` ciphertext/keysets) are excluded from **both** `<cloud-backup>` and `<device-transfer>`. Flag relying on `allowBackup="false"` alone.
7. **Hidden Album vs Private Vault Boundary:**
   - **Hidden Album (`CAND-006`):** confirm it is disclosed honestly as **visibility-only** (never called encrypted/secure/PIN/vault), does **not** use `.nomedia`, `IS_PENDING`, or `IS_TRASHED`, excludes hidden items from every normal surface, and preserves originals.
   - **Private Vault (`CAND-007`, if present):** verify authenticated streaming encryption of bytes **and** metadata/thumbnails, non-exportable Android Keystore keys, API 28/29 vs 30+ `BiometricPrompt` matrix, fail-closed key invalidation (never silently regenerating a key), `FLAG_SECURE`, zero plaintext temp/cache leaks, and uninstall data-loss warnings.
8. **File Operations, Trash & Smart Delete Safety:**
   - **File ops (`CAND-009`):** no `file://` URIs, no raw paths from `RELATIVE_PATH`, Sharesheet uses `content://` + temporary read grant, `IS_PENDING=1` staging on writes, no silent Move → copy+delete fallback, no silent overwrites.
   - **Trash (`CAND-008`):** API 30+ `createTrashRequest` / `MATCH_ONLY` query / Restore / actual `DATE_EXPIRES` read (no hard-coded 30-day promise) / separate `createDeleteRequest`. Pre-API-30 fallback (if present): full copy + checksum verification before any original delete; preserve original on failure; no auto-purge.
   - **Smart Delete (`CAND-023`):** confirm swipes NEVER call trash/delete/move/rename; distinct in-app confirmation precedes `createTrashRequest`; permanent delete is never called; hidden/vault/trashed/inaccessible items are excluded; identity is revalidated before commit.
9. **Local Dependencies & Native Code:**
   - Flag any Rust/NDK/C++/JNI/unapproved `.so`, unapproved DB (`Room`/`SQLite`/`AppSearch`), `OpenCV`, heavy blur library, or unapproved ML model.

## Output Format
Return a findings table: **`Severity (CRITICAL/HIGH/MEDIUM/LOW/INFO) | Category | File & Line | Evidence | Required Action`**, followed by an overall **`PASS` / `FAIL` / `BLOCKED` / `NOT RUN`** status per section above. **Do NOT mark `PASS` without direct evidence.** Do not fix findings in this turn.
