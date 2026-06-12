# DESIGN.md — Caddo Creek Wild Game Processing

> **Project type:** Spec/portfolio piece — fictional East Texas deer & wild game processor.
> **Purpose:** Sellable template to pitch to real processors across East Texas. The digital cut sheet is the centerpiece feature that no local competitor has.
> **Builder:** JonForrest Willeford — vanilla HTML/CSS/JS, deployed on Vercel.
>
> **Instructions for Claude (VS Code extension):** This file is the source of truth. When generating code for any page or component, follow the design tokens, component specs, and build order below exactly. If a decision isn't covered here, choose the option most consistent with the existing tokens and flag it in a comment.

---

## 1. Project Overview

**Fictional business:** Caddo Creek Wild Game Processing — family-run processor outside Longview, TX. Deer, hogs, and exotics. Sausage, jerky, and smoked specialty meats.

**Primary user:** A hunter, on their phone, often standing in a parking lot or deer stand, who wants to know: *Are y'all open? What's it cost? How do I want my deer cut?*

**Business goals the site must serve:**
1. Answer the phone for them during season (hours, pricing, wait times, drop-off procedure)
2. Capture cut sheet orders digitally **before** the customer arrives
3. Build trust (years in business, deer counts, photos, plain-spoken copy)

**Anti-goals:** No e-commerce, no login, no CMS. Content updates happen via one JSON config file.

---

## 2. Tech Stack

| Layer | Choice |
|---|---|
| Frontend | Vanilla HTML / CSS / JS (no frameworks, no build step) |
| Backend | Vercel serverless functions (`/api/`) |
| Email | Resend (cut sheet delivery + customer confirmation) |
| Fonts | Google Fonts: Bebas Neue (display) + Source Sans 3 (body) |
| Icons | Inline SVG (Lucide-style strokes). **Never emoji as icons.** |
| Hosting | Vercel, with analytics enabled |

### File structure

```
caddo-creek/
├── index.html              # Home
├── pricing.html            # Pricing & services
├── cut-sheet.html          # Digital cut sheet (the centerpiece)
├── about.html              # About + FAQ + field care guide
├── contact.html            # Contact + map + hours
├── css/
│   └── style.css           # Single stylesheet, CSS custom properties
├── js/
│   ├── main.js             # Nav, season banner, shared UI
│   ├── cutsheet.js         # Cut sheet form logic
│   └── config.js           # SEASON_STATUS + pricing data (owner edits this)
├── api/
│   ├── cutsheet.js         # Serverless: receives cut sheet, sends emails via Resend
│   └── contact.js          # Serverless: standard contact form
├── img/                    # WebP, with width/height attrs everywhere
└── vercel.json
```

---

## 3. Design Direction

**Concept: "Modern butcher shop meets hunting camp."** Clean, bold, and plain-spoken — NOT camo-clipart, NOT corporate. Think hand-painted butcher signage, kraft paper, blaze orange vests, topographic hunting maps. The site should feel like a business run by people who know what they're doing and don't waste your time.

**Style pattern:** Trust & Authority (feature-rich showcase) — credentials, counts, and process clarity front and center. CTA above the fold on every page.

**Avoid:** playful/cartoon styling, camo backgrounds, stock photos of businessmen, AI purple/pink gradients, glassmorphism, emoji icons.

### 3.1 Color Tokens

Define all of these as CSS custom properties on `:root`. Never use raw hex in components.

```css
:root {
  /* Brand */
  --color-primary: #1E3A2B;        /* Hunter green — headers, footer, nav */
  --color-primary-dark: #14271D;   /* Footer, hero overlays */
  --color-on-primary: #FAF6EF;     /* Text on green */

  --color-accent: #D9480F;         /* Blaze orange — CTAs, season banner, prices */
  --color-accent-hover: #B83B0A;
  --color-on-accent: #FFFFFF;

  /* Surfaces */
  --color-background: #FAF6EF;     /* Bone/cream — main page background */
  --color-surface: #FFFFFF;        /* Cards, form fields */
  --color-muted: #EFE9DD;          /* Alt section backgrounds, table stripes */

  /* Text */
  --color-foreground: #1C1917;     /* Near-black warm charcoal */
  --color-foreground-muted: #57534E;

  /* Utility */
  --color-border: #DDD5C7;
  --color-success: #2D6A4F;
  --color-destructive: #B91C1C;
  --color-ring: #D9480F;           /* Focus rings — blaze orange, 2px offset */
}
```

