# SlotForge

Rooms, labs and equipment booking that stops double-bookings.

Functional MVP for schools, labs & studios. Original code (single-file HTML/CSS/JS, localStorage) inspired by the problem space of [LibreBooking](https://github.com/LibreBooking/app) (GPL-3.0). No LibreBooking code/branding/assets included — see attribution in the page footer/legal section. If forking LibreBooking later, comply with its licence.

## Features
- Resource calendar list
- Conflict check on add
- Approval-ready records
- CSV export
- Demo sign-in, add/edit/delete/search records, CSV export
- Landing page, pricing ($0/$59/$149/$299), FAQ, privacy, terms, SEO/OG meta, sitemap, robots

## Run locally
Open `index.html` in a browser, or: `python3 -m http.server 8000`

## Deploy (free)
GitHub Pages / Cloudflare Pages / Netlify / Vercel: publish this folder as a static site. No env vars, no backend, no secrets.

## Architecture
Static single-page app; state in browser localStorage (`slotforge_v1`). Next step for production: real auth + Postgres + multi-tenancy + payments.

## Licence
MVP code: MIT (yours to rebrand). Attribution to LibreBooking (GPL-3.0) retained as above.
