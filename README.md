# BENIX SHOP V9 — Render

V8 UI (catalog, Reels, TOP, favorites, cart, RU/UZ, Light/Dark, Telegram checkout). Real backend, initially empty catalog. The demo password is not embedded. Choose a NEW private admin password (the previous HTML password was publicly visible to anyone with the file). Likes/comments are shared, anonymous browser identities; not verified Telegram accounts. Cart stays local. No Telegram bot token required: set the Mini App URL in BotFather, checkout opens @flx_ai with a draft message.

## Recommended: paid always-on Web Service
1. Upload contents of this folder to a private GitHub repo (package.json at root).
2. Render → New → Blueprint → select repo. Review paid Starter plan and persistent disk costs before confirming. Or manually create Web Service, build `npm install`, start `npm start`, health check `/health`.
3. Set `ADMIN_PASSWORD` in Render Environment; never commit it. Set `DATA_DIR=/var/data` and attach a persistent disk mounted at `/var/data`. Blueprint includes disk.
4. Set your deployed HTTPS URL as BotFather's Mini App/menu button URL. Admin: lock icon. Publish items. Health URL: `https://YOUR-SERVICE.onrender.com/health`.

## Free alternative (2 separate deployments)
Free Web Service sleeps after 15 minutes and loses local files on sleep/restart. The following only hides initial Render startup page by serving the UI separately; it does NOT make backend always-on or protect products. Do not use for real orders unless you replace JSON storage with a durable database.
1. Create Free Web Service manually (do not use paid blueprint). Build `npm install`, start `npm start`, health `/health`, set `ADMIN_PASSWORD`.
2. New Static Site, same repo. Build `npm run build:static`, publish directory `public`, set `API_BASE_URL` to Web Service HTTPS origin. Set `FRONTEND_URL` on Web Service to Static Site HTTPS origin (no trailing slash). Redeploy both after changes. Point Telegram at the STATIC SITE URL.
3. UI loads independently, cached catalog when available; shimmer and automatic retry while waiting for API. New visitors must still wait for live data. Optional external uptime monitor: monitor `/health` every 5–10 minutes, subject to Render limits and provider schedule; not a 24/7 guarantee, not preconfigured. Internal timers stop when the server sleeps. Free plan has 750 shared instance-hours/month; restarts and maintenance can still happen.

## Local test
Node 22+, set ADMIN_PASSWORD in shell, run `npm start`, open http://localhost:3000. Data stored in `data/store.json`; do not commit. Backup persistent disk/store regularly. User-generated comments require moderation for public launch. Anonymous likes can be manipulated by resetting browser ID; production Telegram identity verification is a future step.
