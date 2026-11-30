# Build an APK online (no computer required)

This project includes a GitHub Actions workflow at `.github/workflows/android-apk.yml`.
GitHub's hosted runner builds the Android APK; the source project itself is not an APK.

## Phone-only steps
1. Sign in to GitHub in your phone browser and create a new **private** repository.
2. Upload the contents of this project ZIP to the repository, preserving folders (especially `.github/workflows`).
3. Open the repository's **Actions** tab and allow workflows if prompted.
4. Run **Build MAZ PC Engine APK** using **Run workflow** (or wait for the push build).
5. Open the completed workflow run, scroll to **Artifacts**, and download `MAZ-PC-Engine-debug-apk`.
6. Extract the artifact ZIP and install `app-debug.apk` on your Android phone. Android may ask permission to install unknown apps.

## Important
- This APK is only a device/graphics diagnostic prototype. It does NOT run GTA V or Windows PC games.
- A debug APK is for testing, not Play Store distribution.
- Never upload copyrighted game files, Windows system files, passwords, or private keys to the repository.
