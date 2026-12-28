# 10 — COMMANDS, CHECKS & RULES REFERENCE (MARK 34 / LEAF GALLERY)

Practical copy-paste card for Google AI Studio, Gradle builds, `adb` device testing, static privacy/no-AI-API audits, and Git/PR/CHANGELOG governance.

> **CURRENT REPO STATUS:** MARK 34 is currently **documentation-only** (zero Android source or `gradlew` exists yet). All `./gradlew` and `adb` commands below are **run only AFTER the approved Android project exists**. Until then, every build/runtime check remains **`NOT RUN`**.

Cross-references: [`../docs/WORK_TREE.md`](../docs/WORK_TREE.md) · [`../docs/ACCEPTANCE_CRITERIA.md`](../docs/ACCEPTANCE_CRITERIA.md) · [`../MARK-UNIVERSAL-CHANGE-CONTROL.md`](../MARK-UNIVERSAL-CHANGE-CONTROL.md)

---

## 1. Google AI Studio Do / Never-Do Card

| DO | NEVER DO |
|---|---|
| Paste [`00_MASTER_CONTEXT.md`](00_MASTER_CONTEXT.md) first in every new session. | Do **NOT** ask AI Studio to "add AI features", "add Gemini", or "auto-tag photos with cloud AI". |
| Export via reviewed ZIP (or verified GitHub export if actually shown in UI) into a staging folder outside the active tree, then diff carefully. | Do **NOT** let AI Studio overwrite `docs/`, `prompts/`, `AGENTS.md`, or signing configs blindly. |
| Keep **Kotlin + Jetpack Compose**, 1 Activity, 1 module, offline-first. | Do **NOT** accept `Rust`, `NDK`, `C++`, `JNI`, `Firebase AI Logic`, `Room`, `OpenCV`, or third-party blur libs without explicit approval. |
| Enforce calm **iPhone Photos–inspired Sticky Liquid Glass** (chrome-only blur + crisp fallback). | Do **NOT** accept neon/cluttered UI or per-tile blur inside `LazyVerticalGrid`. |
| Verify every build/test output honestly as `PASS` / `FAIL` / `BLOCKED` / `NOT RUN`. | Do **NOT** accept "I tested it and everything passes" without actual command output or device evidence. |
| Check `merged AndroidManifest.xml`, dependencies, and backup XML after every export. | Do **NOT** trust absence of a raw API key as proof of zero remote calls. |

---

## 2. Gradle Build, Lint, Test & Dependency Commands
*(Run **after** the approved Android project and `gradlew` exist at the app root.)*

```bash
# 1. Clean & compile Kotlin + assemble debug APK
./gradlew clean :app:assembleDebug

# 2. Android Lint + Unit tests
./gradlew :app:lintDebug :app:testDebugUnitTest

# 3. Instrumentation / Compose UI tests (device or emulator connected)
./gradlew :app:connectedDebugAndroidTest

# 4. Release build with R8 & resource shrinking (check exact AGP DSL first)
./gradlew :app:assembleRelease :app:bundleRelease

# 5. Full dependency graph inspection (check for hidden AI/network/Firebase/tracking deps)
./gradlew :app:dependencies --configuration releaseRuntimeClasspath > /tmp/leafgallery_deps.txt
rg -i "firebase|gemini|generativeai|openai|anthropic|groq|openrouter|huggingface|okhttp|retrofit|ktor|volley|crashlytics|analytics|ads|billing|play-services-mlkit|room|appsearch|opencv" /tmp/leafgallery_deps.txt || echo "CLEAN: no flagged dependency hits"

# 6. Exact artifact sizes + SHA-256 (never guess sizes!)
ls -lh app/build/outputs/apk/debug/*.apk app/build/outputs/apk/release/*.apk app/build/outputs/bundle/release/*.aab 2>/dev/null
sha256sum app/build/outputs/apk/release/*.apk app/build/outputs/bundle/release/*.aab 2>/dev/null

# 7. Inspect merged release manifest (permissions, backup rules, exported components)
find app/build/intermediates/merged_manifest -name "AndroidManifest.xml" -exec cat {} + | rg -n "uses-permission|allowBackup|dataExtractionRules|fullBackupContent|exported|provider|service"
```

---

## 3. `adb` Device Install, Offline, Permission & Memory Commands
*(Run **after** debug/release APK exists and a physical Android phone or emulator is attached via USB/Wi-Fi debugging. Replace `<PKG>` with actual generated package name, e.g. `com.leafgallery.app`.)*

