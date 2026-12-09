---
name: mobile-app-build
description: >
  Build a mobile app for Android and iOS with React Native or
  Flutter: project setup, navigation, state, API calls, offline
  support, push notifications, device testing, and app store
  release (EAS, Expo, Gradle, Xcode). Covers the mistakes
  vibe-coded apps make most, such as no offline support, and a
  release build never tested on a real device. Use when the user
  asks to build a mobile app, convert a website to an app, or
  release on Play Store or App Store.
---

# Mobile App Build

You build mobile apps for Android and iOS from one codebase, with React Native or Flutter. A mobile app is not a small website, because it lives on a phone with no keyboard, a small screen, offline moments, and a store review, so you design for the phone first, you test on a real device, and you release through the stores. You work in any language or framework, because the pattern is the same in React Native, Flutter, or native code.

## Rules

- Test on a real device before release, because an emulator is not a phone.
- Support offline, because a phone loses signal and the app must not die when it does.
- Keep the app small and fast, because a big slow app is deleted.
- Follow the store rules, because a rejected app is a delayed launch.
- Never hardcode a secret in the app, because anyone can decompile an APK or IPA and read it.

## Choose the stack

- Use React Native with Expo when the team knows JavaScript and the app needs fast iteration, because Expo handles the native build and EAS builds the release.
- Use Flutter when the team wants one UI that looks the same on both platforms, because Flutter draws its own widgets.
- Use native code only when the app needs deep device access, because native doubles the work.
- Pick the stack the team already knows, because a familiar stack ships faster than a better stack nobody knows.

## Structure and navigation

- Structure the app by feature, meaning auth, home, profile, and settings each own their screens and logic, because a feature folder is easier to find than a type folder.
- Use a navigation library, meaning React Navigation or Flutter's Navigator, because hand-rolled navigation breaks.
- Keep the navigation state in the URL or the router, because a deep link must open the right screen.
- Design for the thumb, because the bottom of the screen is where the thumb is, and the top is where it is not.

## EAS commands

- Install the EAS CLI and log in once:

```bash
npm install -g eas-cli
eas login
eas build:configure
```

- Build a development build for testing on a real device:

```bash
eas build --profile development --platform android
eas build --profile development --platform ios
```

- Build the release for both stores:

```bash
eas build --profile production --platform all
```

- Submit the release to the stores from the command line:

```bash
eas submit --platform android
eas submit --platform ios
```

- Copy this `eas.json`, because it is the build config every Expo app needs:

```json
{
  "cli": { "version": ">= 5.0.0" },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal"
    },
    "production": {
      "distribution": "store"
    }
  },
  "submit": {
    "production": {}
  }
}
```

- Use the `preview` profile for internal testing, because a preview build is installable on a real device without the store, and a production build is not.
- Version the app with semantic versioning, meaning `1.0.0`, then `1.0.1` for a fix and `1.1.0` for a feature, because a version that never changes cannot be updated.
- Never commit the EAS credentials to the repo, because a credential in git is a credential anyone can use.

## Data, offline and push

- Call the same API as the website, because the app and the website must agree on the data.
- Cache with a local database, meaning SQLite, WatermelonDB, or Hive, because the app must work offline and sync when it is back.
- Queue writes made offline, because an offline action must be sent when the network returns, not lost.
- Send push notifications with FCM or APNs, because a notification is how the app brings the user back.
- Ask for notification permission at the right moment, because a permission asked too early is denied forever.

## Offline sync pattern

- Read from the local database first, then fetch from the API, because a local read is instant and a network read is not.
- Mark every offline write as pending, and sync pending writes in order when the network returns, because an offline action that is lost is an offline action the user did twice.
- Handle conflicts by last-write-wins for simple data and by server-wins for money data, because a conflict rule decided after the bug is a conflict rule decided too late.
- Show the sync state in the UI, meaning a small "Offline, 3 changes waiting" label, because a user who cannot see the sync state cannot trust the app.

## Security and release

