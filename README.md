# Fitness Studio One-Page HTML Starter

**A free, single-file one-page website for fitness, pilates, yoga and personal-training studios.**
No build tools. No framework. No monthly fee. Open `index.html`, change a few lines, publish it free.

[![Live demo](https://img.shields.io/badge/▶_Live_demo-GitHub_Pages-2ea44f?style=for-the-badge)](https://big140730.github.io/fitness-studio-onepage-starter/)
[![Full 4-in-1 kit](https://img.shields.io/badge/Full_4--in--1_kit-$19-b4673a?style=for-the-badge)](https://bigdreamer52.gumroad.com/l/local-shop-invite-html-kit)

![Core & Flow fitness studio starter — desktop preview](screenshots/starter-desktop.jpg)

> **Live demo:** https://big140730.github.io/fitness-studio-onepage-starter/

---

## What's in this free starter

| File | What it is |
|---|---|
| `index.html` | The whole site in one file — layout, styles and a tiny bit of JS are inline |
| `assets/hero.webp`, `pilates.webp`, `strength.webp`, `coach.webp`, `coach2.webp` | Fictional sample photos (AI-generated) — swap in your own with the same file names |
| `screenshots/` | Desktop + mobile previews of the starter, section shots, plus previews of the paid kit |

**Included in the free starter**

- Fresh forest-green and lime fitness studio design with a bold grotesque display headline (Bricolage Grotesque + Inter via Google Fonts, with system-font fallbacks)
- Sticky header with a mobile hamburger menu (no library, ~15 lines of vanilla JS)
- Hero with call-to-action buttons and a floating **"First class is on us"** badge
- Three feature cards, two **program lists with durations** (Pilates · Strength — 8 programs) and alternating studio photos
- **Membership pricing cards** — Intro offer, Drop-in, 5-Class Pack and Unlimited Monthly (one featured card)
- **Weekly class timetable** — a real HTML `<table>` (5 time slots × Mon–Sun), colour-coded class chips (Pilates · Strength · Express), coach names and a horizontal scroll wrapper for phones
- **Free trial request form** — name, email, phone, class, preferred day, time window and notes, with **JavaScript validation** (inline error messages) and a friendly confirmation card
- **Coaches section** — two instructor cards with photos, bios and credential tags
- **Visit card** — address, click-to-call phone link, email, studio hours, Google Maps directions link and a dashed **map placeholder** ready for your Google Maps embed
- Responsive at **390 px, 768 px and 1440 px** — zero horizontal overflow, zero console errors
- Semantic HTML (`<table>` timetable with caption/headers, real `<label for>` on every field), visible focus rings and reduced-motion support

**Not included (that's in the paid kit)** — `config.json` editing, service tabs, live "Open now" status, reviews, FAQ, photo lightbox, sticky mobile call bar, JSON-LD structured data, the café/academy/invitation templates and the written guides.

---

## Quick start (3 steps, ~5 minutes)

1. **Get the files** — click **Code → Download ZIP**, or clone:
   ```bash
   git clone https://github.com/big140730/fitness-studio-onepage-starter.git my-studio
   ```
2. **Edit `index.html`** — open it in any text editor and search for `EDIT:`. Those are the only lines to change: studio name, tagline, programs, memberships, timetable, trial form, coaches, hours, address, phone and links.
3. **Publish for free** — either drag the folder to [Netlify Drop](https://app.netlify.com/drop), or push it to GitHub and turn on **Settings → Pages → Deploy from branch → `main` / root**.

No coding needed. Double-click `index.html` to preview your changes locally before publishing.

### Where to edit

| What | Where |
|---|---|
| Studio name & tagline | `<header>` → `.brand` and the `<h1>` in `.hero` |
| Programs & durations | `<!-- EDIT: programs, durations, descriptions -->` → `.prog-list` (both "Pilates" and "Strength" blocks) |
| Membership plans & prices | `<!-- EDIT: plans & prices -->` → `.plans` (4 `.plan` cards) |
| Weekly timetable | `<!-- EDIT: days, classes, coaches -->` → `<table class="timetable">` body rows; one `<td>` per day |
| Trial form fields & class list | `#trialForm` → `<select id="trProgram">` options |
| Coaches | `<!-- EDIT: names, roles, bios, photos -->` → `.coaches` cards & `assets/coach*.webp` |
| Address, phone, email | `<!-- EDIT: address, phone, hours, map embed -->` → `.visit-info` |
| Studio hours | `.hours-list` inside `#hours` |
| Map | replace `.map-box` in `#visit` with your Google Maps embed `<iframe>` (see below) |
| Colours | CSS variables at the top of `<style>` (`--forest`, `--sand`, `--lime`, `--clay`, `--ink`, …) |
| Photos | replace the files in `assets/` (keep the same names) |

### Weekly timetable

The timetable is a plain HTML table — the easiest thing in the page to keep current:

```html
<tr>
  <th scope="row">6:30 am</th>
  <td><span class="chip chip-pilates">Reformer Flow</span><span class="cell-coach">Maya</span></td>
  ...
  <td class="empty">—</td>
</tr>
```

- **Chip colours:** `chip-pilates` (sage), `chip-strength` (charcoal), `chip-express` (lime).
- **Empty slot:** `<td class="empty">—</td>`.
- The table lives inside `.schedule-scroll`, which scrolls sideways on phones without making the page wider. Keep the `min-width` on `table.timetable` if you have seven day columns; drop it if you only show weekdays.

### Free trial form

The form validates in the browser (required fields, email format, phone length, today-or-later date) and shows a confirmation message, but **the demo does not send requests anywhere**. To start receiving requests, pick one of these:

- **Formspree** (free tier): create a form at [formspree.io](https://formspree.io) and copy its endpoint. Change the form tag to
  `<form class="trial-form" id="trialForm" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">`
  and **delete the demo submit handler** at the bottom of `<script>` (the block starting with `// Demo trial form`).
- **Netlify Forms**: add `data-netlify="true"` and a hidden `form-name` input to the same `<form>`, delete the demo submit handler, and deploy on Netlify.
- **Your own booking app / Mindbody / Calendly**: replace the "Request my free class" button with a link to your booking page, or paste its embed in `#trial`.

### Map

The visit card has a styled `.map-box` placeholder. To show a real map, open [Google Maps](https://maps.google.com), find your studio → **Share → Embed a map → Copy HTML**, and replace the whole `<div class="map-box" …>…</div>` block with the copied `<iframe …></iframe>` (add `style="width:100%;border:0;min-height:220px"` if needed). Until then, the "Open in Google Maps" button already works.

---

## Want all four templates?

The free starter is one lightweight fitness-studio page. The full kit is a **4-in-1 one-page HTML kit** for local businesses and celebrations — every template is a single HTML file driven by a simple `config.json`, so you edit plain text instead of HTML.

### 👉 **[Get the 4-in-1 kit on Gumroad — $19](https://bigdreamer52.gumroad.com/l/local-shop-invite-html-kit)**

| # | Template | Best for |
|---|---|---|
| 01 | **Café / Bakery** | cafés, bakeries, brunch spots, coffee bars |
| 02 | **Studio** | pilates, yoga, hair, nails, barber, small fitness studios |
| 03 | **Academy** | music, art, language, dance, tutoring, kids' classes |
| 04 | **Mobile Invitation** | wedding invitations + event invite preset (birthday, shower, anniversary) |

![Café template from the paid kit](screenshots/kit-preview-01-cafe.jpg)
![Studio template from the paid kit](screenshots/kit-preview-02-studio.jpg)
![Academy template from the paid kit](screenshots/kit-preview-03-academy.jpg)
![Mobile invitation template from the paid kit](screenshots/kit-preview-04-invitation.jpg)

**Free starter vs. Full 4-in-1 kit ($19)**

| | Free starter | Full 4-in-1 kit |
|---|:---:|:---:|
| Templates | 1 (pilates & strength studio) | 4 (café, studio, academy, mobile invitation + event preset) |
| Edit via `config.json` (no HTML) | — | ✅ |
| Service tabs, live "Open now" status, reviews, FAQ, lightbox | — | ✅ |
| Sticky mobile call / directions bar | — | ✅ |
| Invitation extras: envelope cover, countdown, RSVP, `.ics`, registry | — | ✅ |
| JSON-LD structured data (SEO) | — | ✅ |
| Written guides + printable quick-start PDF | — | ✅ `GUIDE.md` (EN), `GUIDE_KO.md` (KO), PDF |
| License | Free starter license | Commercial license, unlimited client projects |
| Price | Free | **$19** one-time |

**In the $19 kit:** 4 templates · sample `config.json`s · AI-generated sample photos · `GUIDE.md` (English) · `GUIDE_KO.md` (한국어) · 2-page `Quick-Start-Guide.pdf` · license · instant ZIP download. Checked at 390 / 768 / 1440 px, no frameworks, no build step, free hosting on GitHub Pages or Netlify.

---

## More free starters

- **Café & bakery starter** — [github.com/big140730/local-shop-onepage-html-starter](https://github.com/big140730/local-shop-onepage-html-starter) · [live demo](https://big140730.github.io/local-shop-onepage-html-starter/)
- **Beauty shop starter** — nail, lash & beauty studio with a service price list, booking form and map placeholder: [github.com/big140730/beauty-shop-onepage-starter](https://github.com/big140730/beauty-shop-onepage-starter) · [live demo](https://big140730.github.io/beauty-shop-onepage-starter/)
- **Fitness studio starter (this repo)** — pilates & strength studio with a weekly timetable, membership pricing and free trial form: [github.com/big140730/fitness-studio-onepage-starter](https://github.com/big140730/fitness-studio-onepage-starter) · [live demo](https://big140730.github.io/fitness-studio-onepage-starter/)
- **Mobile invitation starter** — wedding / party / shop-opening invite with a live D-day countdown, timeline, gallery, address & gift copy buttons and RSVP form: [github.com/big140730/mobile-invite-onepage-starter](https://github.com/big140730/mobile-invite-onepage-starter) · [live demo](https://big140730.github.io/mobile-invite-onepage-starter/)

## Topics

`html-template` · `one-page-website` · `landing-page` · `small-business` · `fitness-studio` · `pilates-studio` · `gym-website` · `class-schedule` · `free-trial-form` · `responsive-template` · `static-site` · `github-pages` · `vanilla-js`

Browse more: [html-template](https://github.com/topics/html-template) · [one-page-website](https://github.com/topics/one-page-website) · [landing-page](https://github.com/topics/landing-page) · [small-business](https://github.com/topics/small-business) · [fitness-studio](https://github.com/topics/fitness-studio) · [pilates-studio](https://github.com/topics/pilates-studio)

---

## License

The free starter (`index.html` and the files in this repository) is free for personal and commercial use, including client projects — modify it freely. Please don't resell or redistribute it as a template or starter kit. See [LICENSE](LICENSE).

All studio names, people, addresses, phone numbers, emails, class schedules and prices in the demo are fictional. Sample photos were generated with AI for this project.

Fonts are loaded from Google Fonts under the SIL Open Font License 1.1 (Bricolage Grotesque, Inter). An offline fallback stack is built in.

---

Made by [Hanjang Studio](https://bigdreamer52.gumroad.com/) · [Get the full 4-in-1 kit — $19](https://bigdreamer52.gumroad.com/l/local-shop-invite-html-kit) · [Café & bakery free starter](https://github.com/big140730/local-shop-onepage-html-starter) · [Beauty shop free starter](https://github.com/big140730/beauty-shop-onepage-starter) · [Mobile invitation free starter](https://github.com/big140730/mobile-invite-onepage-starter)