**Contrast notes (verified intent — keep these pairings):**
- Body text: `--color-foreground` on `--color-background` (≥ 12:1) ✓
- Blaze orange `#D9480F` on cream/white passes 4.5:1 for large text and UI elements; for orange *body-size* text, it's borderline — use it only at 18px+ bold or as background with white text.
- White on `#1E3A2B` ✓, white on `#D9480F` ✓ (large text / buttons).

### 3.2 Typography

```css
@import url('https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Source+Sans+3:wght@400;600;700&display=swap');

:root {
  --font-display: 'Bebas Neue', 'Arial Narrow', sans-serif;
  --font-body: 'Source Sans 3', system-ui, sans-serif;
}
```

- **Bebas Neue** — headings ONLY (h1–h3, prices, stat counters, nav logo). It's all-caps by nature; add `letter-spacing: 0.02em`. Never for body or form labels.
- **Source Sans 3** — everything else. Base `16px` minimum (prevents iOS zoom on inputs), `line-height: 1.6`.
- Type scale: `16 / 18 / 20 / 24 / 32 / 48 / 72`. Hero h1 uses `clamp(3rem, 8vw, 4.5rem)`.
- Prices and counters use `font-variant-numeric: tabular-nums`.

### 3.3 Texture & Motifs

- **Topographic lines:** subtle SVG topo-map line pattern (single color, ~6% opacity, `--color-primary`) as a background accent in the hero and footer. This is the signature visual flourish — distinctive without being camo.
- **Stamp badge:** a circular "EST. 1998 · GREGG COUNTY, TX" SVG stamp, slightly rotated (-6deg), used in hero and footer. Ink-stamp aesthetic.
- Section dividers: simple 2px solid `--color-border`, or a thin blaze-orange rule (4px, 64px wide) under section headings.
- Border radius: `6px` on cards/inputs, `4px` on buttons. Keep it squared-off and utilitarian — no pill buttons.
- Shadows: one scale only — `0 2px 8px rgb(28 25 23 / 0.08)` for cards, `0 8px 24px rgb(28 25 23 / 0.14)` for sticky elements. No glow effects.

### 3.4 Motion

- Micro-interactions 150–250ms, `ease-out` in / `ease-in` out. `transform`/`opacity` only.
- Signature loader (optional, build last): **antler line-draw** — a minimal SVG antler rack drawn via `stroke-dashoffset` animation on first page load, ~900ms, then fades. Respect `prefers-reduced-motion` (skip entirely).
- Stat counters on home page count up on scroll-into-view (IntersectionObserver), once.
- All animation wrapped in `@media (prefers-reduced-motion: no-preference)`.

---

## 4. Shared Components

### 4.1 Season Status Banner (sitewide, top of page)

Reads from `js/config.js`:

```js
// config.js — THE OWNER EDITS THIS FILE. Keep it dead simple.
const SEASON_STATUS = {
  open: true,
  message: "NOW TAKING DEER — Current turnaround: 3–4 weeks",
  // when open: false →
  closedMessage: "Closed for the season. See you in October!"
};
```

- Full-width bar above the nav. Open = blaze orange bg / white text. Closed = `--color-muted` bg / charcoal text.
- This banner is a **selling point in the pitch**: "you change one line in one file and your whole site updates."

### 4.2 Navigation

