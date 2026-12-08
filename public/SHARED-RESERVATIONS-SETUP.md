# Barren County Golf Simulator — Shared Reservations

This update adds Firebase Realtime Database and Firebase Anonymous Authentication so reservations sync between phones, tablets, and computers. The site intentionally does not fall back to local-only preview mode. Booking remains disabled until Firebase is configured and connected.

## Firebase setup (one time)

1. Open https://console.firebase.google.com/ and create or open the Firebase project for this site.
2. In **Project settings > General > Your apps**, register a **Web app** (the </> icon), if one is not already registered.
3. Copy the Web app configuration object. In `index.html`, replace the placeholders inside `FIREBASE_CONFIG` with the actual values from Firebase.
4. In **Build > Realtime Database**, create/open the database. Copy its URL into the `databaseURL` field. The URL is shown in the database page and may end in `.firebaseio.com` or `.firebasedatabase.app`.
5. In **Build > Authentication > Sign-in method**, enable **Anonymous** sign-in.
6. In **Realtime Database > Rules**, paste the contents of `database-rules.json` and click **Publish**.
7. Confirm the correct Firebase Web App values are saved in `index.html`, then merge this branch into `main` (or commit the files to `main`).
8. After GitHub Pages deploys, open the site in two browsers/devices. Make a test booking on one; it should appear on the other.

## What the rules do

- Visitors are automatically signed in anonymously before the site reads the schedule.
- All signed-in visitors can view the shared schedule.
- A visitor can reserve a time only while that time is empty.
- A visitor can cancel only reservations created by that same browser's anonymous identity.
- Atomic transactions prevent two devices from successfully reserving the same time.
- The optional note is visible to people using the site. Do not enter private information.

Anonymous browser identities are saved by Firebase in that browser. A different browser can see a reservation but cannot cancel it. Cross-device cancellation by the same person would require a persistent sign-in system.

## Existing local preview reservations

The new page attempts to import old preview bookings from the browser that first opens the configured shared version. It cannot retrieve old preview bookings from other devices because those were never uploaded to a server. Re-enter any reservations that were saved only on other devices.

## Security note

Firebase Web App configuration is designed for client-side use. Do not paste a Firebase service-account JSON file, private key, or server credential into this public repository.
