# AHNAF Chaquopy Android Template

This project is a Chaquopy-based Android Python console template.

## Put your Python script here

Replace:

`app/src/main/python/main.py`

The Android launcher calls `main.main()`, so your file must define a `main()` function.
For example:

```python
def main():
    print("Hello from Python")
```

This template is an interactive console app. Scripts which depend on desktop-only
libraries, terminal features, native binaries, or unsupported pip packages may need
Android-specific changes.

## Build with GitHub Actions

1. Create a GitHub repository and upload the contents of this folder.
2. Push to `main` (or `master`), or open **Actions** and run **Build Android APK**.
3. Wait for the workflow to finish.
4. Open the workflow run, find **Artifacts**, and download
   `ahnaf-chaquopy-debug-apk`.
5. Extract the ZIP to get `app-debug.apk`.

The workflow builds a debug APK for testing. It is not a Play Store release-signed APK.

## Requirements

- JDK 17
- Android SDK platform 36 and build-tools 36.0.0
- Gradle wrapper included in this repository
- Chaquopy 17.2.0

## Important

This is a starter template, not a guarantee that every Python script will run unchanged.
Check package compatibility with Chaquopy/Android and adapt file paths, permissions,
network access, and console input/output as needed.
