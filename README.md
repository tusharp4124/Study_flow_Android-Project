# StudyFlow — Smart Study Planner

An Android study organizer written in Java with Firebase Authentication and Cloud Firestore. Author: Tushar Patil.

## Features
Email registration, login and password reset; subject creation/removal; task creation, editing, deletion, completion, date and priority selection; deadline-sorted task list; live completion percentage and per-account cloud synchronization.

## Setup
1. Install Android Studio with JDK 17 and Android SDK 35. Use Gradle 8.9 with Android Gradle Plugin 8.7.3.
2. Extract this project and open the StudyFlow folder in Android Studio. If prompted, select a local Gradle 8.9 distribution. This archive does not include a Gradle wrapper; alternatively install Gradle 8.9 and run `gradle wrapper --gradle-version 8.9` from the project root.
3. Create a project at https://console.firebase.google.com/ and register an Android app with package `com.studyflow.planner`.
4. Download your `google-services.json` and place it in `app/`. It is excluded from Git by default.
5. In Firebase Authentication, enable Email/Password sign-in. Create a Cloud Firestore database. In its Rules tab, paste the included `firestore.rules` and publish. Do not use public test rules.
6. Sync Gradle, select an Android emulator or USB-debugging-enabled device (Android 6.0+), and click Run. Internet access is needed for initial authentication and synchronization.
7. To build a debug APK, run `gradle assembleDebug` (or `./gradlew assembleDebug` after generating the wrapper). Output: `app/build/outputs/apk/debug/app-debug.apk`.

## Data model
- `users/{uid}/subjects/{id}`: name (string)
- `users/{uid}/tasks/{id}`: title, subject, priority, due (YYYY-MM-DD), done (boolean)

Rules restrict each collection to the authenticated owner and validate fields. Subject deletion preserves existing task labels. Progress is completed tasks divided by all tasks; no tasks means 0%.

## Manual verification checklist
- Register two separate accounts; verify login, sign-out and password reset.
- Create a subject, create a task with a date and priority, edit it, mark it complete and check progress; delete it.
- Restart the app and verify saved data. Sign into the second account and verify isolation.
- Try invalid empty titles and check validation. Test Firestore rules in the Firebase emulator or Rules Playground before deployment.

## GitHub
Create an empty repository named `studyflow-smart-study-planner`, then run:
```sh
git init
git add .
git commit -m "Initial StudyFlow Android project"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/studyflow-smart-study-planner.git
git push -u origin main
```

## Status and scope
Source implementation provided; Android compilation, device execution and live Firebase tests have not been performed in the generation environment. Firebase configuration is supplied by the developer. No AI scheduling, push notifications or Play Store release are included. See LINKEDIN.md for a project post; update it after testing.
