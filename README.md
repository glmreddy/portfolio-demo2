# Portfolio — Marreddy Gade

A static, single-page portfolio site (Data & AI Leader) built with plain HTML/CSS/JS —
no build step, no framework, ready to host on GitHub Pages.

## Folder structure

```
portfolio-demo2/
├── index.html          # main page — all sections live here
├── css/
│   └── style.css       # all styling (light/dark theme via CSS variables)
├── js/
│   └── script.js       # nav, theme toggle, scroll-reveal, stat counters, contact form
├── images/              # profile photo, favicon, project thumbnails (placeholders)
├── resume/
│   └── resume.html     # printable resume (Download Resume button opens this)
├── temp/                # scratch/staging folder, not linked from the live site
├── .nojekyll             # tells GitHub Pages to skip Jekyll processing
└── README.md
```

## Sections included

Home / Hero, About, Experience (timeline), Skills, Projects, Achievements,
Certifications, Contact — plus a sticky nav with dark/light mode toggle and a
mobile hamburger menu.

## Before you go live — customization checklist

- [ ] **Photo**: replace `images/profile.svg` with a real photo. Easiest path:
      add `images/profile.jpg`, then in `index.html` change
      `<img src="images/profile.svg" ...>` to `<img src="images/profile.jpg" ...>`.
- [ ] **Social links**: in `index.html`, replace the placeholder `href="#"` on the
      LinkedIn and GitHub icons (hero section and Contact section) with your real profile URLs.
- [ ] **Contact form**: the form in the Contact section posts to a placeholder
      Formspree endpoint (`https://formspree.io/f/your-form-id`). Sign up at
      [formspree.io](https://formspree.io) (or any form backend) and swap in your real
      form ID — GitHub Pages is static hosting and can't process form submissions itself.
- [ ] **Resume**: `resume/resume.html` is a print-friendly resume page — open it and
      click "Print / Save as PDF" to generate a real PDF, or drop your own
      `resume/resume.pdf` in and point the "Download Resume" button at it instead.
- [ ] **Experience, Projects, Achievements, Certifications**: all content is currently
      realistic placeholder text (generic company names, plausible metrics). Search
      `index.html` and `resume/resume.html` and replace with your real employers,
      project details and numbers.
- [ ] **Education**: add your real degrees in `resume/resume.html` (currently placeholders).

## Running locally

No build tools needed — just open `index.html` in a browser, or serve it locally:

```powershell
# from the portfolio-demo2 folder
python -m http.server 8080
# then visit http://localhost:8080
```

## Deploying to GitHub Pages

1. Create a new GitHub repository (e.g. `portfolio-demo2` or `<username>.github.io`
   if you want it at the root of your GitHub Pages domain).
2. Push this folder's contents to the repo:
   ```powershell
   git init
   git add .
   git commit -m "Initial portfolio site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
3. On GitHub, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to "Deploy from a branch",
   branch `main`, folder `/ (root)`, then **Save**.
5. GitHub will publish the site at:
   - `https://<your-username>.github.io/<your-repo>/` (project site), or
   - `https://<your-username>.github.io/` (if the repo is named `<username>.github.io`).
6. Re-run steps to push future edits — GitHub Pages redeploys automatically on each push to `main`.

## Notes

- All icons are inline SVG (no external CDN/font dependency), so the site works
  fully offline and has no third-party runtime dependencies.
- Dark/light theme preference is remembered via `localStorage` and defaults to the
  visitor's OS preference on first visit.
