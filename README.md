# Block Blast Android project

## Build an APK with GitHub Actions

1. Create/open a GitHub repository.
2. Upload the **contents of this ZIP** to the repository root (the `.github` folder must remain present).
3. Open the repository's **Actions** tab.
4. Select **Build Block Blast APK** and press **Run workflow**. A push to `main` or `master` also starts a build.
5. When the run finishes, open it and download the `BlockBlast-debug-apk` artifact. Inside it is `app-debug.apk`.

The workflow builds a debug APK. It is suitable for testing/installing on your own Android device; it is not a Play Store release-signed APK.
