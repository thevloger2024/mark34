# Leaf Gallery — Feature Backlog

**Status:** Research candidates only; not approved for implementation.  
**Rule:** Confirmed requirements and constraints live in [Product Requirements](PRODUCT_REQUIREMENTS.md).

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
| CAND-017 | AI object removal or enhancement | Selected Google/Samsung/Apple devices | Pending; local model feasibility required |
| CAND-018 | Home-screen widget | Samsung-style gallery widget | Pending |
| CAND-019 | Photo details and storage information | Xiaomi and other galleries | Pending |

## Mandatory implementation filter for every candidate

Before a candidate can be approved:
1. Define exact user-visible behaviour and acceptance criteria.
2. Confirm it can operate on-device/offline without API keys or remote APIs.
3. Identify Android platform APIs or libraries needed.
4. Record dependency and transitive dependency size.
5. If it needs an ML model, record model file size, RAM, battery, hardware compatibility and licensing; obtain user approval before bundling/downloading.
6. Confirm privacy and media-file side effects.
7. Assign P0/P1/P2 or Out of scope after user approval.

## Current hard constraints

- No login, signup, cloud sync, cloud backup or automatic media upload.
- No API keys, Gemini API, Firebase AI Logic, App Check, Firestore, Auth, Cloud Storage or remote services.
- No INTERNET permission or network requests by default.
- All approved features must be built into Leaf Gallery and run locally/offline.
- Keep package size minimal; no unapproved bundled ML models.
- Competitor features are inspiration only; user approval is required.

## Approval workflow

For each approved feature:
1. Move it from candidate status and assign a stable FR ID.
2. Define behaviour, edge cases, privacy, offline feasibility and size impact.
3. Add acceptance criteria.
4. Record the decision and change log.
