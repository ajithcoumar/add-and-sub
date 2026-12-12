BUILD THE ANDROID APP (.apk)
1. Install Node.js (LTS) from https://nodejs.org
   and Android Studio from https://developer.android.com/studio
2. Unzip this folder and open Command Prompt / Terminal inside it.
3. Run these one by one:
     npm install
     npx cap add android
     npx cap sync
     npx cap open android
4. In Android Studio wait for Gradle to finish, then:
     Build > Build Bundle(s) / APK(s) > Build APK(s)
5. Click "locate" in the popup. The file is app-debug.apk
   (android/app/build/outputs/apk/debug/app-debug.apk)
6. Copy it to the phone, tap it, and allow "Install unknown apps".

To run straight on a USB-connected phone: npx cap run android
After editing www/index.html run: npx cap sync

----------------------------------------------------------
GET THE APK WITHOUT INSTALLING ANYTHING (using GitHub, free)
1. Make a free account at https://github.com and create a new repository.
2. Click "uploading an existing file" and drag ALL files from this folder
   (package.json, capacitor.config.json, www, .github) into it. Commit.
   If the .github folder does not upload: Add file > Create new file, type
   .github/workflows/build-apk.yml as the name and paste the file contents.
3. Open the "Actions" tab > "Build APK" > "Run workflow".
4. After 3-5 minutes open the finished run and download "math-practice-apk"
   from the Artifacts section. Unzip it to get app-debug.apk.
5. Copy app-debug.apk to the phone, tap it, allow "Install unknown apps".
