# MARK 34 — Project Rules

## A. Project isolation
1. MARK 34 is Leaf Gallery; keep all files, code, plans and workflows separate from all other MARK projects.
2. Do not modify any other MARK repository, website, service, workflow or deployment.
3. Verify owner, repository and branch before every write.
4. Preserve user data and unrelated files.

## B. Preserve workflows and documentation
1. Inspect relevant files/docs before editing.
2. Make the smallest change; do not replace unrelated workflows.
3. Update the correct source-of-truth document, not duplicate docs.
4. Record changed paths, rationale, actor, tests and commit SHA.
5. Never report planned work as completed.

## C. Absolute AI API prohibition
1. The installed app must not call any AI API from any provider.
2. Prohibited examples include Gemini, OpenAI, Anthropic Claude, Groq, OpenRouter, Hugging Face Inference API and all other hosted/remote AI inference or AI service endpoints.
3. No AI API keys, tokens, secrets or credentials in source, build configuration, assets or APK.
4. No remote prompts, image/video uploads, embedding calls, cloud vision, semantic AI search or generative AI endpoints.
5. Firebase AI Logic is prohibited because it makes remote model calls even when a raw API key is not embedded.
6. AI Studio may assist development/code generation; the installed app must not call the model used by AI Studio.
7. Local algorithms and on-device ML are allowed only for approved features; large models require explicit size/performance approval.

## D. No cloud/backend by default
1. No login or signup.
2. No cloud backup or automatic media upload.
3. No server, backend, Firebase Auth, Firestore or Cloud Storage.
4. No analytics, ads, telemetry, remote config or crash-upload SDKs.
5. Leaf Gallery must support both online and offline operating conditions as requested. Core gallery and approved local tools must work offline.
6. No INTERNET permission/network client is added until a specific non-AI online feature or model-delivery flow is documented and approved. Dual-mode support does not authorize unspecified network services.

## E. Built-in/offline feature policy
1. Every approved feature must be part of Leaf Gallery; the core gallery and every approved local tool must function offline.
2. Online-only functions, if any, must be explicitly named, non-AI, user-approved and limited to the documented purpose. They must not transmit user media/metadata or add cloud backup, account, tracking or analytics.
3. Android OS capabilities such as MediaStore, ContentResolver, system biometric UI and system sharesheet may be used where approved.
4. No mandatory third-party companion app, paid service or remote AI endpoint.
5. Review each dependency's licence, binary footprint, transitive dependencies and network behaviour.
6. Do not bundle or download a large ML model without explicit model/size/storage approval.
7. If Private Vault is approved, hiding alone is not security: use encrypted app-private storage and Android Keystore-protected keys with system authentication. Protect metadata/thumbnails/cache, define recovery and uninstall data-loss warnings, and never silently delete the original.
8. Recently Deleted must distinguish trash/restore from permanent deletion. Use system MediaStore trash/delete confirmation where supported; do not request MANAGE_MEDIA only to bypass prompts. Read actual DATE_EXPIRES; do not promise a universal 30-day period.
9. For an app-managed older-Android trash fallback, copy and verify the full file before any original deletion. If copy, integrity check, storage or user authorization fails, preserve the original. No automatic low-storage purge or unapproved retention expiry.

## F. Technology and size
1. Use Kotlin + Jetpack Compose for Google AI Studio Android.
2. No Rust/NDK/C/C++/JNI in the first AI Studio release.
3. Keep one Activity and one app module unless a documented need is approved.
4. Minimize dependencies, assets, fonts and native binaries.
5. Enable R8 and resource optimization in the release build using the correct AGP version's configuration.
6. Measure actual APK/AAB size; never invent a size number or target before baseline.

## G. Android permission/privacy
1. Request only needed media permissions.
2. Handle denial, selected/partial access, revocation and app resume.
3. Prefer MediaStore/ContentResolver; no broad all-files access for an ordinary gallery without approved need.
4. Audit manifest, dependencies, backup rules, local caches and network behaviour.

