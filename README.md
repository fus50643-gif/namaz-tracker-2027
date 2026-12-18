# Namaz Tracker 2027 - Android APK (personal use)

Capacitor project: the web app is in `www/index.html`. Notifications use
`@capacitor/local-notifications` (real scheduled Android notifications).

## Easiest: build the APK online (no Android Studio)
1. Create a free GitHub account, make a new **private** repository.
2. Upload ALL files of this folder (including the hidden `.github` folder) to it.
3. Open the repo > **Actions** > "Build debug APK" > **Run workflow**.
4. After about 5-8 minutes open the finished run > **Artifacts** >
   `NamazTracker2027-debug-apk` > download and unzip > `app-debug.apk`.

## Or build on a PC with Android Studio
Install Node 22, JDK 21 and Android Studio, then:
    npm install
    npx cap add android
    npx capacitor-assets generate --android
    (add the 4 <uses-permission> lines from .github/workflows/build-apk.yml to AndroidManifest.xml)
    npx cap sync android
    cd android && ./gradlew assembleDebug
APK: android/app/build/outputs/apk/debug/app-debug.apk

## Install on the phone
1. Copy `app-debug.apk` to the phone and tap it.
2. If asked, allow "Install unknown apps" for your file manager/browser.
3. Open "Namaz Tracker 2027". Allow Notifications, and "Alarms & reminders" if asked.
4. Settings > Apps > Namaz Tracker 2027 > Battery > **Unrestricted** (needed on Xiaomi/Oppo/Vivo/Samsung etc.).
5. Alarm tab: write prayer times, turn Reminders on, tap "Ijazat dein".
