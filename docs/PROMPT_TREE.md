# MARK 34 — Google AI Studio Prompt Tree

## Hierarchy

```text
PROMPT ROOT — 00_MASTER_CONTEXT.md
│
├── 01_READ_ONLY_PROJECT_AUDIT.md
│   └── Inspect only; no edits
├── 02_ANDROID_BASELINE.md
│   └── Minimal Kotlin/Compose shell after phase approval
├── 03_FEATURE_IMPLEMENTATION_TEMPLATE.md
│   └── One approved requirement per prompt
├── 04_LOCAL_PRIVACY_AUDIT.md
│   └── API key, network, manifest and data-flow audit
├── 05_TESTING_AND_RELEASE_AUDIT.md
│   └── Build, lint, tests and physical-device checks
└── 06_SIZE_OPTIMIZATION.md
    └── R8, resource shrinking and measured package size
```

## Execution order

1. Select Android in AI Studio Build mode.
2. Read `00_MASTER_CONTEXT.md` first.
3. Run the read-only audit before any imported project edits.
4. Do not run implementation prompts until Phase 1 scope, Phase 2 UX and Phase 3 architecture are approved.
5. Use the feature template for one approved requirement at a time.
6. Run local privacy and testing audits after each significant milestone.
7. Optimize and measure the release artifact at the end.

## Required prompt rules

- No API keys, runtime APIs, server, network, INTERNET permission, Firebase, Gemini API, account, cloud backup, analytics, ads or telemetry.
- All approved features must work locally/offline.
- No unapproved feature generation.
- No Rust/NDK in the AI Studio first release.
- No large ML model bundled or downloaded without explicit approval.
- Preserve files, user data, package identity and unrelated workflows.
- Report changed paths, dependencies, permissions, tests and limitations after every task.

## Prompt files

- [00 Master context](../prompts/00_MASTER_CONTEXT.md)
- [01 Read-only project audit](../prompts/01_READ_ONLY_PROJECT_AUDIT.md)
- [02 Minimal Android baseline](../prompts/02_ANDROID_BASELINE.md)
- [03 One-feature template](../prompts/03_FEATURE_IMPLEMENTATION_TEMPLATE.md)
- [04 Local privacy audit](../prompts/04_LOCAL_PRIVACY_AUDIT.md)
- [05 Testing and release audit](../prompts/05_TESTING_AND_RELEASE_AUDIT.md)
- [06 Size optimization](../prompts/06_SIZE_OPTIMIZATION.md)
