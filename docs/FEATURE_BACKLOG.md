# Leaf Gallery — Feature Backlog

**Status:** Research candidates only; none are approved solely by appearing here.

| ID | Candidate feature | Reference inspiration | Status |
|---|---|---|---|
| CAND-001 | Photo/video timeline and date grouping | Google Photos, Apple Photos | Pending |
| CAND-002 | Albums and folder browsing | Samsung, vivo, Xiaomi, POCO | Pending |
| CAND-003 | Favorites and custom sorting | Gallery apps | Pending |
| CAND-004 | Search by name, date, file type and metadata | Google Photos, Apple Photos | Pending |
| CAND-005 | Similar/duplicate media detection | Google Photos, Apple Photos | Pending |
| CAND-006 | In-app hidden album: hide selected items from Leaf Gallery's normal views; hiding alone is not encryption/security | Samsung, Apple, Xiaomi | Pending; visibility-only behaviour must be clearly labelled |
| CAND-007 | Private Vault: encrypted app-private photo/video storage, Android Keystore-protected key and system biometric/device-credential authentication | Samsung | Pending; recovery, copy/move and threat model must be approved |
| CAND-008 | Built-in Recently Deleted: local trash, restore, expiry visibility and separately protected permanent delete for photos/videos | Gallery apps | Pending; use MediaStore system trash where supported, researched app-local fallback only after platform/retention approval |
| CAND-009 | Move, copy, rename, share and delete | Gallery apps | Pending |
| CAND-010 | Full-screen viewer, zoom and media details | Gallery apps | Pending |
| CAND-011 | Video player controls and playback speed | Gallery apps | Pending |
| CAND-012 | Photo editor: crop, rotate, light, colour and filters | Google, Apple, vivo | Pending |
| CAND-013 | Built-in offline video editor: trim, crop, rotate, resize, overlays/text, filters, audio controls and export; speed, split/join and music mixing need separate validation | Samsung, Xiaomi | Pending; local processing only; exact controls TBD |
| CAND-014 | Collage and slideshow | Google, vivo | Pending |
| CAND-015 | Memories, stories and generated collections | Google, Samsung, Apple | Pending |
| CAND-016 | Smart local categories (screenshots/documents/selfies) | vivo, Google, Apple | Pending |
| CAND-017 | Local intelligent object removal / generative fill (beyond simple background cutout) | Selected competitor devices | Pending; on-device model only; no AI API |
| CAND-018 | Home-screen widget | Samsung | Pending |
| CAND-019 | Photo details and storage info | Xiaomi | Pending |
| CAND-020 | Connected + disconnected operating experience; exact online-only tools still to be defined | User request | Dual-mode direction confirmed; online feature scope Pending |
| CAND-021 | Built-in background removal with local/offline processing | User request | Requested; exact quality/model/device scope Pending |
| CAND-022 | Built-in photo enhancement (basic controls plus possible local low-light/upscale/denoise tools) | User request | Requested; exact tool list/model/device scope Pending |

## Newly captured user requests (2026-12-15)

CAND-020 records the requested online + offline product direction. Core gallery and every approved local tool must still work without network access. The exact connected-mode feature list is open; no generic backend, cloud backup, media upload or AI endpoint is implied.

CAND-021 and CAND-022 record the requested built-in background removal and image enhancement. Treat them as product requests, not implementation approval. Research candidate models, but do not bundle or download a large model, enable a network permission, or promise quality/device support before an explicit model and size decision.

See [On-device image tools research](research/ON_DEVICE_IMAGE_TOOLS.md) for model sizes, licences, benchmark caveats and the small-vs-high-quality trade-off.

CAND-013 remains Pending. Android Media3 Transformer documents local trim, crop, rotate, scale, overlays/effects, audio processing, format conversion and export. Speed-change export, split/join and multi-track music mixing require additional verification. See [Built-in offline video tools research](research/VIDEO_EDITING_TOOLS.md).

CAND-008 — Recently Deleted is now under technical research. Android 11+ MediaStore can move media to trash and restore it with system confirmation; permanent deletion uses a distinct system request. The provider's expiry is typically around 30 days but must be read from DATE_EXPIRES. Older Android fallback may need a verified app-private copy, additional storage and an uninstall-loss warning. Exact behaviour and retention remain Pending. See [Recently Deleted and Trash research](research/RECENTLY_DELETED_AND_TRASH.md).

## Newly captured UI and privacy direction (2026-12-17)

- **UI-001 — Liquid Glass:** user-confirmed visual direction; translucent glass-like surfaces, controlled blur, layered depth and accessible fallback. Detailed tokens and screens remain Phase 2 work. See [UI Design System Direction](decisions/UI_DESIGN_SYSTEM.md).
- **CAND-006/CAND-007 — Hidden album and Private Vault:** private media options have entered discovery. A hidden album is only an in-app visibility feature; a secure vault must use encrypted app-private storage and an Android Keystore-protected key with system authentication. They remain Pending until exact behaviour and recovery are approved. See [Private Vault security research](research/PRIVATE_VAULT_SECURITY.md).

## Recently Deleted feature discovery (2026-12-17)

CAND-008 now covers accidental-deletion protection, local offline recovery and a clearly separate permanent-delete flow. Android 11+ MediaStore has system trash/restore and permanent-delete confirmation requests. Typical system trash expiry is around 30 days, but Leaf Gallery must read the item's actual DATE_EXPIRES rather than assume an exact fixed period. Android versions below API 30 need a separately evaluated app-managed copy/verify/delete fallback; app uninstall and storage cost risks must be visible. No fallback auto-purge period or broad storage permission is approved. See [Recently Deleted and Trash research](research/RECENTLY_DELETED_AND_TRASH.md).

## Required approval filter

For every candidate:
1. Define exact behaviour and acceptance criteria.
2. Confirm it does not call any AI API or remote AI service.
3. Identify Android platform APIs and dependencies required.
4. Record dependency licence, transitive size and network behaviour.
5. For on-device ML, record model size, RAM, CPU/GPU, battery, licensing and device compatibility.
6. Confirm privacy, file mutation, undo and restore behaviour.
7. Assign P0/P1/P2/out of scope only after user approval.

## Hard boundaries

- No API keys, AI APIs, remote AI endpoints or cloud inference from any provider.
- No login, cloud backup or automatic media upload.
- No backend/Firebase/network analytics/ads/telemetry.
- No INTERNET permission or network client until an exact non-AI online feature or model-delivery flow is specified and approved.
- All approved features must work locally/offline.
- No large model bundle/download without explicit approval.
- Competitor features are inspiration, not approval.
