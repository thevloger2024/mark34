# MARK 34 — Private Vault Security Research

**Project:** Leaf Gallery / MARK 34  
**Candidate:** CAND-007  
**Research checked:** 2026-12-17  
**Status:** Expanded technical discovery only. CAND-007 remains Pending. No implementation, permission, dependency, UI, key format, recovery policy or first-release approval is implied.  
**Hard constraints:** local/offline only; no login, cloud backup, upload, telemetry, API key or AI API from any provider.

## 1. Hidden Album and Private Vault are different features

- **CAND-006 Hidden Album:** an app-local visibility marker. The original remains in shared media storage; other gallery apps and file managers may still see it. No encryption is implied.
- **CAND-007 Private Vault:** copies selected media into Leaf Gallery's private internal storage and encrypts the content, its metadata and any persisted thumbnails/previews. The encryption key is protected by Android Keystore, and key use is gated by system authentication.

Never advertise CAND-006 as a vault. Never advertise CAND-007 as absolutely unbreakable or guaranteed recoverable. See [Hidden Album research](HIDDEN_ALBUM.md) for the visibility-only feature.

## 2. Threat model and honest guarantees

### Proposed protection goals

The vault should protect stored media at rest from:
- Other ordinary apps and file managers that do not have Leaf Gallery's app UID.
- Accidental exposure through the normal shared MediaStore gallery.
- Straightforward extraction of app-private encrypted files without the required Keystore key/authentication.
- Casual viewing after the Leaf Gallery vault session has been locked.

### Limits that must be disclosed

No Android application can guarantee protection against every threat. The vault cannot promise safety if:
- The device OS, kernel, application process or device is compromised/rooted while the vault is unlocked.
- An attacker can use the unlocked device and authenticate using a credential they know or control.
- Plaintext is already being viewed, copied by a user, photographed by another camera, or captured by a privileged attack.
- The user loses the Keystore key and has no valid recovery export.
- The app is uninstalled or its private data is cleared without an independently stored recovery export.

The security promise must be bounded to a tested device/Android support matrix and a documented threat model. Do not claim "military grade", "100% safe" or forensic-proof deletion.

## 3. Proposed local storage architecture

1. Import a media item through the existing permission-approved content URI or a user-selected Storage Access Framework URI.
2. Copy bytes into a temporary encrypted staging file under app-private internal storage. Do not place vault content in shared/external storage.
3. Encrypt the media bytes using authenticated encryption. Encrypt filenames, media details, dates, source URI/path, album labels, thumbnails, previews and the vault index/manifest too; plaintext metadata can reveal private information even when media bytes are encrypted.
4. Commit the encrypted file and its encrypted metadata only after the write and integrity validation have completed.
5. On unlock, decrypt only what is needed for display/playback. Do not write plaintext media or thumbnails to ordinary cache, external storage, logs, notifications, clipboard, shared MediaStore or unprotected temp files.
6. On process death, app background timeout or device lock, clear visible previews, release decrypted buffers as far as practical and require authentication according to the approved policy.

### App-private storage

Android app-specific internal storage is sandboxed from other apps and is encrypted by Android on Android 10/API 29 and newer. It is an appropriate storage location, but app-specific files are deleted on uninstall. The vault must add app-layer encryption; do not rely on filesystem encryption alone.

Prefer a dedicated subdirectory under internal no-backup storage for encrypted vault data, with a separate non-sensitive app state only where required. Check available internal space before import. The vault must not depend on removable external storage being present.

## 4. Cryptographic design — key protection and authenticated encryption

### Candidate approach

- Use Android's platform cryptographic APIs and Android Keystore for a non-exportable key.
- Android's cryptography guidance recommends AES in CBC or GCM mode with 256-bit keys; for this vault, authenticated encryption such as AES/GCM/NoPadding is the preferred candidate.
- Generate keys with secure randomness. Use a fresh random IV/nonce for every encryption operation under the same AES-GCM key; store the IV with ciphertext. Never reuse an IV with the same key.
- Preserve GCM authentication tags and treat any tag/decryption failure as corruption or tampering. Never display partially decrypted content after authentication failure.
- Authenticate important format/version/item binding metadata as associated data (AAD), remembering that AAD is authenticated but not encrypted.
- Consider envelope encryption: a random per-item data-encryption key (DEK) encrypts the media, while a Keystore-protected key-encryption key (KEK) protects the DEK. This can support key rotation and separate file processing, but the exact format requires a reviewed design and prototype.
- Use a versioned, documented encrypted file/manifest format so future app releases can read existing vault content and perform controlled migration.

