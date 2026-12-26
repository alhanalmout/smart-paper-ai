# Smart Paper AI

An Android app that captures worksheets, solves academic questions, and syncs
study sessions across devices.

## Repository layout

- `app/src/main/java/com/example/` — Kotlin application code, grouped by feature:
  AI, authentication, camera, data, diagnostics, domains, orchestration,
  processing pipeline, presentation, tools, UI, verification, and view models.
- `app/src/main/res/` — Android UI resources, images, fonts, and app icons.
- `app/src/test/` and `app/src/androidTest/` — local unit and instrumented tests.
- `gradle/` and the root Gradle files — build configuration and dependency versions.
- `firestore.rules`, `firebase.json`, and `firestore.test.js` — Firebase/Firestore
  configuration, access rules, and rule tests.
- `public/assets/` — project reference assets.

## Build and test

Requires a compatible JDK and Android SDK. Run the local unit tests with:

```sh
./gradlew testDebugUnitTest
```
