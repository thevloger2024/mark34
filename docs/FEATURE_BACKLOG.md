# Leaf Gallery — Feature Backlog

**Status:** Research candidates only; not approved for implementation.  
**Rule:** Only the five requirements in [Product Requirements](PRODUCT_REQUIREMENTS.md) are currently confirmed.

| ID | Candidate feature | Reference inspiration | User decision |
|---|---|---|---|
| CAND-001 | Photo/video timeline with date grouping | Google Photos, Apple Photos | Pending |
| CAND-002 | Albums and folder browsing | Samsung, vivo, Xiaomi, POCO | Pending |
| CAND-003 | Favorites and custom sorting | Multiple gallery apps | Pending |
| CAND-004 | Search by name, date, type and metadata | Google Photos, Apple Photos | Pending |
| CAND-005 | Similar/duplicate media detection | Google Photos, Apple Photos | Pending |
| CAND-006 | Hidden/private album | Samsung, Apple, Xiaomi | Pending |
| CAND-007 | Biometric/device-authenticated private vault | Samsung-style private media experience | Pending |
| CAND-008 | Recently deleted / recycle bin | Multiple gallery apps | Pending |
| CAND-009 | Move, copy, rename and delete media | Android gallery/file-management apps | Pending |
| CAND-010 | Full-screen photo viewer with zoom and details | Multiple gallery apps | Pending |
| CAND-011 | Video player controls and playback speed | Multiple gallery apps | Pending |
| CAND-012 | Photo editor: crop, rotate, light, colour and filters | Google Photos, Apple Photos, vivo | Pending |
| CAND-013 | Video editor: trim, speed, captions, audio and filters | Samsung, Xiaomi | Pending |
| CAND-014 | Collage and slideshow | Google Photos, vivo | Pending |
| CAND-015 | Memories, stories or automatically generated collections | Google Photos, Samsung, Apple | Pending |
| CAND-016 | Smart categories (screenshots, documents, selfies, etc.) | vivo, Google Photos, Apple Photos | Pending |
| CAND-017 | AI object removal or enhancement | Selected Google/Samsung/Apple devices | Pending |
| CAND-018 | Home-screen widget | Samsung-style gallery widget | Pending |
| CAND-019 | Photo details and storage information | Xiaomi and other galleries | Pending |

## Approval workflow

For every candidate the user chooses:
1. Move it to confirmed requirements with a stable requirement ID.
2. Define exact expected behaviour and edge cases.
3. Define local-only/privacy implications.
4. Add acceptance criteria and tests.
5. Record the approval in [Decisions](DECISIONS.md) and [Change Log](CHANGELOG.md).

## Constraints

- Cloud sync, cloud backup, account login and automatic uploads are excluded by the confirmed project requirements.
- AI features must be evaluated for on-device processing. A feature that requires sending personal media to a remote AI service does not fit the current privacy boundary unless the user explicitly changes that requirement.
- Device/OEM-specific features must not be promised as universally available on every Android phone.