### Large videos and streaming encryption

A single encrypted-file approach must be tested with long videos and constrained memory. Do not load entire media files into RAM.

For large files and random-access playback, segmented/streaming authenticated encryption is a candidate. Google Tink's Streaming AEAD uses authenticated segments and is designed for files/streams that do not fit in memory; segment position/order is protected. Tink's Java Android artifact is currently documented as tink-android 1.24.0, with full support from API 24 (some parts are expected on API 23). This is a research candidate only.

Before choosing Tink or a platform-only implementation:
- Prototype encryption/decryption and random access for a long video on actual target hardware.
- Confirm the current Android Keystore integration and that user-authentication gating remains effective; do not silently fall back to an unprotected/cleartext keyset if Keystore fails.
- Inspect transitive dependencies, native binaries, licence, minSdk compatibility, APK/AAB size and performance.
- Avoid old/archived Tink AndroidKeysetManager examples; use current maintained guidance and verify actual Keystore behaviour.
- Do not invent a custom chunk format without a security review. A custom nonce/segment scheme can break AES-GCM security if implemented incorrectly.
- Ensure a corrupted, truncated or reordered encrypted file fails closed; no partial decrypted content should be accepted as a valid vault item.

No encryption library, Tink dependency or custom file format is approved during Phase 1.

## 5. Android Keystore, hardware level and authentication

### Keystore requirements

- Generate the vault's key in AndroidKeyStore; never hard-code a key or save raw KEK material in app preferences/files.
- Require user authentication for key use through the supported Keystore authorization options.
- Android Keystore key material is non-exportable; the actual protection level varies by device. Query KeyInfo.getSecurityLevel() where available and distinguish software, Trusted Execution Environment (TEE) and StrongBox-backed keys.
- StrongBox can provide stronger isolation on supported devices, but it is not guaranteed, is slower, more resource constrained and may reject a requested algorithm/key size. Do not require it without a specific threat-model decision; do not silently claim StrongBox when another level is in use.
- If the approved design requires hardware-backed security and the device only offers software-backed protection, explain that the vault is unavailable or the protection level is reduced; do not silently downgrade the claim.

### Biometric and device credential

Use the Android system BiometricPrompt / BiometricManager, not custom fingerprint/face capture. Do not store a user's PIN, pattern, password or biometric template. The app receives only authentication result / cryptographic operation success.

Candidate authenticators:
- Strong biometric (Class 3) such as a qualifying fingerprint/face modality.
- Device screen-lock credential (PIN, pattern or password).
- A documented combination where the Android version supports it.

Compatibility matters:
- AndroidX BiometricPrompt documents that DEVICE_CREDENTIAL alone is unsupported before API 30.
- BIOMETRIC_STRONG | DEVICE_CREDENTIAL is unsupported on API 28–29; a different system prompt/key strategy is required for those versions.
- Check BiometricManager.canAuthenticate() and the actual key's accepted authentication type before setup/unlock.
- Use version-aware Keystore authentication configuration: setUserAuthenticationParameters() on API 30+, with a carefully evaluated older-API path.
- Decide whether authentication is required for every cryptographic operation or for a short bounded window. Never choose a long unlock timeout just for convenience without a threat-model review.

### Key invalidation

- Biometric-only keys may be irreversibly invalidated when new biometrics are enrolled or all are removed, depending on key configuration.
- Disabling/reconfiguring the device secure lock screen or a forced credential reset can invalidate authentication-bound keys.
- Handle KeyPermanentlyInvalidatedException, UserNotAuthenticatedException, lockout, missing hardware, no enrollment, cancellation and Keystore/provider errors as distinct states.
- Do not respond to an invalid key by silently generating a new key and presenting an empty vault. Preserve ciphertext, explain the recovery state and guide the user to an approved recovery export if one exists.

