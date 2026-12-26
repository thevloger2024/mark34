# 00 — MASTER CONTEXT: MARK 34 / LEAF GALLERY

Build **Leaf Gallery**, an independent native Android gallery application and **MARK 34** project.

## Identity and stack
- Official name: Leaf Gallery.
- Project ID: MARK 34.
- Environment: Google AI Studio Build mode, Android selected.
- Stack: Kotlin + Jetpack Compose.
- Expected project: one Activity and one app module.

## Goal
A lightweight Android gallery that browses and manages photos/videos already stored on the user's phone.

## ABSOLUTE PROHIBITIONS
1. No AI API from ANY provider: Gemini, OpenAI, Anthropic Claude, Groq, OpenRouter, Hugging Face Inference API or any hosted/remote AI inference endpoint.
2. No remote AI processing, remote prompts, cloud image/video understanding, embeddings, semantic AI search or AI-generation endpoint.
3. No API keys, tokens, credentials or secrets in source, build files, assets or APK.
4. No Gemini API, OpenAI API, Claude API, Firebase AI Logic or other AI service integration.
5. No login, sign-up, cloud backup or automatic media uploads.
6. No backend, Firebase, analytics, ads, telemetry, remote config or crash-upload SDKs.
7. Leaf Gallery must support both online and offline operating conditions. Core gallery and all approved local features must work offline.
8. Do not add INTERNET permission or runtime network requests until a specific non-AI online feature or user-initiated model-pack delivery is documented and approved. Dual-mode support does not authorize AI APIs, remote AI, media uploads, cloud backup or unspecified online services.
9. All approved tools must be built into Leaf Gallery; no required external editor, account, subscription or AI API.
10. User requested built-in image enhancement and background removal, preferably offline. Exact behaviour and model choice are pending.
11. On-device ML requires licence, package size, RAM/CPU/GPU, battery, device compatibility and offline verification before selection.
12. Keep size minimal: few dependencies, assets, fonts and native binaries.
13. User-approved visual direction is a Liquid Glass-inspired native Android UI: translucent layered surfaces, subtle blur, accessible contrast and a performant tint/gradient fallback.
14. Private Vault (CAND-007) is a research candidate only. Follow docs/research/PRIVATE_VAULT_SECURITY.md. Do not implement until authenticated encryption of media AND metadata/thumbnails, Android Keystore key policy, system BiometricPrompt/device-credential API matrix, hardware security level, key invalidation handling, large-file streaming, cloud-backup/device-transfer exclusion, uninstall warning, recovery export and original-source policy are approved. Preserve originals by default; never silently generate a replacement key for an invalidated vault.
15. Recently Deleted / Restore / Permanent Delete Protection is a research candidate only. Use MediaStore user-confirmed trash/delete operations where supported; never treat one tap as authorization for permanent deletion. Read actual trash expiry and do not promise exactly 30 days.
16. On Android versions without system trash, any app-managed fallback must copy and verify the entire original before asking to delete it; on any failure preserve the original. Do not automatically purge the bin or request broad storage permissions.
17. No Rust, C, C++, JNI or NDK in the AI Studio first-release project.

## AI Studio distinction
AI Studio may use its own model to generate code during development. This does not authorize the finished app to call any AI API or send personal media to any AI provider.

## Android implementation
- Kotlin + Jetpack Compose.
- Use MediaStore/ContentResolver for local media where appropriate. Query the Images and Video collections for shared media; under scoped storage, do not assume MediaStore.Files exposes other apps' complete media library.
- For timeline grouping, keep MediaStore time units explicit: DATE_TAKEN is milliseconds; DATE_ADDED and DATE_MODIFIED are seconds. Prefer valid capture time; keep added/modified meanings distinct.
- Use RELATIVE_PATH only for organisational folder display/grouping, never to build a raw filesystem path. Pair folder identity with storage volume; never rely on display name alone.
- Under Android 14+ selected/partial media access, show only currently accessible media and calculate album counts from that visible set.
- Favourites, if later approved, are app-local markers only: never mutate, move, upload or sync the original media. Do not add a database/dependency before architecture approval.
- Handle OS-version-specific permission, including selected/partial access on Android 14+.
- Re-check permission on app resume.
- Ask only permissions needed by approved features.
- Do not request broad all-files access for a normal gallery.
- Prefer OS/platform capabilities over third-party dependencies.
- UI implementation must follow docs/decisions/UI_DESIGN_SYSTEM.md, including blur fallback and accessibility requirements.
- Any approved vault must follow docs/research/PRIVATE_VAULT_SECURITY.md; never treat a hidden folder as encryption.
- Timeline/albums/favourites/sorting are discovery candidates only; follow docs/research/ALBUMS_TIMELINE_SORTING.md and do not implement before the user approves their exact scope.
- Offline metadata search (CAND-004) is a discovery candidate only; follow docs/research/LOCAL_SEARCH.md. Search only currently accessible MediaStore metadata, use parameterized selectionArgs, never log/upload query text or filenames, do not persist history by default, and do not add AppSearch/Room/a database without architecture approval. OCR, face/person, object, semantic, GPS and transcript search are out of scope unless separately approved.
- Duplicate/similar media detection (CAND-005) is a research candidate only; follow docs/research/DUPLICATE_DETECTION.md. Separate exact streaming SHA-256 file matches from pHash/dHash visual-similarity suggestions; user-initiated/cancellable scans only; no auto-delete/move/overwrite; never expose inaccessible/private/vault/trashed media; no hash/log/network lookup, OpenCV, database, native or ML dependency without approval.
- Hidden Album (CAND-006) is a research candidate only; follow docs/research/HIDDEN_ALBUM.md. It is visibility-only: originals stay unchanged in shared storage and may be visible to other apps. Never call it secure/encrypted or PIN/biometric protected. Do not use .nomedia, IS_PENDING or IS_TRASHED as hide flags. Exclude hidden items from all normal app surfaces; preserve an app-private no-cloud-backup marker, validate item identity/current access and never let stale IDs hide another file. Private Vault is separate CAND-007.

