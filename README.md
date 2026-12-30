# MindQuest: build and publish

`www/` is the whole game (works offline, no server, no accounts, no ads).

## Get an Android APK with no software to install
1. Create a free GitHub repository and upload the contents of this folder, including the hidden `.github` folder.
2. Open the **Actions** tab, choose **Build apps**, and wait for the run to finish.
3. Download **MindQuest-android-apk**, unzip it, copy the APK to your phone and open it (allow "install unknown apps").

This is a debug APK for testing. It has Capacitor's default icon until you replace it (step below).

## Build on your own computer (Node 22+)
    npm install
    npx cap add android && npx cap open android     # needs Android Studio
    npx cap add ios && npx cap open ios             # needs a Mac with Xcode

## App icon
    npm install -D @capacitor/assets
    mkdir assets && cp www/icon-1024.png assets/icon-only.png
    npx capacitor-assets generate --iconBackgroundColor "#14123a"

## iPhone
Apple only installs signed apps. Open the iOS project in Xcode, pick your Apple ID under *Signing*, and run it on your phone.
The GitHub iOS job only checks that the app compiles; it does not produce an installable file.

## Without any app store
Host `www/` on any HTTPS site (GitHub Pages, Netlify). Then on Android use Chrome > Install app;
on iPhone use Safari > Share > Add to Home Screen.

## Publishing to stores
- Change `appId` in `capacitor.config.json` to your own (for example `com.yourname.mindquest`) before the first release.
- Google Play: developer account, a signed App Bundle (Android Studio > Generate Signed Bundle), store listing, privacy policy.
- Apple App Store: paid Apple Developer Program, archive in Xcode, upload, store listing, privacy details.
- If you market it to children, both stores have extra family/kids rules.
- Check the current Google and Apple requirements before submitting.

## Adding content
Edit `www/data.js`. Each line is one question; fields are separated by `|`. More lines create more levels automatically.
