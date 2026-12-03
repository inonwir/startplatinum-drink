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

## Admin PIN — one-day event mode
Open Admin and enter PIN 1000. No email/password or device approval required for menu, branding and location configuration. Refresh resets the UI PIN. Anonymous Firebase Auth still runs automatically. Publish the updated firestore.rules from Firebase Console before testing. WARNING: PIN is public in frontend source and all authenticated users (including anonymous users) can modify shared menu/settings and upload images. Only use non-sensitive public menu data; restore restricted rules after the event. Order reads/status changes continue to require the original role rules; separate Barista account or approved role is still required. Never store private information in store/images.

## Barista PIN — one-day event
Barista uses PIN 1000 with no account or device approval. PIN is a UI lock, not server authentication. The queue collection exposes only drink items, pickup location, mode, order ID and status to authenticated users including anonymous sessions; customer names and addresses stay in private orders. Anyone can bypass the PIN to read the queue and advance status. Publish updated firestore.rules before use. New orders create queue and private order documents atomically; old orders lack queue entries and are not shown. Each complete order takes 8 writes, so Spark's 20,000/day allows fewer than 2,500 fully processed orders/day before other writes. Restore restricted rules after the event.

## Event queue & menu groups
Publish latest firestore.rules before use. New orders receive atomic sequential Order#00001 numbers via counters/orders (no manual initialization). Barista can start, finish, call pickup and mark collected; customer orders show live pickup alert. Browser speech may announce the call on the Barista device if supported. Older orders retain their original ID suffix and 4-state workflow. Admin > จัดกลุ่มเมนู configures menu title, groups and order; edit a drink to assign its category. Each complete new order requires 11 document writes (counter + 2 creation + 8 status writes), so Spark allows fewer than 1,818 fully processed orders per day, before other operations. Do not reset the counter while orders exist.
