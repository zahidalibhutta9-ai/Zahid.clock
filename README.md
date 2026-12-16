# Liquid Glass Clock — Android starter project

An Android Studio starter app for a customizable, iOS-inspired clock. It is an independent implementation and does not contain Apple's private source code or proprietary font files.

## Included
- Dark studio screen with a live clock preview.
- Thin, Light, Regular, Medium and Rounded Android system font choices.
- 12/24-hour display.
- Liquid-glass-inspired translucent gradient and border treatment.
- Vertical and horizontal clock scaling controls.
- Original photo picker using Android's document picker.
- Separate transparent PNG foreground picker.
- Manual three-layer depth rendering: photo → clock → PNG.
- Drag the foreground PNG around the preview.
- Basic Android home-screen clock widget using TextClock.
- Intro scale animation.
- GitHub Actions workflow to build a debug APK.

## Important limitations
- The app is an original Android approximation, not an exact reproduction of iOS or Apple's private implementation.
- Apple San Francisco/SF Pro font files are not bundled. Use licensed fonts if adding custom font files.
- Manual depth requires a transparent PNG cutout prepared separately from the original photo. There is no AI segmentation.
- The home-screen widget is intentionally lightweight because Android launcher widgets have rendering and update restrictions.
- A normal third-party Android app cannot replace Samsung One UI's native lock-screen clock.
- This starter project has not been compiled or tested on a physical Samsung Galaxy A12. Please build and test before daily use.
- Wallpaper setting/export is not included.

## Build locally (Windows 11)
1. Install Android Studio and Android SDK Platform 35.
2. Open this folder in Android Studio.
3. Let Gradle sync. Use JDK 17.
4. Connect your Android phone with USB debugging enabled.
5. Press Run, or use Build → Build Bundle(s) / APK(s) → Build APK(s).

## Build APK through GitHub
1. Create a new GitHub repository.
2. Upload the complete contents of this project to the repository root.
3. Open the Actions tab and run **Build Android APK**, or push to `main`.
4. Open the completed workflow run.
5. Download the `LiquidGlassClock-debug-apk` artifact.
6. Extract it and install `app-debug.apk` on your Android phone. Android may ask you to allow installation from the browser/file manager you used.

The GitHub workflow uses Gradle 8.7 and Java 17. The output is a debug APK for testing, not a Play Store release.
