# Inward2Onward — Email & Secure Communication Guides (static site)

A four-page static site plus a landing page. No build step, no framework, no database. It's ready to publish to **Cloudflare Pages** straight from a GitHub repository.

## What's in this folder

| File | What it is |
|---|---|
| `index.html` | Landing page that links to all four guides |
| `business-email-setup-guide.html` | The full setup guide |
| `business-email-setup-checklist.html` | One-page printable checklist |
| `business-email-faq.html` | FAQ |
| `private-secure-communication-guide.html` | Private & secure communication guide |
| `404.html` | Branded "page not found" page (Cloudflare Pages serves this automatically) |
| `_headers` | Security + cache headers applied to every page |
| `robots.txt` | Lets crawlers index everything |
| `.gitignore` | Keeps junk files out of the repo |

> **Keep all files in the same folder.** The pages link to each other by filename (e.g. `business-email-faq.html`). If you split them across folders, the links break.

---

## Deploy it — the simple path (GitHub Desktop, no command line)

**You'll need:** a free GitHub account and a free Cloudflare account.

### 1. Put these files in a GitHub repo
1. Install **GitHub Desktop** (desktop.github.com) and sign in.
2. **File → New repository.** Name it something like `i2o-email-guides`. Pick a local folder.
3. Copy every file from this folder into that repository folder.
4. In GitHub Desktop you'll see the files listed. Add a summary ("Initial guides"), click **Commit to main**, then **Publish repository** (uncheck "keep private" if you want it public — either works for Pages).

### 2. Connect the repo to Cloudflare Pages
1. Go to the **Cloudflare dashboard → Workers & Pages → Create → Pages → Connect to Git.**
2. Authorize GitHub and pick your `i2o-email-guides` repo.
3. On the build settings screen:
   - **Framework preset:** None
   - **Build command:** *(leave empty)*
   - **Build output directory:** `/`
4. Click **Save and Deploy.** In under a minute you'll get a live URL like `i2o-email-guides.pages.dev`.

### 3. (Optional) Put it on your own domain
1. In the Pages project → **Custom domains → Set up a custom domain.**
2. Enter the address you want (e.g. `guides.inward2onward.com`). Cloudflare walks you through the DNS step.

From now on, **any change you commit in GitHub Desktop auto-deploys.** Edit a file, commit, done.

---

## Deploy it — the command-line path (if you prefer)

```bash
cd i2o-email-guides-site
git init
git add .
git commit -m "Initial guides"
git branch -M main
git remote add origin https://github.com/<your-username>/i2o-email-guides.git
git push -u origin main
```

Then connect the repo in the Cloudflare dashboard exactly as in Step 2 above.
(Or deploy directly without git: `npx wrangler pages deploy . --project-name i2o-email-guides` — this needs you to be logged into Wrangler with your own Cloudflare account.)

---

## Search setup — already done (confirm the domain)

The search/crawler pieces are in place, built on the assumption that the site is served at **`https://guides.inward2onward.com/`**:

- Each page has a `canonical` link and an `og:url` pointing at its address on that domain.
- `sitemap.xml` lists all five pages.
- `robots.txt` points crawlers to the sitemap.

**If your real domain or path is different** (for example the site's root, or `inward2onward.com/guides/`), update the domain in three places and you're set:
1. The `<link rel="canonical">` and `<meta property="og:url">` in the `<head>` of each of the five HTML pages.
2. Every `<loc>` in `sitemap.xml`.
3. The `Sitemap:` line in `robots.txt`.

A quick find-and-replace of `https://guides.inward2onward.com` with your real address covers all of it. (Or ask and it'll be swapped for you.)

**After the domain is confirmed live,** submit the sitemap once in Google Search Console and Bing Webmaster Tools so the pages get indexed faster.

---

*Inward2Onward LLC — Built Right: Accountable Throughout · ai@inward2onward.com*
