# MARK 34 — Project Rules

These rules apply to every Leaf Gallery change in this repository.

## A. Project isolation
1. MARK 34 is Leaf Gallery. Do not mix its code, plans, credentials, assets, workflows or releases with any other MARK project.
2. Do not modify MARK 1, 3, 4, 16, 31, 32, 33 or any other project while working on MARK 34.
3. Verify repository owner, repository name and branch before every write operation.

## B. Preserve workflows
1. Do not break or replace existing workflows for unrelated reasons.
2. Do not delete deployments, branches, files, assets or data unless the user explicitly asks and the impact is understood.
3. Do not change login/authentication, signing, package identity, release channels or external integrations without explicit approval.
4. Make the smallest change that satisfies the approved requirement.

## C. Documentation as source of truth
1. Inspect the existing relevant documentation before editing.
2. Update the correct existing document rather than creating duplicate documents.
3. Keep the requirements, master plan, feature backlog, decisions and changelog current.
4. Distinguish confirmed requirements, proposals, assumptions and completed work.
5. Record file paths, rationale and commit identifiers in the change history.

## D. Privacy-first product rules
1. Local media remains on the phone; no cloud backup and no automatic media uploads.
2. No login or sign-up.
3. Request only the Android permissions needed for approved functionality.
4. Handle denial, partial media selection, permission revocation and app resume correctly.
5. Audit network permissions, SDKs, analytics, ads and dependencies before release.
6. Never make absolute security claims. Document the threat model, verification scope and known limitations.

## E. Engineering and release quality
1. Prefer maintainable, testable Android architecture and platform-supported APIs.
2. Do not add a dependency without documenting why it is needed and reviewing its privacy/network behaviour.
3. Run the available build, lint, unit and relevant instrumentation checks before claiming success.
4. Test permission and media behaviour across the supported Android-version matrix.
5. Do not declare an APK/AAB release-ready until the exact artifact has been installed and smoke-tested.
6. Report checks honestly: PASS, FAIL, BLOCKED or NOT RUN.

## F. Change log
Every meaningful change must be recorded in [CHANGELOG.md](CHANGELOG.md), including the responsible tool/AI or human when known, files changed, reason, checks and commit SHA.

## G. Scope approval
Research findings and feature ideas are not implementation permission. Promote candidates to confirmed requirements only after the user approves them.
