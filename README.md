# LactaCare – رعاية الرضاعة

A bilingual Arabic/English, responsive Progressive Web App (PWA) for breastfeeding tracking and postpartum maternal education.

## Features
- Separate pages: Home, Feeding Log, Diaper Tracking, Breastfeeding Guide, Maternal Recovery, Warning Signs, Settings & Backup.
- Quick feed logging (right/left/both breast, duration, time, notes).
- Wet/dirty diaper tracking and daily totals.
- Practical breastfeeding positioning, engorgement, sore nipple, and latch guidance.
- Daily postpartum check-in for bleeding, wound, sleep, mood, fever, and breast symptoms.
- Prominent emergency and same-day warning guidance for maternal and infant red flags.
- Arabic/English interface.
- Local device storage, JSON export/import backup, and data deletion.
- Responsive layout and installable PWA shell.

## Run locally
Because the app uses a service worker, serve the folder through a local web server:
```bash
python -m http.server 8000
```
Then open `http://localhost:8000`.

## Publish with GitHub Pages
1. Create a new GitHub repository.
2. Upload all files in this folder to the repository root.
3. Open **Settings → Pages**.
4. Select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
5. Open the published URL on your phone and use **Add to Home Screen** / **Install**.

## Privacy and limitations
This starter version stores records in the browser's local storage. There is no account, cloud synchronization, or server-side database. Export a JSON backup before changing or clearing browser data. The app does not send automatic alerts, diagnose conditions, or contact emergency services.

Health education is general and should be reviewed by a qualified maternity/breastfeeding clinician before clinical deployment. Emergency symptoms require immediate local emergency care; the app is not a substitute for professional assessment.
