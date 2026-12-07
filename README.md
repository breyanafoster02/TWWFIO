# Together We Will Figure It Out — Website

Static site (HTML/CSS/JS, no build step) for TWWFIO, ready for GitHub Pages.

## Files

```
index.html          the whole site (one page with section links)
assets/style.css    styles
assets/main.js      mobile menu + footer year
assets/logo-*.png   logo files (cut from FullLogo.jpg)
assets/favicon.png  browser tab icon
404.html            not-found page
.nojekyll           tells GitHub Pages to serve files as-is
```

## Deploy on GitHub Pages

1. Create a new repository on GitHub (for example `twwfio-website`). Public repos get Pages for free.
2. Upload everything in this folder (keep the `assets` folder and the `.nojekyll` file):
   - In the browser: **Add file → Upload files**, drag the folder contents in, then **Commit changes**.
   - Or from a terminal:
     ```bash
     git init
     git add .
     git commit -m "Initial TWWFIO website"
     git branch -M main
     git remote add origin https://github.com/<your-username>/twwfio-website.git
     git push -u origin main
     ```
3. In the repo go to **Settings → Pages**. Under **Build and deployment**, set **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, then **Save**.
4. After a minute or two the site is live at `https://<your-username>.github.io/twwfio-website/`.

### Custom domain (optional)

To use `TogetherWeWill.com`: in **Settings → Pages → Custom domain** enter the domain, then at your domain registrar add the DNS records GitHub shows you (A records for the apex domain, or a CNAME for `www`). Tick **Enforce HTTPS** once it becomes available.

## Before you launch — fill these in

Search `index.html` for `[PLACEHOLDER` (they show as yellow boxes on the page):

- Board approval date and conflict-of-interest policy link (Transparency section)
- Founder photo — save it as `assets/founder.jpg` and replace the placeholder `<div>` with
  `<img src="assets/founder.jpg" alt="Breyana, founder of TWWFIO">`
- Advisory board names and titles (About section)
- Online donation link (e.g. Zeffy, Givebutter, PayPal Giving Fund)

## Editing

All text lives in `index.html`. Colors are set at the top of `assets/style.css` (`--teal`, `--coral`, etc.).
