# MOJO PLUS — Android starter project

This is a **native Android WebView shell** for the MOJO PLUS interface. It is a real Android project structure, but it is **not yet a functioning Minecraft Java launcher**.

## What is included
- Android app module (Java)
- Main activity and manifest
- Local interface bundled in `app/src/main/assets/index.html`
- Basic navigation between prototype panels

## What is not included yet
- Minecraft Java runtime / native libraries
- Microsoft account authentication
- Minecraft version and asset downloader
- Game process launch and log handling
- Mod installation or actual performance controls
- Discord Rich Presence

## Build
Open this folder as a project in an Android development environment that supports Android Gradle Plugin 8.6.1 and Gradle 8.7, with Android SDK 35 installed. Let Gradle sync, then build the debug APK.

A phone-only IDE may require installing its compatible JDK/SDK components first. If it cannot sync this project, share the exact error screenshot; do not randomly change Gradle versions.

## Important
Minecraft runtime integration is a substantial next step. Use only a runtime/launcher codebase whose licence permits your intended use, preserve required notices, and follow official account/authentication requirements. Do not collect or store Microsoft passwords yourself.


## GitHub Actions build
A workflow is included at `.github/workflows/android.yml`. Upload the project contents to your own GitHub repository, then open **Actions** and run **Build MOJO PLUS Android APK** (or push to the `main` branch). The workflow uploads a debug APK as an artifact when the build succeeds.

This only builds the current Android shell. It does not add Minecraft runtime, account sign-in, game downloading, game launching, mods, or Discord integration.
