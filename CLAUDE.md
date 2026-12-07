# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A one-page marketing website for a financial planning firm, delivered as a **single self-contained `index.html`** (inline `<style>` and `<script>`, vanilla JS, no frameworks, no build step, no package manager, no tests). The only external dependency is Google Fonts (Playfair Display + Inter). Keep it a single file unless the user asks otherwise.

## Running / previewing

- Open directly: `Start-Process index.html` (PowerShell) or double-click the file.
- Playwright MCP blocks `file://` URLs. To test in the browser, serve the folder first: `python -m http.server 8765`, then open `http://localhost:8765/index.html`. Stop the server and delete any `.playwright-mcp/` folder afterwards.
- `.reveal` elements start hidden until scrolled into view. Before a full-page screenshot, add the `visible` class to them, e.g. `document.querySelectorAll('.reveal').forEach(e=>e.classList.add('visible'))`.

## How the file is organised

Editable content is grouped behind `EDIT ME` markers. A guide comment at the very top of the file lists them all.

- **Design tokens**: CSS `:root` block at the top of `<style>` (colours, fonts, radius, shadow, `--header-h`). `--emerald` (#13A579) fails WCAG AA for small text and white-on-emerald buttons on light backgrounds, so those use `--emerald-dark` (#0E7C5A). Plain `--emerald` is only for the navy areas and decoration. Keep this split when restyling.
- **JS config**: the `CONFIG` object at the top of `<script>` (`FORM_ACTION`, `BUSINESS_NAME`). While `FORM_ACTION` contains `YOUR_FORM_ID`, form submissions are **simulated** (1.2s delay, then the success state, nothing sent). Any other value triggers a real `fetch` POST of `FormData` with `Accept: application/json` (Formspree-compatible).
- **Business name**: the literal `[Your Firm Name]` appears in many places (title, OG tags, logo, aria-labels, consent label, footer). Use find-and-replace across the whole file.
- **Section order**: sticky header/nav → `#home` hero (contains the `#how-we-help` service cards) → `#testimonials` → `#enquiry` form → `#contact` footer. Nav links and the scroll-spy list in JS (`sections` array) reference these IDs. Update both if you add or rename sections.

## Behaviours that span CSS + HTML + JS

- **Mobile-first breakpoints**: the nav switches from hamburger to inline at 860px. Testimonials are a CSS scroll-snap carousel below 860px and a 3-column grid above it. JS-built dots (`#t-dots`) are hidden on desktop by CSS.
- **Form validation** is custom (`novalidate` on the form). The `rules` object in JS is keyed by field `name`. Each field's error element is found through its `aria-describedby` ID. A new validated field needs a matching rule, an `aria-describedby`, and an `.error-msg` span. The honeypot field is `name="_gotcha"`: if it is filled, the form fakes a success without sending.
- **Reduced motion**: handled in both the CSS `@media (prefers-reduced-motion)` block and the JS `reduceMotion` flag (reveal and carousel scrolling). New animations should respect both.
- The `no-js` class on `<body>` keeps `.reveal` content visible when JS is off. JS removes the class on load.

## Content constraints

- The footer compliance disclaimer is user-specified wording. Don't reword it.
- The testimonials are clearly marked placeholders (`PLACEHOLDER TESTIMONIAL` comments and `[Placeholder]` in the quote text).