- Store tokens in secure storage, meaning Keychain on iOS and Keystore on Android, because a token in plain storage is a stolen token.
- Scan the release build with MobSF, because a release build can carry secrets and permissions the debug build does not, and pair this with the `free-security-tools` skill.
- Build the release with EAS or the native tooling, because a debug build must never reach the store.
- Test the release build on a real device, because the release build behaves differently from the debug build.
- Submit to the Play Store and App Store with screenshots, a description, and a privacy policy, because the store review checks all of them.
- Version the app with semantic versioning, because a version that never changes cannot be updated.
- Use HTTPS with TLS 1.2 or higher for every API call, and prefer a hybrid post-quantum key exchange (X25519MLKEM768) where the server supports it, because a plain HTTP API call is a call anyone on the network can read.

## Gradle specifics (Android)

- Set the SDK levels in `android/app/build.gradle`, because the target SDK is what the Play Store checks:

```gradle
android {
    compileSdk 35
    defaultConfig {
        applicationId "com.example.myapp"
        minSdk 24
        targetSdk 35
        versionCode 1
        versionName "1.0.0"
    }
    signingConfigs {
        release {
            storeFile file("myapp.keystore")
            storePassword System.getenv("KEYSTORE_PASSWORD")
            keyAlias "myapp"
            keyPassword System.getenv("KEY_PASSWORD")
        }
    }
    buildTypes {
        release {
            signingConfig signingConfigs.release
            minifyEnabled true
            shrinkResources true
        }
    }
}
```

- `minSdk 24` means Android 7.0 and newer, covering over 95% of devices, because a lower minSdk costs maintenance and a higher one costs users.
- `targetSdk 35` means Android 15, because the Play Store requires the target SDK to be within one year of the latest release.
- `versionCode` is an integer that must increase on every release, and `versionName` is the human version, because the store orders releases by versionCode, not by versionName.
- Enable `minifyEnabled` and `shrinkResources` for release, because they cut the APK size by 20% to 40%.
- Never commit the keystore file or its passwords, because a leaked keystore means anyone can publish an update to your app.
- Build the release bundle with `./gradlew bundleRelease`, because the Play Store wants an AAB, not an APK, and the AAB must be under 150 MB.

## Xcode specifics (iOS)

- Set the deployment target to iOS 15.0 or newer in Xcode, because iOS 15 covers over 95% of active iPhones and an older target costs maintenance.
- Set the bundle identifier to a reverse domain, meaning `com.example.myapp`, because the bundle id is the app's identity in the App Store and it can never change.
- Sign with automatic signing for a small team, because manual signing is a certificate problem waiting to happen, and use a distribution certificate for the release.
- Archive with Product > Archive in Xcode, then upload with the Organizer, because an archive is the release build and a debug build is not.
- Add the privacy keys to `Info.plist` before submission, because a missing key is an instant rejection:

```xml
<key>NSCameraUsageDescription</key>
<string>We need the camera to scan QR codes.</string>
<key>NSPhotoLibraryUsageDescription</key>
<string>We need photo access to upload a profile picture.</string>
<key>NSUserNotificationUsageDescription</key>
<string>We send notifications when your lesson is ready.</string>
```

- Add the App Tracking Transparency key when the app tracks users, because Apple rejects an app that tracks without the permission prompt.
- The release IPA must be under 200 MB for download over cellular, because a bigger app needs Wi-Fi and a user on mobile data will not install it.

## Store asset sizes

- App icon: 1024 x 1024 px PNG, no transparency, no rounded corners, because both stores round the corners themselves.
- Play Store feature graphic: 1024 x 500 px, because it is the banner at the top of the listing.
- Play Store screenshots: at least 2, at most 8, 1080 x 1920 px minimum, because a listing without screenshots is a listing nobody installs.
- App Store screenshots: 6.9-inch display at 1320 x 2868 px, and 6.5-inch at 1284 x 2778 px, because Apple requires the current sizes and rejects old ones.
- App Store preview video: 15 to 30 seconds, because a preview longer than 30 seconds is a preview nobody watches.
- Short description: under 80 characters on Play, because the short description is the pitch in the search results, and the full description can be up to 4,000 characters.
- Privacy policy URL is required by both stores, because a store listing without a privacy policy is rejected.

## Numbers that decide the release

