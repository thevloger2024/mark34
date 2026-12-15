# 04 — LOCAL-ONLY PRIVACY AND NO-AI-API AUDIT

READ ONLY. Do not modify files.

Inspect:
- AndroidManifest permissions and exported components.
- Direct and transitive Gradle dependencies and native libraries.
- AI API providers/endpoints: Gemini, OpenAI, Anthropic Claude, Groq, OpenRouter, Hugging Face Inference and equivalent hosted AI services.
- API keys, tokens and secrets (never print values).
- Firebase AI Logic, Firebase Auth, Firestore, Cloud Storage and backend integrations.
- HTTP clients, WebViews, remote URLs, background workers and uploads.
- Analytics, ads, telemetry, remote config and crash-reporting/upload SDKs.
- Local media copies, thumbnails, database/index/cache and backup rules.
- Media permission and URI lifecycle.

Important:
- No raw API key does not mean offline. Any hosted AI service call is prohibited.
- Check INTERNET permission and real network call paths.
- Check whether photos, videos, thumbnails, metadata, embeddings or prompts leave the device.
- Identify any remote model or server dependency.

Return findings with file path, evidence, severity and recommended action. Mark PASS only with evidence. Do not fix findings in this prompt.
