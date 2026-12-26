# Android Media Access — Research Notes

**Research checked:** 2026-12-26  
**Project:** MARK 34 / Leaf Gallery  
**Scope:** Android platform media-access behaviour and Google Play policy; research only. No permission or manifest choice is approved by this document.

## 1. Product access models — three different outcomes

The product decision is still open. These models must not be treated as interchangeable:

| Model | What Leaf Gallery can do | Permission / policy consequence |
|---|---|---|
| Full local gallery | Continuously browse and organize the accessible device photo/video library through MediaStore | Requires the version-appropriate broad image/video read permissions for other apps' media. On Google Play, explain why Photo Picker is insufficient and complete the required declaration. |
| User-selected media only | Open the system Photo Picker and display/process only the photos/videos the user selects | Uses selected content URIs; avoids broad library permissions. It does not provide a persistent full-library gallery view or general MediaStore inventory. |
| Hybrid | Browse a full library and also let users explicitly pick additional items from a system picker | The full-gallery path still needs its own permission model; adding Photo Picker does not replace broad access where full-library browsing is a core function. |

**Current non-binding recommendation:** a full local gallery is the most product-consistent option for a product named and described as a gallery, but this remains PH1-D01 and must not be treated as an owner decision. If the owner instead wants selected-only access, the navigation, albums, timeline, search and file-management promises must be reduced to the selected set.

Android recommends Photo Picker when an app only needs selected media. For a custom gallery that maintains its own library UI, Android 14+ requires careful handling of Selected Photos Access and `READ_MEDIA_VISUAL_USER_SELECTED`.

## 2. Version-aware permissions and API levels

| Device Android version | Media access model to account for |
|---|---|
| Android 9 / API 28 and lower | Legacy `READ_EXTERNAL_STORAGE` where the selected app scope requires reading shared media. |
| Android 10–12L / API 29–32 | Scoped storage applies; `READ_EXTERNAL_STORAGE` is the legacy read permission for other apps' shared media. Do not add broad write/all-files access for an ordinary gallery. |
| Android 13 / API 33 | Separate dangerous permissions: `READ_MEDIA_IMAGES` and `READ_MEDIA_VIDEO`. Request only the media types actually required by the approved scope. |
| Android 14–15 / API 34–35 | Selected Photos Access is available. A custom permission-controlled gallery must explicitly support full, partial-selected and denied states, and use `READ_MEDIA_VISUAL_USER_SELECTED` with the relevant image/video permission when implementing its own reselection flow. |
| Android 16 / API 36 | The Android 14+ partial-access model still matters. When targeting API 36+ on Android 16+, app-owned photos can be preselected in the system selected-media dialog; the user can deselect them, which revokes the app's access. Re-query and refresh rather than assuming an app-owned item remains accessible. |

The permission names are not interchangeable. `READ_MEDIA_IMAGES` is for images, `READ_MEDIA_VIDEO` is for videos, and `READ_MEDIA_VISUAL_USER_SELECTED` represents the user-selected visual-media access path. Do not interpret an apparent grant for an image/video permission as proof that the app can see the full library.

## 3. Keep minSdk, targetSdk and compileSdk separate

- **minSdk:** the oldest Android API level the installed app promises to support. It determines the bottom of the device compatibility range and remains an owner decision (PH1-D02).
- **targetSdk:** the Android behaviour-compatibility level the app opts into. It is not the minimum Android version that can install the app.
- **compileSdk:** the SDK level used to compile against platform APIs; it must support the APIs referenced by the code and should be selected with the actual Android toolchain.

**Google Play policy checked 2026-12-26:** new apps and app updates submitted to Google Play must target Android 16 / API level 36 or higher from **2026-08-31**. This is a submission target-API requirement, not a requirement that the phone itself run Android 16 and not a decision about Leaf Gallery's minSdk. If distribution is private APK/sideload only, that specific Play submission rule does not apply, although Android platform permission behaviour still does. Re-check policy before submission because it can change.

No Gradle, manifest, minSdk, targetSdk or compileSdk value is set by this research.

## 4. Permission UX and lifecycle requirements

For a full-gallery implementation, the eventual UX must:

1. Explain why local photo/video access is required before the system prompt.
2. Ask only when the user enters a feature that needs the access; do not show an unexpected permission prompt on first launch.
3. Distinguish full access, selected/partial access and denied access in UI and internal state.
4. Provide a clear user-initiated action to change/reselect the allowed media set. Do not repeatedly reopen the OS prompt without a user action.
5. Re-check permission state when the app resumes and refresh the MediaStore result set. Users can change full access to partial access in Settings.
6. Treat selected URI access as revocable/temporary. Handle a URI that no longer opens; do not retain stale thumbnails or list entries as if still accessible.
7. Never infer that an empty query means the device contains no media when access is partial or denied. Explain the visible access scope.
8. Reconcile app-owned media too: on Android 16 with target API 36+, the user can deselect app-owned items from selected access.