- Sticky top nav, `--color-primary` background, cream text.
- Logo left (wordmark in Bebas Neue + small antler SVG), links right: Pricing · Cut Sheet · About · Contact.
- Primary CTA in nav: **"Start a Cut Sheet"** button (blaze orange) — visible at all viewports.
- Mobile: hamburger → full-screen overlay menu (same pattern as Moss & Moon). Focus-trapped, ESC to close, 48px touch targets.

### 4.3 Buttons

- Primary: blaze orange bg, white text, Bebas Neue 20px, `padding: 14px 28px`. Hover: `--color-accent-hover` + `translateY(-1px)`. Active: scale(0.98).
- Secondary: 2px solid `--color-primary` outline, transparent bg.
- All buttons: `cursor: pointer`, visible focus ring (`2px solid var(--color-ring); outline-offset: 2px`), disabled state at 50% opacity with `pointer-events: none`.
- Async buttons show inline spinner + "Sending…" label while pending.

### 4.4 Toast Notifications

Reuse your standard toast component: fixed bottom-center on mobile / bottom-right on desktop, success (green) / error (red) variants with SVG icon + text (never color alone), auto-dismiss 5s, dismiss button.

---

## 5. Page Specs

### 5.1 Home (`index.html`)

Section order:

1. **Hero** — Full-width, `--color-primary-dark` bg with topo-line texture overlay and a darkened photo (hanging cooler / butcher block — sourced from Unsplash, WebP). 
   - H1: `"YOUR DEER. CUT YOUR WAY."` 
   - Subhead: one sentence, plain-spoken: "Family-run wild game processing in Gregg County since 1998. Drop it off, fill out your cut sheet, and we'll text you when it's ready."
   - Dual CTA: primary **"Start Your Cut Sheet"** → cut-sheet.html, secondary **"See Pricing"**.
   - Season status reflected here too (small pill under CTAs showing current turnaround).
2. **Trust bar** — 3 stat counters (Bebas Neue, count-up animation): `27 YEARS RUNNING` · `40,000+ DEER PROCESSED` · `100% VACUUM SEALED`.
3. **Services grid** — 6 cards (SVG icon + title + 2 lines): Whole Deer Processing · Summer Sausage & Links · Jerky · Wild Hog · Exotics · Skinning & Caping. Each links to pricing.html anchor.
4. **How It Works** — numbered 4-step horizontal strip (vertical on mobile): ① Field dress & ice it down → ② Drop off (no appointment) → ③ Fill out your cut sheet (here or in person) → ④ We text you when it's ready. Step ③ links to the cut sheet.
5. **Why digital cut sheet** — short split section: left copy ("Skip the clipboard. Fill out your cut sheet from the deer stand."), right: stylized screenshot/mock of the form. CTA.
6. **Testimonials** — 3 short quotes, plain cards. Fictional but realistic names ("J. Whitaker, Hallsville").
7. **Footer** — `--color-primary-dark`, topo texture, stamp badge, hours, address, phone (click-to-call `tel:` link), nav links, "Site by JonForrest — jonforrest.dev" credit line (this is a spec piece; the credit is your lead generator).

### 5.2 Pricing (`pricing.html`)

- Data lives in `config.js` as a `PRICING` object; tables are rendered by JS so the owner edits prices in one place. Provide a `<noscript>` fallback note.
- Sections (anchor-linked from home): **Deer Processing** (basic process $135; skinning +$25; caping for shoulder mount $60; european mount prep $45) · **Specialty Meats** (summer sausage $4.25/lb, jalapeño-cheese links $4.75/lb, breakfast sausage $3.50/lb, jerky $7.50/lb — *all prices are realistic placeholders; mark with an HTML comment*) · **Wild Hog** (by hanging weight) · **Exotics** (call for quote).
- Table style: `--color-surface` cards, striped rows with `--color-muted`, prices right-aligned in Bebas Neue tabular figures, blaze orange.
- Sticky note card: "Minimum batch sizes apply to specialty meats — 25 lb per recipe." 
- Page-level CTA banner at bottom → cut sheet.

