# MARK 34 — Project Rules

These rules apply to every Leaf Gallery change in this repository.

## A. Project isolation
1. MARK 34 is Leaf Gallery. Keep all code, plans, assets, credentials, workflows and releases separate from all other MARK projects.
2. Do not modify any other MARK repository, website, service, workflow or deployment.
3. Verify repository owner, name and branch before every write.
4. Do not delete or overwrite user data or unrelated files.

## B. Preserve workflows
1. Preserve existing workflows; do not replace them for unrelated reasons.
2. Make the smallest change satisfying an approved requirement.
3. Do not change signing, package identity, deployment or external integration without approval.
4. Inspect existing files and documentation before modifying them.

## C. Documentation source of truth
1. Maintain README, master plan, Phase 1 plan, file tree, plan tree, prompt tree, requirements, backlog, rules, decisions and change log.
2. Update the correct existing document rather than making duplicates.
3. Label confirmed requirements, candidates, assumptions and completed work distinctly.
4. Record changed file paths, rationale, actor and commit SHA.

## D. No API keys, remote APIs or cloud services
1. The installed app must not require API keys, secrets, tokens, remote APIs, server functions or cloud services.
2. Do not integrate Gemini API, Firebase AI Logic, App Check, Firestore, Firebase Authentication, Cloud Storage or remote AI by default.
3. Do not add analytics, ads, telemetry, crash upload, remote config or tracking SDKs.
4. Do not declare `android.permission.INTERNET` or perform network requests by default.
5. A change to any of these constraints requires explicit user approval and an entry in DECISIONS.md.
6. Google AI Studio may use Gemini while generating source code; that development-time tool use must not add runtime AI calls to Leaf Gallery.

## E. Built-in/local features
1. Approved features must be in Leaf Gallery and work on-device/offline.
2. Android platform APIs may be used for media access, permission, biometric authentication and system share flows where approved.
3. No feature may silently depend on an external installed app, website, paid subscription or remote service.
4. Evaluate any third-party dependency for necessity, licence, binary size, transitive dependencies and network behaviour.
5. Do not bundle or download large ML models without documenting size/runtime impact and receiving user approval.

## F. Technology and app size
1. Use Kotlin and Jetpack Compose for the Google AI Studio native Android workflow.
2. Do not use Rust/NDK/native-code modules in the AI Studio generated first release; the documented Android workflow does not support NDK/native code.
3. Keep one Android app module and single-activity structure unless a documented platform change or user-approved requirement demands otherwise.
4. Minimize dependencies, assets, fonts, bundled resources and native binaries.
5. Enable release optimization/code shrinking and resource shrinking using the correct Android Gradle Plugin DSL.
6. Measure and report actual debug/release APK or AAB size; do not invent a size target or claim a size before a build.

## G. Android privacy and media permissions
1. Request only the permissions required by approved features.
2. Handle denial, selected/partial media access, permission changes, revocation and app resume.
3. Prefer MediaStore/ContentResolver or other platform-supported APIs; do not request broad all-files access without a distinct approved use case.
4. Audit manifest, dependencies, backup rules, caches and network behaviour before release.

## H. Engineering and quality
1. Prefer maintainable, testable and platform-supported Android code.
2. Run build, lint, unit and relevant instrumentation tests before claiming success.
3. Test on the supported Android version/device matrix.
4. Report checks as PASS, FAIL, BLOCKED or NOT RUN.
5. Do not call an APK/AAB ready until the exact artifact is installed and smoke-tested.

## I. Phase and prompt gates
1. Phase 1 is requirements discovery and scope approval, not app implementation.
2. Do not run implementation prompts before first-release scope and required architecture gates are approved.
3. Each AI Studio prompt must state its allowed scope, forbidden changes, tests and reporting requirements.
4. The agent must inspect before editing and report every changed file.
