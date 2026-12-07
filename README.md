# doors-fanmade-download-v1.4
Türklere özel kanalın yorumlarına yazdığınız şeyler ayda bir oyuna eklenecek. Oyunun şuan bir dil desteği olmadığı için Türkçe.

## Doors Fanmade Android

The `Doors-Fanmade.apk` file is a debug-signed Android APK for testing. The Android WebView project and the original game page are in `android/` and `index.html`. The app is unofficial fan-made work; game scripts load some content from the internet.

### Build

Open the `android/` directory in Android Studio, or run `gradle assembleDebug` there with Android SDK Platform 35 installed. GitHub Actions also builds the APK on pushes to `main` and through manual workflow dispatch; download the `doors-fanmade-debug-apk` artifact from the workflow run.
