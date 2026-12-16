# i_am_rich

My first Flutter app, built while following a Flutter beginner course: a single screen with an "I am Rich" app bar and a diamond image in the middle of a blue-grey background. It is a learning project.

## What it does

- Material app with a dark indigo app bar titled "I am Rich".
- Shows `images/diamond.png` centred on the screen.
- Hides the debug banner.

All the code is in `lib/main.dart`.

## Running

With a Flutter SDK of the right era (see below) and an emulator or device connected:

```sh
flutter pub get
flutter run
```

## Flutter and Dart version

This app was written in May 2020 with the Flutter 1.x stable toolchain of that time (Flutter 1.12 to 1.17 were current then) and Dart 2, before null safety. The project files pin that era:

- Dart SDK constraint `>=2.1.0 <3.0.0` in `pubspec.yaml`
- Android Gradle Plugin 3.5.0, Gradle 5.6.2, Kotlin 1.3.50
- `compileSdkVersion` and `targetSdkVersion` 28, `minSdkVersion` 16
- Flutter revision `f139b11009aeb8ed2a3a3aa8b0066e482709dde3` in `.metadata`

A current Flutter SDK (Dart 3) will not build it as is: Dart 3 requires null-safe code and an SDK constraint of at least 2.12, and today's Android tooling needs a much newer Gradle and Android Gradle Plugin. Two ways to run it:

- **As it is:** install a Flutter 1.x release from 2020 (for example with a Flutter version manager such as FVM) and use JDK 8 or 11, which Gradle 5.6.2 supports.
- **Updated:** on a current Flutter, set the SDK constraint to `'>=3.0.0 <4.0.0'`, delete the `android/` and `ios/` folders and regenerate them with `flutter create --project-name i_am_rich .`, and fix any null-safety errors the analyzer reports. The Dart code is small, so this is a short job.
