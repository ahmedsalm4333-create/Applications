# pump

Arabic pump management application for Android.

The build workflow expects the original Flutter `lib/` directory or `pump-source.zip` in the repository root. It generates the Android platform files, restores Dart dependencies, builds an installable APK and publishes `pump.apk` to GitHub Releases.

Initial builds use Flutter's default debug signing for testing, not a private production signing key.