## Scope/workflow
- Implement only features the user explicitly approved and MARK 34 docs record.
- Do not start implementation during Phase 1.
- Inspect code/docs before changing anything.
- Preserve user data, package identity, signing and unrelated workflows.
- After every task report paths changed, dependencies, permissions, network/API audit, tests and limitations.
- Never claim checks passed unless actually run.

Acknowledge these constraints and wait for an approved task. Do not build the app yet.

## File-operation constraints — CAND-009 (research only)
- Follow docs/research/FILE_OPERATIONS.md. CAND-009 is Pending; do not implement until user approval and Phase 3 architecture review.
- Use MediaStore for currently accessible shared photos/videos; use SAF only for user-selected/provider-managed documents. Re-check access and media ownership before each mutation.
- For other-app-owned media, follow the correct Android version's system user-consent flow. Do not assume a read grant authorizes write/delete.
- Inspect SAF Document flags before copy/move/rename/delete. Never silently convert unsupported Move into copy+delete.
- Copy must preserve source, stream with bounded memory, avoid overwrite and publish no partial output; use MediaStore IS_PENDING only as new-file write staging.
- Share via system Sharesheet using content:// URIs and temporary read grants. Never use file:// URIs or raw filesystem paths; no automatic upload.
- Delete must distinguish CAND-008 trash/restore from permanent deletion and honor system/provider consent. Do not request MANAGE_MEDIA or MANAGE_EXTERNAL_STORAGE to bypass prompts.
- Exclude Hidden Album and Private Vault content from ordinary bulk actions/sharing by default. No new permissions, provider, dependency, database, manifest change or Android code is approved during Phase 1.


## Smart Delete constraints — CAND-023 (research only)

- Read docs/research/SMART_DELETE.md, docs/research/RECENTLY_DELETED_AND_TRASH.md and docs/SMART_DELETE_OWNER_DECISIONS.md before proposing UX or implementation. Treat SD-OD-01 through SD-OD-11 as non-binding proposals until the owner explicitly approves them. CAND-023 remains Pending; do not implement during Phase 1.
- The user deliberately opens Smart Delete; show one currently accessible photo at a time. Right swipe = Keep/Skip. Left swipe = Mark for review only. Provide visible buttons and Undo.
- Swiping never trashes/deletes/moves/renames or mutates the original. Use a local decision queue; final review must allow each photo to be inspected and unmarked.
- Only after a distinct in-app confirmation may an API-30+ MediaStore.createTrashRequest flow request Android system consent. Handle the activity result, cancellation, denial and provider outcomes; never call permanent-delete from Smart Delete. A swipe is never consent.
- Re-query current MediaStore access on resume and before commit; Android 14+ selected/partial access and URI grants can change or expire. Validate each queued media identity; skip stale/inaccessible items rather than targeting a replacement.
- Connect successful trash with CAND-008 Recently Deleted and actual DATE_EXPIRES when available. Before API 30, disable removal until a separately approved and verified CAND-008 fallback exists.
- Photos-only is the starting proposal. Month/screenshot filters and session resume are inspirations to evaluate, not approved defaults. Do not add Pixder's up-swipe favourite behaviour unless the owner explicitly asks.
- Exclude inaccessible, hidden, vault and already-trashed items by default. Keep all triage local/offline; no AI scoring, upload, API, backend, analytics, ads, telemetry, INTERNET permission, broad storage permission, database or dependency is approved.
- Preserve project phase gates, privacy rules, existing app workflows and all other MARK repositories.
