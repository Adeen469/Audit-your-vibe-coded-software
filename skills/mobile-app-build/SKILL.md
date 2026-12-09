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

## Data, offline and push

- Call the same API as the website, because the app and the website must agree on the data.
- Cache with a local database, meaning SQLite, WatermelonDB, or Hive, because the app must work offline and sync when it is back.
- Queue writes made offline, because an offline action must be sent when the network returns, not lost.
- Send push notifications with FCM or APNs, because a notification is how the app brings the user back.
- Ask for notification permission at the right moment, because a permission asked too early is denied forever.

## Security and release

- Store tokens in secure storage, meaning Keychain on iOS and Keystore on Android, because a token in plain storage is a stolen token.
- Scan the release build with MobSF, because a release build can carry secrets and permissions the debug build does not, and pair this with the `free-security-tools` skill.
- Build the release with EAS or the native tooling, because a debug build must never reach the store.
- Test the release build on a real device, because the release build behaves differently from the debug build.
- Submit to the Play Store and App Store with screenshots, a description, and a privacy policy, because the store review checks all of them.
- Version the app with semantic versioning, because a version that never changes cannot be updated.

## Report the app

- List the stack, the structure, and the navigation.
- List the offline support and the sync rules.
- List the push setup and the permission flow.
- List the release checklist with its status.
- End with a verdict, meaning the app is ready for the store, or the list of gaps.

## Available connectors

- Use the GitHub connector for repo reads when the app lives on GitHub.
