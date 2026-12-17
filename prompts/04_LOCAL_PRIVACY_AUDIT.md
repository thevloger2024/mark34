# 04 — PRIVACY, ONLINE/OFFLINE AND NO-AI-API AUDIT

READ ONLY. Do not modify files.

**Mandatory rule: NO AI API from any provider.** Check every hosted/remote AI integration, including Gemini, OpenAI, Anthropic Claude, Groq, OpenRouter, Hugging Face Inference and equivalent providers. No AI API key, token, remote model endpoint, cloud inference, remote embedding or AI media upload is permitted.

Inspect:
- AndroidManifest permissions and exported components.
- Direct/transitive Gradle dependencies and native libraries.
- AI API providers/endpoints and remote inference code paths.
- API keys, tokens and secrets (never print secret values).
- Firebase AI Logic, Firebase Auth, Firestore, Cloud Storage and backend.
- HTTP clients, WebViews, remote URLs, background workers and uploads.
- Analytics, ads, telemetry, remote config and crash-reporting/upload SDKs.
- Local media copies, thumbnails, database/index/cache and backup rules.
- Recently Deleted/Trash state, MediaStore IS_TRASHED and DATE_EXPIRES use, MATCH_ONLY query, Restore flow and createDeleteRequest/system confirmation.
- Any pre-API-30 app-managed trash copy/verify/delete flow, checksums, low-storage failure handling, uninstall data loss and retention/purge policy.
- Media permission and URI lifecycle.

Important:
- No raw API key does not mean offline. Any hosted AI service call is prohibited.
- Check INTERNET permission and actual network call paths against the exact user-approved non-AI online feature allowlist. Online/offline operation is requested, but unspecified network behaviour is not allowed.
- Confirm core gallery and every approved local editing/ML tool still work with network disabled.
- Verify no photo, video, thumbnail, metadata, embedding or prompt is sent off-device.
- Identify any remote service/server dependency; reject AI APIs, remote inference, media/thumbnail/metadata upload, cloud backup, analytics, ads and telemetry.
- If a model is downloaded, verify user action, exact download URL, file size, checksum, licence, storage lifecycle, interrupted-download handling and offline inference after download.

Return findings with file path, evidence, severity and recommended action. Mark PASS only with evidence. Do not fix findings in this prompt.
