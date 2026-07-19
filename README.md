# Jupiter Physics — Website

Single-page website for **Jupiter Physics** coaching center (Er. Alok Kumar, Nasriganj), hosted free on GitHub Pages.

Live site: `https://<your-github-username>.github.io/jupiter-physics/`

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

## Replace the placeholder photo
1. Put a square photo (e.g. 500×500 JPG) at `assets/alok-kumar.jpg`.
2. In `index.html`, change `assets/alok-kumar.svg` to `assets/alok-kumar.jpg` (in the Faculty section).
3. Commit and push — the site updates in about a minute.

## Publish / update
```bash
git add -A
git commit -m "Update site"
git push
```
GitHub Pages redeploys automatically on every push to `main`.
