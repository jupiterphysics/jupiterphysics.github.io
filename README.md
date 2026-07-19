# Jupiter Physics — Website

Single-page website for **Jupiter Physics** coaching center (Er. Alok Ranjan, Nasriganj), hosted free on GitHub Pages.

Live site: https://jupiterphysics.github.io/

## How it works
- Everything is in one file: `index.html` (HTML + CSS + JavaScript, no frameworks).
- The "Book a Free Demo" form opens WhatsApp (73719 26751) with the student's details pre-typed — no server needed.
- HTTPS/SSL is provided automatically by GitHub Pages.

## Common edits

| What to change | Where |
|---|---|
| Phone / WhatsApp number | Search `index.html` for `7371926751` and replace all occurrences (both `tel:` and `wa.me` links) |
| Testimonials & results | The `<!-- RESULTS -->` section |
| Fees | The `fee-line` box in the `<!-- FEES + DEMO FORM -->` section |
| Batch timings / FAQ answers | The `<!-- COURSES -->` and `<!-- FAQ -->` sections |

## Replace the photo
Overwrite `assets/alok-ranjan.jpeg` with a new square photo (keep the same filename), then commit and push — the site updates in about a minute.

## Publish / update
```bash
git add -A
git commit -m "Update site"
git push
```
GitHub Pages redeploys automatically on every push to `main`.
