# MARK 34 — Contributor Instructions

Read `MARK-UNIVERSAL-CHANGE-CONTROL.md`, `PROJECT_SAFETY_RULES.md`, `docs/PROJECT_RULES.md`, `docs/MASTER_PLAN.md` and the relevant feature research/acceptance docs before any change.

- MARK 34 is Leaf Gallery only. Do not mix its source, plans or assets with another MARK project or import MARK 32/Class Hub material.
- Preserve its privacy-first, local-media purpose: no login, AI API, cloud backup, automatic upload, analytics, ads or telemetry; no INTERNET permission/network client by default.
- Treat unapproved feature candidates and unresolved Phase 1 requirements as pending. Do not silently approve features, permissions, libraries, models, database, online services or release scope.
- Before implementing an idea/requirement, update the authoritative plan/backlog/decision and acceptance criteria.
- Use one consolidated branch/PR per coherent change batch; reuse an existing matching PR. Do not create PRs per file or tiny changes. A GitHub PR cannot span independent repositories.
- Preserve the existing canonical `docs/CHANGELOG.md` as the sole append-only audit register; do not create another changelog.
- Run appropriate Gradle build, lint, unit/UI tests, offline/network-disabled tests, permission/revocation tests, performance and real-device checks. Report PASS/FAIL/NOT RUN honestly.
- No production release, signing, permissions, network exception, data migration, destructive file operation or external integration without the approval required by project rules.
- Never commit secrets, private media, device data or signing materials.