## H. Engineering quality
1. Build, lint, unit and relevant instrumentation tests must be run before claiming success.
2. Test supported Android versions and devices.
3. Report PASS / FAIL / BLOCKED / NOT RUN with evidence.
4. Do not mark release-ready until exact APK is installed and tested.

## I. Phase gates
Phase 1 = requirements only; Phase 2 = UX; Phase 3 = architecture; Phase 4 = implementation. Do not skip gates. AI Studio prompts must state permitted scope, prohibited integrations, testing and reporting requirements.


## J. Liquid Glass UI direction
1. Use the user-approved Liquid Glass-inspired visual language: translucent layered surfaces, restrained blur, fine highlights/borders, subtle depth and smooth restrained motion.
2. Preserve text/icon contrast, font scaling, touch usability and accessible state indication.
3. Blur must be adaptive and performance-aware, with a translucent gradient/tint fallback on unsupported, disabled or low-performance devices.
4. Do not add heavy UI/blur dependencies without size, licence and performance review.
5. Detailed tokens and screens are approved in Phase 2; no UI runtime performance may be claimed before device testing.


## K. Timeline, albums and favourites safety
1. Gallery results, album thumbnails and counts must reflect only currently accessible media; never imply full-library visibility under selected/partial access.
2. Keep MediaStore date units explicit: DATE_TAKEN is milliseconds; DATE_ADDED and DATE_MODIFIED are seconds. Do not label modified time as capture time.
3. Folder identity must not be based only on a display name. Include storage-volume identity and relative folder path where supported; do not build filesystem paths from RELATIVE_PATH.
4. Under scoped storage, query shared images/videos from their appropriate MediaStore collections; do not assume MediaStore.Files exposes other apps' full library.
5. Favourites are app-local metadata only and must never alter, relocate or upload the original media. Reconcile stale/moved/inaccessible items safely.
6. Keep sorting deterministic when values tie; query and thumbnail work must not block the UI. No new database/dependency until architecture review.
7. CAND-001, CAND-002 and CAND-003 remain Pending until the user approves exact behaviour and acceptance criteria.

## L. Offline local search privacy
1. CAND-004 is metadata-only unless the user separately approves another search modality; search must work offline.
2. Query only media currently accessible through the active MediaStore permission state. Never let a cached index reveal media after selected/partial permission changes or revocation.
3. Use explicit projections and parameterized ContentResolver selection arguments. Never concatenate user-entered search text into SQL.
4. Run search off the main thread, cancel stale queries, paginate results and avoid decoding full-resolution media for metadata matching.
5. Never log or transmit search text, filenames, folder paths or media metadata. Do not persist search history by default.
6. Do not add AppSearch, Room, SQLite or another index/database without measured need and an approved Phase 3 architecture decision. If AppSearch is evaluated for private gallery metadata, review storage/visibility and prefer app-specific LocalStorage.
7. OCR, object/person/face/semantic search, GPS search and audio transcription are outside CAND-004 and require separate permission/model/privacy/size review. No AI API from any provider is ever permitted.
8. CAND-004 remains Pending until exact fields, matching behaviour, filters, history policy and acceptance criteria are approved.

## M. Duplicate detection safety
1. Exact byte-level matches and perceptual/visual similarity must be separate result types and confidence labels. A perceptual hash match is not proof that files are duplicates.
2. CAND-005 scans only currently accessible media and works offline. Any scan cache/signature is sensitive local metadata and requires app-private storage, clearability and an approved Phase 3 lifecycle.
3. Prefer platform streaming SHA-256 after cheap same-size grouping; never load an entire large media file into memory for hashing.
4. pHash/dHash thresholds require labelled target-device fixtures and measured precision/recall; do not invent a universal threshold.
5. Video frame similarity is a later optional experiment unless performance and codec support are measured; exact video-file hashing is a separate safe baseline.
6. Scans should be user-initiated and cancellable; no continuous background full-library hashing without explicit approval.
7. Duplicate review must never auto-delete, move, overwrite or choose a "best" original automatically. Any later delete follows approved CAND-008/CAND-009 confirmation and restore rules.
8. Do not surface inaccessible, hidden, vault or Recently Deleted media by default. No hash, filename, URI, thumbnail or scan result may be logged or sent to any network.
9. Do not add OpenCV, a hash library, AppSearch, Room/database, native code or ML model without measured need and explicit architecture/size/privacy approval.
10. CAND-005 remains Pending until exact-vs-similar scope, video handling, cache, scan UX and false-positive tolerance are approved.

