# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A one-page marketing website for **Finance Pro Agency**, a family-focused financial planning firm (v2: cute, family-friendly, lead-generation focused). It is delivered as a **single self-contained `index.html`** (inline `<style>` and `<script>`, vanilla JS, no frameworks, no build step, no package manager, no tests). The only external dependency is Google Fonts (Fredoka + Nunito). Keep it a single file unless the user asks otherwise.

Other deployed files: `og-image.png` (1200x630 social image), `sitemap.xml`, `robots.txt`. `.github/workflows/deploy.yml` copies exactly these four files to GitHub Pages. If you add a deployed file, add it to the workflow's `cp` line.

## Running / previewing

- Open directly: `Start-Process index.html` (PowerShell) or double-click the file.
- Playwright MCP blocks `file://` URLs. To test in the browser, serve the folder first: `python -m http.server 8765`, then open `http://localhost:8765/index.html`. Stop the server and delete any `.playwright-mcp/` folder afterwards.
- `.reveal` elements start hidden until scrolled into view. Before a full-page screenshot, add the `visible` class to them, e.g. `document.querySelectorAll('.reveal').forEach(e=>e.classList.add('visible'))`.
- The exit-intent popup remembers itself in `localStorage` (`fpa_popup_seen`, `fpa_lead`). Clear these to test it again.

## How the file is organised

Editable content is grouped behind `EDIT ME` markers. A guide comment at the very top of the file lists them all.

- **Design tokens**: CSS `:root` block at the top of `<style>`. Only `--ink`, `--muted`, `--teal` and `--coral-dark` are safe for text on the light backgrounds. White text goes only on `--teal`/`--teal-deep`. The bright tints (`--coral`, `--sun`, `--mint`, `--pink`, `--sky`) are decoration only; `--sun` buttons use `--ink` text. Keep this split when restyling (WCAG AA).
- **Style**: chunky 2-2.5px `--ink` outlines, rounded radii, "pop" drop shadows (`--shadow-pop`) and the `--bounce` easing. Reveals stagger through an inline `style="--d:N"`.
- **JS config**: the `CONFIG` object at the top of `<script>`. `FORM_ACTION` handles consultation requests. `LEAD_FORM_ACTION` handles the checklist, calculator and popup sign-ups. `GUIDE_URL` is an optional PDF link shown after sign-up. While an endpoint contains `YOUR_FORM_ID`, submissions are **simulated** (1.2s delay, then success, nothing sent). Otherwise the form is POSTed as `FormData` with `Accept: application/json` (Formspree-compatible). Every form sends a hidden `lead_source`.
- **Business name**: "Finance Pro Agency" appears in the title, meta/OG tags, JSON-LD, logos, aria-labels, consent labels, hidden `_subject` fields and the footer. Use find-and-replace across the whole file.
- **Section order**: sticky header/nav → `#home` hero → `#services` → `#how-it-works` → `#calculator` → `#free-guide` → `#testimonials` → `#faq` → `#enquiry` → `#contact` footer. Nav links and the scroll-spy `sections` array in JS reference these IDs. Update both if you add or rename sections. Wavy `<svg class="wave">` dividers sit between sections; their fill and background colours must match the neighbouring sections.

## SEO

- `<head>` has the title, meta description, canonical, OG/Twitter tags and one JSON-LD `@graph` (FinancialService, WebSite, WebPage, FAQPage). URLs point to `https://alfredang.github.io/financialplanning3/`. Change all of them together (and `sitemap.xml`/`robots.txt`) if the domain changes.
- **The FAQPage JSON-LD must match the visible `#faq` text word for word.** Edit both together.
- Don't add review/rating schema while testimonials are placeholders. Add address/phone to the JSON-LD only when they are real, and keep them identical to the footer.
- Keep exactly one `<h1>` (hero). Sections use `<h2>`, cards and FAQ questions use `<h3>`.

## Behaviours that span CSS + HTML + JS

- **Breakpoints**: the nav switches from hamburger to inline at **1024px**. Testimonials are a CSS scroll-snap carousel (dots plus prev/next) below 860px and a 3-column grid above it. The sticky `#mobile-cta` bar exists only below 860px. It appears after the hero and hides while `#free-guide`, `#enquiry` or the footer is on screen.
- **Forms**: four forms (`#enquiry-form`, `#guide-form`, `#calc-lead-form`, `#popup-form`) share one `setupForm()` and one `rules` object keyed by field `name`. Each field's error element is found through its `aria-describedby` ID. A new validated field needs a matching rule, an `aria-describedby`, and an `.error-msg` span. Each form has its own honeypot `name="_gotcha"` (unique id). If it is filled, the form fakes a success without sending.
- **Calculator**: monthly saving = future-value-of-annuity solve with monthly compounding. Goal presets live in the `presets` object. The result is copied into the hidden `calculator_result` field of the calculator lead form.
- **Popup**: native `<dialog>`, desktop/fine-pointer only. It opens on exit intent after 8s, at most once every `POPUP_DELAY_DAYS`, and never after any lead form succeeds.
- **Reduced motion**: handled in both the CSS `@media (prefers-reduced-motion)` block and the JS `reduceMotion` flag (reveals, count-ups, calculator tween, carousel scrolling). New animations should respect both.
- The `no-js` class on `<body>` keeps `.reveal` content visible when JS is off. JS removes the class on load.

## Content constraints

- The footer compliance disclaimer is user-specified wording. Don't reword it.
- The testimonials are clearly marked placeholders (`PLACEHOLDER TESTIMONIAL` comments and `[Placeholder]` in the quote text).
- Trust numbers (500+ families, 15 years) and the "How are you paid?" FAQ answer are placeholders for the firm to confirm.
