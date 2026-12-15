# 🍃 Leaf Gallery

**Project ID:** MARK 34  
**Platform:** Android  
**Official project name:** Leaf Gallery (locked)  
**Development workspace:** Google AI Studio  
**Repository:** https://github.com/thevloger2024/mark34  
**Default branch:** `main`  
**Current stage:** Phase 1 — Requirements discovery

Leaf Gallery is a privacy-first Android gallery application for browsing and managing photos and videos already stored on the user's device.

## Confirmed product requirements

1. Ask the user for the appropriate permission to access local photos and videos.
2. Display the accessible local photos and videos inside the app.
3. Operate on the user's device/local storage; no account is required.
4. No login or sign-up.
5. No cloud backup; user media must remain on the phone and must not be automatically uploaded.

Only the requirements above are confirmed so far. Ideas gathered from Google Photos, Samsung Gallery, Apple Photos, vivo Albums, Xiaomi Gallery and POCO Gallery are research candidates, not approved product requirements.

## Non-negotiable project boundaries

- Leaf Gallery is **MARK 34** and must remain separate from every other MARK project.
- Do not modify another MARK project's repository, files, services, workflows or deployment settings.
- Preserve existing workflows; do not introduce unrelated changes.
- Read the relevant documentation before changing project files.
- Keep requirements, plans, decisions, project rules and change history in this repository.
- Run the applicable build, lint and tests before declaring an implementation or release verified.
- Do not claim that privacy or security is guaranteed; verify permissions, storage, network access and dependencies.

## Documentation

- [Master plan](docs/MASTER_PLAN.md)
- [Phase 1 — Requirements discovery plan](docs/PHASE_1_PLAN.md)
- [Product requirements](docs/PRODUCT_REQUIREMENTS.md)
- [Feature backlog — candidates, not approved](docs/FEATURE_BACKLOG.md)
- [Project rules](docs/PROJECT_RULES.md)
- [Architecture and product decisions](docs/DECISIONS.md)
- [Change log](docs/CHANGELOG.md)
- [Android media-access research](docs/research/ANDROID_MEDIA_ACCESS.md)

## Current status

Phase 0 documentation baseline is established. The Phase 1 plan is ready, but requirements discovery is not yet complete. No Android application implementation or tests are claimed. The first-release scope must be approved before Phase 2 UX design begins.

## Repository identity note

During the initial connection check, the repository URL/name changed from `mark32` to `mark34` while GitHub returned the same repository ID (**1497761562**); the only existing file was a README containing `# mark32`. The repository is now being treated as the MARK 34 / Leaf Gallery repository according to the current project instruction. This note preserves the audit trail; it does not imply that MARK 32 and MARK 34 are the same project.
