# Android Media Access — Research Notes

**Research checked:** 2026-12-17  
**Sources:** Official Android Developers and Google Play policy documentation.

## 1. Gallery access options

Leaf Gallery is intended to behave as a gallery that browses user-permitted local photos/videos.

Two access patterns must not be confused:
- **Photo Picker:** privacy-preserving, user-selected media access without granting full library permission. Good for apps that only need selected items.
- **Full gallery:** maintains and manages the user's photo/video library. This may require persistent access through MediaStore and media permissions.

The user's product intent currently points toward a full local gallery, but the final scope and Play distribution plan must be confirmed in Phase 1.

## 2. Version-aware media permissions

| Android version | Permission model to account for |
|---|---|
| Android 12L / API 32 and lower | Legacy `READ_EXTERNAL_STORAGE` where needed. |
| Android 13 / API 33 | Separate `READ_MEDIA_IMAGES` and `READ_MEDIA_VIDEO`. |
| Android 14 / API 34+ | Selected Photos Access; for custom permission-controlled galleries also handle `READ_MEDIA_VISUAL_USER_SELECTED` when appropriate. |

Do not assume a grant means full access. Users may grant partial access, change permission in Settings, revoke permission or let selected URI access expire.

## 3. Permission UX

- Explain the reason for media access before showing the Android system prompt.
- Request permission when the user enters the gallery/media feature that needs access, not unexpectedly.
- Handle full, partial/selected and denied access distinctly.
- Provide an intentional user action before requesting permission again or asking them to reselect media.
- Re-check permission between app foreground/resume lifecycle events.
- Refresh media after changes; do not rely on stale lists or permission state.
- Do not request broad all-files access for a standard photo/video gallery.

## 4. Local media query approach

Use Android `MediaStore` via `ContentResolver` for shared photos/videos. Query off the main thread, return only columns needed for the UI, paginate large libraries and load thumbnails efficiently. Android documents that images/screenshots typically map to Images collections and videos to Video collections. Accessing another app's item in `MediaStore.Downloads` requires a user-mediated Storage Access Framework flow; ordinary image/video permissions do not automatically grant access to every download. EXIF location may require a separate permission and explicit consent.

For cache reliability, compare `MediaStore.getVersion()` at process startup and fully reconcile cached media when the version changes. A `ContentObserver` can signal collection changes so Leaf Gallery schedules a debounced, fresh query. On runtimes exposing R Extensions 1+ generation APIs, `getGeneration()` and generation columns may support incremental updates after the version check; treat that as an optional optimization, not a compatibility requirement. Never use cached entries to bypass current permission/partial-access checks.

### Timeline and folder organisation notes

For a mixed photo/video gallery, query the appropriate Images and Video collections rather than assuming `MediaStore.Files` exposes other apps' media under scoped storage. On API 29+, `RELATIVE_PATH` is useful only as an organisational directory label; pair it with volume identity and never construct a raw filesystem path from it. Bucket display names are useful for clustering but may collide. Timeline and album data must refresh when full/selected media permissions change and must represent only currently accessible items.

See [Albums, Timeline and Sorting research](ALBUMS_TIMELINE_SORTING.md) for date units, folder identity, sorting, favourites and planned verification.

## 5. Google Play policy

Google Play restricts `READ_MEDIA_IMAGES` and `READ_MEDIA_VIDEO` for apps targeting Android 13+:
- Apps should use the Photo Picker when it is sufficient.
- Apps whose core function manages and maintains users' photo/video libraries (such as gallery apps) may need broad access.
- Apps requesting these permissions must submit a Play Console declaration explaining why Photo Picker/alternatives are insufficient.
- `MANAGE_EXTERNAL_STORAGE` is a separate highly restricted permission and is not appropriate for a normal gallery.

Before release, validate current Play policy and complete any required declaration and user-data disclosures.

## 6. Official references

1. https://developer.android.com/about/versions/14/changes/partial-photo-video-access
2. https://developer.android.com/training/data-storage/shared/media
3. https://support.google.com/googleplay/android-developer/answer/16935362
4. https://support.google.com/googleplay/android-developer/answer/16558241

## 7. Open decisions

- Full gallery or selected-media-only experience.
- Supported Android versions/device matrix.
- Included media types and folders.
- Whether EXIF location details are needed.
- Whether users can modify/delete/share existing media.
- Play distribution and media-permission declaration requirements.

These are planning notes, not final implementation code. Re-check current platform and policy docs during Phase 3 and before submission.