## 6. Authentication lifecycle and session privacy

Proposed behaviours requiring approval:
- Require system authentication before showing vault contents or decrypting media.
- Lock on app background, screen lock, process restart and a user-configurable or fixed short inactivity timeout.
- Clear/cover vault screen content in the app switcher when backgrounded.
- Consider WindowManager.LayoutParams.FLAG_SECURE on vault screens to prevent content appearing in screenshots or on non-secure displays. This is defence in depth, not protection against external cameras, rooted devices or every privileged capture method.
- Do not put private filenames or thumbnails in notifications, widgets, recents previews, clipboard or ordinary share suggestions.
- Re-authenticate after process death; do not persist a boolean "unlocked" state.

## 7. Import, verification and original-media handling

Recommended safe import transaction:
1. Check available internal space and estimate the final encrypted output; fail early if storage is insufficient.
2. Keep original shared media untouched while reading from its authorized content URI.
3. Encrypt into a temporary, app-private staging file. Support cancellation, progress and clean-up of incomplete ciphertext.
4. Flush/close encryption output and validate the authentication tag/integrity by a complete authenticated read-back or the selected streaming-AEAD validation mechanism.
5. Verify the resulting item metadata/manifest is committed consistently. Only then make the encrypted vault item visible in the vault index.
6. Mark import successful only after all encrypted content and metadata have passed integrity validation.
7. Keep the original in the normal gallery by default.
8. If a future user-approved "move into vault" action removes the original, require a separate explicit confirmation after the vault copy is verified, then use the appropriate Android system media deletion consent flow. Do not claim the original is forensically wiped; flash storage and OS deletion semantics do not guarantee secure overwrite.

If any stage fails (permission revoked, low storage, file changed, I/O error, process kill, encryption/tag failure, metadata write failure), leave the original untouched. Do not publish a partial vault item. Do not delete an original simply because the encrypted file exists.

## 8. Recovery, backup and device migration

### No automatic cloud backup

- The user's project rule forbids automatic cloud backup and media uploads.
- Android Auto Backup includes most app data by default for eligible apps unless configured otherwise. Android 12+ uses data-extraction rules for apps targeting API 31+, with separate cloud-backup and device-transfer policy blocks.
- Android documentation warns that android:allowBackup="false" may disable cloud backup but not device-to-device transfer on some manufacturers. Therefore it is not sufficient as the only control.
- Place encrypted vault content/keyset/manifest/cache in a no-backup app-private location and explicitly exclude vault data from both cloud backup and device-transfer rules for the supported target SDKs and older Android compatibility rules. Test actual backup/restore and OEM transfer behaviour.
- Do not back up the Keystore-bound key or assume it can be transferred to a new device. Never restore encrypted vault ciphertext without its corresponding valid key/recovery method.

### Recovery choices

A device-bound Keystore key can become unusable after key invalidation, app uninstall/data clear, device loss or migration. A new key cannot decrypt old ciphertext. There is no safe "forgot PIN" bypass around authenticated encryption.

Recommended product direction to evaluate:
- Keep the source original by default until the user has explicitly selected a recovery strategy.
- Offer an optional **user-initiated encrypted vault export** through Android's Storage Access Framework. The archive must contain encrypted media plus encrypted metadata/key material wrapped using a separate user-held recovery passphrase; it must not contain plaintext thumbnails/media/metadata.
- The recovery passphrase must never be stored by Leaf Gallery. Losing it means the export cannot be decrypted. Do not promise password reset or server recovery.
- Import the export on a new device by validating the archive, unlocking with the user-held passphrase, and creating a new local Keystore-protected key. Test version compatibility and interrupted restore.
- This is a local user-controlled export/import, not automatic backup or cloud sync. Whether to include it in the first release is open.
- If no recovery export is approved, explain before import that uninstall/device loss/key invalidation can permanently destroy access to vault data; keep originals untouched unless the user explicitly accepts that risk.

### Uninstall and clearing app data

App-specific internal files are removed when Leaf Gallery is uninstalled. Keystore-bound keys must be assumed unavailable after uninstall/reinstall or device migration. The app must not claim that the vault will survive uninstall unless a tested, user-controlled recovery export exists.

## 9. Plaintext, metadata, backup and cache leakage audit

