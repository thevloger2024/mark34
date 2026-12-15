# 01 — READ-ONLY PROJECT AUDIT

Inspect the Leaf Gallery project and its MARK 34 documentation.

**READ ONLY.** Do not create/edit/delete/move files or change Gradle, manifest, package identity, signing, Firebase or workflows.

**Explicitly verify that NO AI API of ANY provider is used.** This includes Gemini, OpenAI, Anthropic Claude, Groq, OpenRouter, Hugging Face Inference API and all hosted/remote AI endpoints.

Report:
1. Complete file tree.
2. Kotlin, Compose and Android Gradle Plugin versions.
3. Every manifest permission, especially INTERNET and media access.
4. Direct/transitive dependencies and native libraries.
5. All AI API clients/endpoints and remote inference call paths.
6. Firebase AI Logic, Firebase Auth, Firestore, Cloud Storage, backend, analytics, ads, telemetry and crash upload.
7. Any API keys/tokens/secrets found (path and type only; never print values).
8. Build variants and test tasks.
9. APK/AAB size if an artifact exists.
10. Differences from MARK 34 requirements and planned tree.

Do not fix anything. Return PASS/FAIL/BLOCKED/NOT RUN per area and the safest next step.
