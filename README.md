# Near Me Shops — Hyperlocal Live Offers Platform

A working implementation of the features described in your project report: geolocation-based
offer discovery (1–10 km radius), real-time updates via Socket.IO, a shop-owner dashboard, an
admin verification panel, in-app chat, click-to-call, and Amazon affiliate reference links —
in a red/orange UI.

## What's actually in this build (read this first)

| Feature | Status |
|---|---|
| Map + radius search, live offer feed | ✅ Fully working |
| Real-time sync (Socket.IO) — new/removed/expired offers push instantly | ✅ Fully working |
| Shop owner dashboard (create/remove offers) | ✅ Fully working |
| Admin panel (verify shops) | ✅ Fully working |
| In-app chat (customer ⇄ shop) | ✅ Fully working (basic — no persistence to disk, resets on server restart) |
| Click-to-call | ✅ Working via `tel:` links — opens the phone's own dialer, no telephony account needed |
| Amazon "reference" links | ✅ Working as affiliate-style deep links — **you must drop in your own Amazon Associates tag** (see below) |
| Native Play Store app | ⚠️ Not published — see "Turning this into an Android app" below. Publishing requires *your own* Google Play Developer account |
| Real VoIP calling / SMS | ❌ Not included — needs a paid provider (Twilio etc.), noted below as an upgrade path |
| Database | Currently in-memory (data resets on server restart) — swap for PostgreSQL + PostGIS for production, matching your report's architecture |

This is a genuine, runnable full-stack app, not a mockup — but a couple of pieces (Play Store
publishing, a real Amazon API, paid telephony) need *your own* accounts/credentials that only
you can create. I've documented exactly how to plug those in.

---

## 1. Project structure

```
near-me-shops/
├── server/              # Node.js + Express + Socket.IO backend
│   ├── server.js
│   └── package.json
├── public/               # Frontend (plain HTML/CSS/JS + Leaflet map)
│   ├── index.html
│   ├── style.css
│   └── app.js
└── README.md
```

## 2. Run it on your computer

**Prerequisites:** [Node.js](https://nodejs.org) v18+ (includes npm). Check with:
```bash
node --version
```

**Steps:**
```bash
cd near-me-shops/server
npm install
npm start
```
Then open **http://localhost:4000** in your browser. That's it — frontend and backend are
served from the same port.

To auto-restart on code changes while developing:
```bash
npm run dev
```

## 3. Run it on your friend's computer

Same three steps as above — Node.js installed, `npm install`, `npm start`. If you want your
friend to use *your* running copy instead of installing anything, use the deployment option
in section 5, and just send them the URL.

## 4. Open it in VS Code

```bash
cd near-me-shops
code .
```
(If `code` isn't recognized, open VS Code → Command Palette → "Shell Command: Install 'code'
command in PATH".) Recommended extensions: **ESLint**, **Prettier**, **Live Server** (for
quick frontend-only previews, though you should run the real server for the app to work).

## 5. Push to GitHub

```bash
cd near-me-shops
git init
git add .
git commit -m "Initial commit: Near Me Shops MVP"
```
Create a new empty repository on github.com (no README/gitignore), then:
```bash
git remote add origin https://github.com/YOUR_USERNAME/near-me-shops.git
git branch -M main
git push -u origin main
```
Add a `.gitignore` with:
```
node_modules/
.env
```

## 6. Deploy so it's reachable on the internet

Cheapest path for a student project:
- **Backend:** [Render](https://render.com) or [Railway](https://railway.app) — free/low-cost
  Node.js hosting. Point it at your GitHub repo, set the start command to `npm start` inside
  `server/`.
- **Frontend:** Since this app serves the frontend from the same Express server, you can deploy
  the whole thing as one service on Render/Railway — no separate hosting needed.
- Your report mentions Vercel + DigitalOcean — that split works too: put `public/` on Vercel and
  `server/` on DigitalOcean, but then update `API_BASE` in `app.js` to point at your DigitalOcean
  URL instead of `window.location.origin`.

## 7. Turning this into an installable app (Android)

The fastest real path is **[Capacitor](https://capacitorjs.com)**, which wraps this exact web
app in a native Android shell:

```bash
npm install -D @capacitor/core @capacitor/cli @capacitor/android
npx cap init "Near Me Shops" "com.yourname.nearmeshops"
npx cap add android
npx cap open android
```
This opens Android Studio, where you can run it on an emulator or a real phone immediately —
no Play Store needed to just install it on your own/friend's device (enable "Install from
unknown sources" and share the built `.apk`).

**To publish on the Play Store**, you additionally need:
1. A [Google Play Developer account](https://play.google.com/console) — **$25 one-time fee**, your own Google account.
2. A signed release build (Android Studio: Build → Generate Signed Bundle).
3. Store listing assets: icon, screenshots, privacy policy URL, short/long description.
4. Submit for review (Google's review typically takes a few days).

I can't create the Google account, pay the fee, or click "submit" on your behalf — but every
technical step up to that point is scriptable and I've laid out the commands above.

## 8. Wiring in real Amazon products

Sign up for the [Amazon Associates Program](https://affiliate-program.amazon.com) (free) to get
your own affiliate tag, then replace `YOUR-AFFILIATE-ID` in `public/app.js`
(search for `tag=YOUR-AFFILIATE-ID`) with your real tag. For live product data (price, stock)
instead of static ASIN links, apply for the
[Amazon Product Advertising API](https://webservices.amazon.com/paapi5/documentation/) — that
requires an approved Associates account with qualifying sales history.

## 9. Upgrading chat and calling

- **Chat:** already real-time via Socket.IO. For persistence across server restarts, swap the
  in-memory `chatMessages` object in `server.js` for a database table (see PostgreSQL note below).
- **Calling:** the "Call shop" button uses `tel:` links, which work today with zero setup — it
  just opens the user's own phone dialer. If you specifically want *in-app* VoIP (no phone
  minutes used), integrate [Twilio Voice](https://www.twilio.com/voice) or a similar provider —
  this needs a paid account and its own SDK integration, which is a separate build.

## 10. Moving from in-memory storage to PostgreSQL + PostGIS

Your report specifies this as the production architecture. The in-memory arrays in `server.js`
(`shops`, `offers`, `chatMessages`) are structured so each can become a table 1:1. At minimum:
```sql
CREATE EXTENSION postgis;
CREATE TABLE shops (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT, category TEXT, phone TEXT, verified BOOLEAN DEFAULT false,
  location GEOGRAPHY(POINT, 4326)
);
CREATE TABLE offers (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  shop_id UUID REFERENCES shops(id),
  title TEXT, discount_type TEXT, discount_value NUMERIC,
  original_price NUMERIC, expires_at TIMESTAMPTZ, amazon_asin TEXT
);
```
A nearby query becomes:
```sql
SELECT * FROM shops WHERE ST_DWithin(location, ST_MakePoint($lng,$lat)::geography, $radius_km * 1000);
```

## 11. Suggested next features (my recommendations)

Beyond what's in your report, worth adding as you build this out:
- **Push notifications** (Web Push / Firebase Cloud Messaging) so customers get alerted even when the tab isn't open.
- **Offer analytics** for shop owners — views, clicks, redemptions.
- **QR-code redemption** — customer shows a QR code in-store, shop scans to mark an offer redeemed (prevents abuse of "unlimited" claims).
- **Multi-language support** (Nepali/Hindi/English) given your target market.
- **Rate limiting** on the offer-creation endpoint once this is public, to prevent spam. 
