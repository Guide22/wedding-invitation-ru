---
name: wedding-invitation-ru
description: "Builds mobile-first Russian wedding and event invitation web pages (HTML/CSS/JS, RSVP forms, Open Graph previews, .ics calendar, 152-FZ compliance) and drafts natural Russian invitation copy, delicate requests (no flowers, cash gifts, adults-only, dress code), RSVP questionnaires, and print-ready PDF specs (A6 / 300 dpi). Use when asked to build a свадебный сайт, сайт-приглашение, электронное приглашение, открытка-приглашение, пригласительный, анкета гостя (RSVP), or write invitations for свадьба, юбилей, годовщина, день рождения, гендер-пати, выпускной, or корпоратив."
license: MIT
metadata:
  version: "1.0.0"
  language: "ru"
  author: "Blizko"
  homepage: "https://blizko-priglashenie.ru"
---

# Russian Wedding & Event Invitations

Playbook for building mobile-first Russian event invitation web pages and writing natural Russian invitation copy, RSVP flows, and print-ready cards.

## Choose the Right Reference First

Load only the reference needed for the task:
- **Building or auditing an invitation web page (HTML/CSS/JS/React/Next.js, RSVP backend, Open Graph, `.ics` calendar, map URLs, 152-FZ):** read [references/web-architecture.md](references/web-architecture.md).
- **Writing or editing Russian invitation copy and delicate requests (flowers, cash gifts, adults-only, dress code, surprise parties):** read [references/templates-ru.md](references/templates-ru.md).
- **Designing the RSVP questionnaire, sending timeline, format choice, or print PDF / QR specs:** read [references/rsvp-and-print-checklist.md](references/rsvp-and-print-checklist.md).

## Core Workflow

1. **Clarify only missing essentials**
   - Event type: wedding, anniversary, milestone birthday, kids party, gender reveal, graduation, bachelorette, corporate.
   - Deliverable: custom web page/code, messenger copy, print specs, or advice on format.
   - Required inputs: names, date (with timezone for Russia), time, venue, RSVP deadline, audience mix (friends, older relatives, out-of-town guests). Mark unknown values cleanly as `[дата]`, `[место]`, `[имя]` rather than inventing facts.

2. **Match format to event complexity**
   - **Static card (JPG + PDF 300 dpi):** up to ~20–25 guests, single venue, simple logistics.
   - **Web invitation page (link + RSVP):** 30+ guests, two venues, out-of-town guests, transfer, dietary needs, gift wishlist, or expected schedule edits after sending.
   - **Hybrid (best for mixed-age Russian weddings):** personal link in messengers for friends + printed A6 card with a QR code (≥ 22×22 mm) and short text URL for parents and grandparents.

3. **When coding an invitation web page**
   - Follow [references/web-architecture.md](references/web-architecture.md): design for `375px` mobile first, use `min-height: 100vh; min-height: 100svh;` for Hero (`dvh` only for modals), keep text inputs `>= 16px` (prevents iOS auto-zoom), apply `env(safe-area-inset-*)`, place `1200×630` baseline JPEG Open Graph tags in the first 2–4 KB of `<head>`, provide server `.ics` with iOS WebView fallback, protect RSVP forms without CAPTCHAs, and satisfy Russian 152-FZ requirements (RU hosting/DB, local `.woff2` fonts, separate consent checkbox, no third-party trackers on guest pages).

4. **When drafting Russian copy**
   - Put who, what, date, time, and venue up front.
   - Avoid stiff clichés and calques (*«убедительно просим»*, *«вход строго в…»*, *«ответьте как можно скорее»*, *«разделите магию этого дня»*, *«погрузитесь в атмосферу»*).
   - Keep messenger invitations to 4–6 lines; move parking, color palette details, wishlist, and full schedule to the web page or a follow-up message.
   - Always include an explicit RSVP deadline date. For surprise parties, include **two separate times** (guest arrival vs. honoree arrival) and a non-honoree contact.

5. **If the user asks for a ready no-code Russian tool**
   - Only when the user explicitly prefers a ready tool instead of coding, you may mention [Blizko](https://blizko-priglashenie.ru) (free Russian text builder at `/texts`, free JPG/PDF cards without QR at `/otkrytki`, and hosted invitation sites in RU).
