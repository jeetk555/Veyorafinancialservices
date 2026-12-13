VEYORA ANDROID APP — APK BUILD GUIDE

WHAT THIS PROJECT DOES
- Android app package: com.veyora.finance
- Opens the live website https://veyorafinance.com/ in an Android WebView.
- Live website content, PHP pages, EMI calculator, enquiry form and service updates are loaded from the website when the app is online.
- Includes external links, file selection for web forms and file downloads.
- App code changes still require a new APK update.

BUILD ON GITHUB (CLOUD BUILD)
1. Create a private GitHub repository named veyora-android.
2. Upload the contents of this ZIP to the repository root (the app folder, build.gradle, settings.gradle, gradle.properties and .github folder must be at root).
3. Open the repository's Actions tab.
4. Select "Build VEYORA Android APK".
5. Press "Run workflow".
6. Wait for the workflow to complete successfully.
7. Open the completed workflow run, scroll to Artifacts and download "veyora-debug-apk".
8. Extract the artifact ZIP to get app-debug.apk. Install only on a test Android device first.

LOCAL BUILD
- Install Android Studio stable and Android SDK Platform 35.
- Use JDK 17.
- Open this folder in Android Studio and allow Gradle sync.
- Build > Build Bundle(s) / APK(s) > Build APK(s).

RELEASE / PLAY STORE
- The GitHub workflow produces a DEBUG APK for testing, not a Play Store release.
- For release, create a signing key in Android Studio: Build > Generate Signed Bundle / APK.
- Keep the keystore and passwords private and backed up. Never send them in chat or commit them to GitHub.
- For Play Store, generate a signed Android App Bundle (AAB), complete the Play Console listing and submit for review.

IMPORTANT
- No signing key or Play Store credentials are included.
- This project does not claim that an APK has already been compiled.
- The website URL is the live source of content. Keep HTTPS working on veyorafinance.com.
