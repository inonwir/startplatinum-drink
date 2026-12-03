# StartPlatinum Drink — Firebase Edition

Static web app hosted on GitHub Pages. Firebase Auth and Firestore provide the shared backend. No npm build required.

## Setup
1. Firebase Web app config is already set to startplatinum-drink. Continue setup in https://console.firebase.google.com/.
2. Build > Authentication > Sign-in method: enable Anonymous and Email/Password. Add your GitHub Pages hostname to Authentication > Settings > Authorized domains if needed.
3. Build > Firestore Database: create the default database in production mode, choose region. In Rules paste firestore.rules and Publish.
4. Keep Spark plan. Skip Cloud Storage entirely. In Firestore > Indexes > Single field, add an exemption for collection group images and field data (disable indexing), or deploy firestore.indexes.json through the CLI.
5. Authentication > Users > Add user: create the Admin email/password. Copy its UID. In Firestore Console create collection roles, document ID exactly that UID, field role (string) = admin. Repeat for Barista with role = barista. Never put account passwords in code; role documents can only be provisioned via trusted console/privileged server.
6. Upload app files to GitHub repository root; Settings > Pages > Deploy from a branch > main > /(root). Open the deployed site, select Admin, sign in. The first Admin login seeds menu and store settings if absent. Configure menu, locations and branding there.
7. Verify on another browser or phone: guest orders, customer sees only own orders, Barista sees queue, Admin changes shared settings. Never use open/test-mode database rules.

## Files
index.html, firebase-main.js, firebase-config.js, drink*.svg, .nojekyll are the web app.
firestore.rules, firestore.indexes.json, firebase.json are deployment configuration (not automatically applied by GitHub).
Optional rules CLI: firebase deploy --only firestore:rules,firestore:indexes --project YOUR_PROJECT_ID (requires Firebase CLI).

## Data structure
images/{id}: compressed JPEG data, kind (menus/banners). Menu/settings contain image references.
store/menu: items array (menu names, groups, photo URLs, enabled)
store/settings: name, subtitle, headline, message, banner URL, locations
orders/{autoId}: uid, name, address, store, mode, items, status, createdAt
roles/{uid}: role (admin/barista)

Guests use silent anonymous authentication; their own orders are tied to that browser's Firebase UID. Cart only is local. Staff use email and password. Images are compressed to JPEG and stored individually in Firestore images/{id}, with a maximum 450,000-character encoded payload per image. Use only non-sensitive images. Old image documents remain after replacement; periodically remove unused images via the console. Configuration and orders from the old localStorage version are not migrated.

## Limitations
Firebase public Web app configuration is included; live integration must be tested after enabling services and rules. Security rules restrict roles and reads and status transitions, but no trusted server validates each item against the menu, enforces per-user quotas or prevents anonymous order spam. For a public event, add App Check and server-side order validation/rate limiting; restrict access if needed. Shared menu/settings use last-write-wins and are limited to 1 MiB per Firestore document. Spark free quotas constrain daily reads/writes and storage; service may stop if exceeded. Do not store sensitive personal data; prefer pickup names only. No real payments.

## Admin PIN
After the initial Firebase Admin email/password sign-in, Admin prompts for PIN 1000. It unlocks the Admin UI until refresh or logout. Firebase Auth persists the staff login on the device. The PIN is a convenience screen lock, not a secret/security boundary: it is visible in source code. Firestore Rules and Firebase Auth remain the actual access control; do not share staff accounts or leave a signed-in browser unattended. Sign out on shared devices. Barista continues using Firebase Auth.
