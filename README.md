# FNN static site starter

This is a simple, responsive static site you can deploy **for free** with a custom domain on Netlify, Vercel, GitHub Pages, Cloudflare Pages, Firebase Hosting, or Surge.sh.

## Quick deploy (Netlify Drop – no CLI)
1) Zip this folder.
2) Go to app.netlify.com/drop and drag the zip. (Creates a `*.netlify.app` URL.)
3) Add your custom domain: Site settings → Domain management → Add domain.
4) Follow the DNS prompts (usually a CNAME to `your-site.netlify.app`).

## Replace artwork
Swap `assets/globe-placeholder.svg` with your real globe image and update `<img src="assets/...">` in `index.html` if the filename differs.

## Edit content
- Most text is in `index.html`.
- Colors & spacing are in `styles.css`.
- Fonts are loaded from Google Fonts (Cinzel Decorative + Inter).

## Blog / multiple pages
This starter is a single-page for speed. If you want multi-page:
- Duplicate `index.html` to `about.html`, `government.html`, etc.
- Update the nav links to real pages.
- Or convert to a static-site generator (Eleventy/Hugo) and host on Netlify/Vercel with Decap CMS for a visual editor.

## Accessibility & performance
- Keyboard-accessible mobile menu.
- Responsive layout.
- Lightweight (no JS frameworks).
