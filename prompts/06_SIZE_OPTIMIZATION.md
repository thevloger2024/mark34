# 06 — APP SIZE OPTIMIZATION

Optimize the Leaf Gallery release artifact without removing approved functionality.

Measure first:
- Debug APK size.
- Release APK size.
- AAB size if built.
- Installed size where available.
- Largest DEX/resources/assets/native libraries.

Inspect dependencies, transitive dependencies, unused resources, demo media, fonts, duplicate assets, native libraries and bundled ML models.

Rules:
- Keep Kotlin/Compose; no Rust/NDK.
- Enable R8 optimization and resource shrinking in the release build using the correct Android Gradle Plugin DSL.
- Remove only proven unused items; preserve required reflection/Compose/serialization/platform code.
- Prefer vector assets for simple icons.
- No large model bundle or model download without approval.
- No API keys, remote API clients, Firebase or Internet permission.
- Rebuild and rerun relevant tests after optimization.

Report before/after sizes, saved bytes/percentage, dependency/resource changes, test results and remaining size contributors. Never invent size numbers.
