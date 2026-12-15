# MARK 34 — Leaf Gallery Product Requirements

**Status:** Initial baseline and added local/offline constraints  
**Last updated:** 2026-12-15  
**Rule:** Confirmed requirements and proposed ideas must never be mixed.

## 1. Product summary

Leaf Gallery is a native Android gallery app for displaying and managing photos and videos already stored on the user's phone. The user's priorities are local ownership, no account, no cloud backup, no external API keys, built-in/offline features and a small install size.

## 2. Confirmed requirements and constraints

| ID | Requirement | Status | Acceptance check |
|---|---|---|---|
| FR-001 | Ask for suitable permission to access local photos and videos. | Confirmed | Access is not assumed; the app requests the OS-appropriate permission and handles denial and partial access. |
| FR-002 | Display local photos/videos the user has allowed the app to access. | Confirmed | The app displays permitted local media and clear empty/denied/partial-access states. |
| FR-003 | Core gallery operation uses the user's local phone storage. | Confirmed | Core browsing does not depend on network or server availability. |
| FR-004 | No login or sign-up. | Confirmed | No account creation, login screen or authentication backend. |
| FR-005 | No cloud backup or automatic media upload; media stays on the phone. | Confirmed | No backup/upload feature or automatic remote transfer. |
| FR-006 | No API keys and no external/remote API dependency in the installed app. | Confirmed | No app secrets, Gemini API, Firebase AI Logic, remote API clients, tokens or server calls. |
| FR-007 | Approved tools/features are built into the app and run locally/offline. | Confirmed product constraint | Approved core features work with network disabled and do not require a separate service, account or API key. |
| NFR-001 | Keep application size as small as practical. | Confirmed quality constraint | Dependencies/assets/models are justified; optimized release artifact size is measured and reported. |

## 3. Offline/local implementation rules

- The app should not declare `android.permission.INTERNET` or perform network requests by default.
- Do not add Firebase AI Logic, Firebase App Check, Firestore, Firebase Authentication, Gemini API, Cloud Storage, remote ML, analytics, ads, telemetry or crash-upload SDKs.
- Android platform APIs (such as MediaStore, ContentResolver, system permission UI and system biometric prompt) may be used where approved.
- Any third-party library must be justified, size-measured and checked for network behaviour.
- Any on-device ML model must have its size, memory, performance, compatibility, battery and licensing implications documented and explicitly approved.
- No remote model download or large bundled model without approval.
- App runtime is separate from AI Studio's use of Gemini to generate code during development. Runtime Gemini access is not approved.

## 4. Size strategy

- Prefer platform features and minimal AndroidX dependencies.
- Avoid unnecessary resources, large fonts, demo assets, duplicate images and native binaries.
- Use R8 optimization and resource shrinking for the release build according to the generated Android Gradle Plugin version.
- Measure debug and release artifacts; record installed/download size separately when possible.
- Do not set an arbitrary size promise before the first build. Agree a target from the measured baseline.

## 5. Not yet approved feature ideas

Albums, favorites, sorting, search, private vault, biometric lock, recycle bin, editors, collage, slideshow, memories, duplicate detection, AI object removal, face recognition, widgets and other ideas remain pending until the user approves them. See [Feature Backlog](FEATURE_BACKLOG.md).

## 6. Platform and permission compatibility

Android 14 and later can grant selected/partial access to photos/videos. The app must not assume full-library access. Permission state must be checked again when the app resumes, and results must refresh when selection/access changes.

See [Android Media Access Research](research/ANDROID_MEDIA_ACCESS.md).

## 7. Privacy and data lifecycle review

Before release, inspect manifest permissions, all dependencies, transitive dependencies, generated configuration, app backup settings, local cache/index files, network calls and APK contents. Never claim zero risk or absolute security without a clear threat model and verified evidence.

## 8. Change control

For every new confirmed requirement:
1. Assign the next stable FR ID.
2. Define exact behaviour and testable acceptance criteria.
3. Update this file and the candidate backlog.
4. Record the rationale in [DECISIONS.md](DECISIONS.md).
5. Record paths and checks in [CHANGELOG.md](CHANGELOG.md).
