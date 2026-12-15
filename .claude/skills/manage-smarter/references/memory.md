# Memory (public-safe). Update, do not just append.

## Site facts
- Static HTML on Cloudflare; a push to `main` deploys in 1-2 min. Pages: home (`index.html`, ar/tr/en via a JS dictionary), `/services/`, `/dalelak/`, `/privacy/`, a competitions page, `/cas/`, and the unlisted `/ikamet/`.
- `/ikamet/` = Maher's personal service ad (helping Syrians in Türkiye turn the kimlik into a residence permit): Arabic only (his request), premium navy and gold, tap-to-call and WhatsApp (0553 555 43 61), link-preview image `ikamet/og.jpg` (1200x630), not in the sitemap and not linked from home on purpose. No prices, guarantees or success numbers; includes a small eligibility disclaimer.
- Contact facts for the main brand are in `managesmarter-magic/SKILL.md`.
- A logo concept for the ikamet service was drawn (doorway arch + dome and minarets, navy/gold, name "إقامة إسطنبول"); files were sent in chat, not yet added to the site.

## Positioning (Dec 15 2026)
- Manage Smarter is now pitched as running ANY organization (schools, companies, clinics, pharmacies, agencies), on the same domain. Only schools are live; other sectors stay marked "launching soon" until built. Work Hub (companies/sales) is a module inside the platform, not its own domain.
- Markets stated on the site: Türkiye, the Gulf and Egypt (Maher, Dec 15 2026).

## Decision on naming (Nov 27 2026)
- Maher decided to KEEP the name "Manage Smarter" and the domains as they are. Do not suggest a rename unless he reopens it. If he does: change the visible name first, keep the domains, and add any new domain later with redirects (printed QR codes point to the app domain).

## Preferences learned (apply everywhere, same as the private skill)
- Arabic by default; trilingual only when the audience needs it. "خليها عربي بس" = remove other languages and the language switch.
- Premium look = dark/gold or navy/gold, big clear call-to-action, elegant icons, subtle motion, mobile first.
- Shareable links should look good when shared (link-preview image, title, description).
- Do not put his personal name on materials unless he asks.
- Short answers, one recommendation, exact link.

## Technical quirks
- Sandbox cannot open the live sites: tell him to hard refresh (Ctrl+Shift+R) and test.
- Playwright works offline with `route(/googleapis|gstatic/, abort)`; Arabic renders with fallback fonts in screenshots.
- Use the Edit tool for files containing `$$`; the Bash safety check may reject some commands.
- Link-preview images are cached by WhatsApp: resend the link later to see updates.
