# the-next.com — Site Files

Single-page site for The Next / Peter Smart.

## Files
- `index.html` — complete single-page site, no dependencies, no build step required

## To deploy

### Option A — GitHub Pages (recommended)
1. Create a GitHub repo (public or private)
2. Push this folder: `git init && git add . && git commit -m "init" && git push`
3. Enable GitHub Pages in repo settings → point to main branch
4. In GoDaddy DNS: add CNAME record pointing `the-next.com` → `[username].github.io`

### Option B — Bluehost
1. Log into Bluehost control panel
2. Upload `index.html` to `public_html/` via File Manager or FTP
3. Point GoDaddy DNS to Bluehost nameservers (if not already done)

### Option C — Netlify (drag and drop, no account needed initially)
1. Go to netlify.com/drop
2. Drag the `site/` folder onto the page
3. Get an instant URL
4. Add custom domain in Netlify settings, update GoDaddy DNS

## To update
Edit `index.html` directly. No build process. No dependencies.

## Email
Update `peter@the-next.com` in the contact section once email is set up.