For a selected-only implementation, use the system Photo Picker contract and retain only the URI access needed for the user-selected workflow. Do not request broad media permissions merely to simplify a selected-only feature.

## 5. MediaStore and SAF boundaries

- Use the Images and Video MediaStore collections for permitted shared photos/videos through `ContentResolver`.
- Query on a background dispatcher, use an explicit projection, paginate, and load thumbnails efficiently.
- Refresh the accessible result set after permission changes and on app resume; do not let a persisted cache broaden the current permission scope.
- Use SAF when the user explicitly selects a document or a file outside the normal shared photo/video media scope. Access to another app's Downloads item is not implied by photo/video permissions.
- Share through `content://` URIs and temporary grants, never `file://` or raw paths.
- Do not request `MANAGE_EXTERNAL_STORAGE` for an ordinary photo/video gallery. It is a separate, highly restricted all-files capability.
- Do not request `ACCESS_MEDIA_LOCATION` unless a separately approved user-facing feature truly requires unredacted location metadata; no such feature is approved in the current baseline.

## 6. Google Play photo/video permission policy

Google Play treats user photos/videos as sensitive data. For apps targeting Android 13 / API 33 or higher, `READ_MEDIA_IMAGES` and `READ_MEDIA_VIDEO` should be requested only when the system picker is insufficient for the app's core functionality. Apps that continue to request these broad permissions must submit a Play Console declaration explaining why Photo Picker or another minimum-scope alternative is insufficient.

A gallery app may have a case for broad access when its core function is to maintain and manage the user's local photo/video library, but the declaration is not automatic approval. The exact app purpose, actual user journeys and Play review determine whether the request is accepted. Keep PH1-D01 and PH1-D12 open until product scope and distribution are settled.

Do not use `MANAGE_EXTERNAL_STORAGE` as a workaround for photo/video permission review.

## 7. Planned permission verification matrix

All checks below are plans, not completed tests. Run them only after an approved Android support range and app source exist.

| Test environment / scenario | Required check |
|---|---|
| Minimum supported API | Verify the correct legacy read path, only if the final minSdk includes this range. |
| Android 13 / API 33 | Grant images only, videos only, both, and neither; ensure each collection is limited to the granted type. |
| Android 14 / API 34 and Android 15 / API 35 | Grant full access, selected/partial access, and denial. Test reselecting a different set. Verify `READ_MEDIA_VISUAL_USER_SELECTED` handling. |
| Android 16 / API 36 with target API 36+ | Verify app-owned media starts selected as the system specifies; deselect an app-owned item and confirm Leaf Gallery immediately removes its now-inaccessible row/thumbnail/count. |
| Settings changes | Change full access to partial, partial to full, or deny/revoke while the app is backgrounded; resume and verify a fresh query. |
| URI invalidation | Reopen media after selected access changes or URI grant expiry; handle access failure without stale content. |
| Empty vs partial | Distinguish an actually empty library from an empty visible subset or denied access. |
| Photo Picker-only model | Verify selected URI display and downstream processing without broad media read permissions. |
| Network disabled | Permission and local-media browsing UX must still work in airplane mode. |
| Manifest audit | Confirm no `MANAGE_EXTERNAL_STORAGE`, no unapproved `ACCESS_MEDIA_LOCATION`, and no `INTERNET` permission/network client by default. |

## 8. Official references checked 2026-12-26

1. [Grant partial access to photos and videos — Android Developers](https://developer.android.com/about/versions/14/changes/partial-photo-video-access)
2. [Photo Picker — Android Developers](https://developer.android.com/training/data-storage/shared/photo-picker)
3. [Access media files from shared storage — Android Developers](https://developer.android.com/training/data-storage/shared/media)
4. [Manifest.permission — Android Developers](https://developer.android.com/reference/android/Manifest.permission)
5. [Permissions and APIs that access sensitive information — Google Play policy](https://support.google.com/googleplay/android-developer/answer/16558241)
6. [Target API level requirements for Google Play apps](https://support.google.com/googleplay/android-developer/answer/11926878)

## 9. Open decisions — not resolved by this research

- PH1-D01: full library through MediaStore or selected-only through Photo Picker.
- PH1-D02: minimum Android API (minSdk), actual target handset(s), and supported test-device matrix.
- PH1-D03: whether photos and videos are both included in the first release; no other media type is assumed.
- PH1-D12: Google Play, private APK distribution, or both.
- Whether any user-facing unredacted EXIF location feature is needed (not currently proposed).
- Exact P0 media actions and whether any edit/delete/write capability is approved.

These are requirements and product decisions, not implementation approvals. Re-check official platform and Play documentation when Phase 3 starts and immediately before Play submission.
