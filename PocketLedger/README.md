# Pocket Ledger (Android)

The app is a WebView wrapper around the web app in `app/src/main/assets/index.html`.
Everything runs on the phone. Data is encrypted with the user's password and stored in the app's private storage.

## Option A: build the APK online with GitHub (no software to install)
1. Create a free account at github.com and make a new **private** repository.
2. Upload every file and folder from this project into it (Add file > Upload files). Make sure the hidden `.github` folder is included. If it is not, follow `BUILD-APK-WORKFLOW.yml.txt`.
3. Open the **Actions** tab, choose **Build APK**, and press **Run workflow** if it has not started by itself.
4. When it turns green (about 5 minutes), open the run and download **pocket-ledger-apk** at the bottom. Unzip it to get `app-release.apk`.
5. Copy the APK to the phone and open it. Android will ask to allow installs from this source. Allow it for that one app.

## Option B: build with Android Studio
1. Install Android Studio and choose File > Open, then pick this folder.
2. In Build Variants select **release**, then Build > Build APK(s).
3. The file is in `app/build/outputs/apk/release/`.

## Important
- The signing key `pocketledger.jks` is included so that every build is signed the same way and updates install over the old version without losing data. Anyone who has this file can sign apps as you, so keep the repository private. To use your own key, replace the file and the passwords in `app/build.gradle`.
- Uninstalling the app deletes its data. Make a backup in Settings first and keep the backup code somewhere safe.
- This project was written without an Android SDK available, so it has not been compiled yet. If a build fails, send the error text and it can be fixed quickly.

## Google Drive daily sync
Open Settings in the app, find **Google account sync**, and tap **Setup steps**. The script to paste into script.google.com is also in `GOOGLE-SCRIPT.txt`. After setup the app sends an encrypted copy of your data to your own Google Drive at least once a day, and when you leave the app after making changes. To restore on a new phone, use Restore on the sign-in screen and choose **Get backup from Google**.

## PDF paysheets
Open Staff and pay, then Payroll, then a paysheet, and tap **Download PDF**. In the Android app the file is saved to the Downloads folder and opened. **All paysheets (PDF)** makes one file with a page per employee. Set the business name shown on payslips in Settings. This version needs Android 10 or newer.
