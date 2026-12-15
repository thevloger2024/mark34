# MARK 34 — Google AI Studio Prompt Tree

## Hierarchy

```text
PROMPT ROOT — 00_MASTER_CONTEXT.md
│
├── 01_READ_ONLY_PROJECT_AUDIT.md
│   └── Inspect only; no edits
├── 02_ANDROID_BASELINE.md
│   └── Minimal Kotlin/Compose app after approval
├── 03_FEATURE_IMPLEMENTATION_TEMPLATE.md
│   └── One approved FR per prompt
├── 04_LOCAL_PRIVACY_AUDIT.md
│   └── All-provider AI API, network, permission and data audit
├── 05_TESTING_AND_RELEASE_AUDIT.md
│   └── Build/lint/tests/offline/device checks
└── 06_SIZE_OPTIMIZATION.md
    └── R8, resource shrinking and measured APK/AAB size
```

## Mandatory execution order

1. Select Android in AI Studio Build mode.
2. Apply the master context.
3. Run read-only audit before edits/import.
4. Wait for Phase 1 scope, Phase 2 UX and Phase 3 architecture approvals.
5. Implement one approved feature ID at a time.
6. Run privacy and tests after major changes.
7. Optimize and measure the release artifact.

## Rules embedded in every prompt

- No AI API from any provider: Gemini, OpenAI, Claude, Groq, OpenRouter, Hugging Face Inference API or any hosted AI inference endpoint.
- No remote AI processing, image/video/prompt upload, API key, token or secret.
- No backend, Firebase, account, cloud backup, analytics, ads or telemetry.
- No INTERNET permission/network calls by default.
- Approved features run locally/offline inside Leaf Gallery.
- On-device ML requires separate approval and model size/device assessment.
- No Rust/NDK for first AI Studio release.
- Preserve user data, project identity and unrelated workflows.
- Report changed files, dependencies, permissions, tests and limitations.

## Prompt files

- [00 Master context](../prompts/00_MASTER_CONTEXT.md)
- [01 Read-only audit](../prompts/01_READ_ONLY_PROJECT_AUDIT.md)
- [02 Android baseline](../prompts/02_ANDROID_BASELINE.md)
- [03 Feature template](../prompts/03_FEATURE_IMPLEMENTATION_TEMPLATE.md)
- [04 Privacy audit](../prompts/04_LOCAL_PRIVACY_AUDIT.md)
- [05 Testing/release](../prompts/05_TESTING_AND_RELEASE_AUDIT.md)
- [06 Size optimization](../prompts/06_SIZE_OPTIMIZATION.md)
