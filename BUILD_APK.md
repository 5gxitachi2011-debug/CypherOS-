# Building the CipherOS Android APK

This package is a complete, ready-to-compile native Android Gradle project (`com.itachi.cipheros`) with all mobile-optimized CipherOS web assets bundled in `app/src/main/assets/www/` and served over `WebViewAssetLoader` (so ES6 modules, IndexedDB, and Web Crypto AES-256-GCM work natively).

## Option A: Build the `.apk` in the Cloud (No Android Studio / Works from a Phone)
1. Create a new GitHub repository and upload all files inside `CipherOS-Android/` (including `.github/workflows/build-apk.yml`).
2. Open the repository's **Actions** tab on GitHub and wait ~2 minutes for **Build CipherOS Android APK** to finish.
3. Click the completed run and download the **CipherOS-debug-apk** artifact containing `app-debug.apk`.
4. Transfer or open `app-debug.apk` on your Android phone and allow **Install unknown apps** when prompted.

## Option B: Build Locally in Android Studio (Windows / macOS / Linux)
1. Extract `CipherOS-Android.zip` and open the `CipherOS-Android/` folder in **Android Studio** (JDK 17 + Android SDK 34).
2. Let Gradle sync finish, then choose **Build -> Build Bundle(s) / APK(s) -> Build APK(s)**.
3. Locate the compiled APK at `app/build/outputs/apk/debug/app-debug.apk` and install it on your phone.