Protect the entire vault, not only original media bytes:
- Encrypted media files and authenticated metadata manifest/index.
- Encrypted thumbnails, previews, generated posters, waveform/derived files.
- Temporary imports, partial output, export staging and keyset/wrapped-key files.
- Search results, filenames, source URI/path and album labels.
- App switcher snapshots, notifications, logs, crash diagnostics, clipboard and share intents.

No plaintext media or metadata should remain in shared storage, normal cache, logs or telemetry. For viewing, use bounded in-memory buffers or a reviewed authenticated streaming/decryption path; clear buffers as far as practical and verify no plaintext temp file survives app crash/force-stop. The app's existing no-analytics/no-crash-upload rule applies equally to vault screens.

## 10. Dependencies and app-size strategy

| Component | Research option | Status |
|---|---|---|
| Private storage | Android internal app-specific storage / no-backup location | Platform candidate |
| AEAD encryption | Platform AES/GCM/NoPadding + Android Keystore | Primary candidate; prototype required |
| Large-file encryption | Reviewed streaming AEAD; Google Tink Java Android artifact is one candidate | Not selected; measure size, licence, Keystore integration and API compatibility |
| Key protection | Android Keystore; inspect KeyInfo.getSecurityLevel() | Required design direction; exact hardware requirement open |
| Authentication | AndroidX BiometricPrompt + BiometricManager and device-credential fallback | Candidate; Android-version matrix needed |
| Screenshot protection | FLAG_SECURE for vault surfaces | Optional defence in depth |
| Recovery | User-held passphrase-encrypted SAF export/import | Product decision open |

Do not add a third-party crypto, biometric, database or video dependency during Phase 1. Avoid native C/C++/JNI/NDK/Rust in the initial AI Studio release. Any selected library must be checked for licence, transitive dependency size, native binaries, minSdk, current maintenance, known issues and actual APK/AAB impact.

## 11. Required security and device tests

- No biometric hardware; no enrolled biometric; weak-only biometric; strong biometric; device credential only; combined strong biometric/device credential; cancellation; failure; lockout.
- API 28/29 vs API 30+ allowed-authenticator compatibility and Keystore-authentication behavior.
- Keystore software/TEE/StrongBox security level, StrongBox unavailable, provider busy and key invalidation.
- Add/remove biometrics; remove all biometrics; disable/change/reset device credential; app update; process death; reboot; background timeout.
- Encrypt/decrypt a tiny file, large photo, long video and file larger than available RAM. Validate file size, integrity/tag and playback seek/random access.
- Interrupt during each import stage; low storage; permission revocation; source mutation; storage full; app force-stop; process kill; corrupted/truncated/reordered ciphertext; failed manifest commit.
- Verify no plaintext media or metadata appears in ordinary cache, shared storage, logs, notifications, crash upload, recents screenshots, backup or device transfer.
- Verify restore from encrypted export on a second device; wrong/lost passphrase; corrupted archive; partial restore; format-version mismatch.
- Verify uninstall/reinstall and device migration warnings match actual behaviour; originals remain intact under default copy policy.
- Test performance, memory, storage overhead, battery/thermal load and UI responsiveness on the POCO M6 5G Android 15 and a lower-capability supported device.
- Runtime network disabled; inspect manifest, dependency graph, strings and runtime traffic for no Internet/AI/API/upload services.

All tests remain **NOT RUN** until an exact design is approved and implemented.

## 12. Open product and security decisions

1. Exact protection goal: other apps/file managers, casual use of an unlocked device, stolen locked device, or a stronger adversary?
2. Which authenticators are required: strong biometric, device PIN/pattern/password, or both?
3. What is the minimum Android version, considering biometric/key-authenticator combinations and streaming encryption support?
4. Is authentication required per cryptographic operation or for a short session window? What is the lock timeout?
5. Is hardware-backed Keystore mandatory, or may supported devices use a clearly disclosed software fallback?
6. Should StrongBox be opportunistic or required on devices that support it?
7. Is optional passphrase-encrypted export/import required in the first release?
8. May the app ever delete the original after verification, or must it always preserve it?
9. Should the vault support all media types/very large videos, and what storage/performance budget is acceptable?
10. Should screenshot prevention be mandatory or user-configurable?
11. What is the exact behaviour when the key is invalidated, app is uninstalled, data is cleared or device is replaced?

