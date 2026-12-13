VEYORA Android app source (not a signed APK)
- Opens https://veyorafinance.com/ live in Android WebView.
- Website content and server-side page updates are available without a new APK.
- Open this folder in Android Studio, use JDK 17 and Android SDK 35, sync Gradle.
- Test on a physical Android device.
- Build > Build Bundle(s) / APK(s) > Build APK(s) for a test APK.
- Build > Generate Signed Bundle / APK for release. Keep your signing keystore private and backed up.
- Play Store distribution requires a Google Play Console account and release review.
