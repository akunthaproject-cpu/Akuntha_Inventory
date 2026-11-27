PROJECT INVENTORY - ANDROID APP (APK)
=====================================

You do NOT need Android Studio or any software on your PC.
GitHub builds the APK for you, free, in about 5 minutes.

STEP 1 - Put the project on GitHub (once)
  1. Make a free account at github.com and click New repository (name: project-inventory, Private is fine).
  2. On the new repository page click "uploading an existing file".
  3. Unzip ProjectInventory_Android_Project.zip on your PC, open the folder,
     select EVERYTHING inside it (including the hidden folder .github) and drag it onto the page.
     IMPORTANT: the folder ".github" must be uploaded too - it holds the build instructions.
     (If your PC hides it, turn on "Show hidden files", or use the GitHub Desktop app instead.)
  4. Click "Commit changes".

STEP 2 - Build the APK
  1. Open the "Actions" tab of the repository.
  2. If asked, click "I understand my workflows, go ahead and enable them".
  3. Choose "Build Android APK" on the left, then "Run workflow".
  4. Wait until the run shows a green tick (about 5 minutes).
  5. Open the finished run and download "ProjectInventory-apk" at the bottom (a zip containing app-debug.apk).

STEP 3 - Install on the phone
  1. Send app-debug.apk to the phone (WhatsApp, e-mail, Drive, cable).
  2. Tap it. If Android says "install unknown apps", allow it for the app you opened the file from.
  3. Open "Project Inventory". It connects to the same live Neon database as the Windows program.

Notes
  * The app opens straight to the Main Menu; the connection string is built in.
  * The Back button of the phone goes back inside the app first, then closes it.
  * To change the design later, edit app/src/main/assets/index.html and run the workflow again.
  * Using Android Studio instead: File > Open this folder, wait for Gradle sync, then Build > Build APK(s).
  * This is a "debug" APK (signed with a test key). It installs and works normally; it is not for the Play Store.
