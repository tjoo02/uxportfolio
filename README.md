# Handoff: Terrie Joo — Portfolio Site

## Overview
A personal portfolio website for a product designer. It's a single-page hero/home (`Portfolio`) plus four supporting pages (a case study, About, Fun/experiments, and a print-ready Resume). The aesthetic is editorial and "systems-minded": warm paper backgrounds, an italic serif display face paired with a monospace label voice, and a single green accent used for the logo, links, and status accents.

## About the Design Files
The files in this bundle are **design references created in HTML** — prototypes that demonstrate the intended look, layout, and behavior. They are **not production code to copy directly.**

They are authored as "Design Components" (`.dc.html`) and rely on a runtime helper (`support.js`) that interprets `{{ … }}` template holes, `<sc-if>`/`<sc-for>` tags, and an attached logic class. **Do not port that runtime.** Your task is to **recreate these designs in the target codebase's existing environment** (React, Vue, Svelte, Astro, etc.) using its established components, routing, and styling conventions. If no codebase exists yet, choose an appropriate framework — for a content site like this, a static-first framework (Astro, Next.js, plain Vite + React) is a good fit — and implement there.

When reading a `.dc.html` file, mentally treat `style="…"` as the source of truth for styling and ignore the `{{ }}` holes except where this README explains the dynamic behavior behind them.

## Fidelity
**High-fidelity.** Colors, typography, spacing, and interactions are final. Recreate the UI pixel-accurately using the codebase's libraries and patterns. Exact hex values, fonts, and measurements are listed below.

---

## Global Design System

### Fonts (Google Fonts)
- **Display / headings:** `Instrument Serif`, italic (`font-style:italic`), weight 400. Used for the name wordmark, all big headlines, and case-study captions.
- **Body / UI:** `Inter`, weights 400/500/600.
- **Labels / mono voice:** `JetBrains Mono`, weights 400/500/700. Used for all-caps eyebrow labels, nav links, metadata, and "spec" text. Letter-spacing on these runs roughly `.08em`–`.22em`.

Import (all pages use this):
```
https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500;700&display=swap
```

### Colors
| Token | Hex | Use |
|---|---|---|
| Paper (page bg) | `#f5f3ea` | Main background |
| Paper alt / band | `#efece1` | Showcase + Contact section bands |
| Card surface | `#fff` / `#fbfaf4` | Cards, resume sheet |
| Ink (primary text) | `#15242b` | Headings, body emphasis |
| Muted text | `#4c5b64` | Body copy |
| Faint mono | `#9aa39c` | Footer, browser-chrome url text |
| Green accent | `#178a5c` | Logo, links, accent borders |
| Green light label | `#5f9d7c` / `#7faa90` | Eyebrow labels, spec labels |
| Green bright (on dark) | `#8fe0b6` | Case-study overlay accent |
| Mint card bg | `#eef7f1`, border `#cbe6d5` | View-mode spec card |
| Toggle track | `#dcefe3`, border `#bfe1cd` | Perspective toggle |
| Overlay scrim | `rgba(13,30,28,.92→0)` top-gradient | Case-study hover caption |
| Hairline border | `rgba(21,36,43,.08–.14)` | Dividers, card borders |

### Spacing / layout
- Content max-width: **1280px** for header/footer, **1180px** for section bodies, **760px** for the work grid and spec rows.
- Standard horizontal page padding: **48px**.
- Section vertical padding: ~**90–110px**.
- Border radius: cards **14–15px**, pills/toggle **18px**, browser-chrome dots **50%**.

### Animations / easing
- Link underline & card lift: `cubic-bezier(.2,.7,.2,1)`, ~`.28–.4s`.
- Toggle knob: `cubic-bezier(.4,0,.2,1)`, `.22s`.
- Logo spin: `@keyframes` rotate 0→360deg, `.7s cubic-bezier(.45,.05,.2,1)`, runs once on logo hover.
- Status dot pulse keyframe exists in source but the visible "Available" tagline has been **removed** — ignore it.

