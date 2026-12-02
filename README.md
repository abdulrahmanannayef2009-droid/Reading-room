# Reading Room – Android app (APK)

This is the Reading Room web app wrapped as a native Android app (Capacitor 9).
Inside the APK, book downloads go through Android's own network stack, so the
browser's download blocking (CORS) doesn't apply – no proxy needed.

## Get the APK (GitHub builds it for you, free)
1. Create a free account at github.com and a **new private repository** (e.g. `reading-room`).
2. Upload the contents of this folder to it (on the repo page: **Add file → Upload files**, drag in everything
   *including the hidden `.github` folder* – easiest from a computer; or use GitHub Desktop / `git push`).
3. Open the **Actions** tab. The "Build APK" workflow starts automatically (≈5–8 min).
   If it doesn't, choose *Build APK → Run workflow*.
4. When it's green, open **Releases** (right side of the repo page) → newest release → download **ReadingRoom.apk**
   on your phone.
5. Open the file on Android and allow "Install unknown apps" for your browser/files app when asked.

Every push builds a new release. All builds are signed with the same key (`android/app/readingroom.keystore`),
so a new APK installs as an update and keeps your library. Keep the repository private, since the signing key is
inside it.

## Updating the app later
Replace the files in `www/` with a new web version (`./update-web.sh /path/to/new/web/folder`), commit, push,
and download the new APK from Releases.

## Notes
- Your library, files and bookmarks are stored inside the app on the phone. Uninstalling the app deletes them.
- The Android back button closes the bookmarks panel → the reader → dialogs → then exits.
- Building locally instead: Node 24+, JDK 21, Android SDK; then `npm ci && npx cap sync android && cd android && ./gradlew assembleRelease`.
