# GATE DA 2027 · 3-Month Study Planner (GitHub Pages)

A static, zero-backend **GATE Data Science & Artificial Intelligence (DA)** study planner hosted directly on **GitHub Pages** — built around a ~10.5 h/day syllabus schedule (`Oct 5 → Dec 17` syllabus + full mocks & revision until `Feb 6`), daily Aptitude plan, `PYQs & Tests` directory, insights heatmap, and automatic GitHub-synced progress ticks.

- **Live Demo:** https://dronaop.github.io/gate-da-3month-planner/
- **Study Notes (PDFs):** Click **`📚 Study Notes`** in the top bar of the live planner (or browse [`study-notes/`](study-notes/)) to view/download the Hinglish Concept & GATE Trap PDFs for **Machine Learning** (`7` PDFs) and **Probability** (`1` PDF).
- **How storage works:** Only `index.html` (the planner UI) and `progress.json` (your saved ticks) power the tracker. No server, no database.

---

## Quick Setup: Host Your Own Copy & Track Progress (5 Minutes)

### Step 1: Fork this repository
1. Sign in to your GitHub account.
2. Click **Fork** (top-right of this repo) → keep the name **`gate-da-3month-planner`** (or pick any name) → **Create fork**.
   > Make sure the repo visibility is **Public** if you want to use free GitHub Pages and share your progress URL with others.

---

### Step 2: Turn on GitHub Pages
1. Open your forked repo on GitHub.
2. Go to **Settings → Pages** (in the left sidebar).
3. Under **Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` and folder `/ (root)`
4. Click **Save**.
5. Wait ~1–2 minutes and refresh — your live planner URL will appear at:
   ```text
   https://<YOUR-GITHUB-USERNAME>.github.io/gate-da-3month-planner/
   ```

---

### Step 3: Create a Fine-Grained GitHub Token (for ticking boxes)
To let your browser save ticks to `progress.json`, create a **single-repo token** that can ONLY touch this planner repo:

1. Click your **GitHub Profile Picture** (top-right) → **Settings**.
2. Scroll down the left sidebar → **Developer settings** → **Personal access tokens** → **Fine-grained tokens**.
3. Click **Generate new token** and fill in:
   - **Token name:** `gate-da-planner`
   - **Expiration:** **Custom** → pick a date after your exam *(fine-grained tokens last up to 1 year)*
   - **Repository access:** **Only select repositories** → select **`gate-da-3month-planner`**
   - **Permissions → Repository permissions → Contents:** set to **Read and write** *(GitHub automatically includes `Metadata: Read-only`)*
4. Click **Generate token** and **copy the token** immediately (starts with `github_pat_...` — GitHub only shows it once).

---

### Step 4: Sign in on Your Live Planner
1. Open your planner in **owner mode** by adding `#owner` to your Pages URL:
   ```text
   https://<YOUR-GITHUB-USERNAME>.github.io/gate-da-3month-planner/#owner
   ```
2. Paste your `github_pat_...` token into the sign-in box and click **Sign in**.
3. Do this once on each device/browser you study from (laptop, phone, tablet). All devices sync to the same `progress.json` automatically!

---

## Share Your URL to Show Off Your Progress! 🚀

Once you're set up, you can **share your public planner link** (WITHOUT `#owner`):
```text
https://<YOUR-GITHUB-USERNAME>.github.io/gate-da-3month-planner/
```

- **Read-only showcase:** Anyone with this link (friends, study partners, mentors, or social media) can see your live **overall %**, **completed lectures**, **activity heatmap**, and **daily progress** in real time.
- **Safe to share:** Viewers see a clean read-only view with **no sign-in button** and **cannot** change your ticks.
- **Automatic study log:** Every time you tick tasks, the planner commits `progress.json` (`Progress: ticked 3 (D5)`), so your GitHub commit graph also doubles as a verified daily study streak!

---

## How Sync & Security Work

- **Auto-save:** ~2.5 seconds after you tick/untick a task, the planner fetches the latest `progress.json`, merges your changes, and commits them via the GitHub Contents API (so phone and laptop won't overwrite each other). Unsaved ticks also survive a reload or closed tab.
- **Viewers:** Load the latest `progress.json` via GitHub's API (falling back to the cached GitHub Pages copy if anonymous API rate limits are hit).
- **Token privacy:** Your token is stored **only** in that browser's `localStorage` and is sent **only** to `api.github.com`. The planner rejects any token that doesn't belong to the repo owner. Click **Sign out** anytime to clear it from a device, or revoke it in GitHub settings.
- **Token expired:** If your token expires or is revoked, the planner switches to view-only and prompts `"Token expired · sign in again"`. Generate a new token (Step 3) and sign in again.

> **Note:** All `*.github.io` project sites on the same GitHub account share one browser origin (`localStorage`), so only host trusted pages on your GitHub Pages sites.

---

## Customizing the Schedule

- **Different repo name or custom domain:** If your site is not served from `<username>.github.io/<repo>/`, update `CONFIG` near the top of the `<script>` in `index.html` (`owner`, `repo`, `branch`, `path`).
- **Editing tasks (`DAYS`):** Edit the `DAYS` array in `index.html` and commit. Ticks are keyed by position (`m_<day>_<i>`, `e_<day>_<i>`, `apt_<day>`), so append new tasks to the end of a session rather than inserting in the middle after you've already ticked items on that day.