## 13. Official Android and technical references

1. Android Keystore: user authentication, authentication windows and biometric enrollment invalidation: https://developer.android.com/privacy-and-security/keystore
2. Android KeyGenParameterSpec: authentication types, biometric invalidation and StrongBox: https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec.Builder
3. AndroidX BiometricPrompt allowed authenticators and API 28/29 compatibility limits: https://developer.android.com/reference/androidx/biometric/BiometricPrompt.PromptInfo.Builder
4. BiometricManager authenticator classes: https://developer.android.com/reference/androidx/biometric/BiometricManager.Authenticators
5. Android app-specific internal storage and uninstall behaviour: https://developer.android.com/training/data-storage/app-specific
6. Auto Backup, Android 12+ data-extraction rules, cloud vs device transfer and allowBackup limitation: https://developer.android.com/identity/data/autobackup
7. Android cryptography guidance and AES-GCM recommendation: https://developer.android.com/privacy-and-security/cryptography
8. KeyPermanentlyInvalidatedException: https://developer.android.com/reference/android/security/keystore/KeyPermanentlyInvalidatedException
9. KeyInfo security level (software / TEE / StrongBox): https://developer.android.com/reference/android/security/keystore/KeyInfo
10. FLAG_SECURE and screenshot/non-secure display protection: https://developer.android.com/reference/android/view/WindowManager.LayoutParams#FLAG_SECURE
11. Google Tink Streaming AEAD for large files: https://developers.google.com/tink/streaming-aead
12. Tink Android setup, current artifact version and supported API levels: https://developers.google.com/tink/setup/java

---
**Conclusion:** A local encrypted Private Vault is technically possible, but key lifecycle, large-file authenticated streaming, backup/device-transfer exclusion and recovery must be solved before implementation. The safest default is copy-and-preserve original, never silent source deletion, and no claim of recovery unless a tested encrypted export exists. CAND-007 remains Pending; no key, dependency, app permission, manifest, Gradle or Android source code was changed.

## Google AI Studio Implementation Contract

> **Status:** **SECURITY-GATED — Planning contract only.** `CAND-007` remains **Pending** and must NOT be scaffolded with fake/placeholder crypto or mixed into `CAND-006`. Cross-references: [Acceptance Criteria](../ACCEPTANCE_CRITERIA.md), [AI Studio Blueprint](../AI_STUDIO_BLUEPRINT.md), [File Tree](../FILE_TREE.md).

### 1. Target Kotlin files (`com.leafgallery.app`)
- `ui/screens/PrivateVaultScreen.kt` *(security-gated)*
- `data/local/VaultStorageManager.kt` *(security-gated)*
- `ui/components/StickyGlassTopBar.kt`, `ui/components/ConfirmActionSheet.kt`, `ui/components/GlassBottomSheet.kt`, `ui/components/EmptyStateView.kt`
- `permissions/SafContractHelper.kt`, `data/media/MediaIdentityValidator.kt`
- `util/BlurCapability.kt`

### 2. Android platform APIs & API-level guards
- **App-private storage:** `Context.noBackupFilesDir` dedicated vault subdirectory + explicit `android:dataExtractionRules` (API 31+ separating cloud backup & device-to-device transfer) and legacy `android:fullBackupContent` (API ≤ 30). Note: `android:allowBackup="false"` alone is insufficient against OEM D2D transfers.
- **Keystore & AEAD:** `java.security.KeyStore` (`AndroidKeyStore`), `KeyGenParameterSpec.Builder` (`AES/GCM/NoPadding`, 256-bit key, fresh random IV per operation, AAD binding format/version/item). Inspect `KeyInfo.getSecurityLevel()` (`SOFTWARE` / `TEE` / `StrongBox`) — never falsely claim StrongBox.
- **User authentication:** AndroidX `BiometricManager.canAuthenticate()` + `BiometricPrompt`. **API guards:** `DEVICE_CREDENTIAL` alone is unsupported before API 30; `BIOMETRIC_STRONG | DEVICE_CREDENTIAL` is unsupported on API 28–29. Use `KeyGenParameterSpec.Builder.setUserAuthenticationParameters()` on API 30+; evaluate older-API key strategy explicitly before approving `minSdk`.
- **Exception handling:** handle `KeyPermanentlyInvalidatedException`, `UserNotAuthenticatedException`, lockout, missing hardware, no enrollment, and cancellation as distinct states.
- **Screenshot defence in depth:** `WindowManager.LayoutParams.FLAG_SECURE` on vault screens when unlocked.
- **Large files:** Streaming AEAD candidate (e.g. Google Tink Streaming AEAD) requires Phase 3 security/size/Keystore-auth prototype; **not approved yet**.

