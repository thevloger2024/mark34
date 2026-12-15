# Leaf Gallery — Feature Backlog

**Status:** Research candidates only; none are approved solely by appearing here.

| ID | Candidate feature | Reference inspiration | Status |
|---|---|---|---|
| CAND-001 | Photo/video timeline and date grouping | Google Photos, Apple Photos | Pending |
| CAND-002 | Albums and folder browsing | Samsung, vivo, Xiaomi, POCO | Pending |
| CAND-003 | Favorites and custom sorting | Gallery apps | Pending |
| CAND-004 | Search by name, date, file type and metadata | Google Photos, Apple Photos | Pending |
| CAND-005 | Similar/duplicate media detection | Google Photos, Apple Photos | Pending |
| CAND-006 | Hidden/private album | Samsung, Apple, Xiaomi | Pending |
| CAND-007 | Biometric/device-authenticated private vault | Samsung | Pending |
| CAND-008 | Recently deleted / recycle bin | Gallery apps | Pending |
| CAND-009 | Move, copy, rename, share and delete | Gallery apps | Pending |
| CAND-010 | Full-screen viewer, zoom and media details | Gallery apps | Pending |
| CAND-011 | Video player controls and playback speed | Gallery apps | Pending |
| CAND-012 | Photo editor: crop, rotate, light, colour and filters | Google, Apple, vivo | Pending |
| CAND-013 | Video editor: trim, speed, captions, audio and filters | Samsung, Xiaomi | Pending |
| CAND-014 | Collage and slideshow | Google, vivo | Pending |
| CAND-015 | Memories, stories and generated collections | Google, Samsung, Apple | Pending |
| CAND-016 | Smart local categories (screenshots/documents/selfies) | vivo, Google, Apple | Pending |
| CAND-017 | AI object removal/enhancement | Selected competitor devices | Pending; local model feasibility only |
| CAND-018 | Home-screen widget | Samsung | Pending |
| CAND-019 | Photo details and storage info | Xiaomi | Pending |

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
- No INTERNET permission or network client by default.
- All approved features must work locally/offline.
- No large model bundle/download without explicit approval.
- Competitor features are inspiration, not approval.
