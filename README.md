# Jimyyy OFC GGB

Public repository for the Jimyyy OFC GGB Android app.

## Automatic APK build

This repository includes a GitHub Actions workflow at `.github/workflows/build-android.yml`.

After the **complete Android Studio source project** is uploaded to the repository root (including `gradlew`, `settings.gradle` or `settings.gradle.kts`, root Gradle build file, and the `app/` module), open **Actions → Build Jimyyy OFC GGB APK → Run workflow**.

A successful run creates a downloadable artifact named **Jimyyy-OFC-GGB-debug-apk**.

The workflow currently builds a debug APK. It does not sign a production release APK.

## Important

- `ebolkpgs.zip` is an app/archive file, not a complete editable Android Studio project.
- Splitting that archive into smaller ZIP files does not turn it into Android source code.
- The workflow intentionally stops with a clear error until the original Android Studio project is present.
- Do not commit signing keys, passwords, API keys, or other secrets.

## Branding target

- App name: **Jimyyy OFC GGB**
- Launcher icon: user's supplied lion logo
- Scope: branding changes while preserving existing app functionality
