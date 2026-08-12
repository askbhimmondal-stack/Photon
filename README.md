# Photon Birthday — GitHub APK Project

This project wraps the supplied Photon webpage into an Android APK using a native Android WebView.

## Build on GitHub

1. Create a new GitHub repository.
2. Upload all files from this folder to the repository.
3. Commit to `main` or `master`.
4. Open **Actions**.
5. Run **Build Photon Birthday APK** (or push to the branch).
6. Open the completed workflow run.
7. Under **Artifacts**, download `Photon-Birthday-APK`.
8. Extract the artifact and install `app-debug.apk` on Android.

No Android Studio is required for the GitHub build.

## App ID
`com.photon.birthday`

## Website
The original `index.html` and Photos assets are bundled inside the APK, so the main page works offline.


## Build error fix
The project intentionally uses Android's built-in `Activity` and `WebView` APIs and has no AppCompat/WebKit Maven dependencies. This avoids dependency-resolution/AndroidX issues in GitHub Actions.
