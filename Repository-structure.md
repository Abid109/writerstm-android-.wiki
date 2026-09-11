# Repository Structure

The project is organized into a web application and an Android application.

```text
writerstm-android/
│
├── .github/
│   └── workflows/
│       ├── build-apk.yml
│       └── deploy-pages.yml
│
├── app/
│   ├── build.gradle
│   ├── proguard-rules.pro
│   │
│   └── src/
│       └── main/
│           ├── AndroidManifest.xml
│           │
│           ├── assets/
│           │   └── index.html
│           │
│           ├── java/
│           │   └── com/
│           │       └── writerstm/
│           │           └── stream/
│           │               └── MainActivity.java
│           │
│           └── res/
│               ├── drawable/
│               │   └── ic_launcher.png
│               │
│               └── values/
│                   └── styles.xml
│
├── web/
│   └── index.html
│
├── build.gradle
├── settings.gradle
├── LICENSE
└── SECURITY.md