SCHOOL SURVEILLANCE & SAFETY RECORD SYSTEM — ANDROID PWA (CLASS XII)

WHAT THIS VERSION DOES
- Installable Progressive Web App (PWA), opens from Android home screen.
- Uses IndexedDB in the browser as a mobile-friendly local database.
- Works offline after first successful visit/install, provided the browser has cached the app.
- Visitor register, entry/exit log, incident reports, dashboard and simulated camera statuses.
- Export/import JSON backup.

IMPORTANT LIMITATION
This version stores records locally in the browser on ONE device. It does not sync between phones, and clearing browser site data may remove records. Export backups regularly. It is a demonstration, not a secure school records product. Do not enter real student personal information.

HOW TO USE WITHOUT A LAPTOP
PWA installation requires the files to be served from a secure HTTPS website (or localhost). You can publish these files using an online static hosting service from your Android phone's browser, or ask a teacher/friend to publish them once. After publication:
1. Open the HTTPS website in Chrome on Android.
2. Choose Chrome menu (⋮) > Install app or Add to Home screen.
3. Open the installed School Safety app.
4. Demo PIN: 1234.
5. It works offline after the first load/install, and data remains on that same browser/device.

A ZIP file alone cannot install itself as a PWA. It must first be hosted over HTTPS. Hosting providers may change their free-plan rules; check current terms. Do not upload real school/student records to a public demo.

FILES
index.html: application screen
style.css: mobile responsive design
app.js: UI, IndexedDB operations, export/import
manifest.webmanifest: PWA metadata
sw.js: offline service worker
icon-192.png and icon-512.png: app icons

PRIVACY / SAFETY
Camera statuses are fictional examples; no CCTV, image, audio, face recognition, biometric or location capture exists. Use sample data only. Any real school deployment needs school approval, transparent notice, restricted access, data minimization, retention/deletion rules and legal/policy review.