```bash
PKG=com.leafgallery.app

# Device & Android API baseline (record exact handset, API, RAM!)
adb devices -l
adb shell getprop ro.product.manufacturer
adb shell getprop ro.product.model
adb shell getprop ro.build.version.release
adb shell getprop ro.build.version.sdk
adb shell cat /proc/meminfo | head -n 3

# Fresh install / clean state
adb install -r app/build/outputs/apk/debug/app-debug.apk
adb shell pm clear "$PKG"

# Inspect actually granted runtime permissions (Android 13–16)
adb shell dumpsys package "$PKG" | rg -A 30 "runtime permissions:"

# Revoke permissions to test denial / resume refresh (adjust to actual API level)
adb shell pm revoke "$PKG" android.permission.READ_MEDIA_IMAGES
adb shell pm revoke "$PKG" android.permission.READ_MEDIA_VIDEO
# API 34+ partial access permission check:
adb shell pm revoke "$PKG" android.permission.READ_MEDIA_VISUAL_USER_SELECTED

# Disable network completely (Airplane mode test — FR-003 / FR-009 / FR-010)
adb shell cmd connectivity airplane-mode enable
# Verify app launch & local browsing offline, then restore afterward:
adb shell am force-stop "$PKG"
adb shell am start -W -n "$PKG/.MainActivity"
# Restore network when done:
adb shell cmd connectivity airplane-mode disable

# Check sensitive-data logging leaks (NEVER paste user filenames/URIs into tickets/logs!)
adb logcat -d --pid="$(adb shell pidof -s "$PKG")" | rg -i "content://|/storage/|/DCIM/|latitude|longitude|gps|exif|query=|api[_-]?key|token|bearer" || echo "CLEAN: no sensitive log pattern matched"

# Measure RAM / Graphics frame pacing (Sticky Liquid Glass scroll check!)
adb shell dumpsys meminfo "$PKG" | head -n 30
adb shell dumpsys gfxinfo "$PKG" reset
# (Scroll timeline rapidly on device for ~10s, then inspect:)
adb shell dumpsys gfxinfo "$PKG" | rg -n "Total frames rendered|Janky frames|50th percentile|90th percentile|95th percentile|99th percentile"

# Verify backup & D2D rule config via PackageManager
adb shell dumpsys package "$PKG" | rg -i "allowBackup|fullBackup|dataExtraction|ALLOW_BACKUP"
```

---

## 4. Static Zero-AI-API, Secret, Permission & Safety Audit (`rg`)
*(Run from repo root or Android app source root. Never print secret values in shared output.)*

```bash
# 1. All-provider AI API & Firebase AI Logic scan
rg -n -i --hidden --glob '!.git' \
  "generativelanguage|aiplatform|gemini|firebase-ai|firebase\.ai|openai|api\.openai|anthropic|claude|groq|openrouter|huggingface|hf\.co|replicate|mistral|cohere|together\.ai|fireworks\.ai" \
  app/ src/ build.gradle* settings.gradle* gradle/ 2>/dev/null || echo "OK: no Android source matched / clean"

# 2. Network / Backend / Telemetry / Tracking scan
rg -n -i --hidden --glob '!.git' \
  "INTERNET|okhttp|retrofit|ktor|volley|HttpURLConnection|URLConnection|WebView|firebase|crashlytics|analytics|admob|gms\.ads|sentry|amplitude|mixpanel|telemetry" \
  app/ src/ build.gradle* settings.gradle* 2>/dev/null || echo "OK: no matches"

# 3. Secrets / Keys pattern scan (report filenames/line numbers ONLY — never leak real values!)
rg -l -i --hidden --glob '!.git' \
  "(AIza[0-9A-Za-z_-]{20,}|sk-[A-Za-z0-9]{20,}|hf_[A-Za-z0-9]{20,}|gsk_[A-Za-z0-9]{20,}|PRIVATE KEY|API_KEY\s*=|SECRET\s*=|storePassword|keyPassword)" \
  . 2>/dev/null || echo "OK: no secret patterns matched"

# 4. Dangerous Android media / storage / SQL / privacy shortcuts
rg -n -i \
  "MANAGE_EXTERNAL_STORAGE|MANAGE_MEDIA|ACCESS_MEDIA_LOCATION|\.nomedia|file://|rawQuery|execSQL|Log\.(d|i|v|w|e)" \
  app/src/ 2>/dev/null || echo "OK: no Android source present or clean"

# 5. Native code / Rust / NDK / unapproved DB or blur libs check
find . -maxdepth 5 \( -name "*.rs" -o -name "Cargo.toml" -o -name "CMakeLists.txt" -o -name "*.cpp" -o -name "*.so" -o -name "*.tflite" -o -name "*.onnx" -o -name "*.litert*" \) -not -path "./.git/*"
```

---

## 5. Git Consolidated Branch, PR & `docs/CHANGELOG.md` Workflow
Follow [`../MARK-UNIVERSAL-CHANGE-CONTROL.md`](../MARK-UNIVERSAL-CHANGE-CONTROL.md) and [`../docs/WORK_TREE.md`](../docs/WORK_TREE.md):

- **One consolidated branch & PR** per coherent change batch (reuse an existing open matching PR; never one PR per file or tiny edit).
- **Never** push directly to protected `main` or force-push/rewrite history.
- **One canonical append-only audit register:** [`../docs/CHANGELOG.md`](../docs/CHANGELOG.md) — never create a second changelog and never edit/delete historical entries.
- **Required CHANGELOG fields:** `MARK34-YYYYMMDD-NN`, date/time in IST (`+05:30`), requester/approval, actor/tool, status, reason/plan/acceptance criteria, before → after, exact files, protected-workflow & security impact, branch/commit/PR, checks (`PASS`/`FAIL`/`NOT RUN`), deployment (`NONE` / `NOT RUN` for docs-only or local builds), owner approval, rollback, and remaining risks.

```bash
# Start of coherent batch: confirm repo, branch & clean status
git remote -v
git status -sb
git branch --show-current

# Create one consolidated branch (only when starting a new batch)
git checkout -b docs/mark34-short-batch-name-YYYYMMDD

# Review full diff before staging / committing (never commit secrets, APKs, or private media!)
git status
git diff --stat

# Inspect branch log & PR status via gh (one repo per PR)
git log -n 5 --oneline
gh pr list --state open
```
