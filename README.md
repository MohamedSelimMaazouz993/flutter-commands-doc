# Flutter Commands doc

A Flutter application for configuring and calibrating OSYN gamepad controllers using the GMacro SDK. This app provides comprehensive gamepad testing, calibration, and button mapping capabilities.

## Creating a New Flutter Project

To create a new Flutter project, run the following command:

```bash
flutter create <project_name>
```

Replace `<project_name>` with your desired project name. This will generate a new Flutter project with the basic structure and dependencies.

## Features

## Requirements

- Flutter SDK 3.9.2 or higher
- **Android**: Android SDK (minimum API level 26)
- **iOS**: Xcode 14+ and CocoaPods
- GMacro SDK (included as local dependency)
- OSYN gamepad controller

## Installation

1. Install dependencies:

```bash
flutter pub get
```

2. **For Android**: Ensure minimum SDK version is set to 26 in `android/app/build.gradle.kts`:

```kotlin
minSdk = 26
```

3. **For iOS**: Install CocoaPods dependencies:

```bash
cd ios
pod install
cd ..
```

## Building the App

### Debug APK

Build a debug APK for testing:

```bash
flutter build apk --debug
```

Output: `build/app/outputs/flutter-apk/app-debug.apk`

### Release APK

Build a release APK for distribution:

```bash
flutter build apk --release
```

Output: `build/app/outputs/flutter-apk/app-release.apk`

### Split APKs by ABI

Build separate APKs for different architectures (reduces APK size):

```bash
flutter build apk --release --split-per-abi
```

This creates separate APKs for:

- `app-armeabi-v7a-release.apk` (32-bit ARM)
- `app-arm64-v8a-release.apk` (64-bit ARM)
- `app-x86_64-release.apk` (64-bit x86)

### App Bundle (AAB) for Google Play

Build an Android App Bundle for Google Play Store:

```bash
flutter build appbundle --release
```

Output: `build/app/outputs/bundle/release/app-release.aab`

## Building for iOS

### Prerequisites

1. **Xcode**: Install Xcode 14+ from the Mac App Store
2. **CocoaPods**: Install if not already installed:
   ```bash
   sudo gem install cocoapods
   ```
3. **Code Signing**: Configure your Apple Developer account in Xcode
   - Open `ios/Runner.xcworkspace` in Xcode
   - Select the Runner target
   - Go to "Signing & Capabilities"
   - Select your development team

### Install iOS Dependencies

Before building, install CocoaPods dependencies:

```bash
cd ios
pod install
cd ..
```

### Debug Build (iOS)

Build and run on a connected iOS device or simulator:

```bash
flutter build ios --debug
```

Or run directly:

```bash
flutter run --debug
```

### Release Build (iOS)

Build a release IPA for distribution:

```bash
flutter build ios --release
```

Output: `build/ios/iphoneos/Runner.app`

**Note**: For App Store distribution, you need to:

1. Open `ios/Runner.xcworkspace` in Xcode
2. Select "Any iOS Device" as the target
3. Go to Product → Archive
4. Follow the App Store submission process

### iOS Release IPA (for Ad-Hoc/Enterprise)

To create an IPA file:

```bash
flutter build ipa --release
```

Output: `build/ios/ipa/`

### Other Useful Commands

**Clean build files:**

```bash
flutter clean
flutter pub get
```

**Check for issues:**

```bash
flutter analyze
```

**Run on connected device:**

```bash
flutter run --release
```

**Build with specific build number/name:**

```bash
flutter build apk --release --build-name=1.0.0 --build-number=1
```

**Install APK directly to connected device:**

```bash
flutter install
```

**List connected devices:**

```bash
flutter devices
```
