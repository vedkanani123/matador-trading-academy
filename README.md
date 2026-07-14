# Matador Trading Academy — Ad Landing Page

This package contains a distraction-free landing page for social-media and search-ad traffic.

## Files

- `index.html` — landing page
- `privacy.html` — privacy notice
- `assets/logo.png` — transparent PNG horizontal logo
- `assets/logo-mark.svg` — favicon / compact brand mark
- `assets/og-cover.svg` — social sharing image

## Important setup before publishing

1. Upload the entire folder without changing the file structure.
2. In `index.html`, find `const CONFIG` near the end of the file.
3. The default form flow opens WhatsApp to `+91 90991 11264` with the lead details prefilled.
4. To save every lead automatically, add a secure CRM, Google Apps Script, Formspree or server endpoint in `formEndpoint`.
5. Install your Meta Pixel, Google Ads conversion tag and GA4 through Google Tag Manager. The page pushes these events to `dataLayer`:
   - `lead_form_start`
   - `lead_form_step`
   - `generate_lead`
6. Test the form on Android, iPhone and desktop before running ads.
7. Replace the redrawn SVG logo with the company’s original master logo when the original transparent SVG/PNG is available. The included version is based on the current website identity: white logo artwork with a bright-cyan rising market line.
8. Confirm the address, telephone, email, programs, delivery formats and privacy wording before launch.

## Honest conversion strategy used

The page uses small-batch positioning and changing schedule availability, but it does not contain fake countdowns, invented seat counts, fabricated testimonials, guaranteed returns or daily-income claims.

## Recommended ad links

Use UTM parameters, for example:

`https://yourdomain.com/landing/?utm_source=instagram&utm_medium=paid_social&utm_campaign=price_action`

The page automatically captures UTM fields, GCLID and FBCLID with the form submission.

## Suggested hosting

The files can be hosted on the existing WordPress domain, Cloudflare Pages, Netlify, Vercel or any standard web host. For strongest ad trust, publish it under the main company domain, for example:

`https://matadortradingacademy.com/course-guidance/`
