# Haus of Identity: Business Systems Setup Plan

Your one-stop plan for moving your web work into a proper system: GitHub for storage and version history, Cursor for editing, Claude for the brains, and your domain pointed wherever you want it.

Think of it like moving into a proper studio. GitHub is the archive room (every version of everything, forever), Cursor is your workbench, Claude is your assistant sitting at the bench with you, and your domain is the signage out front directing clients to the right door.

---

## Phase 1: GitHub Repository (the archive room)

**Why:** Every file, every version, every change tracked. No more "landing-page-FINAL-v3-ACTUAL.html" chaos.

1. Create a free account at github.com (use your business email)
2. Click **New repository**
   - Name: `haus-of-identity` (or one repo per project, e.g. `haus-landing-pages`)
   - Set to **Private** (your work stays yours)
   - Tick **Add a README file**
3. Suggested folder structure inside the repo:
   ```
   /landing-pages     (the-haus-experience.html lives here)
   /website-copy      (Squarespace copy drafts, FAQ answers)
   /brand             (brand voice docs, keywords, client personas)
   /assets            (logos, graphics. NOT full photo galleries, they're too big)
   ```
4. Install **GitHub Desktop** (desktop.github.com) if you'd rather click buttons than type commands. Totally legitimate choice.

**Do not** store client photo galleries in GitHub. It's built for text and code, not terabytes of RAW files. Keep those on your existing photo storage.

---

## Phase 2: Cursor Setup (the workbench)

1. Download Cursor from cursor.com and install
2. Sign in (you can use your GitHub account, which links everything nicely)
3. Choose a plan. The paid plan includes access to AI models out of the box, so for most people this is the simplest path
4. Open your repo: **File → Open Folder**, or clone it directly: **Clone Repository** and paste your GitHub repo link

---

## Phase 3: Connect Claude (the brains)

Two ways to do this. Pick ONE:

**Option A: Use Cursor's built-in Claude access (easiest, recommended)**
1. In Cursor: **Settings → Models**
2. Select a Claude model from the list (e.g. Claude Sonnet)
3. Done. Usage is covered by your Cursor subscription

**Option B: Bring your own Anthropic API key (more control, pay per use)**
1. Go to **platform.claude.com** and create an account
2. Add a payment method under **Settings → Billing** and buy some prepaid credits (start small, $10 to $20 is plenty). Skipping this is the number one reason a new key doesn't work
3. Go to **Settings → API Keys → Create Key**. Name it something like `cursor-dani`
4. **Copy the key immediately.** It starts with `sk-ant-` and is shown exactly ONCE. If you lose it, revoke it and make a new one
5. In Cursor: **Settings → Models → API Keys**, paste your Anthropic key and enable it
6. Treat the key like a house key. Never paste it into files in your repo, never share it, and set a monthly spending limit in the console so there are no billing surprises

Docs if you get stuck: platform.claude.com/docs

---

## Phase 4: Hosting the Landing Page (GitHub Pages)

Your Squarespace site stays exactly where it is. GitHub Pages is a FREE way to host standalone pages like the-haus-experience.html.

1. In your repo, put the landing page at the top level or in `/landing-pages`
2. Repo **Settings → Pages**
3. Source: **Deploy from a branch**, select `main`, folder `/ (root)`, save
4. Within a few minutes your page is live at `https://YOUR-USERNAME.github.io/haus-of-identity/the-haus-experience.html`
5. Rename the file to `index.html` inside a folder (e.g. `/haus-experience/index.html`) for a cleaner URL

---

## Phase 5: Domain Setup (the signage)

You have two solid options. Recommended: **Option 1**, it keeps your main site untouched.

**Option 1: Subdomain for landing pages (recommended)**
Your main site stays at hausofidentity.com.au on Squarespace. Landing pages live at something like `go.hausofidentity.com.au`.

1. Log in to wherever your domain is registered (your registrar)
2. Open DNS settings
3. Add a **CNAME record**:
   - Host/Name: `go`
   - Value/Points to: `YOUR-USERNAME.github.io`
4. In your GitHub repo: **Settings → Pages → Custom domain**, enter `go.hausofidentity.com.au` and save
5. Tick **Enforce HTTPS** once it verifies (can take up to 24 hours)
6. Your Google Ads then point to `go.hausofidentity.com.au/haus-experience`

**Option 2: Brand new domain**
If you want a dedicated campaign domain (e.g. thehausexperience.com.au):
1. Buy it from an Australian registrar (VentraIP, Crazy Domains, GoDaddy AU etc.). For .au domains you'll need an ABN
2. Point it at GitHub Pages with these DNS records:
   - **A records** on the root: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - **CNAME** on `www`: `YOUR-USERNAME.github.io`
3. Add the domain in **Settings → Pages → Custom domain** as above

**Simple redirect only?** If all you want is one address forwarding to another (no hosting), most registrars have a built-in "domain forwarding" toggle. Two clicks, done.

---

## Phase 6: Versioning in GitHub (how to never lose work again)

The mental model: a **commit** is a saved snapshot, like a Polaroid of your entire project at that moment. You can always go back to any Polaroid.

**The daily rhythm (GitHub Desktop):**
1. Make your edits in Cursor
2. Open GitHub Desktop. It shows every change highlighted
3. Write a short summary of what changed (e.g. "Updated FAQ answers on Haus Experience page")
4. Click **Commit to main**, then **Push origin** (this backs it up to the cloud)

**The daily rhythm (command line in Cursor's terminal):**
```
git add .
git commit -m "Updated FAQ answers on Haus Experience page"
git push
```

**Golden rules:**
- Commit small and often. One change, one commit. "Fixed dark mode contrast" beats "updated stuff"
- Write commit messages your future self will understand in six months
- To see history: the **History** tab in GitHub Desktop, or `git log` in the terminal
- To recover an old version of a file: right click it in History → restore. Nothing is ever truly lost
- For big milestones (e.g. landing page goes live), create a **tag**: `git tag v1.0` then `git push --tags`. Like putting a gold star on that Polaroid

**When to branch:** if you want to experiment (say, testing a totally different headline layout) without touching the live version, create a branch: `git checkout -b headline-experiment`. Play freely, then merge it back if you love it or delete it if you don't.

---

## Suggested Order of Attack

- [ ] Week 1: GitHub account + repo + upload existing files (Phases 1)
- [ ] Week 1: Install Cursor, connect Claude (Phases 2 to 3)
- [ ] Week 2: Publish landing page on GitHub Pages (Phase 4)
- [ ] Week 2: Set up `go.` subdomain, test on your phone (Phase 5)
- [ ] Ongoing: commit and push every time you finish a work session (Phase 6)
