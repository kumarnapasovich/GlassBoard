# GlassBoard 0.3.1

Android input method (IME), Kotlin, package `com.glassboard.keyboard`.

## Included in this source version

- English, Russian and Polish QWERTY layouts; language switching from the globe key.
- Liquid Glass-inspired translucent gradient styling and rounded translucent keycaps.
- Number/symbol page, shift, backspace and editor action/enter.
- Polish diacritics through long-press on the corresponding Latin letters.
- Optional short haptic feedback.
- Setup screen with enable/select buttons, activation status and a test field.
- No `INTERNET` permission and no network code.

This project does **not** currently include predictive text, cloud sync, clipboard history, swipe typing or an emoji panel.

## Build a debug APK

Requirements: JDK 17 and Android SDK Platform 35 with Android build-tools installed.

From this directory:

```bash
gradle :app:assembleDebug
```

Output:

```text
app/build/outputs/apk/debug/app-debug.apk
```

A GitHub Actions workflow is stored at `.github/workflows/android.yml` (at the repository root). Push the project to a repository you control, open **Actions → Build GlassBoard APK → Run workflow**, then download the `GlassBoard-debug-v0.3.1` artifact from the completed run.

## Install and activate

1. Install `app-debug.apk` on the Android phone.
2. Open GlassBoard and tap **1. Включить GlassBoard**.
3. Enable GlassBoard in Android's on-screen keyboard settings.
4. Return to GlassBoard and tap **2. Выбрать GlassBoard**.
5. Choose GlassBoard in the input-method picker, then test in the field on the setup screen.

Android may show its standard warning when enabling a third-party keyboard. The app does not request network access. As with any keyboard, text typed into fields is handled by Android's input-method framework; avoid entering sensitive passwords into untrusted apps.
