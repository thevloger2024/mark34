# MARK 34 — Project Safety Rules

**Project:** Leaf Gallery — MARK 34  
**Repository:** `thevloger2024/mark34`  
**Canonical plan:** `docs/MASTER_PLAN.md`  
**Canonical change register:** `docs/CHANGELOG.md`

## 1. Project identity and no-regression
- Read `MARK-UNIVERSAL-CHANGE-CONTROL.md`, `AGENTS.md`, `docs/PROJECT_RULES.md` and `docs/MASTER_PLAN.md` before any edit.
- Keep MARK 34 separate from every other MARK repository and deployment.
- Preserve Leaf Gallery's confirmed product identity and its local, privacy-first design.
- Do not treat a researched/pending feature as owner-approved implementation scope.

## 2. Privacy and network boundaries
- No AI API of any provider, remote inference, backend, account/login, cloud backup, automatic upload, analytics, ads or telemetry.
- No INTERNET permission or network client by default. Any exact online exception requires owner approval and updated product/security plan.
- Keep approved core gallery and local tools functional offline; test with network disabled.
- Do not add credentials, API keys, secrets or remote model calls to the installed app.

## 3. Android permissions and user media
- Request only least-privilege Android media permissions needed for the approved feature; handle grant, partial access, denial, revocation and lifecycle changes.
- Preserve user originals. No hidden background media access, silent delete/move/rename, destructive operation or broad storage access.
- Use MediaStore/SAF and system consent as required. Explain any feature limitation honestly.
- Vault, hidden album, trash, duplicate search and file operations have separate documented security and acceptance gates. Never claim visibility filtering is encryption.

## 4. Architecture, dependencies and data
- Preserve native Kotlin/Jetpack Compose direction and existing module boundaries.
- No new ML model, native/Rust/NDK layer, database, crypto library, networking dependency, provider or background worker without an approved plan and measured device/size/privacy review.
- No destructive migration or media operation without backup/recovery plan, provider/OS consent and explicit owner approval.
- Never log filenames, media URIs, paths, search terms, thumbnails, private media or device identifiers.

## 5. Test and release gates
- Run clean Gradle build, lint, unit/UI tests and affected acceptance checks.
- Verify airplane-mode/offline behavior, permission revocation, partial media access, large files, low storage, process death, provider errors and supported Android API/device behavior where applicable.
- A failed required test blocks merge/release; unavailable checks are NOT RUN.
- Do not publish APK/AAB or change signing/release identity until owner approval and all required release gates pass.

## 6. Documentation and PR batching
- `docs/CHANGELOG.md` is the single canonical append-only audit register.
- Follow `MARK-UNIVERSAL-CHANGE-CONTROL.md` for every idea, plan, code, UI, permission, test, configuration, release or deployment batch.
- Group related code, plan, tests and the complete log entry into one PR; reuse an open matching PR. Do not PR every file/tiny fix.
- A GitHub PR belongs to one repo; coordinated updates across MARK repos require one consolidated PR per affected repository.
- Keep all older changelog entries. Never rewrite history.
