My 2nd Journey — installable web app

Files:
- index.html: the complete journal app
- manifest.json: install metadata
- sw.js: basic offline cache

Features:
- Day 1–365 calendar
- Per-day priority, satisfied and unsatisfied task lists
- Ten reflection lines per day
- Five editable Progress pages with tickable tasks
- Five editable Routine pages with tickable tasks
- Local browser saving and JSON export/import backup

Important:
Data is saved in the browser's local storage on the device. It is not cloud-synced.
Use Backup > Download backup regularly. Keep the backup file somewhere safe.
To install as a home-screen app, host these files on an HTTPS static host, open the hosted link in Chrome on Android, then use the browser menu > Add to Home screen / Install app.
This is a web app/PWA project, not a signed Android APK.
