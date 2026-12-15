# 00 — MASTER CONTEXT: MARK 34 / LEAF GALLERY

Build **Leaf Gallery**, an independent native Android gallery application and **MARK 34** project.

## Identity and stack
- Official name: Leaf Gallery.
- Project ID: MARK 34.
- Environment: Google AI Studio Build mode, Android selected.
- Stack: Kotlin + Jetpack Compose.
- Expected project: one Activity and one app module.

## Goal
A lightweight Android gallery that browses and manages photos/videos already stored on the user's phone.

## ABSOLUTE PROHIBITIONS
1. No AI API from ANY provider: Gemini, OpenAI, Anthropic Claude, Groq, OpenRouter, Hugging Face Inference API or any hosted/remote AI inference endpoint.
2. No remote AI processing, remote prompts, cloud image/video understanding, embeddings, semantic AI search or AI-generation endpoint.
3. No API keys, tokens, credentials or secrets in source, build files, assets or APK.
4. No Gemini API, OpenAI API, Claude API, Firebase AI Logic or other AI service integration.
5. No login, sign-up, cloud backup or automatic media uploads.
6. No backend, Firebase, analytics, ads, telemetry, remote config or crash-upload SDKs.
7. No INTERNET permission or runtime network requests by default.
8. All approved features must be built into Leaf Gallery and work locally/offline.
9. On-device ML requires separate approval and model size/performance/device/licensing assessment.
10. Keep size minimal: few dependencies, assets, fonts and native binaries.
11. No Rust, C, C++, JNI or NDK in the AI Studio first-release project.

## AI Studio distinction
AI Studio may use its own model to generate code during development. This does not authorize the finished app to call any AI API or send personal media to any AI provider.

## Android implementation
- Kotlin + Jetpack Compose.
- Use MediaStore/ContentResolver for local media where appropriate.
- Handle OS-version-specific permission, including selected/partial access on Android 14+.
- Re-check permission on app resume.
- Ask only permissions needed by approved features.
- Do not request broad all-files access for a normal gallery.
- Prefer OS/platform capabilities over third-party dependencies.

## Scope/workflow
- Implement only features the user explicitly approved and MARK 34 docs record.
- Do not start implementation during Phase 1.
- Inspect code/docs before changing anything.
- Preserve user data, package identity, signing and unrelated workflows.
- After every task report paths changed, dependencies, permissions, network/API audit, tests and limitations.
- Never claim checks passed unless actually run.

Acknowledge these constraints and wait for an approved task. Do not build the app yet.
