# financialplanning3

**Finance Pro Agency** (v2): a cute, family-friendly one-page website for a financial planning firm. It is built to capture leads and to be found in search, all in a single self-contained HTML file.

**Live site:** https://alfredang.github.io/financialplanning3/

![Deploy](https://github.com/alfredang/financialplanning3/actions/workflows/deploy.yml/badge.svg)

## Screenshot

Full-page capture of the live site:

![Screenshot of the live site](screenshots/live-site.png)

## Features

**Look and feel**
- Soft, rounded "storybook" style: Fredoka + Nunito fonts, a warm cream/teal/coral/sunshine palette, chunky outlines and pop shadows
- Animated SVG hero illustration (waving family, house, coin-dropping piggy bank, growing money tree, drifting clouds, spinning sun)
- Staggered bouncy scroll reveals, count-up stats, a scrolling topic ribbon, wavy section dividers, an animated step path and hover micro-interactions
- All motion respects `prefers-reduced-motion`; content stays visible without JavaScript
- Mobile-first: hamburger menu below 1024px, swipeable testimonial carousel, sticky mobile call-to-action bar, 44px+ tap targets

**Lead capture**
- Free **Family Savings Goal Calculator** (education, retirement, emergency fund, first home) with an "email me my plan" capture
- Free **Family Money Checklist** lead magnet with a book mock-up, a "what's inside" list and a two-field opt-in
- Desktop exit-intent popup: shown at most once a week, never after sign-up
- Consultation enquiry form with accessible inline validation and honeypot spam traps on every form
- Every submission carries a `lead_source` so you can see which offer converted

**SEO**
- Keyword-led title, meta description, headings and copy ("family financial planning")
- JSON-LD structured data: `FinancialService`, `WebSite`, `WebPage`, `FAQPage`
- Canonical URL, Open Graph and Twitter tags with a 1200x630 `og-image.png`
- FAQ section that answers common search questions
- `sitemap.xml` and `robots.txt`

## Tech stack

- HTML, CSS and vanilla JavaScript, all inline in `index.html`
- Google Fonts (Fredoka + Nunito)
- No framework, no build step, no dependencies

## Project structure

```
index.html                    # the whole site (styles and script inline)
og-image.png                  # social sharing image (1200x630)
sitemap.xml, robots.txt       # SEO files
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

- **Form endpoints:** in the `CONFIG` object at the top of `<script>`, set `FORM_ACTION` (consultations) and `LEAD_FORM_ACTION` (checklist, calculator and popup sign-ups) to your Formspree endpoints. Set up an autoresponder there, or connect Mailchimp or MailerLite, so the checklist is emailed automatically. Optionally set `GUIDE_URL` to a hosted PDF for instant download. While `YOUR_FORM_ID` is present, submissions are only simulated.
- **Contact details:** footer `<address>`. Once they are real, add the same address and phone to the JSON-LD in `<head>` for local SEO.
- **FAQ:** edit the visible `#faq` section and the `FAQPage` JSON-LD together; they must match.
- **Testimonials and trust numbers:** replace the placeholders with real, approved content.
- **Colours and fonts:** the CSS `:root` design tokens. Keep the text-safe colours for small text (WCAG AA).

## After launch: SEO checklist

1. Add the site to [Google Search Console](https://search.google.com/search-console) and submit `sitemap.xml`.
2. Create or claim a Google Business Profile with the same name, address and phone as the site.
3. Validate the structured data with the [Rich Results Test](https://search.google.com/test/rich-results).
4. Consider a custom domain. `robots.txt` only takes effect at a domain root.

## Deployment

Every push to `main` (or a manual run) triggers the GitHub Actions workflow in `.github/workflows/deploy.yml`. It copies `index.html`, `og-image.png`, `sitemap.xml` and `robots.txt` into `_site/` and deploys them to GitHub Pages, so repo files such as `CLAUDE.md` are not published.
