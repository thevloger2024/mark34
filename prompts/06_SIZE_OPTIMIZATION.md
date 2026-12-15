# 06 — APP SIZE OPTIMIZATION

Optimize the Leaf Gallery release artifact without removing approved functionality.

Measure first:
- Debug APK, release APK and AAB sizes.
- Installed size where available.
- Largest DEX, assets, resources, ML models and native libraries.

Inspect dependency graph, transitive libraries, unused resources, duplicate assets, fonts, demo media, models and native binaries.

Rules:
- Kotlin + Compose; no Rust/NDK.
- No AI API of any provider or hosted AI model.
- No keys, network clients, Firebase or INTERNET permission.
- Avoid large local models unless separately approved.
- Enable R8/code/resource optimization for release using the actual AGP version DSL.
- Remove only proven unused dependencies/resources; preserve required reflection, Compose and Android entry points.
- Prefer platform APIs and simple/vector assets.
- Rebuild and rerun relevant tests after optimization.

Report actual before/after sizes, saved bytes/percentage, changed dependencies/resources, test results and remaining size contributors. Never invent size values.
