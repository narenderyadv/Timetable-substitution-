# School Teacher Substitution Planner — Mobile App (PWA + GitHub Android APK)

## Option A: Instant Install on Android / iPhone via GitHub Pages (No APK Needed)
1. Upload all files in this folder (`index.html`, `manifest.json`, `icon.svg`, `sw.js`, `package.json`, `capacitor.config.json`, and `.github/workflows/build-android-apk.yml`) to a GitHub repository.
2. Open **Repository Settings → Pages → Source: Deploy from a branch (`main` / `/root`)**.
3. Open your GitHub Pages URL in **Chrome on Android** and tap **Add to Home screen / Install App**.
4. All buttons (**Export Excel**, **Weekly PDF**, **Print**, **Export JSON Backup**, **Share**) use the built-in mobile export bridge (Downloads + Android Share/Print sheet).

## Option B: Automatic Android `.apk` Build via GitHub Actions
1. Push these files to your `main` branch on GitHub.
2. Go to the **Actions** tab in your GitHub repository and open the **Build Android APK** workflow.
3. Once finished, download **SubPlanner-Android-APK** from the **Artifacts** section and install `app-debug.apk` on your phone.
4. Native `@capacitor/filesystem` and `@capacitor/share` plugins are pre-wired in `index.html` so every Excel, PDF, Print, and JSON button opens Android's native Share/Save/Print sheet directly inside the APK.