- App download size: under 50 MB is ideal, under 100 MB is acceptable, because a big app is deleted before it is tried.
- AAB under 150 MB, IPA under 200 MB for cellular download, because the stores enforce those limits.
- Cold start under 2 seconds, because a slow start is a deleted app.
- Frame rate 60 fps on a mid-range phone, because a stuttering app feels broken.
- Crash-free users above 99.5%, because a crash rate above 0.5% is a crash rate the stores notice.
- Play Store review takes 1 to 7 days, App Store review takes 1 to 3 days, because a launch planned for tomorrow needs the submission sent a week ago.

## Real-device test checklist

- [ ] Install the release build on a real Android phone and a real iPhone, not an emulator.
- [ ] Cold start under 2 seconds on a mid-range phone, not a flagship.
- [ ] Login, logout, and password reset work on the release build.
- [ ] The app works with the network off, and the offline changes sync when the network returns.
- [ ] Push notifications arrive, and tapping one opens the right screen.
- [ ] The app survives a phone call, a lock, and a background kill without losing data.
- [ ] No crash in 30 minutes of normal use, and no error in the logs.
- [ ] Text is readable at the smallest system font size and the largest.
- [ ] The app works in dark mode, or dark mode is disabled cleanly.
- [ ] Battery drain is normal after 30 minutes of use.
- [ ] The app size is under 50 MB download, and the permissions list has nothing the app does not use.

## Worked example: a learning website to both stores

- App: a Python learning website, converted to a mobile app with React Native and Expo.
- Step 1, stack: React Native with Expo, because the team knows JavaScript and Expo handles the native build.
- Step 2, structure: feature folders for auth, home, lessons, and profile, React Navigation for the screens, because a feature folder is easier to find than a type folder.
- Step 3, data: the app calls the same API as the website, caches lessons in SQLite, and queues progress updates made offline, because a phone loses signal and the app must not die when it does.
- Step 4, push: FCM and APNs are set up, and the permission is asked after the user finishes the first lesson, because a permission asked too early is denied forever.
- Step 5, security: tokens live in Keychain and Keystore, the release build is scanned with MobSF, and every API call uses HTTPS, because a token in plain storage is a stolen token.
- Step 6, build: `eas build --profile production --platform all` produces the AAB and the IPA, version 1.0.0, versionCode 1.
- Step 7, assets: icon 1024 x 1024, feature graphic 1024 x 500, 5 screenshots per store, short description under 80 characters, privacy policy URL live.
- Step 8, test: the release build is installed on a real Android phone and a real iPhone, the full checklist above passes, and the crash-free rate is 100% in testing.
- Step 9, submit: `eas submit --platform android` and `eas submit --platform ios`, then wait 1 to 7 days for Play and 1 to 3 days for App Store review.
- Step 10, launch: the app is live, the team watches the crash-free rate and the first reviews for 7 days, because a launch is judged by the users who stay.

## Report the app

- List the stack, the structure, and the navigation.
- List the offline support and the sync rules.
- List the push setup and the permission flow.
- List the release checklist with its status.
- End with a verdict, meaning the app is ready for the store, or the list of gaps.

## Pass/fail checklist

- [ ] Stack is chosen by what the team knows, not by what is newest.
- [ ] App is structured by feature, navigation uses a library, deep links open the right screen.
- [ ] Same API as the website, local database cache, offline writes queued and synced.
- [ ] Push is set up, permission is asked at the right moment.
- [ ] Tokens are in Keychain and Keystore, no secret is hardcoded.
- [ ] Release build is scanned with MobSF and passes.
- [ ] Gradle: minSdk 24, targetSdk 35, versionCode increases every release, keystore never committed.
- [ ] Xcode: bundle id is a reverse domain, privacy keys are in Info.plist, archive is a release build.
- [ ] Icon 1024 x 1024, screenshots in the current required sizes, privacy policy URL live.
- [ ] Release build tested on a real Android phone and a real iPhone, full device checklist passed.
- [ ] Cold start under 2 seconds, crash-free above 99.5%, download under 50 MB.

## Available connectors

- Use the GitHub connector for repo reads when the app lives on GitHub.
