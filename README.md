# financialplanning3

A one-page marketing website template for a financial planning firm, built as a single self-contained HTML file.

**Live site:** https://alfredang.github.io/financialplanning3/

![Deploy](https://github.com/alfredang/financialplanning3/actions/workflows/deploy.yml/badge.svg)

## Screenshot

Full-page capture of the live site (hero, testimonials, enquiry form):

![Screenshot of the live site](screenshots/live-site.png)

## Features

- Sticky header with a mobile hamburger menu (inline nav from 860px up) and scroll-spy highlighting
- Hero section with "How we help" service cards
- Testimonials: a scroll-snap carousel with dots on mobile, a 3-column grid on desktop (placeholder content)
- Enquiry form with custom, accessible validation and a honeypot spam trap
- Form submission to Formspree (or any compatible endpoint); simulated until a real form ID is set
- Footer with contact details, social links and a compliance disclaimer
- Scroll-reveal animations that respect `prefers-reduced-motion`, and content that stays visible without JavaScript
- SEO and Open Graph meta tags

## Tech stack

- HTML, CSS and vanilla JavaScript, all inline in `index.html`
- Google Fonts (Playfair Display + Inter)
- No framework, no build step, no dependencies

## Project structure

```
index.html                    # the whole site (styles and script inline)
.github/workflows/deploy.yml  # GitHub Pages deployment
screenshots/live-site.png     # README screenshot of the live site
CLAUDE.md                     # notes for AI-assisted editing
```

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8765
# then open http://localhost:8765/index.html
```

## Customise

Search `index.html` for `EDIT ME`. A guide comment at the top of the file lists every editable spot.

- **Firm name:** find-and-replace `[Your Firm Name]` across the whole file (title, meta tags, logo, footer and more).
- **Colours and fonts:** the CSS `:root` design tokens at the top of `<style>`. Keep `--emerald-dark` for small text and buttons on light backgrounds (contrast).
- **Form endpoint:** in the `CONFIG` object at the top of `<script>`, replace `YOUR_FORM_ID` in `FORM_ACTION` with your Formspree form ID. While the placeholder is there, submissions are only simulated and nothing is sent.
- **Contact details, social links, SEO / Open Graph tags, logo and favicon:** each has its own `EDIT ME` block.
- **Testimonials:** replace the `PLACEHOLDER TESTIMONIAL` entries with real, approved quotes.

## Deployment

Every push to `main` (or a manual run) triggers the GitHub Actions workflow in `.github/workflows/deploy.yml`. It copies `index.html` into `_site/` and deploys it to GitHub Pages, so repo files such as `CLAUDE.md` are not published.
