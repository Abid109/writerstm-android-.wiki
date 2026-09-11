## Important Directories

### `.github/workflows/`

Contains the GitHub Actions workflows used to automate the project.

Main workflows:

- `build-apk.yml` — builds the Android APK
- `deploy-pages.yml` — deploys the website to GitHub Pages

### `app/`

Contains the Android application source code and configuration.

Important files include:

- `app/build.gradle` — Android build configuration
- `app/proguard-rules.pro` — ProGuard/R8 configuration

### `app/src/main/`

Contains the main Android application files.

### `app/src/main/assets/`

Contains web assets packaged inside the Android application.

Main file:

- `index.html` — web application bundled with the Android app

### `app/src/main/java/`

Contains the Android Java source code.

Main application class:

- `MainActivity.java` — Android activity responsible for the application interface

### `app/src/main/res/`

Contains Android resources.

Important resource directories include:

- `drawable/` — application graphics and launcher icon
- `values/` — styles and other XML resources

### `web/`

Contains the standalone web version of Writerstm Stream.

Main file:

- `index.html` — main website entry point

### Root Directory

Important root-level files include:

- `build.gradle` — root Gradle configuration
- `settings.gradle` — Gradle project settings
- `LICENSE` — project license and usage terms
- `SECURITY.md` — security policy and vulnerability reporting information