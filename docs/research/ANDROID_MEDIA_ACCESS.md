# Android Media Access — Research Notes

**Date checked:** 2026-12-15  
**Source priority:** Official Android Developers documentation.

## 1. Why this matters for Leaf Gallery

Leaf Gallery is intended to be a gallery that browses photos and videos stored on the device. Android media permissions vary by OS version, and Android 14+ supports selected/partial access. The app must not interpret a partial grant as full-library access.

## 2. Key platform points

- Android 13 (API 33) introduced separate image and video read permissions: `READ_MEDIA_IMAGES` and `READ_MEDIA_VIDEO`.
- For apps targeting Android 14 (API 34) or later, users can grant access to selected photos/videos rather than the entire library.
- Android documents `READ_MEDIA_VISUAL_USER_SELECTED` for an app that maintains its own gallery interface and needs to handle selected-media access.
- Re-check permissions when the app resumes. The user can change access from system settings while the app is in the background.
- Query shared media through supported platform APIs; do not rely on a stale permanent cache of media URIs or permission state.
- Treat selected-media URI access as something that can change or expire.
- A full gallery experience differs from a one-off media picker. The final UX must decide whether it needs broad library browsing, selected-media-only browsing, or both.

## 3. Initial implementation guidance (to validate during architecture phase)

| Android version | Permission model to account for |
|---|---|
| Android 12L (API 32) and lower | Legacy `READ_EXTERNAL_STORAGE` handling where needed. |
| Android 13 (API 33) | `READ_MEDIA_IMAGES` and `READ_MEDIA_VIDEO`. |
| Android 14 (API 34) and later | Images/videos permissions plus selected-media handling with `READ_MEDIA_VISUAL_USER_SELECTED` where applicable. |

Do not add broad all-files access (`MANAGE_EXTERNAL_STORAGE`) merely to build a photo/video gallery. Any special permission must have a separately justified, user-approved use case.

## 4. Security and reliability checklist

- Request media permissions only when the user understands why access is needed.
- Show clear UI when permission is denied or only some items are selected.
- Provide a way to manage/reselect media where selected access is supported.
- Re-check actual permission status after returning to the app.
- Refresh media results after permission changes.
- Do not upload media to a remote service.
- Audit the app manifest, dependencies and network behaviour before release.

## 5. Official references

1. [Grant partial access to photos and videos](https://developer.android.com/about/versions/14/changes/partial-photo-video-access)
2. [Access media files from shared storage](https://developer.android.com/training/data-storage/shared/media)
3. [Android 14 behaviour changes](https://developer.android.com/about/versions/14/behavior-changes-14)

## 6. Limitations

These notes are planning guidance, not a finished technical design. Confirm the final target SDK, supported Android versions and exact permission flow when the native project structure is available. Recheck the official documentation during implementation because platform requirements can evolve.
