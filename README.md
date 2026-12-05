# Powder Ridge: Ski Resort Tycoon — app project

This project packages the uploaded **Powder_Ridge_v9 (1).html** game file as a desktop/mobile app. It contains the game wrapped as a Windows desktop app and an Android app.

## Build both installers without installing Node.js on your PC

A GitHub Actions workflow is included at `.github/workflows/build-apps.yml`. GitHub's cloud runners install the build tools and create:
- a Windows `.exe` installer
- an Android `.apk` (debug/personal-install build)

### One-time setup
1. Sign in to GitHub and create a **new public or private repository** named `powder-ridge-app`.
2. In the repository, choose **Add file → Upload files**.
3. Upload the contents of this project folder (including the hidden `.github` folder and its workflow file), then commit to the `main` branch.
4. Open the repository's **Actions** tab. If prompted, enable workflows.
5. Select **Build Powder Ridge installers** and choose **Run workflow**. (A push to `main` also starts a build.)
6. Wait for both jobs to finish successfully. Open the completed workflow run and download the two files under **Artifacts**:
   - `Powder-Ridge-Windows-Installer` contains the `.exe`.
   - `Powder-Ridge-Android-APK` contains the `.apk`.

### Install
- Windows: run the downloaded `.exe` installer.
- Android: transfer the `.apk` to the phone and open it. Android may ask you to allow installation from that file source.

The Android APK is an unsigned-for-store debug build intended for personal testing/sideloading, not Play Store publishing. The Windows installer is not code-signed, so Windows SmartScreen may show an unfamiliar-app warning.

## Notes
- The game saves using local storage on each device; saves do not sync between PC and phone.
- The game loads Three.js and Google Fonts from online CDNs. Internet is needed on first launch; cached copies may be reused after loading.
- The game uses WebGL/Three.js. Test on the target devices, especially lower-powered phones.
