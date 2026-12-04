LUDO ROYALE — ANDROID PHONE BUILD PACK

INCLUDED
- www/index.html: playable 4-player local Ludo prototype
- package.json and capacitor.config.json: Capacitor app setup
- .github/workflows/build-apk.yml: GitHub cloud APK build workflow

BUILD USING ONLY YOUR ANDROID PHONE
1. Download this ZIP and extract it with your phone's Files app.
2. In Chrome, sign in to GitHub and create a repository named ludo-royale.
3. Upload the project files into the repository, keeping the folder structure:
   www/index.html
   package.json
   capacitor.config.json
   .github/workflows/build-apk.yml
   README.txt
   If GitHub's mobile upload screen hides the .github folder, upload the other
   files first, then use Add file > Create new file and name the file exactly:
   .github/workflows/build-apk.yml
   Paste the contents of the included workflow file.
4. Make sure the repository's default branch is named main.
5. Open the repository's Actions tab. Enable Actions if GitHub asks.
6. Select "Build Ludo Royale APK" and tap "Run workflow". A push to main
   should also start the workflow automatically.
7. Wait for a green check. Open the completed run and scroll to Artifacts.
   Download "Ludo-Royale-APK", then extract that downloaded ZIP.
8. Tap app-debug.apk to install. If Android asks, allow your browser or Files
   app to install unknown apps for this installation.

IMPORTANT
- The APK is built on GitHub's cloud computers. Your phone is used to upload,
  trigger, and download the build; no laptop is needed.
- This is a debug APK for testing and direct sharing, not a Play Store release.
- The current game is a first prototype: 2–4 people can play locally on one
  phone. It does not yet have online multiplayer, user accounts, ads or payments.
- Never put passwords, signing keys, or private credentials in the repository.

Official guides:
https://capacitorjs.com/docs/android
https://docs.github.com/actions
