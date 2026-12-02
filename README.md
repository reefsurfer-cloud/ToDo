# To Do

A simple, offline-first Android task app for keeping personal lists in one place. Create lists for things like groceries, travel, home projects, or anything else, then add and organize tasks inside each list.

## Features

- Create, rename, delete, and reorder custom lists
- Add, edit, complete, and reorder tasks
- Swipe left to delete a task
- Add checkable steps, notes, and due dates to a task
- Export and restore all lists and tasks as a JSON backup
- Save task data locally on the device

To reorder a list or task, press and hold it, then drag it into place. A left swipe of about half a task row deletes that task. Restoring a backup replaces the data currently in the app.

## Privacy and connectivity

The app does not require an account or an internet connection for normal use. Lists and tasks are stored locally. When exporting or restoring a backup, Android's file picker lets you choose the file location; choosing a cloud storage provider may use that provider's internet connection.

## Build and run

1. Open the `Daylist` project folder in Android Studio.
2. Allow Gradle to sync. The initial sync may need internet access to download Android build tools and Gradle plugins.
3. Select an Android emulator or connected device and press **Run**.

To create an APK, use **Build → Build Bundle(s) / APK(s) → Build APK(s)**. To prepare a Play Store release, use **Build → Generate Signed Bundle / APK** and choose **Android App Bundle**.

## Project details

- Language: Java
- Android application ID: `com.daylist.app`
- Minimum Android version: Android 6.0 (API 23)
- Compile SDK: API 37
- Android Gradle Plugin: 9.5.3
- No third-party app libraries
