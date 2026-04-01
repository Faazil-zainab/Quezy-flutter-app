# Quezy Mobile App - Flutter WebView Wrapper

A native Android/iOS app that wraps the Quezy Firebase web application (https://quezy-queue-system.web.app/) in a Flutter WebView for a native app experience.

## Quick Start

### Prerequisites
- Flutter SDK 3.0+
- Android SDK 21+ or iOS 11+
- Java JDK 11+

### Setup

1. **Clone/Extract this folder**
   ```powershell
   cd quezy_flutter_template
   ```

2. **Get dependencies**
   ```powershell
   flutter pub get
   ```

3. **Run on device/emulator**
   ```powershell
   flutter run
   ```

4. **Build APK (Android)**
   ```powershell
   flutter build apk --release
   # Output: build/app/outputs/apk/release/app-release.apk
   ```

5. **Build IPA (iOS, on macOS only)**
   ```bash
   flutter build ipa --release
   ```

## Project Structure

```
quezy_flutter_template/
├── lib/
│   └── main.dart          # WebView entry point
├── android/               # Android-specific config
├── ios/                   # iOS-specific config
├── pubspec.yaml          # Dependencies
└── README.md
```

## Features

- ✅ Wraps Quezy Firebase web app in native WebView
- ✅ Back button navigation
- ✅ JavaScript enabled (for booking flow)
- ✅ Error handling and page load detection
- ✅ Responsive layout (Android & iOS)

## Customization

### Change App Name

**Android:**
1. Edit `android/app/src/main/AndroidManifest.xml`
   ```xml
   <application android:label="Quezy">
   ```

2. Edit `android/app/build.gradle`
   ```gradle
   applicationId "com.yourdomain.quezy"
   ```

**iOS:**
1. Edit `ios/Runner/Info.plist`
   ```xml
   <key>CFBundleName</key>
   <string>Quezy</string>
   ```

### Change Web URL

Edit `lib/main.dart`:
```dart
..loadRequest(
  Uri.parse('https://your-custom-url.com/'),
)
```

### Add App Icon

1. Generate icon at https://appicon.co/
2. Place Android icons in `android/app/src/main/res/mipmap-*/`
3. Place iOS icon in `ios/Runner/Assets.xcassets/AppIcon.appiconset/`

### Add Splash Screen

Edit `android/app/src/main/AndroidManifest.xml`:
```xml
<meta-data
    android:name="io.flutter.embedding.android.SplashScreenDrawable"
    android:resource="@drawable/splash" />
```

## Troubleshooting

### App shows blank white screen
- Check internet permission in `android/app/src/main/AndroidManifest.xml`:
  ```xml
  <uses-permission android:name="android.permission.INTERNET" />
  ```

### WebView not loading Firebase app
- Ensure `https://quezy-queue-system.web.app/` is accessible
- Check device internet connection
- Try debug APK first: `flutter build apk --debug`

### Build fails with dependency errors
```powershell
flutter clean
flutter pub get
flutter pub upgrade
flutter build apk --release
```

### APK size too large
```powershell
flutter build apk --release --split-per-abi
```

## Full APK Build Guide

See [FLUTTER_APK_BUILD_GUIDE.md](../FLUTTER_APK_BUILD_GUIDE.md) for detailed steps including:
- JDK/Android SDK installation
- Keystore creation for release signing
- Device/emulator setup
- Google Play Store publishing

## Support

For issues:
1. Check Flutter doctor: `flutter doctor`
2. Enable verbose logging: `flutter run -v`
3. Check WebView console: DevTools in Chrome at http://localhost:port/
