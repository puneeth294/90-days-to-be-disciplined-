90 DAYS — TO BE DISCIPLINED
PWA-ready Android web app package

FILES
- index.html: app interface
- manifest.webmanifest: installable-app metadata
- service-worker.js: offline app-shell caching
- icons/: Android/PWA icons

IMPORTANT: HTTPS HOSTING IS REQUIRED
A Progressive Web App must be served from HTTPS (or localhost) for service workers and installation. This ZIP cannot install itself and does not contain an APK.

EASIEST SETUP (GitHub Pages)
1. On a computer, sign in to GitHub and create a new public repository, e.g. disciplined-90-days.
2. Upload the CONTENTS of this folder (index.html, manifest.webmanifest, service-worker.js, icons folder) to the repository root.
3. In repository Settings > Pages, choose Deploy from a branch, select main and /(root), then Save.
4. Wait for GitHub Pages to publish the site. Open the published HTTPS address on your Android phone in Chrome.
5. In Chrome, open the menu (three dots) and choose "Install app" or "Add to Home screen" (wording may vary).
6. Launch the installed app from your home screen.

PHONE-ONLY ALTERNATIVE
A static hosting provider that supports HTTPS can host the same folder. Upload the folder contents and use its HTTPS URL, then install through Chrome.

DATA & PRIVACY
Entries are saved in browser local storage on the device/browser profile. They are not synced to a server and there is no PIN lock in this build. Export JSON backups regularly from Progress. Do not clear Chrome site data unless backed up. Reinstalling, changing browsers, or changing devices may make local records unavailable unless restored from backup.

LIMITATIONS
- No native APK is generated.
- No push notifications in this build.
- Workout calorie burn is manually entered as an estimate.
- Nutritional values are entered manually from your nutrition app.
- No medical diagnosis or automatic clinical nutrition advice.
