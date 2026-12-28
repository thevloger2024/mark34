# 01 — READ-ONLY PROJECT AUDIT

Inspect the **Leaf Gallery (MARK 34)** workspace and compare it against the authoritative blueprint before making any edit.

> **STRICTLY READ ONLY.** Do NOT create, edit, delete, move, or reformat any file. Do NOT modify Gradle, manifest, package identity, signing, backup rules, workflows, or documentation.

## Required Reference Alignment
Check against:
- [`../docs/FILE_TREE.md`](../docs/FILE_TREE.md) — planned repository & Kotlin source map (`com.leafgallery.app`)
- [`../docs/AI_STUDIO_BLUEPRINT.md`](../docs/AI_STUDIO_BLUEPRINT.md) — architecture & feature matrix
- [`../docs/decisions/UI_DESIGN_SYSTEM.md`](../docs/decisions/UI_DESIGN_SYSTEM.md) — Sticky Liquid Glass UI rules
- [`../docs/decisions/TECH_STACK.md`](../docs/decisions/TECH_STACK.md) — approved stack & prohibited items
- [`../docs/ACCEPTANCE_CRITERIA.md`](../docs/ACCEPTANCE_CRITERIA.md) — verification matrix (`FR-001`–`010`, `UI-001`, `SD-01`–`14`)

## Explicit Checks — Report Every Area
1. **Complete file tree:** compare actual tree against [`../docs/FILE_TREE.md`](../docs/FILE_TREE.md); flag unexpected modules, extra Activities, stray assets, demo media, or native (`cpp/`, `jni/`, `rs/`, `.so`) folders.
2. **Toolchain versions:** Kotlin, Jetpack Compose BOM/compiler, AGP, Gradle wrapper, `minSdk`, `targetSdk`, `compileSdk` (keep all three clearly separated; note Google Play API 36+ submission policy checked 2026-12-26).
3. **Manifest & permissions audit:** every `<uses-permission>`, exported component, `<provider>`, `allowBackup`, `fullBackupContent`, `dataExtractionRules` (cloud **and** D2D transfer exclusion), `FLAG_SECURE` usage, and presence of `INTERNET`, `MANAGE_EXTERNAL_STORAGE`, `MANAGE_MEDIA`, or `ACCESS_MEDIA_LOCATION`.
4. **Dependencies & native binaries:** full direct + transitive dependency summary, `.so` files, bundled fonts, large drawables, and any ML/model assets (`.tflite`, `.litert`, `.onnx`, `.bin`, etc.).
5. **All-provider AI API audit (MANDATORY):** explicitly verify **ZERO** clients, SDKs, URLs, or call paths to **Gemini, OpenAI, Anthropic Claude, Groq, OpenRouter, Hugging Face Inference API, Firebase AI Logic**, or any other hosted/remote AI inference, embedding, cloud vision, or generative endpoint.
6. **Backend / tracking audit:** Firebase (Auth, Firestore, Storage, Analytics, Crashlytics, Remote Config), HTTP clients (`okhttp`, `retrofit`, `ktor`, `HttpURLConnection`), `WebView`, ads, analytics, telemetry, login/OAuth, cloud backup, or auto-upload paths.
7. **Secrets scan:** report file path and secret **type** only for any API key, token, keystore, password, or credential (**never** print secret values).
8. **Android 13–16 media & privacy readiness:** check handling of `READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO`, `READ_MEDIA_VISUAL_USER_SELECTED`, Android 16 app-owned deselection, resume re-query, `RELATIVE_PATH` misuse, `.nomedia` misuse, `file://` URIs, SQL concatenation, EXIF GPS exposure, and Hidden vs Private Vault boundary confusion.
9. **Sticky Liquid Glass UI readiness:** confirm adaptive blur is bounded to chrome only (no `Modifier.blur`/blur effect applied per-tile inside scrolling `LazyVerticalGrid`), blur-free tint/gradient fallback exists, and contrast/48dp touch targets/reduced-motion are respected.
10. **Build variants, tests & artifact size:** list available Gradle variants, test tasks, and actual APK/AAB size if an artifact exists (mark `NOT RUN` if no build exists).
11. **Phase-gate / unapproved-scope check:** flag any code implementing pending `CAND-001`–`CAND-023` or `SD-OD-01`–`11` items without recorded approval in `docs/`.

## Output Format
- Table of **Area | Status (`PASS` / `FAIL` / `BLOCKED` / `NOT RUN`) | Evidence (file/line) | Gap vs Blueprint**.
- Do **not** fix anything in this turn.
- End with the **safest next step** (typically returning to Phase 1 owner approval or running [`04_LOCAL_PRIVACY_AUDIT.md`](04_LOCAL_PRIVACY_AUDIT.md) / [`05_TESTING_AND_RELEASE_AUDIT.md`](05_TESTING_AND_RELEASE_AUDIT.md)).
