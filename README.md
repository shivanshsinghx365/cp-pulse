# CP Pulse

**Rolling 12-month competitive programming tracker, gap analyzer & private upsolve hub** covering **LeetCode (Weekly, Biweekly & POTD)**, **Codeforces (Div. 4 / 3 / 2 / 1+2)**, and **AtCoder ABC** over a **rolling 365-day sliding window**.

[![Open CP Pulse](https://img.shields.io/badge/Live_App-CP_Pulse-0284c7?style=for-the-badge&logo=googlechrome&logoColor=white)](https://shivanshsinghx365.github.io/cp-pulse/)
[![React](https://img.shields.io/badge/React-18-149eca?style=flat-square&logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06b6d4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Firebase](https://img.shields.io/badge/Firebase-Auth_%26_Firestore-ffca28?style=flat-square&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![GitHub Pages](https://img.shields.io/badge/Deployed-GitHub_Pages-181717?style=flat-square&logo=github&logoColor=white)](https://shivanshsinghx365.github.io/cp-pulse/)

---

## Features

- **POTD & Dynamic Upsolve Queue**
  - Today's LeetCode Problem of the Day with live fallback via Cloudflare Worker and related 12-month contest follow-ups.
  - Prioritized upsolve buckets with live counts (**Tried & Unsolved**, **Contest Missed**, **Recent POTDs**, **POTD Match**, **Topic Growth**), rating-accurate Early/Late filtering, search, pagination, and one-click filter reset.
  - Status tracking (`Todo` / `Done` / `Revisit`), per-problem notes, and owner-only **Gemini AI Coach** hints (cached in memory across tab switches).
- **Performance Overview**
  - Cross-platform standing cards for Codeforces, AtCoder, and LeetCode with recent deltas, topic health split, top clean wins, and highest-priority struggling problems.
- **Weak Points & Tag Audit**
  - Codeforces rating distribution, attended contest slot consistency (`A–D` on CF, `Q1–Q4` on LC), and a **sortable Tag-by-Tag Audit table** where clicking any topic jumps directly to matching upsolve drills.
- **1-Year Contest Heatmap**
  - Topic × question-slot frequency heatmap across LeetCode Weekly/Biweekly, Codeforces Div. 1+2/2/3/4, and AtCoder ABC, with toggleable generic tags and a drill-down panel with `done/total` progress and status filters.
- **Resilient Live Fetching & Theme Support**
  - Independent `Promise.allSettled` fetching per platform (partial failures never wipe healthy data), Enter-key submission on the handle bar, stale-request protection, dismissible error banners, and dark/light mode.

---

## Security & Guest vs. Owner Design

- **Guest Mode (Zero Login Required):** Visitors can explore the public 12-month contest heatmap, today's LeetCode POTD, and enter **their own** Codeforces / AtCoder / LeetCode handles to analyze their profile live in-browser. **Guests never read or write to your Firebase and never see your handles, ratings, notes, or Gemini API key.**
- **Owner Mode (Google Sign-In via Firebase Auth):** Signing in as the repository owner unlocks:
  - Persistent **Tickmarks (`Todo` / `Done` / `Revisit`)** and **Per-Problem Notes** in Cloud Firestore.
  - **Auto-synced private handles & snapshot** stored in `cp_pulse_users/{uid}/private/*`.
  - **Owner-only Gemini AI Coach** (your Gemini API key is stored strictly inside your private Firestore document, protected by `firestore.rules` — **never** bundled into the public repo or `dist/`).

---

## Tech Stack

- **Frontend:** React 18, TypeScript 5, Vite 6, Tailwind CSS 4, `lucide-react`
- **Auth & Persistence:** Firebase Auth (Google Sign-In) & Cloud Firestore (owner-only rules)
- **Live Data Proxy:** Cloudflare Worker (`worker/cp-proxy.js`) for LeetCode GraphQL CORS & live POTD fallback; native CORS APIs for Codeforces & AtCoder (`kenkoooo.com`)
- **AI Coach:** Google Gemini API (`v1beta/models` dynamic Flash discovery with fallback)
- **Automation & Hosting:** Daily GitHub Actions workflow (`scripts/sync_all.py`) syncing `public/data/*.json` and deploying to GitHub Pages

---

## Step-by-Step Setup Guide (Fork / Self-Host)

### 1. Create a Firebase Project
1. Go to [Firebase Console](https://console.firebase.google.com/) → **Add Project** → Register a **Web App**.
2. Go to **Authentication → Sign-in method**:
   - Enable **Google** (one-click OAuth).
   - Go to **Authentication → Settings → Authorized domains** → **Add domain** → add `<YOUR_USERNAME>.github.io`.
3. Go to **Firestore Database → Create database** (Production mode).
4. Paste the rules from `firestore.rules` (replacing the email inside `isOwner()` with your Google email) and **Publish**.

### 2. Deploy the Free Cloudflare Worker (for Live LeetCode & POTD)
Codeforces (`codeforces.com/api/*`) and AtCoder (`kenkoooo.com/atcoder/proxy/...`) work directly in the browser via CORS, while LeetCode's GraphQL API blocks browser CORS. A free-tier Cloudflare Worker solves this:
1. Open `worker/cp-proxy.js` and add your GitHub Pages origin (`https://<YOUR_USERNAME>.github.io`) to `ALLOWED_ORIGINS`.
2. Deploy using **either** method:
   - **Option A (CLI, Node 20+):**
     ```bash
     cd worker
     npx wrangler@3 login
     npx wrangler@3 deploy
     ```
   - **Option B (Cloudflare Dashboard, no CLI):**
     Go to [dash.cloudflare.com](https://dash.cloudflare.com) → **Workers & Pages → Create → Start with Hello World!** → name it `cp-proxy` → **Deploy** → **Edit code** → paste `worker/cp-proxy.js` → **Deploy**.
3. Copy your Worker URL (e.g. `https://cp-proxy.<your-subdomain>.workers.dev`).

### 3. Push to GitHub & Configure Variables / Secrets
1. Fork or push this repo to GitHub, then go to **Settings → Pages → Source** and select **GitHub Actions**.
2. In **Settings → Secrets and variables → Actions → Variables**, add:
   - `VITE_FIREBASE_API_KEY`
   - `VITE_FIREBASE_AUTH_DOMAIN`
   - `VITE_FIREBASE_PROJECT_ID`
   - `VITE_FIREBASE_STORAGE_BUCKET`
   - `VITE_FIREBASE_MESSAGING_SENDER_ID`
   - `VITE_FIREBASE_APP_ID`
   - `VITE_OWNER_EMAIL` (your Google Sign-In email)
   - `VITE_CP_PROXY_URL` (your Cloudflare Worker URL from Step 2)
3. *(Optional)* In **Settings → Secrets and variables → Actions → Secrets**, add:
   - `GEMINI_API_KEY` (lets the daily GitHub Action auto-tag brand-new untagged contest problems)
   - `FIREBASE_SERVICE_ACCOUNT` + `OWNER_UID` (optional: if you also want the daily GitHub Action to push your private snapshot to Firestore; otherwise live browser fetch updates it automatically)
4. Trigger **Actions → Sync Rolling 12-Month CP Data & Deploy to GitHub Pages → Run workflow** once.
5. Open your live site → click **Owner Sign In** → open **Settings** → enter your **CF / AtCoder / LeetCode handles** and your **Gemini API Key** (for in-app AI Coach Hints).

---

## FAQ & How It Stays Up to Date Automatically

- **Why do Guests and Owner see the same contest count (200+ contests) and Heatmap?**
  That dataset (`public/data/contests_1yr.json`) is the **global public catalog** of LeetCode Weekly/Biweekly, Codeforces Div 1–4, and AtCoder ABC contests held worldwide in the last 365 days — not personal user data. For Guests, the heatmap shows global topic frequencies with zero personal weak-tag highlights or tickmarks.
- **How do ratings & missed problems stay fresh?**
  - **Codeforces:** Fetched live in-browser (`codeforces.com/api/*`).
  - **AtCoder:** Submissions & rating history fetched live in-browser (`kenkoooo.com` + `kenkoooo.com/atcoder/proxy/...`).
  - **LeetCode:** Contest ranking, history, and live POTD fallback fetched via your Cloudflare Worker (`cp-proxy`), and missed Q1–Q4 problems are matched client-side against the rolling 1-year contest dataset.
- **What about AI Coach Hints when Gemini models update?**
  `fetchGeminiHint` dynamically queries `GET /v1beta/models` for your API key at runtime and falls through available Flash models if one is overloaded (`503`/`429`) or deprecated (`404`).
- **Does the daily GitHub Action stop after 60 days without commits?**
  No — the scheduled workflow commits updated `public/data/*.json` with `[skip ci]` so GitHub keeps the daily schedule active.

---

## Local Development

```bash
npm install
python scripts/sync_all.py --public-only   # refreshes public/data/*.json
npm run dev
```

For a production build check:

```bash
npm run build
npm run preview
```
