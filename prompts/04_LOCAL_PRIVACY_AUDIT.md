# 04 — LOCAL-ONLY PRIVACY AND NETWORK AUDIT

Perform an audit without modifying files.

Inspect AndroidManifest permissions/exported components, Gradle dependencies and transitive dependencies, Firebase/Google configuration, API keys/secrets/tokens, network clients/WebViews/URLs, Gemini/Firebase AI Logic/App Check/Firestore/Auth/Cloud Storage, analytics/ads/telemetry/crash reporting, background jobs, local databases/cache and backup rules.

Rules:
- Never print secret values.
- Do not assume "no raw API key" means "offline"; Firebase AI Logic and other remote services still make remote calls.
- Check INTERNET permission and actual network calls.
- Check whether user media is copied to cache and whether app backups include it.
- Identify features requiring server or remote models.

Return findings with path, evidence, severity and recommended action. Mark PASS only with evidence. Do not fix findings until separately instructed.
