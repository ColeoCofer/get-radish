# get-radish

Public website for the **Radish** iOS app — marketing landing page **and** the app's legal pages
(privacy policy + support), served via GitHub Pages.

- **Live:** https://coleocofer.github.io/get-radish/
- **Privacy:** https://coleocofer.github.io/get-radish/privacy.html
- **Support:** https://coleocofer.github.io/get-radish/support.html

This repo is intentionally **public** (the app's own source repo is private) and contains only the
marketing site + hosted legal text — no app code.

## Layout

```
index.html      Marketing landing page
privacy.html    Privacy policy   (source of truth: Macroni app repo docs/privacy-policy.md)
support.html    Support / FAQ
css/styles.css  Styles (brand palette from the app icon)
assets/         Logo, app icon, and images:
  screenshots/  Raw iPhone + Watch captures shown inside the CSS device frames
  duo/          Framed iPhone Duo shots (open + closed), from Macroni marketing/screenshots/framed-duo
  gallery/      The nine App Store images (Macroni marketing/screenshots/framed/Ai Updated/Correct)
  brand/        Food-photo header background + the social share image (og.jpg)
.nojekyll       Serves the static HTML/CSS as-is (no Jekyll build)
```

Plain static HTML/CSS, no build step. Preview locally with any static server:

```bash
python3 -m http.server 8080   # http://localhost:8080
```

## Notes

- The old Jekyll setup (`_config.yml`, `index.md`, `support.md`, Cayman theme) was replaced by this
  static site on 2026-07-11. History is preserved in git.
- When a custom domain is purchased, add a `CNAME` file and point DNS at GitHub Pages.
- To update the privacy policy, edit the app repo's `docs/privacy-policy.md` (source of truth) and
  mirror the change into `privacy.html` here.
