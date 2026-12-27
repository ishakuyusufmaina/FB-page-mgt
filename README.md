# Facebook page bot
AI drafts posts and comment replies. Nothing is published until you approve it.

## Deploy (about 15 minutes)
1. **Firebase:** open your project > Firestore Database > Create database (name `(default)`, production mode). The bot's service account can access it; keep public rules closed.
2. **Facebook:** `PAGE_ACCESS_TOKEN` must be a long-lived *Page* token with `pages_manage_posts`, `pages_read_engagement`, `pages_read_user_content`, `pages_manage_engagement`.
3. **Edit** `PAGE_BRIEF` in `wrangler.toml` to describe your page.
4. **GitHub:** create a private repo and upload these files (include the `.github` folder). Never commit your token or Firebase JSON.
5. **Cloudflare:** create an API token (template "Edit Cloudflare Workers") and copy your Account ID. Open the Workers section once to set up your `workers.dev` subdomain.
6. **GitHub > Settings > Secrets and variables > Actions:** add `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`.
7. **GitHub > Actions > Deploy > Run workflow.**
8. **Cloudflare > your Worker > Settings > Variables and Secrets**, add as type *Secret*:
   - `PAGE_ACCESS_TOKEN`
   - `FIREBASE_CRED` (the whole service account JSON)
   - `ADMIN_KEY` (a long random password you make up)
9. Open `https://fb-page-bot.<your-subdomain>.workers.dev`, enter the admin key, press **Write a new post**.

## Good to know
- Drafts are created daily at 09:00 UTC (change `crons` in `wrangler.toml`).
- Comment checks cover the 5 latest posts, 10 newest comments each, up to 5 new replies per run.
- Errors appear on the approval page; scheduled-run errors appear in the Worker's logs.
