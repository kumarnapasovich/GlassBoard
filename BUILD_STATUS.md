# Build status — GlassBoard 0.3.1

The source project has been updated and statically inspected. **No APK was built in this environment.**

## Local build limitation

This runtime has Java 21 but no Gradle executable/wrapper, Android SDK, Android platform 35, Android build-tools, or `adb`. Network DNS is unavailable here, so downloading the missing build tools is not possible. Consequently, no compile, APK package inspection, emulator test, or device installation test can honestly be claimed.

## Reproducible build on GitHub Actions

The repository-root workflow `.github/workflows/android.yml` now:
1. installs JDK 17;
2. installs Android SDK platform 35 and build-tools 35.0.0;
3. provisions Gradle 8.9;
4. runs `:app:assembleDebug`;
5. checks the APK package name and ZIP integrity;
6. uploads `GlassBoard-debug-v0.3.1`.

To use it, upload/commit the contents of this project directory to a GitHub repository you control, then run **Actions → Build GlassBoard APK → Run workflow**. Download the `GlassBoard-debug-v0.3.1` artifact from the completed run.

Expected APK after a successful CI build:
`app/build/outputs/apk/debug/app-debug.apk`

This ZIP intentionally does not contain a fabricated or unverified APK.