### 3. Runtime flow
**Happy path:**
1. User enters `PrivateVaultScreen` → verify `BiometricManager.canAuthenticate()` and Keystore key state before rendering any metadata or thumbnails.
2. Require system `BiometricPrompt` authentication to unlock key use; apply `FLAG_SECURE` and keep unlocked state strictly in memory (never persisted).
3. **Atomic import:** verify available internal storage → read source via authorized `content://` or SAF URI → encrypt media bytes, filename, metadata, dates, thumbnails, and manifest into temporary staging file under `noBackupFilesDir` → flush/close → validate tag/read-back integrity → commit encrypted manifest atomically → **keep original intact by default**.
4. **Viewing:** decrypt bounded data into memory/reviewed streaming path only; clear previews/buffers on lock, background timeout, screen off, or process death.
5. Optional original removal requires separate explicit user confirmation after vault verification and uses Android system delete consent (`CAND-008`/`CAND-009`).

**Failure / Permission-revoked / Offline path:**
1. On `KeyPermanentlyInvalidatedException` (biometric change/lock-screen reset), **never** silently generate a replacement key or show an empty vault; preserve all ciphertext and display honest recovery guidance.
2. On GCM tag/authentication failure or truncated/corrupted ciphertext, fail closed and render zero plaintext.
3. On import interruption, low storage, or source permission revocation, delete staging file only and preserve the original completely untouched.
4. Zero cloud recovery or network calls exist; optional user-initiated passphrase-encrypted SAF export/import operates 100% offline.

### 4. Feature-specific hard prohibitions
- Do NOT confuse or blend `CAND-006` Hidden Album with `CAND-007` Private Vault.
- Do NOT store custom PINs, passwords, biometric templates, or raw/hard-coded keys in preferences or files.
- Do NOT store plaintext filenames, thumbnails, previews, source URIs, or manifests in shared storage, ordinary cache, logs, notifications, Recents, or clipboard.
- Do NOT reuse an AES-GCM IV/nonce or invent a custom unreviewed chunk/streaming cipher format.
- Do NOT silently fall back to an unprotected/cleartext Tink keyset or use archived `AndroidKeysetManager` examples.
- Do NOT silently delete originals after import or claim forensic secure erase / "100% unbreakable" security.
- Do NOT add Tink, crypto dependencies, native/Rust/NDK code, or `INTERNET` permission without Phase 3 security approval.

### 5. Sticky Liquid Glass UI touchpoints
- **`StickyGlassTopBar`**: calm translucent bar with explicit **Lock Vault** action and honest Keystore security-level badge (e.g. only if verified).
- **`ConfirmActionSheet` & `GlassBottomSheet`**: frosted sheets with high-contrast disclosures covering uninstall data loss, key invalidation, recovery export passphrase loss, and original-preservation default.
- **Locked veil**: opaque/high-blur cover screen hiding all previews whenever backgrounded or locked (`FLAG_SECURE` enabled).
- **Blur-free fallback**: via `BlurCapability`, degrade chrome cleanly without ever exposing plaintext behind translucent surfaces when locked.

### 6. Acceptance criteria cross-link
- [../ACCEPTANCE_CRITERIA.md](../ACCEPTANCE_CRITERIA.md): Section 1 (`FR-001`, `FR-003`, `FR-004`, `FR-005`, `FR-009`, `FR-010`), Section 4 (`UI-001`), Section 5 (`CAND-007` table — all 13 checks).
- **Execution status:** `NOT RUN` (security-gated; no Android source/build exists yet).

