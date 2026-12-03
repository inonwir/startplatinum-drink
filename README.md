# StartPlatinum Drink — Free Drink Ordering

Static, mobile-first web application (HTML, CSS, vanilla JavaScript). No build step or dependencies.

## Features
- Customer: browse drinks, customize options, cart, pickup/delivery and order tracking.
- Barista: manage order status.
- Admin: create, edit, delete and enable/disable drinks; upload images; configure per-drink groups/options/defaults; manage locations; update store name, tagline, headline and banner.
- All drinks are free; no payment.

## Run locally
Open index.html, or run:
```sh
python3 -m http.server 8000
```
Open http://localhost:8000.

## GitHub Pages
1. Create a GitHub repository.
2. Extract this ZIP. Upload the **contents** of the ZIP into its root (index.html and SVG files at root).
3. Under Settings > Pages, choose Deploy from a branch, select main and / (root), then Save.
4. Open the URL displayed in Settings > Pages after deployment.

Alternatively, from the extracted folder:
```sh
git init
git add .
git commit -m "Initial drink ordering app"
git branch -M main
git remote add origin YOUR_REPOSITORY_URL
git push -u origin main
```

## Important limitations
This prototype stores settings, images, cart and orders in localStorage, scoped to the browser and site origin. Settings from the existing hosted site do not automatically transfer to GitHub Pages, and different devices do not share orders. No login or role-based authorization is implemented. Admin and Barista are demo tabs, accessible to anyone who opens this app. Do not use to collect real personal information or manage live event orders until a shared backend and access controls are implemented. No secrets are included.

## Files
- index.html: UI, styles, app logic
- drink0.svg to drink7.svg: original demo drink illustrations
- .nojekyll: GitHub Pages configuration
