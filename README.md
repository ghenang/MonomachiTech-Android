# Monomachi Tech Android App

This Android Studio project wraps your original Monomachi Tech billing-system HTML in an Android WebView. The HTML file is included unchanged at `app/src/main/assets/index.html`.

## Build an APK using GitHub (recommended)

1. Create a new GitHub repository (for example, `MonomachiTech-Android`).
2. Upload **all files and folders inside this ZIP** to the repository's root. Make sure `.github/workflows/build-apk.yml` is included.
3. Commit the files to the `main` branch.
4. Open the repository's **Actions** tab and select **Build Monomachi Tech APK**.
5. If it has not run automatically, click **Run workflow**.
6. Wait for the workflow to finish with a green check mark.
7. Open the completed workflow run, scroll to **Artifacts**, and download **Monomachi-Tech-APK**.
8. Extract the downloaded ZIP. The APK inside is `app-debug.apk`.
9. Send the APK to your Android phone, open it, and allow installation from that source if Android asks.

## Build with Android Studio

Open this folder in Android Studio, let Gradle sync, then choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**. The debug APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

## Notes

- This is an Android APK wrapper; the app's original HTML interface and billing logic are retained.
- The original page loads Tailwind, Lucide icons, and fonts from online CDNs, so those assets require internet access. The app itself is packaged locally.
- Receipt history uses the Android WebView's local storage on that device.
- This is a debug APK for testing/internal use. A signed release APK is needed for Play Store distribution.
