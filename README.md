# Matchday Manager — marketing site

Static marketing + legal site for **Matchday Manager**, hosted on **GitHub Pages** at the apex
domain **`matchdaymanager.app`**.

- Hand-authored static HTML + CSS. **No build step**, **no Node toolchain**, **no GitHub Actions.**
- Tailwind is loaded via the Play CDN; Inter via Google Fonts. The branch is served as-is.
- Deploys via GitHub Pages **"Deploy from a branch"** (the owner is near their Actions budget — do **not** add `.github/workflows/*`).

## Pages
| File | Purpose |
| --- | --- |
| `index.html` | Landing page (hero, 6-card feature grid, Matchday Pro teaser, screenshots, final CTA, footer) |
| `privacy.html` | Privacy Policy — **required** by Apple at App Store submission |
| `support.html` | Support / contact + FAQ — **required** by Apple at App Store submission |
| `terms.html` | Terms of Use |
| `404.html` | Friendly not-found page |
| `robots.txt`, `sitemap.xml` | SEO |
| `CNAME` | Apex domain for Pages (`matchdaymanager.app`) |
| `.nojekyll` | Serve files as-is (needed for `/.well-known/`) |
| `.well-known/apple-app-site-association` | **Stub** for future iOS Universal Links |
| `assets/` | `logo.svg`, `icon.png`, `favicon.png`, `og-image.png`, `screenshots/` |

## Known stubs / TODOs (search the codebase for `TODO`)
- **App Store links** — every download CTA and badge is `href="#"` with a `<!-- TODO: App Store URL -->`
  comment. The app is in TestFlight beta; swap in the real URL at launch.
- **TestFlight public link** — `<!-- TODO: TestFlight public link -->` next to the "In TestFlight beta" notes.
- **Screenshots** — `assets/screenshots/shot-{1,2,3}.svg` are branded placeholders labeled
  `TODO: real screenshots`. Replace with real app captures (and re-point `index.html` if you change filenames/extensions).
- **OG image** — `assets/og-image.png` (1200×630) is a clean branded card; refresh if the messaging changes.
  Source vector is `assets/og-image.svg` (rasterize with any SVG→PNG tool).
- **Support email** — `support@matchdaymanager.app` is published across the site (confirmed address).
  ⚠️ **This mailbox still needs receiving/forwarding configured to actually deliver mail.** Set up an inbox
  or a forwarding rule (e.g. via your domain registrar's email forwarding, or add an MX/route in Resend/Cloudflare/etc.)
  before relying on it. The address is intentionally published now regardless.
- **`apple-app-site-association`** — empty placeholder; fill in `applinks.details` when Universal Links are wired up.

---

## Deploy: create the repo and push (run these yourself)

This repo is committed locally but has **no remote** and was **not pushed**. From the repo root
(`/Users/trutch/Dev/matchdaymanager-site`):

```bash
# 1. Create the GitHub repo (public) and add it as the remote.
#    Option A — GitHub CLI:
gh repo create matchdaymanager-site --public --source=. --remote=origin

#    Option B — manually: create an empty repo named "matchdaymanager-site" on github.com, then:
# git remote add origin git@github.com:<your-user>/matchdaymanager-site.git

# 2. Push main.
git push -u origin main
```

## Deploy: configure GitHub Pages (branch-based — NO Actions)

1. On GitHub: **Settings → Pages**.
2. **Build and deployment → Source = "Deploy from a branch"** (do **not** pick "GitHub Actions").
3. **Branch = `main`**, **Folder = `/ (root)`** → **Save**.
4. **Custom domain**: the `CNAME` file already contains `matchdaymanager.app`. GitHub should pick it up;
   if the field is empty, enter `matchdaymanager.app` and Save.
5. Wait for the TLS certificate to provision (can take a few minutes up to ~an hour after DNS resolves),
   then tick **Enforce HTTPS**.

## DNS: point the apex at GitHub Pages

⚠️ **Do NOT remove the existing email DNS records.** `matchdaymanager.app` already has Resend records on
the `send.` subdomain and a `_dmarc` TXT. **Only ADD** the apex records below — the email records coexist.

Add these **A** records on the apex (`@` / root):

```
@   A   185.199.108.153
@   A   185.199.109.153
@   A   185.199.110.153
@   A   185.199.111.153
```

Optional **AAAA** (IPv6) records on the apex:

```
@   AAAA   2606:50c0:8000::153
@   AAAA   2606:50c0:8001::153
@   AAAA   2606:50c0:8002::153
@   AAAA   2606:50c0:8003::153
```

Optional `www` redirect to the apex:

```
www   CNAME   <your-user>.github.io.
```

Verify once DNS propagates:

```bash
dig +short matchdaymanager.app A          # expect the four 185.199.x.153 addresses
curl -I https://matchdaymanager.app       # expect HTTP 200 once HTTPS is enforced
```

## Local preview

No build needed — just serve the folder:

```bash
python3 -m http.server 8000     # then open http://localhost:8000
```