### 5.3 Cut Sheet (`cut-sheet.html`) — THE CENTERPIECE

A multi-step form that replicates the paper cut sheet processors use. **Spend the most build time here.** Desktop: form left (2/3) + live **Order Summary** sidebar right (1/3, sticky). Mobile: summary collapses into an expandable bar pinned above the submit button.

**Step structure** (progress indicator at top, 4 steps, back/next, no data loss between steps):

**Step 1 — Your Info**
- Name*, phone* (formatted as user types: `(903) 555-0142`), email*, how you'll pick up (drive-up / call ahead).

**Step 2 — Your Animal**
- Species* (radio cards w/ SVG icons: Whitetail Deer / Wild Hog / Exotic)
- Tag/confirmation number* (TX requirement — helper text: "Found on your hunting license log or app confirmation")
- Field condition checkboxes: field dressed, skinned, iced/quartered
- Caping options (radio): None / Shoulder mount cape (+$60) / European mount (+$45)

**Step 3 — Your Cuts** (the heart of the form)
- Intro line: "Tell us how to break it down. Anything you don't choose becomes ground meat."
- **Backstraps** (radio): Whole · Butterflied chops · Sliced ¾" steaks
- **Hindquarters** (checkbox group): Steaks · Roasts · Cutlets/tenderized · Grind it all
- **Front shoulders** (radio): Roasts · Grind
- **Ground meat add-in** (radio): Plain · Add 10% beef fat (+$0.50/lb) · Add 10% pork fat (+$0.50/lb)
- **Specialty meats** — quantity steppers (+/- buttons, 44px targets, 5 lb increments, 25 lb minimum enforced with inline validation): Summer sausage · Jalapeño-cheese links · Breakfast sausage · Jerky. Each shows live price math.
- **Special instructions** — textarea, 300 char counter.

**Step 4 — Review & Submit**
- Full read-only summary (same component as sidebar), estimated total ("Estimate only — final price by weight"), required checkbox: "I understand turnaround times vary during season."
- Submit button → loading spinner state → success screen (stamp-badge animation: "CUT SHEET RECEIVED") with confirmation number `CC-{timestamp-base36}`.

**Form behavior requirements:**
- Client-side validation on blur + on step-advance; errors inline next to the field (icon + red text, never color alone). Focus moves to first invalid field.
- **Draft persistence:** serialize form state to `localStorage` (`cc_cutsheet_draft`) on every change; restore on load with a dismissible "Pick up where you left off?" toast. Clear on successful submit.
- Visible `<label>`s on every field. No placeholder-only labels.
- All inputs ≥16px font (iOS), touch targets ≥44px.

**Data model (POST body to `/api/cutsheet`):**

```json
{
  "customer": { "name": "", "phone": "", "email": "", "pickup": "drive-up" },
  "animal": { "species": "whitetail", "tagNumber": "", "fieldCondition": [], "caping": "none" },
  "cuts": {
    "backstraps": "butterflied",
    "hindquarters": ["steaks", "roasts"],
    "shoulders": "grind",
    "groundFat": "pork-10",
    "specialty": { "summerSausage": 25, "jalapenoCheese": 0, "breakfast": 0, "jerky": 10 },
    "instructions": ""
  },
  "estimate": 212.50,
  "confirmation": "CC-XXXXXX",
  "submittedAt": "ISO-8601"
}
```

### 5.4 About + FAQ (`about.html`)

- Short owner story block with photo (2–3 paragraphs, plain-spoken, first person).
- **Field Care Guide** — this is the SEO/trust section: "Get it cold, keep it clean" — 5 tips on field dressing, icing, and transport. Accordion or simple headed prose. (In the sales pitch: this section ranks for "deer processing near me" adjacent searches.)
- **FAQ accordion** (native `<details>/<summary>`, styled): turnaround times, do I need an appointment, minimum batch sizes, payment accepted, do you take hogs year-round, what happens to unclaimed meat. ARIA handled natively by `<details>`.