## N. Hidden Album visibility and privacy
1. CAND-006 is an app-local visibility filter only. Never describe it as encryption, a secure vault, PIN protection or biometric protection.
2. Hidden originals stay in shared storage unchanged. Other gallery apps, file managers, USB/MTP access and apps with media permission may still see them.
3. Hide/unhide must not move, copy, rename, modify, trash or delete original media or alter EXIF/MediaStore flags.
4. Do not use `.nomedia` as a per-item toggle; it affects the containing directory and subdirectories for the Android media scanner. Do not misuse IS_PENDING or IS_TRASHED for hiding.
5. If approved, filter hidden items out of every ordinary app surface, including timeline, albums/counts, search, favourites, duplicate review, memories, categories and widgets. Show content only in the dedicated Hidden Album flow inside the app.
6. Use minimal app-private local state, with explicit exclusion from cloud backup. No backup/sync service or database/library is approved in Phase 1. Document that uninstall may remove hidden markers while shared originals remain.
7. Validate media identity and current permissions before applying a marker. A stale ID/URI must never hide an unrelated item; inaccessible content and cached thumbnails must not be exposed.
8. A failed hide/unhide metadata write must not be reported as success and must leave source media untouched.
9. CAND-006 remains Pending. Any optional PIN/biometric lock is a separate security decision; real encrypted storage belongs to CAND-007.

## O. Private Vault security and recovery
Follow [Private Vault security research](research/PRIVATE_VAULT_SECURITY.md) and keep CAND-007 Pending until explicit user sign-off.
1. CAND-007 is separate from CAND-006 Hidden Album. A visibility marker or hidden folder is not a secure vault.
2. If approved, encrypt media bytes and all sensitive metadata, manifests, thumbnails and previews with authenticated encryption. Do not rely on Android filesystem encryption alone.
3. Use Android Keystore-protected non-exportable keys and system BiometricPrompt/device-credential authentication. Never store PINs, patterns, passwords or biometric templates; never hard-code keys.
4. Test API 28/29 and API 30+ authenticator combinations. Do not assume StrongBox/hardware-backed Keystore exists on every device; inspect actual security level and do not silently downgrade the security claim.
5. Key invalidation, biometric enrollment, secure-lock-screen changes, app uninstall/data clear and device migration must fail closed. Never create a new key and show an empty vault while old ciphertext remains.
6. Use authenticated streaming for large files; never load entire videos into RAM or invent a custom chunk/nonce format without security review. No plaintext cache/temp/thumbnail/log/notification leaks.
7. Vault files, metadata, keysets and temporary exports must be excluded from both cloud backup and device-to-device transfer unless a separately approved, user-held encrypted recovery export is selected. allowBackup=false alone is not sufficient evidence on every OEM.
8. Preserve original shared media by default. Any future source removal requires explicit confirmation after authenticated integrity/read-back verification and approved system deletion flow; never claim forensic secure overwrite.
9. Never promise recovery if the Keystore key or user-held export passphrase is lost. No account/server reset, cloud backup or remote recovery.
10. No crypto/biometric/database/streaming dependency, manifest change, permission, key format, model or app source code is approved before Phase 1 sign-off and Phase 3 architecture review.
11. CAND-007 remains Pending until threat model, minSdk, authenticator matrix, hardware fallback, key lifecycle, backup/D2D policy, recovery export, original handling and acceptance tests are approved.

