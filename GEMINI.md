# Lawrenceville Hair Salon — Website Guidelines

This repository hosts the static website for **Lawrenceville Hair Salon** (`https://lawrencevillehairsalon.com`), deployed to **Cloudflare Workers Static Assets** via GitHub Actions.

## Business Information (Source of Truth)
- **Name:** Lawrenceville Hair Salon
- **Domain:** https://lawrencevillehairsalon.com
- **Address:** 1190 Five Forks Trickum Rd SW Ste 2, Lawrenceville, GA 30046
- **Google Maps:** https://maps.app.goo.gl/UJmZTJoFbvcNskZG9?g_st=ic
- **Phone:** (678) 243-5959 (use `tel:+16782435959` for tap-to-call on mobile)
- **Hours:** Mon–Sat: 10:00 AM – 6:30 PM | Sun: 11:30 AM – 5:30 PM
- **Booking / Contact:** Call or message via social media (Instagram, TikTok, or Facebook)
- **Instagram:** https://www.instagram.com/lawrencevillehairsalon/
- **TikTok:** https://www.tiktok.com/@lawrencevillehairsalon
- **Facebook:** https://www.facebook.com/lawrencevillehairsalon/
- 
## Tech Stack & Repo Structure
- Pure static site (HTML, CSS, minimal vanilla JS if needed)—no build step, no frameworks, no npm dependencies unless explicitly requested.
- Deployment config lives in `wrangler.toml` / `wrangler.jsonc` and `.github/workflows/deploy.yml`.
- Keep all image paths relative (e.g., `./images/photo.jpg`) and optimize image sizes for fast mobile loading.

## Design & Content Standards
- **Mobile-first:** Most visitors will arrive from Instagram, TikTok, or Google Maps on their phone. Keep buttons, phone numbers, and map links large and easy to tap.
- **Accessibility:** Use semantic HTML, readable color contrast, descriptive `alt` text on every image, and proper heading hierarchy.
- **Local SEO:** Keep accurate `<title>`, `<meta name="description">`, Open Graph tags, and JSON-LD `HairSalon` structured data in `index.html` matching the business info above.
- **Brand Personality:** Warm, welcoming, clean salon aesthetic. If featuring the salon's mascots/keychain charms (**Moo** and **Hop**), keep them playful and consistent with the salon's social media vibe.

## Guardrails for Automated Edits
- Make **only** the changes requested in the user prompt—do not rewrite unrelated sections or remove existing contact/social links.
- **Do not** modify `.github/workflows/`, `wrangler.toml`, `wrangler.jsonc`, `.gitignore`, or `GEMINI.md` unless explicitly instructed.
- Never hardcode API keys, tokens, or private credentials anywhere in the repository.
- After making edits, double-check that HTML tags are properly closed and all image/asset filenames referenced in HTML/CSS exist in the repo.
