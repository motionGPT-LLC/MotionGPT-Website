# MotionGPT LLC — Legal Site

A minimal static website containing **Privacy Policy** and **Terms & Conditions** for MotionGPT LLC.

**Effective Date:** October 31, 2025  
**Contact:** founder@motiongpt.com  
**Address:** 930 S 4th St, Ste 209 #5883, Las Vegas, Nevada 89101

## Files
- `/index.html`
- `/privacy.html`
- `/terms.html`
- `/assets/style.css`
- `/robots.txt`
- `/sitemap.xml`

## Quick Deploy

### Option A — GitHub Pages
1. Create a new repo named `motiongpt-site`.
2. Upload all files from this folder to the repo root.
3. In GitHub: *Settings → Pages → Build and deployment → Source: Deploy from a branch*; select `main` and `/ (root)`; Save.
4. Your site will be live at `https://<your-username>.github.io/motiongpt-site/`.
5. To use your domain `motiongpt.com`, add a CNAME record pointing to `your-username.github.io` and add a `CNAME` file with `motiongpt.com` in the repo root.

### Option B — Vercel
1. Go to vercel.com → **New Project** → Import the repo or upload the folder.
2. Framework preset: **Other** (static).
3. Deploy. Then set your custom domain `motiongpt.com` → Add DNS (A/AAAA/CNAME) as instructed.

### Option C — Netlify
1. Drag-and-drop this folder into app.netlify.com or connect the Git repo.
2. Build command: (leave blank). Publish directory: `/`.
3. Assign your custom domain in Netlify Domain settings.

## Link to policies in SMS
Use absolute links after deploy, e.g.:
- `https://www.motiongpt.com/privacy.html`
- `https://www.motiongpt.com/terms.html`
