# 03 — ONE APPROVED FEATURE IMPLEMENTATION TEMPLATE

Implement exactly one approved Leaf Gallery requirement.

**Requirement ID:** [FR-XXX]  
**Approved title:** [TITLE]  
**Approved behaviour and acceptance criteria:** [PASTE FROM docs/PRODUCT_REQUIREMENTS.md]  
**Out of scope:** [LIST]

Rules:
- Read existing code before editing.
- Make the smallest compatible change.
- Use Kotlin + Compose and the existing single-module project.
- Keep media and feature processing local/offline.
- No API keys, remote APIs, Internet permission, Firebase, Gemini API, analytics, ads, telemetry or cloud services.
- No Rust/NDK/native code.
- No new dependency without explaining necessity, size and network behaviour.
- Preserve user data, package identity and unrelated workflows.
- Handle permission denial/partial access and lifecycle where relevant.
- Add/update tests for the approved behaviour.
- Do not implement another feature in the same task.

Report changed files, dependencies, permissions, data effects, offline/API audit, actual build/test results and known limitations.
