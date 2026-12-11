Pocket Books Tools - Android Studio project

This is an Android WebView wrapper for the supplied Pocket Books Tools HTML app.
The existing app logo is retained. The HTML app is bundled in app/src/main/assets/index.html.

Build APK:
1. Install Android Studio (current stable) with Android SDK Platform 35.
2. Open this folder (PocketBooksToolsAndroid) in Android Studio.
3. Wait for Gradle sync to finish.
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Find the debug APK at app/build/outputs/apk/debug/app-debug.apk.

Important limitations:
- This wrapper does not create missing book text or PDFs. Books still need legitimate source files/content.
- Some websites block embedding or require login; those may need to open externally.
- Android WebView does not render every remote PDF itself. A compatible PDF viewer app may be needed for downloaded PDFs.
- Internet is needed for online sources and updates. Offline reading works only for content already bundled or downloaded and supported by the HTML app.
- This environment did not have Android SDK/Gradle installed, so a compiled APK could not be produced here.