---

## Pages / Views

### 1. Portfolio (home) — `Portfolio.dc.html`
The primary page. Sections top to bottom:

**Header / nav** (sticky-feeling top bar, two rows):
- Row 1: **Logo** (left) = a green 4-point sparkle SVG mark + "Terrie Joo" in Instrument Serif 26px. On hover over the logo link, the sparkle **spins once** (360°). Right side: `CONTACT` and `RESUME` nav links.
- Row 2 (below a hairline): left = `WORK`, `FUN`, `ABOUT` links. Right side is now empty (previously held an availability tag — removed).
- **All five nav links** (`WORK FUN ABOUT CONTACT RESUME`) share one hover effect: text color → green `#178a5c` **and** a 1.5px green underline that scales in from the left (`transform:scaleX(0)→1`, origin left). Implement as an animated underline, not a static border.
- Link targets: `WORK`→`#work` (same page), `CONTACT`→`#contact` (same page), `FUN`→Fun page, `ABOUT`→About page, `RESUME`→Resume page (opens in a new tab).

**Hero:**
- Eyebrow (mono): `[ PORTFOLIO // PRODUCT DESIGN — SYSTEMS-MINDED ]`
- H1 (Instrument Serif italic, `clamp(56px,8.4vw,112px)`, line-height .92): "Clarity at every layer."
- Sub (Inter, `clamp(18px,2vw,23px)`, max-width 600px): "I'm a product designer bridging brand identity and functional complexity for enterprise-grade software — turning tangled systems into interfaces people trust."

**View-mode spec card** (mint card, max-width 580px): a **PROD / SYS toggle**. Clicking flips a pill knob (`translateX(0)` ↔ `translateX(46px)`) and swaps which label is white vs green. State: `mode` ∈ `'prod' | 'sys'` (default `sys`). The toggle also gates a faint dashed **column grid overlay** in the Showcase section via a `showGrid` flag. This is a small visual gimmick — preserve it if cheap, but it's not load-bearing.

**Spec rows** (3-col grid, max-width 760px, 4 items so the 4th wraps to row 2). Each = mono label + Inter value:
- `ROLE:` → Product Designer
- `FOCUS:` → B2B/SaaS · Design systems
- `BASED IN:` → San Francisco, CA
- `CURRENTLY AT:` → ServiceNow — Public Sector Digital Services Team

**Showcase — "Selected work"** (`#work`, on the `#efece1` band):
- Eyebrow + sub: "Three case studies — hover any screen to read the story behind it."
- **Three stacked cards**, single column, max-width 760px, 26px gap, equal size. Each card:
  - A faux browser chrome bar (34px tall): three traffic-light dots (`#e4928a`/`#e9cf8e`/`#9fcfa9`) + a url pill.
  - A screenshot image, `width:100%; height:470px; object-fit:cover; object-position:top left` (≈16:10 desktop proportion).
  - A **hover overlay**: dark gradient scrim from the bottom (`opacity 0→1` on hover), containing a mono case label, an Instrument Serif italic caption, and a "VIEW CASE STUDY →" link.
  - **Hover motion:** card lifts `translateY(-10px) scale(1.02)` with a deepened purple-tinted shadow. Each card hovers independently (state = `hoverIdx` ∈ `0|1|2|null`).
  - Card 1 — Civic grants portal — url `grants-portal.gov`, caption "Connecting people to the work that matters.", links to the Civic Grants Platform page. Image `assets/work-1-servicenow.png`.
  - Card 2 — Investigative case management — url `public-sector.workspace`, caption "Every thread of a case, in one place.", image `assets/work-2-investigation.png`. (Currently links to `#work` — wire to a real case page when available.)
  - Card 3 — Knowledge base — url `knowledge.gov.uk`, caption "Answers, surfaced before they're asked.", image `assets/work-3-knowledge.png`. (Links to `#work`.)