## P. File-operation safety (CAND-009)
1. CAND-009 is research-only and remains Pending until exact action/media/destination scope and acceptance criteria are approved.
2. Operate only on currently accessible media or user-granted SAF URIs. Revalidate permission, provider identity and item state immediately before mutation; never trust stale rows or cached URI alone.
3. Use MediaStore for shared gallery photos/videos and SAF for user-selected/provider-managed documents. Never build raw filesystem paths from RELATIVE_PATH or request broad all-files access for ordinary gallery actions.
4. For media not owned by Leaf Gallery, use the required Android user-consent path. Check API level and ownership; do not assume read permission authorizes write/delete.
5. Copy must preserve the source, stream with bounded memory, prevent silent overwrite and never publish a partial destination. A failed copy may clean up only its own incomplete destination when safe.
6. Move and rename must use supported MediaStore/SAF operations. Check provider capability flags; never turn an unsupported Move into silent copy+delete. Any proposed fallback needs separate user approval, integrity verification and source-deletion consent.
7. Share only after explicit user action via Sharesheet with content:// URI and temporary read grant. Never use file://, raw paths, broad URI grants or automatic uploads. Hidden Album/Private Vault stay excluded from ordinary sharing unless separately approved.
8. Delete must clearly separate CAND-008 trash/restore from permanent deletion. Use OS/provider consent, honor cancellation, re-query before reporting success and never auto-empty trash.
9. Batch operations must report per-item outcomes. Handle stale permission, collisions, low storage, cancellation, process death, volume removal and provider failure without data loss.
10. Do not add MANAGE_MEDIA, MANAGE_EXTERNAL_STORAGE, new manifest provider/permission, dependency, database or app code solely for CAND-009 during Phase 1. No feature is approved by this research.

See [File Operations research](research/FILE_OPERATIONS.md). CAND-009 remains Pending; implementation requires Phase 1 scope approval and Phase 3 architecture review.


## Q. Smart Delete swipe triage (CAND-023; Pending)

1. Follow [Smart Delete research](research/SMART_DELETE.md). CAND-023 is research-only and must remain Pending until exact scope, acceptance criteria and phase approvals are complete.
2. Smart Delete is a user-initiated page. Query only photos currently accessible through the active MediaStore permission state; re-check permissions and media identity after resume and immediately before a final action. Never imply that selected/partial access is the whole library.
3. Right swipe means Keep/Skip and leaves original bytes and metadata untouched. Left swipe means Mark for review only. A swipe must never call a trash/delete API or mutate the original.
4. Provide Undo and visible Keep / Mark for review controls as alternatives to gestures. Review all queued items, allow inspection/unmarking, then require a distinct in-app confirmation.
5. For Android 11 / API 30+, use the MediaStore system trash request only after in-app review and let Android show its confirmation. Handle approval, cancellation, denial and partial/provider failures accurately. Integrate with CAND-008 Recently Deleted; never call permanent delete from Smart Delete.
6. Before API 30, do not silently delete or invent a trash fallback. Disable the removal commit action until the separately researched and approved CAND-008 fallback is implemented and verified.
7. Exclude inaccessible, hidden, vault and already-trashed media by default. No AI scoring, network client, INTERNET permission, upload, login, analytics, ads, telemetry, broad storage permission, database or dependency is approved by CAND-023 research.
8. Session persistence, filters/order, video inclusion, queue batching and older-Android support require explicit decisions and Phase 3 lifecycle/architecture review. Every approved flow must work offline and handle process death, revocation, stale URIs and provider errors without data loss.

## Universal change-control adoption — 2026-12-19

All MARK 34 contributors must follow root `MARK-UNIVERSAL-CHANGE-CONTROL.md`. The existing `docs/CHANGELOG.md` remains the single active append-only audit register for every requirement, plan, backlog, decision, source/UI, permission, test, configuration, release and deployment change. Each batch records requester/actor/IST time, reason, before/after behavior, affected page/feature, exact files, PASS/FAIL/NOT RUN checks, branch/commit/PR, deployment status, approvals, rollback and remaining risks. Related files, plan updates, tests and the log entry are grouped in one coherent PR; reuse a matching open PR. A PR cannot span separate repositories. Project-specific privacy, no-AI-API, offline, permission and release rules remain stricter and binding.
