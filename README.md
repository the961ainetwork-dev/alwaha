# AL WAHA — Live Broadcast & Premium Syndication

A static, single-file web app: home hero with the daily broadcast schedule,
category pages, per-show pages, EN/FR/AR language switching, sign in / sign up,
an admin panel, and a Launch Studio console. Audio is synthesized in the
browser (Web Audio API) — there is no backend and no external media files.

Everything lives in `index.html` (HTML + CSS + JS, no build step, no
dependencies to install).

---

## 1. Deploy to GitHub

```bash
# unzip this project, then from inside the folder:
git init
git add .
git commit -m "Initial commit — Al Waha"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

(Create the empty repo on github.com first, or use `gh repo create` if you
have the GitHub CLI installed.)

## 2. Deploy to Vercel

**Option A — Vercel dashboard (no install needed)**
1. Go to https://vercel.com/new
2. Import the GitHub repo you just pushed.
3. Framework preset: choose **"Other"** (it's a static site — no build
   command, no install command, no output directory needed).
4. Click **Deploy**. Vercel will serve `index.html` at your root URL.

**Option B — Vercel CLI**
```bash
npm i -g vercel     # one-time
cd your-repo-folder
vercel               # follow the prompts, accept defaults for a static site
vercel --prod        # promote to your production URL
```

Either way, Vercel auto-detects a plain static `index.html` at the project
root — no `vercel.json`, build step, or framework config is required.

---

## Important: data persistence

Sign-ups, admin edits (pricing, RSS relays, live/off-air toggles) currently
use a `window.storage` API that **only exists inside Claude's own artifact
runtime.** The code already checks for it and safely no-ops when it's
missing, so the site will run fine on Vercel/GitHub Pages — but:

- Nothing typed into Sign Up, or changed in the Admin panel, will persist
  between page loads or between visitors once this is live on Vercel.
- Every visitor effectively gets a fresh, empty in-memory session.

If you need real persistence in production (actual accounts, an admin panel
that sticks, live listener counts that mean something), that data needs a
real backend — e.g. Vercel KV / Postgres, Supabase, or Firebase — wired into
the `loadPersisted()`, `saveSettings()`, and `saveUsers()` functions in
`index.html`. Happy to help build that out when you're ready.

## Admin access

The admin panel at `#/admin` is gated by a single access code set directly
in `index.html` (search for `ADMIN_ACCESS_CODE`). This is a client-side
check only — anyone who views page source can read it — so treat it as a
UI gate for a prototype, not real authentication.
