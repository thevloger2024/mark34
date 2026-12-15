# MARK 34 — Leaf Gallery Product Requirements

**Status:** Initial baseline  
**Last updated:** 2026-12-15  
**Rule:** Confirmed requirements and proposed ideas must never be mixed.

## 1. Product summary

Leaf Gallery is an Android application that displays and manages photos and videos already stored locally on the user's phone. The user's stated priority is that their personal media stays on their device.

## 2. Confirmed requirements

| ID | Requirement | Status | Acceptance check |
|---|---|---|---|
| FR-001 | The app asks the user for permission to access local photos and videos. | Confirmed | On a clean install, access is not assumed; the app requests the Android permission/access flow appropriate to the OS version and handles denial. |
| FR-002 | The app displays the local photos and videos that the user has allowed it to access. | Confirmed | After permission is granted, locally available media is shown; empty, partial-access and denied states are understandable. |
| FR-003 | Media browsing and core gallery operation use the user's phone/local storage. | Confirmed | Core browsing does not depend on a remote media service. |
| FR-004 | No login or sign-up is required. | Confirmed | No account creation, login screen or authentication backend is part of the product. |
| FR-005 | There is no cloud backup; user media remains on the phone and is not automatically uploaded. | Confirmed | No automatic upload or cloud-media backup feature is implemented. Network and third-party SDK behaviour must be audited before release. |

## 3. Privacy and security interpretation

The user's privacy requirement is a product constraint, not a claim that risk can be eliminated completely. The implementation must be reviewed for:
- Android permissions and the exact scope of media access.
- Network permissions, network calls, analytics, advertising and third-party SDKs.
- Local database/cache contents and app backup behaviour.
- Any future share/export action, which must be initiated by the user and clearly explained.
- Safe handling of private media and temporary media URIs.

A future build must not claim "100% secure" or "zero data-leak risk" without a defined threat model and independent verification.

## 4. Not yet approved

The following are ideas only. They are not confirmed requirements until the user explicitly approves them:
- Albums, folders, favorites, sorting and search.
- Hidden/private vault, biometric lock and encryption.
- Recycle bin, restore, move, copy and rename.
- Photo editor, video editor, collage, slideshow and memories.
- Duplicate detection, AI search, face grouping and automatic categories.
- Widgets, stories and advanced video tools.

See [Feature Backlog](FEATURE_BACKLOG.md).

## 5. Platform and permission compatibility

The permission implementation must be version-aware. Android 14 and later can provide selected/partial photo and video access; the app must not assume that a grant always means full-library access. Re-check access when returning to the foreground and refresh the displayed media when permissions change.

Implementation details are tracked in [Android Media Access Research](research/ANDROID_MEDIA_ACCESS.md).

## 6. Change control

When a requirement is added, changed, deferred or removed:
1. Update this file.
2. Record the decision and reason in [DECISIONS.md](DECISIONS.md).
3. Add an entry to [CHANGELOG.md](CHANGELOG.md).
4. Keep the requirement ID stable; do not reuse retired IDs.
