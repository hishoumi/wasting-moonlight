# Deploy "wasting moonlight" on GitHub Pages

Assumes your GitHub username is `hishoumi`. If it is different, swap it in every URL below.

## 0. Before you publish: swap the placeholders
Open `index.html` and search for:
- `hello@hishoumi.dev` — footer email (use your real address or remove the line)
- the `Instagram ↗` and `LinkedIn ↗` links in the footer — they point to `#` right now
- `https://github.com/hishoumi` — GitHub links in the nav and FAQ card

## 1. Create the repository
On github.com: **New repository**
- Name: `wasting-moonlight` (GitHub turns spaces into hyphens, so "wasting moonlight" becomes this)
- Public (GitHub Pages is free for public repos)
- Do NOT tick "Add a README" (this folder already has one)

## 2. Upload the files
### Option A — command line
    cd wasting-moonlight
    git init -b main
    git add .
    git commit -m "first commit"
    git remote add origin https://github.com/hishoumi/wasting-moonlight.git
    git push -u origin main

With the GitHub CLI instead (creates the repo and pushes in one go):

    gh repo create wasting-moonlight --public --source=. --push

### Option B — in the browser
On the empty repo page click **uploading an existing file**, drag in everything from the folder
(`index.html`, `README.md`, `DEPLOY.md`, `.nojekyll`, `.gitignore`), then **Commit changes**.
`index.html` must sit at the top level of the repo, not inside a subfolder.

## 3. Turn on Pages
Repo → **Settings → Pages**
- Source: **Deploy from a branch**
- Branch: `main`, folder `/ (root)` → **Save**

After about a minute the site is live at:

    https://hishoumi.github.io/wasting-moonlight/

## 4. Updating later
Edit `index.html`, then:

    git add . && git commit -m "update" && git push

Pages redeploys on its own. Hard-refresh (Ctrl/Cmd + Shift + R) if you still see the old version.

## Optional: custom domain
Settings → Pages → **Custom domain**, enter it, and add the DNS records GitHub shows.
Tick **Enforce HTTPS** once it is available.

## Troubleshooting
- **404 page:** wait a minute, and check that `index.html` is in the repo root and the branch is `main`.
- **Plain / unstyled text:** the page loads GSAP, Lenis and Google Fonts from CDNs, so it needs internet.
- **Loading screen never ends:** it gives up after 7 seconds on its own; check the browser console
  for a blocked CDN request (ad blockers or strict networks can do this).
