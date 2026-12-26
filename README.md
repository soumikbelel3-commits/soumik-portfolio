# Soumik Belel — Portfolio

An ultramodern personal portfolio with a live GitHub projects viewer and a downloadable resume. Pure static HTML/CSS/JS — no build step, no dependencies.

## Pages
- **`index.html`** — main portfolio: hero, stats, the five-stage career path, experience timeline, an interactive skills constellation, selected projects, and contact.
- **`projects.html`** — a projects viewer that pulls my public repositories live from the free GitHub REST API (with offline fallback + caching), plus a resume download and inline preview.

## Tech
- Vanilla HTML, CSS, and JavaScript
- Canvas animations (dot portrait, footer wordmark, data pipeline, skills constellation)
- GitHub public REST API (no key required) for the projects viewer

## Design system
Tokens live in one place — the `:root` block of `styles.css`. `projects.html`
aliases its own names onto those tokens rather than redeclaring the palette, so
a colour or type change is a one-file edit.

- **Type**: `--fs-3xs` … `--fs-3xl` plus two fluid display sizes. 12px is the
  floor for anything a reader has to read.
- **Text colour**: `--text-hi` / `--text-mid` / `--text-lo` are the three usable
  tiers, all passing WCAG AA against the lightest surface in the system.
  `--text-dim` is ornament only — never put it on text.
- **Spacing**: `--sp-1` … `--sp-9`. Section padding, card insets and gaps of
  12px or more come from the scale; smaller optical values stay raw.
- **Motion**: `--ease-out`, `--ease-spring` and `--t-reveal` sit in `:root`
  beside the other tokens. Every animation lives inside
  `@media (prefers-reduced-motion: no-preference)` or checks `REDUCE_MOTION`
  in `script.js`, and the global reduced-motion block stays last in
  `styles.css`. Pointer effects (spotlight, tilt, magnetic pull, cursor glow)
  also require a fine pointer (`FINE_POINTER`). Animate `transform`/`opacity`
  only, using the individual `translate` / `rotate` / `scale` properties so a
  hover lift and a magnetic pull never overwrite each other. Canvas loops pause
  while offscreen or while the tab is hidden.

- **Dot field**: the site's signature is noise resolving into something you can
  read. `createDotField()` in `script.js` drives both the hero portrait and the
  footer wordmark. The portrait `<img>` and the wordmark text stay in the page
  as fallbacks for reduced motion, no JavaScript, or a blocked canvas read.
  The portrait crop is defined twice, in `initPortraitDots()` and
  `.hero-portrait-wrap`; change both together.
- **Project drawings**: each `.proj-viz` SVG shows the kind of work, never
  results. Keep numbers out of them.
- **Cache busting**: bump `?v=` on `styles.css` and `script.js` in both HTML
  files whenever either asset changes.

## Run locally
Serve the folder. (Opening `index.html` directly works too, but browsers block
canvas reads from disk, so you get the still portrait.)

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Deploy
Any static host works (GitHub Pages, Netlify, Vercel, Cloudflare Pages). Keep these files together:

```
index.html  projects.html  styles.css  script.js
portrait-dithered.png  portrait-avatar-dithered.png
profile pic.jpg  Soumik_resume.pdf  resume-preview-1.png
```
