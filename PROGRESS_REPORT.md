# Travel Vault cloud upgrade — PROGRESS REPORT (Batch 1)

## Completed
- Replaced browser-IndexedDB vault with Firebase: Auth (existing login, `uid`) + Storage (files) + Firestore (metadata).
- Storage path `users/{uid}/vault/{docId}/{fileName}`; metadata `users/{uid}/vault/{docId}` (name, cat, tripId, type, size, path, createdAt, updatedAt).
- 25 MB max, PDF/JPG/PNG only (extension + MIME + file-signature check), upload progress bar, cancel, per-file error messages, orphan cleanup if metadata write fails.
- Preview (PDF iframe / image), download (falls back to signed link if bucket CORS not set), search, category filter, rename, delete (Storage + Firestore).
- Realtime cross-device sync via `onSnapshot`; status line ("Cloud synced · N documents") with retry on error.
- Migration: if old local documents exist for the logged-in UID, a banner offers "Migrate to my account"; each file is uploaded, then removed locally only after success.
- Secure rules: owner-only Firestore + Storage, strict field/type/size validation, files immutable, rename-only updates, everything else denied.
- Existing categories, UI classes, trip scoping and all other app features preserved. No admin keys added.
- Removed the misleading "Local prototype" warning and the false "AES-256 end-to-end" marketing text.

## Modified / new files
- NEW/REWRITTEN: `travel-vault.js` (cloud vault, classic script)
- MODIFIED: `firebase-init.js` (Storage SDK → `JJ.ST`), `script.js` (old IndexedDB vault block removed), `firestore.rules` (+`vault`), `storage.rules` (25 MB, new path), `firebase.json` (+storage rules), `cors.json` (GET/HEAD), `gsap-animations.js` (one text string)
- MOVED: old unused module → `legacy/travel-vault.e2ee-module.unused.js`
- NEW: `PROGRESS_REPORT.md`

## Tested
- Syntax check of all changed JS; mock-based run (in-memory Firebase stand-in that enforces the rule constraints) of upload validation, listing, search, trip filter, preview, download, rename, delete, logged-out view: PASS.

## NOT tested (needs your real Firebase project / browser)
- Real Firebase upload/download, deployed rules (no emulator available here), IndexedDB migration, cross-device sync, UI look in browser.

## Pending / known issues
- Migrated docs get a new upload date (rules require server time).
- Only documents saved under the logged-in UID are migrated (offline-mode `local` ones are not).
- Duplicate stray files in repo (`script (2).js`, `firestore (5).rules`, etc.) left untouched.
- No end-to-end (client-side) encryption; files are private to your account and encrypted by Google at rest/in transit.

## Exact next steps (you)
1. Firebase Console → Storage → enable (Blaze may be asked).
2. Publish `firestore.rules` and `storage.rules` (or `firebase deploy --only firestore:rules,storage`).
3. Apply CORS (for in-app download): `gsutil cors set cors.json gs://journeyjar-b7f0b.firebasestorage.app` (add your site origin to `cors.json` if different).
4. Upload the files to your host, hard-refresh, log in, open Travel Vault, test upload/preview/download/delete on two devices, and migrate old files if the banner appears.
5. Send me any console errors; next batch = fixes from your real-world test.
