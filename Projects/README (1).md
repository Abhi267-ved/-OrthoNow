# OrthoNow — "Book a Consultation" Landing Page

Single-file, dependency-free landing page for OrthoNow's Bengaluru consultation
campaign. No build step, no framework, no external requests.

## Run it locally

No server needed — the spec requires this to run standalone:

```bash
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

Or just double-click the file. It runs entirely from `file://`.

## Verify the dataLayer push

1. Open `index.html` in Chrome.
2. Open DevTools → Console.
3. Fill in a name and a valid 10-digit Indian mobile number (starts 6-9).
4. Click **Book My Consultation**.
5. You'll see logged:
   ```js
   dataLayer push fired: {
     event: "consultation_form_submitted",
     form_location: "landing_page_hero",
     pain_point: "unspecified", // or "knee" / "back" / "both" if a chip was tapped
     campaign: "book_a_consultation_bengaluru",
     page_path: "/index.html"
   }
   ```
6. You can also type `window.dataLayer` directly into the console at any
   point after submit to inspect the full array.

The push fires **only** on validated form submit — not on page load, not on
keystroke. Submitting with an empty name or an invalid phone number shows
inline errors and does not fire the event.

## Deploying (for the PageSpeed screenshot + Loom)

This repo has no backend, so any static host works. Fastest path:

**GitHub Pages:**
```bash
git init
git add .
git commit -m "OrthoNow consultation landing page"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```
Then in GitHub: Settings → Pages → Deploy from branch → `main` / root.
Your live URL will be `https://<username>.github.io/<repo>/`.

**Or Netlify Drop:** drag the folder onto https://app.netlify.com/drop for an
instant URL, no git required, if you want the PageSpeed screenshot faster.

Once live, run the URL through https://pagespeed.web.dev/ (Mobile tab) and
screenshot the score.

## Why this is built to score 90+ on Mobile PageSpeed

- Zero external network requests: no web fonts, no CSS/JS frameworks, no
  images, no analytics scripts. Everything is inline in one ~32KB file.
- All icons are inline SVG — vector, no image decode cost, dimensions fixed
  in markup so nothing shifts on load (no CLS).
- System font stack only — no `@font-face`, so there's no render-blocking
  font request and no flash of invisible/unstyled text.
- The thank-you state is a sibling element toggled with a CSS class, not an
  element injected into the DOM after submit — so the "no reload" UX doesn't
  cost any layout shift either.
- No render-blocking `<script>` in `<head>` — the one script block sits at
  the end of `<body>`.

If your actual score comes in under 90 after hosting, the two most likely
culprits are host-injected overhead (some free static hosts inject their own
analytics/redirect scripts) or testing over a throttled connection with a
CDN cold-start — neither is something in this file's control. Re-run against
GitHub Pages directly if that happens.

## What's intentionally NOT in this file

- **The real GTM container script** (`googletagmanager.com/gtm.js`) — see
  the comment block at the top of `index.html` for the reasoning. The
  commented-out snippet showing exactly where it goes in production is left
  in place.
- **A real backend endpoint** — there's nothing to POST name/phone to in
  this test, so the "submit" is validated client-side and the dataLayer
  push + thank-you state are the full extent of what happens. In
  production, the name/phone would go to OrthoNow's CRM via a real
  endpoint, entirely separately from the analytics push (no PII belongs in
  `dataLayer`).
- **Any additional form fields, secondary CTAs, or nav links** — deliberate,
  per the brief: fewer ways to leave the page without converting.

## File structure

```
.
├── index.html   ← the entire deliverable: HTML + CSS + JS, one file
└── README.md    ← this file
```