**About** (`#about`): eyebrow `[ 01 // MORE ABOUT ME ]`, two-column grid. Left = H2 italic "Structure is a form of empathy." + two body paragraphs. Right = a 2×2 spec grid (APPROACH / TOOLKIT / INDUSTRIES / EXPERIENCE).

**Contact** (`#contact`, `#efece1` band): eyebrow `[ 02 // CONTACT ]`, H2 italic "Let's build something precise.", a large green mailto link `hello@terriejoo.design`, and a row of mono social links (LinkedIn / Read.cv / Dribbble / GitHub — currently `#` placeholders).

**Footer:** "TERRIE JOO © 2026" + a tagline, mono 11px, muted.

### 2. Civic Grants Platform — `Civic Grants Platform.dc.html`
The case-study detail page linked from work card 1. Recreate following the same type/color system. (Open the file for its specific section content.)

### 3. About — `About.dc.html`
A standalone About page reusing the header/nav. Larger restatement of the home About content: H1 "Structure is a form of empathy.", three paragraphs, and a 2×2 spec grid. Shares the same nav (ABOUT shown active with a persistent green underline).

### 4. Fun — `Fun.dc.html`
An experiments/side-projects page. Header/nav (FUN active), an italic hero ("The stuff I make when no one's specced it."), and a **2-col card grid** of four experiment cards. Each card = a gradient thumbnail (200px), a mono category/year label, an italic serif title, and a short Inter description. Cards lift on hover (`translateY(-6px)` + shadow). Content is illustrative — treat titles/copy as placeholder.

### 5. Resume — `Resume.dc.html`
A print-ready résumé "sheet" (max-width 840px, white card on a darker `#d8d4c6` backdrop, shadow). Includes a header (name + contact), summary, an EXPERIENCE list (3 roles with title/date/description), and TOOLKIT / FOCUS columns. Has `@media print` rules to drop the shadow/margins for clean printing. Opens in a new tab from the nav.

---

## Interactions & Behavior (summary)
- **Nav links:** animated left-origin green underline + color change on hover (all 5).
- **Logo:** sparkle SVG spins 360° once on logo hover.
- **PROD/SYS toggle:** flips knob + label colors; toggles a decorative dashed column grid in the Showcase.
- **Work cards:** independent hover — lift + scale + shadow, gradient caption fades in.
- **Fun cards:** hover lift + shadow.
- **Anchor nav:** `#work`, `#about`, `#contact` smooth-scroll within the home page (`scroll-behavior:smooth`, sections use `scroll-margin-top:24px`).
- **Resume:** opens in a new browser tab.

## State Management
Minimal — all local UI state:
- `mode: 'prod' | 'sys'` (toggle) + derived `showGrid`.
- `hoverIdx: 0 | 1 | 2 | null` (which work card is hovered).
No data fetching. In a component framework these are local `useState`/`ref`s; nav can be plain routes/anchors.

## Design Tokens
See the **Colors**, **Fonts**, **Spacing/layout**, and **Animations** tables above — those are the complete token set. There is no separate token file; styling in the source is inline.

## Assets
In `assets/`:
- `work-1-servicenow.png` — civic grants portal screenshot (work card 1).
- `work-2-investigation.png` — investigative case management screenshot (work card 2).
- `work-3-knowledge.png` — knowledge base screenshot (work card 3).

The logo is an inline SVG (4-point sparkle, `fill:#178a5c`) — no asset file; recreate as inline SVG/icon. Fonts load from Google Fonts. The gradient thumbnails on the Fun page are pure CSS `linear-gradient`s (no images).

## Files
- `Portfolio.dc.html` — home page (primary).
- `Civic Grants Platform.dc.html` — case study.
- `About.dc.html`, `Fun.dc.html`, `Resume.dc.html` — supporting pages.
- `assets/` — screenshots.
- `support.js` — the prototype runtime (reference only; **do not port**).