### 5.5 Contact (`contact.html`)

- Two-column: left = hours table (in-season vs off-season rows), phone (click-to-call), address, embedded Google Map (lazy-loaded iframe, `loading="lazy"`, reserve aspect-ratio box to prevent CLS). Right = standard contact form.
- Contact form uses your default stack verbatim: `/api/contact.js` + Resend, client-side validation, loading spinner, toasts, `replyTo` trick, auto-confirmation email to submitter.

---

## 6. API Spec (Vercel Serverless)

### `/api/cutsheet.js`

1. `POST` only; reject others with 405.
2. Validate payload server-side (required fields, types, specialty minimums). Return 400 with field-level errors on failure.
3. Basic anti-spam: honeypot field (`company` — hidden input, reject if filled) + reject if submitted < 3s after page load (`loadedAt` timestamp in payload).
4. Send **two emails via Resend**:
   - **To shop owner:** subject `🦌 New Cut Sheet — {name} — {species} — {confirmation}` *(emoji fine in subject lines, just not as UI icons)*. Body: clean HTML table of every selection, formatted to be printable — the shop will tape this to the carcass tag. `replyTo` set to customer email.
   - **To customer:** confirmation email — their full order summary, confirmation number, drop-off instructions, address, hours, and "bring your tag number."
5. Respond `{ ok: true, confirmation }`.
6. Env vars: `RESEND_API_KEY`, `SHOP_EMAIL`. Never exposed client-side.

### `/api/contact.js`
Your standard implementation. Same honeypot + validation pattern.

---

## 7. Performance & A11y Checklist (pre-delivery)

- [ ] All images WebP with explicit `width`/`height`; below-fold images `loading="lazy"`
- [ ] Fonts loaded with `display=swap`; preload only the two critical font files
- [ ] No horizontal scroll at 375 / 768 / 1024 / 1440
- [ ] Body text contrast ≥ 4.5:1 everywhere; orange text only at large/bold sizes
- [ ] Every interactive element: visible focus ring, `cursor: pointer`, ≥44px touch target
- [ ] Logical heading hierarchy per page (one `h1`, no skips)
- [ ] Skip-to-content link as first focusable element
- [ ] Form fields: real `<label for>`, inline errors with icon + text, `aria-describedby` for helper text
- [ ] `prefers-reduced-motion` kills loader, counters animate instantly to final value
- [ ] Lighthouse: ≥95 performance, 100 accessibility target
- [ ] No emoji used as icons anywhere in the UI
- [ ] `tel:` links on every phone number
- [ ] Test cut sheet draft restore, step navigation, and both emails end-to-end on Vercel preview

---

## 8. Build Order (work top to bottom; commit per milestone)

1. **Scaffold + design system** — file structure, `style.css` with all tokens, base typography, buttons, nav, footer, season banner reading from `config.js`.
2. **Home page** — full build including counters and topo/stamp SVG assets.
3. **Pricing page** — `PRICING` object in config.js + JS-rendered tables.
4. **Cut sheet UI** — all 4 steps, validation, summary sidebar, price math, localStorage drafts. (Biggest milestone — split into sub-commits per step.)
5. **`/api/cutsheet.js`** — Resend integration, both email templates, honeypot. Test on Vercel preview.
6. **About + Contact** — including `/api/contact.js` (standard stack).
7. **Polish pass** — antler loader, count-up animations, hover states, run full checklist in §7.
8. **Content pass** — real-feeling copy throughout, placeholder pricing comments, README for the repo.

---

## 9. Sales Notes (for the pitch, not the build)

- Lead with the cut sheet: "Your customers fill this out from the deer stand. You get a printable order in your inbox before they pull in."
- The season banner + `config.js` = "you update your own site without calling anybody."
- Target price for a real client build: **$1,200–$1,800** flat, +$25/mo hosting/maintenance.
- Pitch window: **July–September**, before the season rush.
- This demo doubles as the template — swap name, colors stay or shift per brand, config.js gets their prices.
