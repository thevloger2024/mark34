# MARK 34 — Private Vault and Hidden Media Security Research

**Status:** Candidate research only. CAND-006 and CAND-007 remain Pending until the user approves exact behaviour.  
**Target:** Local-only Android private media storage; no cloud, no account, no AI API.

## 1. Important distinction

A hidden album and a secure vault are not the same thing:
- **In-app hidden album:** hides selected items from the normal Leaf Gallery timeline or albums, but may not protect the original files from file managers or other gallery apps. It must never be advertised as encryption or secure storage.
- **Private Vault:** stores a separate protected copy inside Leaf Gallery's app-private storage, encrypted with a key protected by Android Keystore and released only after the selected authentication policy succeeds.

A `.nomedia` marker or an app-only visibility filter alone is not sufficient security for a private vault. For CAND-006's exact in-app visibility-only behaviour, see [Hidden Album research](HIDDEN_ALBUM.md); do not confuse it with this encrypted CAND-007 design. Android's `.nomedia` marker has directory-wide media-scanner effects and is not a per-item secure-hiding control.

## 2. Recommended local security architecture to evaluate

1. Import a user-selected photo/video through the existing media permission/content URI flow.
2. Copy it into Leaf Gallery's internal app-specific storage; do not initially delete the original.
3. Encrypt the bytes using an authenticated encryption mode such as AES-GCM. Generate and protect the key with Android Keystore; do not hard-code or store raw key material in app files.
4. Gate key use with AndroidX BiometricPrompt/system biometric authentication, with an explicitly designed device-credential fallback where supported.
5. Store vault metadata, thumbnails and previews securely too; never leave plaintext thumbnails or media copies in ordinary cache, logs, notifications or shared external folders.
6. Only mark an item as safely imported after the encrypted output is complete, its integrity/read-back check succeeds and its metadata is committed.
7. Offer a separate user-confirmed "remove original from normal gallery" step only after the vault copy is verified. Do not silently delete the source.
8. Require authentication again when the app returns from background according to a defined timeout/locking policy. Clear sensitive previews from visible app-switcher snapshots where possible.

## 3. Platform security facts

- Android internal app storage is sandboxed per app; other apps normally cannot access these files. Android documents internal app-specific storage as encrypted on Android 10+.
- Android Keystore keeps key material non-exportable and can restrict key use to an authentication state or cryptographic operation.
- Android biometric APIs provide the system authentication UI. Check canAuthenticate() before relying on a biometric method and handle no hardware, no enrollment, temporary lockout, cancellation and device credential fallback.
- Biometric-only keys can be invalidated by new biometric enrollment depending on key configuration. A recovery/rotation plan is mandatory before using biometric-bound encryption.
- App-private vault files are deleted when the app is uninstalled. Without an approved user-controlled recovery/export design, uninstall, device loss or key invalidation could permanently lose vault contents.

## 4. Required threat model and recovery decisions

Before implementation, decide and test:
- Is the vault intended to protect against casual access by someone using the unlocked phone, other apps, file managers, or a person with physical device access?
- Whether strong biometric, device PIN/pattern/password, or both are allowed.
- How recovery works if biometrics are re-enrolled, the device credential changes, the Keystore key becomes invalid, the app is reinstalled or the phone is replaced.
- Whether users can export an encrypted vault archive with a user-held recovery passphrase. This would be an explicit local/share operation, not cloud backup.
- Whether the vault should be excluded from Android Auto Backup and device-to-device migration; backup and recovery policy must match user expectations.
- Whether the original should remain in the normal gallery or may be removed only after successful encrypted import and explicit confirmation.
- How delete, restore, failed import, interrupted encryption, low storage and partially written files are handled.
- Whether screenshot/screen-record blocking is desired and the limitations of relying on OS UI flags.

Do not promise recovery if the cryptographic key is lost. Do not silently replace an unrecoverable vault with an empty one.

## 5. Privacy and implementation guardrails

- No server, cloud backup, account, telemetry, ads or network access is required for vault operation.
- No image/video, metadata, thumbnail, password or key is transmitted off-device.
- Do not store raw PINs/passwords or biometric templates. Android's system prompt handles biometric matching; Leaf Gallery should receive only success/failure results or a crypto operation result.
- Avoid custom biometric capture or custom fingerprint/face matching.
- Avoid plaintext copies and stale decrypted caches. Handle app process death and temporary files safely.
- Never claim a simple hidden folder is encrypted.
- Do not add an encryption or biometric dependency before reviewing current AndroidX versions, licences, compatibility and APK size.

## 6. Preliminary feasibility

| Component | Local approach | Key risk |
|---|---|---|
| App-private storage | filesDir / internal app-specific storage | Uninstall removes vault files; internal storage alone does not define the full threat model |
| Encryption | AES-GCM through platform crypto APIs | IV uniqueness, authenticated metadata, key rotation and recovery must be correct |
| Key protection | Android Keystore | Key may become unusable under some authentication/enrollment changes |
| Authentication | AndroidX BiometricPrompt / system prompt | Hardware/enrollment/API-level differences; device credential fallback must be planned |
| Hidden timeline | Local vault index excludes items from normal media query | This is only UI hiding; original remains visible elsewhere unless explicitly moved/deleted |
| Thumbnails/previews | Generate only after authorized unlock and keep encrypted or short-lived | Leaked plaintext cache defeats the vault's privacy goal |

## 7. Required tests

- No biometric hardware, no enrolled biometric, weak/unsupported biometric, strong biometric, cancellation, failed attempts and lockout.
- Device credential fallback on every supported Android version.
- Kill/restart app, screen lock/unlock, app background/foreground and authentication timeout.
- Import image/video, interrupt import, run out of storage, corrupt file, verify authenticated decryption and integrity.
- Confirm media doesn't appear in normal timeline, MediaStore scan, ordinary thumbnails, cache, logs or notifications.
- Confirm original remains unchanged unless the user explicitly authorizes removal after verifying vault copy.
- Test biometric enrollment change, device credential change, app update, uninstall/reinstall and device migration recovery behaviour.
- Runtime network disabled; inspect manifest/dependencies/runtime traffic to confirm zero online service use.

All tests remain NOT RUN until a specific design is approved and implemented.

## 8. References

- Android Keystore: https://developer.android.com/privacy-and-security/keystore
- Android security best practices / app-private data: https://developer.android.com/privacy-and-security/security-best-practices
- App-specific files and internal storage: https://developer.android.com/training/data-storage/app-specific
- Sensitive data on external storage: https://developer.android.com/privacy-and-security/risks/sensitive-data-external-storage
- AndroidX BiometricPrompt: https://developer.android.com/reference/androidx/biometric/BiometricPrompt
- AndroidX BiometricManager: https://developer.android.com/reference/androidx/biometric/BiometricManager
