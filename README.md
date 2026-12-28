# vitya-soft.github.io

Vitya Soft landing page for production systems.

## Featured system

- HOME — Home Operations & Maintenance Engine

Static HTML, CSS and JavaScript, ready for GitHub Pages.

## Languages

Every page is trilingual: English, Hungarian and — for fun — Pirate English.
Copy lives in `data-en` / `data-hu` / `data-pr` attributes (plus `data-title-*`,
`data-description-*` on `<body>` and `data-aria-*` for `aria-label`s), and the
switch in the header is driven by `site.js`. English is the fallback for any
missing translation, and `site.js` is kept byte-identical in all four site
repositories.

The four sites are four separate origins, so `localStorage` cannot carry the
chosen language between them. Links to a sibling site are rewritten to carry a
`?lang=` parameter, which the target page adopts on load and then removes from
the address bar.

Pirate English also swaps the artwork: an `<img>` carrying `data-logo-pr` shows
its pirate mascot in that language and returns to the original logo in English
and Hungarian.

Translations have different lengths, so `site.js` measures every translated
element in all three languages once the page has loaded and reserves the
largest box it needs — width for anything sitting in a horizontal row,
height for everything else. Switching languages therefore never moves the
layout. The measurement is repeated after the webfonts settle and after a
viewport resize.

## HOME App Store information pages

- `/home/` — verified product summary and marketing URL.
- `/home/support.html` — support contact and account help.
- `/home/privacy.html` — privacy policy and account deletion information.

These pages support English and Hungarian through the shared language engine.
Legal copy uses unchanged English as the Pirate English fallback to avoid
altering its meaning. They use local assets and no third-party scripts.

The 2026-10-15 policy names netcup (operator-confirmed), describes the actual
account deletion scope, and makes no unsupported promise about automatic
server-log or backup retention. HOME and GitOps follow-ups are recorded in
`vitya-soft/HOME/docs/operations/app-store-readiness-2026-10-15.md`.

## FORK and LIST App Store information pages

- `/fork/` and `/list/` — product summary and marketing URL.
- `support.html`, `privacy.html` and `terms.html` in each — the pages App Store
  Connect links to.

The texts follow `apps/web/src/lib/legal.ts` of the FORK and LIST repositories
(English and Hungarian), with three deliberate differences: netcup is named as the
hosting provider, no fixed backup-expiry period is promised (the GitOps runbook
only documents manual backups), and a section covers GitHub Pages itself. When the
product texts change, update these pages too. They share `home/info.css`.
