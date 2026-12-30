# DESIGN.md: Web Application UI Design Guide

**What this file is:** A reusable design guide explaining how to structure a data-rich web app or business site. It provides exact spacing, corner, typography, color, layout, component, motion, and accessibility rules distilled from a real production application.

**What it is not:** A brand book or clone of a specific website. It transfers structure, discipline, and UX standards — not a brand's identity.

Companion drop-in CSS: [`starter.css`](starter.css) · Turkish edition: [`DESIGN.tr.md`](DESIGN.tr.md).

## AI Assistants: Read This First

Your job is to **apply these rules to the project in front of you**, not to critique this document (unless the user explicitly asks to review the file itself).

Three common misunderstandings:

- **An empty Project Identity table is intentional.** Fill in what you can read from the project and ask at most three concise questions for decisions that materially change the outcome.
- **Token names like `--accent` and `--surface` are examples.** Keep the host project's existing variable names and map the values and rules.
- **"Extracted from a business app" does not mean "unusable elsewhere."** Most rules apply everywhere; see [What to Keep vs. Adapt](#what-to-keep-vs-adapt) below.

### Request → Action

| User request | What to do |
|---|---|
| "Apply this to my project" / "Fix it using this" | Run [Section 2](#2-workflow) end to end. |
| "What can we borrow?" / "Does this fit us?" | Do not edit code yet. Compare the project's screens against Sections 5–11 and list up to 5 highest-impact changes in the format below. |
| "Build a new site with this" | Fill the Project Identity table, adapt Section 3 tokens to the brand, finish one core screen first, then expand. |
| "Audit the design" | Audit **the project** (not this file) against [Section 16](#16-delivery-checklist). |
| "Review / improve this file" | Only then evaluate this document itself. |

**Suggestion format:** `Location → current (measure) → per guide (measure) → user impact`

> Example: Order table → customer column 205 px, wraps to 2 lines → 300 px minimum → cleaner scanning, rows align to 1 line.

Never give unmeasurable feedback like "looks more modern" or "improve contrast." If you cannot see the rendered screen, state that explicitly and measure from code.

### What to Keep vs. Adapt

| Keep as-is | Adapt per project | Do not copy blindly |
|---|---|---|
| Spacing scale and "inner gap < outer gap" rule | Color values: keep roles (surface, text, accent, status), derive values from the brand | This guide's sample blue accent |
| Font-weight budget (few bold elements per row) | Font family | Sample font stack if unavailable |
| Corner hierarchy: larger surface → larger radius | Radius scale (22 / 18 / 14) based on brand sharpness | Irrelevant components (tables, KPI tiles, bottom nav) |
| No nested cards, filled secondary buttons, bordered inputs | Breakpoints where content actually breaks | `[O]` optional flourishes (glass, mascot) |
| 44 px touch targets, WCAG contrast, focus, reduced motion | Density by [page type](#sizing-by-page-type) | |
| All states: empty, loading, error, selected, disabled | Motion timing | |

**If the project already has its own `DESIGN.md`**, do not overwrite it. Save this beside it as `DESIGN_GUIDE.md`; the project's own file wins on conflict.

### Sizing by Page Type

Numbers in this guide target **tool** pages. Other page types adjust only this table:

| | Tool (dashboard, list, form) | Content (news, blog, docs) | Marketing (landing, portfolio) |
|---|---|---|---|
| Priority | Density, speed, scannability | Readability, heading rhythm | Single message, hero visual |
| Body text | 14 px | 14–16 list, 17–19 article | 16–18 px |
| Page title | 32–36 px | 28–44 px | 40–72 px |
| Card gap | 16 px | 16–24 px | 24–32 px |
| Section gap | 24–32 px | 32–48 px | 64–128 px |
| Bold per row | Name and primary value | Headline only | Headline |
| Screen focus | Task to complete | Top story | Single CTA |

## Adding to a Project (Humans)

1. Place `DESIGN.md` (and optionally `starter.css`) in the project root.
2. Add this line to your AI instruction file (`CLAUDE.md`, `AGENTS.md`):
   > For UI work, read `DESIGN.md` first and follow the "AI Assistants: Read This First" section.
3. Kick off with:
   > Read `DESIGN.md`. Apply its rules to this project's screens while preserving our brand colors and logo. Show the top 5 highest-impact changes in "current → guide" format first, then implement after approval.

## Rule Strength

| Marker | Meaning |
|---|---|
| **`[M]`** | Mandatory. Work is incomplete if violated. |
| **`[D]`** | Default. Change only with a written reason. |
| **`[O]`** | Optional. Use only when it fits the brand and product. |

Priority on conflict: accessibility & security → owner's explicit decision → project's own design doc → this guide → general convention.

## Table of Contents

1. [Project Identity](#1-project-identity)
2. [Workflow](#2-workflow)
3. [Starter Tokens](#3-starter-tokens)
4. [Principles](#4-principles)
5. [Typography](#5-typography)
6. [Color & Theme](#6-color--theme)
7. [Spacing, Radii & Surfaces](#7-spacing-radii--surfaces)
8. [Layout: Desktop, Tablet, Mobile](#8-layout-desktop-tablet-mobile)
9. [Components](#9-components)
10. [States: Empty, Loading, Error](#10-states-empty-loading-error)
11. [Motion](#11-motion)
12. [Accessibility](#12-accessibility)
13. [Copy & Localization](#13-copy--localization)
14. [Performance, PWA & Print](#14-performance-pwa--print)
15. [Battle-Tested Pitfalls](#15-battle-tested-pitfalls)
16. [Delivery Checklist](#16-delivery-checklist)

---

## 1. Project Identity

**Intentionally blank template.** Fill what can be verified from code/docs and note the source. Ask the owner for anything missing that changes design decisions; never invent answers.

| Question | Answer |
|---|---|
| What does the product do, and who uses it? | |
| Single most frequent user task | |
| Primary device | |
| Page type: **tool**, **content**, or **marketing** | |
| Three adjectives describing the desired feel | |
| Brand color & source (logo) | |
| One signature element (if any) | |
| Explicitly unwanted patterns | |
| Intentional exceptions & reason | |

## 2. Workflow

1. **Read.** Inspect this guide, project identity, and existing components. Reuse before rebuilding.
2. **Capture baseline.** Screenshot affected screens at `390`, `820`, and `1440 px`.
3. **Diagnose.** Write at most 5 concrete issues with exact location and evidence ("Customer column is 205 px, wrapping names to 2 lines").
4. **Fix at the root.** Update shared tokens or components instead of patching 3 separate pages.
5. **Test realistic data.** Empty list, single item, 100+ items, long names, large amounts, missing fields.
6. **Inspect visually.** Re-capture the same viewports side by side, fix visible flaws, and re-check.
7. **Run the checklist** ([Section 16](#16-delivery-checklist)) and test suite.
8. **Report honestly.** List what changed, what was tested, and what was not (emulation is not a real device).

- **`[M]`** Reading code never replaces looking at rendered screens.
- **`[M]`** Do not add unrequested features, fake data, or fabricated metrics.
- **`[M]`** Remove obsolete styles and unused files after confirming nothing references them.

## 3. Starter Tokens

Copy [`starter.css`](starter.css) directly or map these variables to your existing token layer. Components must use semantic tokens rather than raw hex values **`[M]`**.

| Group | Token | Light | Dark | Role |
|---|---|---|---|---|
| **Surface** | `--page` | `#e2e8f1` | `#0d141e` | Page background |
| | `--surface` | `#f8fafd` | `#182436` | Cards, panels, dialogs |
| | `--surface-2` | `#ebf0f7` | `#1f2e44` | Subtle fills, disabled buttons |
| | `--control` | `#ffffff` | `#1c2a3f` | Form input background |
| **Text** | `--text` | `#101a2a` | `#f1f5fb` | Primary text (`16.69:1` / `14.28:1`) |
| | `--text-muted` | `#46556b` | `#b3c1d4` | Secondary copy (`7.24:1` / `8.55:1`) |
| **Lines** | `--line` | `#d3dce8` | `#2f415b` | Dividers only |
| | `--control-line` | `#76869c` | `#6d86a8` | Input border (`3.71:1` / `3.87:1`) |
| **Accent** | `--accent` | `#1c6bd0` | `#1c6bd0` | Sample brand accent (`5.17:1` on white) |
| | `--accent-hover` | `#1559b2` | `#1559b2` | Hover state |
| | `--accent-soft` | `#dfebfb` | `#24395a` | Pressed / selected tint |
| | `--focus` | `#1c6bd0` | `#7db4ff` | Focus ring |
| **Status** | `--good` / `--good-bg` | `#0d5c33` / `#d0f0dd` | `#b4f2cd` / `#17483a` | Success (`6.62:1` / `8.16:1`) |
| | `--wait` / `--wait-bg` | `#6b4700` / `#ffeab8` | `#ffe0a1` / `#4d3d1b` | Pending (`7.01:1` / `8.22:1`) |
| | `--bad` / `--bad-bg` | `#a51526` / `#fbdcdf` | `#ffc2c2` / `#5d2532` | Error (`6.00:1` / `7.74:1`) |

- **Spacing:** `--s-1: 4px`, `--s-2: 8px`, `--s-3: 12px`, `--s-4: 16px`, `--s-5: 24px`, `--s-6: 32px`, `--s-7: 48px`.
- **Radii:** `--r-control: 14px`, `--r-row: 18px`, `--r-card: 22px`, `--r-pill: 999px`.
- **Motion:** `--ease: cubic-bezier(.22, 1, .36, 1)`, `--t-fast: 160ms`, `--t-base: 280ms`.
- **Layers:** `--z-sticky: 10`, `--z-nav: 20`, `--z-menu: 30`, `--z-modal: 40`, `--z-toast: 50`.

### Pre-Paint Theme Script

Place in `<head>` before styles so the user's choice or OS preference applies with zero white flash (update your CSP if inline scripts are restricted):

```html
<script>
  (() => {
    let saved = null;
    try { saved = localStorage.getItem("theme"); } catch {}
    const dark = saved ? saved === "dark" : matchMedia("(prefers-color-scheme: dark)").matches;
    document.documentElement.dataset.theme = dark ? "dark" : "light";
  })();
</script>
```

## 4. Principles

1. **One focus per screen.** Within two seconds, a user should name the main information or action.
2. **Subtract before adding.** Keep a box, line, icon, or effect only if removing it loses meaning.
3. **Space separates — it does not pad emptiness.** Both dead voids and cramped density are bugs.
4. **Concentrate visual flair.** A sign-in screen may feel expressive; a list opened 50 times a day stays calm.
5. **Color comes from the brand.** Purple-blue gradients, glows, and glass are never defaults.
6. **Same thing, same look.** Every button variant shares height, radius, color, and placement across screens.
7. **Theme changes only appearance.** Function, order, and content remain identical in light and dark modes.

## 5. Typography

| Role | Desktop | Mobile | Weight |
|---|---|---|---|
| Page title | `32–36 px` | `26–30 px` | `680` |
| Section heading | `16–18 px` | `16–18 px` | `680` |
| Big metric | `28–32 px` | `22–26 px` | `680` |
| Body | `14 px` | `14–16 px` | `500` |
| Form input | `14 px` | **`≥16 px [M]`** | `500` |
| Secondary meta | `12–13 px` | `12–13 px` | `500` |
| Minimum label | `11 px` | `11 px` | `600` |

- **`[M]`** Author sizes in `rem` so browser font scaling works.
- **`[M]` Weight budget:** Bold at most two items per list row — record name and primary value (e.g., total). IDs, phone numbers, categories, and dates stay regular/medium.
- **`[D]`** If more than ~1/3 of visible characters are bold, revisit hierarchy.
- **`[D]`** At most 1 font family and 4 weights (static fonts: `400 / 500 / 600 / 700`). Large headings track `-0.02em` to `-0.03em`.
- **`[M]`** Verify full character coverage for target languages (`latin-ext` for accented/Turkish letters).
- **`[M]`** Use `font-variant-numeric: tabular-nums` on aligned numbers and `overflow-wrap: anywhere` on unbreakable strings (URLs, emails, IDs).

## 6. Color & Theme

- **`[M]` Contrast:** Normal text `≥4.5:1`. Large text (`≥24 px` or `≥18.66 px` bold), meaningful icons, input borders, and focus rings `≥3:1` — verified in both themes.
- **`[M]`** Never convey status by color alone; pair dots/icons with text.
- **`[D]`** Reserve accent color for three jobs: primary action, selected item, and links.
- **`[D]`** Style status badges with tinted background + high-contrast text in the same hue family; darken backgrounds and brighten text in dark mode (never invert mechanically).
- **`[D]`** Avoid pure `#000000` dark canvases; separate elevation primarily by surface luminance.
- **`[M]`** Keep borders and focus rings visible under `forced-colors: active`.
- **`[M]`** Respect `prefers-color-scheme` on first load and persist user overrides before first paint.

## 7. Spacing, Radii & Surfaces

- **`[D]` Scale:** `4, 8, 12, 16, 24, 32, 48 px`.
- **`[M]`** Inner spacing within a group must be smaller than outer spacing between groups.
- **`[D]`** Card gap `16 px` horizontally and vertically; card padding `14–16 px`, form card padding `24 px`.
- **`[D]`** Nested corner rule: `inner radius = outer radius − gap` (e.g., `22 − 8 = 14 px`).
- **`[M]` No nested cards.** Separate internal sections with headings, spacing, and single hairlines. Tables span edge to edge inside their panel.
- **`[D]`** Combine at most 2 of: border, shadow, and contrasting fill. Shadows stay soft and diffused.
- **`[O]` Glass surfaces:** Keep text backgrounds opaque enough to prevent bleed-through (start at `~85%`). Move `backdrop-filter` to a `::before` layer or use top-layer `<dialog>`/`popover` so menus never clip behind sibling cards. Turn opaque under `prefers-reduced-transparency: reduce` and `prefers-contrast: more`.

## 8. Layout: Desktop, Tablet, Mobile

Example ranges for data-heavy apps **`[O]`** — adjust where your content actually breaks:

| Width | Layout |
|---|---|
| `≤ 359 px` | Compact phone layout, abbreviated labels |
| `360–750 px` | Single column, stacked record cards, bottom nav |
| `751–900 px` | Two-line hairline list, slim side rail |
| `901–1180 px` | Table with tighter column shares |
| `> 1180 px` | Table + optional summary rail |

- **`[M]`** Zero horizontal overflow at `320`, `390`, `768`, `1024`, `1440`, and `2560 px`.
- **`[M]`** No feature disappears on mobile — it only relocates.
- **Desktop `[D]`:** Slim collapsible icon rail; cap max width on `2560 px`.
- **Tablet:** Treat as its own tier (two-line hairline list with actions on the right, touch targets intact).
- **Mobile `[M]`:** `44×44 px` touch targets (visually smaller icons can expand via `::after`), `env(safe-area-inset-*)` on pinned edges, `100svh`/`100dvh` instead of `100vh`, never lock pinch-zoom.
- **Mobile bottom nav:** Max 5 primary destinations (group extras under "More"). Hide on scroll down only after `90 px`, ignore `<10 px` jitter, restore on tap/focus, and pad scroll content by nav height.

## 9. Components

- **States `[M]`:** Define default, hover, active, `:focus-visible`, selected (`aria-current`/`aria-selected`), and disabled. Copyable read-only fields use `readonly`, not `disabled`.
- **Buttons:** One primary button per zone **`[M]`**. **Filled secondary buttons (`--soft`)** separate clickable actions from **bordered inputs** **`[D]`**. Keep `border: 1px solid transparent` for `forced-colors`. Selected buttons stay filled on hover. Action labels state the verb (`"Save record"`, `"Delete customer"`). Block double-submit while keeping button width fixed.
- **Forms:** Every input has a visible label **`[M]`** (placeholders are not labels). Validate on blur, clear immediately as fixed. Never wipe user input on submit failure; focus the first invalid field and link error text via `aria-describedby`. Set `inputmode` and `autocomplete`.
- **Tables & Lists:** Fix column widths before shrinking text. Align text left, numbers/currency right (matching headers). Sticky headers must be opaque. Reset to page 1 on search/filter changes and display result count. Keep search/filter/sort/page in URL params (no personal data in URLs). Use semantic `<table>` and `aria-sort`. Collapse `>2` row actions into an `"Actions"` menu with destructive delete separated at the bottom.
- **Dialogs, Menus & Toasts:** Use `<dialog>` with focus trap, `Escape` close, and focus return **`[M]`**. Offer `"Undo"` for reversible deletes; require explicit confirmation naming the record (initial focus on `"Cancel"`) for destructive actions. Menus flip upward when near bottom and never clip inside `overflow: hidden`. Success toasts persist `≥5 s`; error/action toasts stay until dismissed.
- **Charts:** Break lines on missing data instead of plotting zero **`[M]`**. One question per chart, no dual Y-axes, label series directly, draw ticked arcs as SVG paths rather than CSS masks.
- **KPI Tiles:** Icon + metric side by side above centered label/note. Omit icon wrapper boxes on phones.

## 10. States: Empty, Loading, Error

Every screen designs all states **`[M]`**: normal, first-time empty, empty search, loading, error, unauthorized, and offline (when applicable).

| State | Rule |
|---|---|
| First-time empty | One sentence explaining what belongs here + one action |
| Empty search | State "No results" + clear-filters button |
| Loading | Skip spinner for `<200 ms`; use layout-matched skeletons for longer waits |
| Error | What happened + next step + retry (never raw system codes) |
| Disabled | Explain nearby why it is unavailable |

## 11. Motion

- **`[D]`** Micro-interactions `120–200 ms`; panels and dialogs `240–380 ms`.
- **`[D]`** Animate `transform`, `translate`, `scale`, and `opacity` — avoid animating `width`, `height`, `top`, or `margin`.
- **`[D]`** Entrance travel `≤8–12 px`; do not stagger long list rows one by one.
- **`[M]`** Never block user clicks until animation finishes; honor `prefers-reduced-motion: reduce`.
- **`[D]`** Pause looping animations when off-screen or when the tab is hidden.

## 12. Accessibility

Target **WCAG 2.2 AA**:

- **`[M]`** Every workflow works via keyboard alone; focus order matches visual order.
- **`[M]`** Focus ring stays visible and clear of sticky headers/nav (`scroll-margin`).
- **`[M]`** Include a keyboard-visible "Skip to main content" link; use single `h1`, ordered headings, and `header`/`nav`/`main` landmarks.
- **`[M]`** Hide decorative icons from screen readers (`aria-hidden="true"` / `alt=""`).
- **`[M]`** Announce live updates via `role="status"` and urgent errors via `role="alert"`.
- **`[M]`** Content remains usable at `200%` text zoom; every drag gesture has a tap alternative.

## 13. Copy & Localization

- **`[M]`** Write in plain user language (`"Could not save. Check your connection and try again."`, not `"Sync failed"`).
- **`[D]`** Use one consistent term per concept across the entire app.
- **`[M]`** Format dates, times, and currencies consistently via `Intl.DateTimeFormat` and `Intl.NumberFormat`; never sum mixed currencies into one total.
- **`[M]`** Set `lang` on `<html>` and pass locale to `toLocaleUpperCase(...)` (critical for languages like Turkish `i → İ`).
- **`[D]`** Allow 30–40% text expansion and prefer logical CSS properties (`margin-inline`, `padding-inline`).
- **`[M]`** Never render empty field labels (`"Tax ID: -"` → omit the row).

## 14. Performance, PWA & Print

- **Performance `[D]`:** Target `LCP ≤ 2.5 s`, `INP ≤ 200 ms`, `CLS ≤ 0.1`. Lazy-load heavy sections after sign-in, declare image `width`/`height` or `aspect-ratio`, avoid `loading="lazy"` on hero images, prefer AVIF/WebP + SVG logos.
- **PWA / Home Screen `[O]`:** Provide `manifest` with `192`/`512 px` (`maskable`) icons and opaque `180 px` `apple-touch-icon`.
- **Print & PDF `[M]`:** Strip nav, buttons, and shadows; force white background and dark ink; repeat `thead` across pages; apply `break-inside: avoid` on table rows; never leak internal notes/IDs onto external documents; avoid orphaned totals.

## 15. Battle-Tested Pitfalls

| Symptom | Root cause | Fix |
|---|---|---|
| Logo shifted on hover | Centered with `transform`, wiped by `:hover { transform: none }` | Center with `grid`, `flex`, or `margin: auto` |
| Table stopped short of panel edge | Negative margins on `width: 100%` | Zero-padding container (or `calc(100% + 2 * var(--pad))`) |
| Colored streak behind cards | Shadow/blur left on translucent wrapper | Remove wrapper effect when cards are rendered as rows |
| Jagged border on circular buttons | `1 px` translucent border on small radii | Use soft background fill (`--soft`) |
| Active page pill hollowed out on hover | Generic `:hover` overrode selected style | Explicitly style selected `:hover` state |
| Completed step lost green fill | Broad rule for "unselected" matched completed state | List & test all states before writing shared rules |
| Footer floated mid-screen | Short page, static flow | Column `flex` with `min-height: 100dvh` and `margin-top: auto` |
| Background pattern bled under text | Surface too translucent | Raise opacity (`≥85%`) beneath text |
| Menu clipped behind next card | `backdrop-filter` created a stacking context | Put blur on `::before` or use `<dialog>`/`popover` |
| Dropdown squeezed to tiny trigger width | Menu width inherited trigger | Give menu its own `min-width` |
| iOS zoomed page on input focus | Input font size `<16 px` | Enforce `max(1rem, 16px)` on touch |
| Bottom-edge swipe jumped to Home screen | Conflict with OS gesture | Provide tap trigger button |
| Quick-reply chips overflowed small phones | One long label for all widths | Maintain short and long variants |
| Company suffix wrapped alone | Equal column widths ignored content | Widen primary name column |
| Nav test failed on short screen | Empty data prevented scrolling | Test with realistic data or fixed height |

## 16. Delivery Checklist

**Visual** (`390`, `820`, `1440 px`; light & dark)
- [ ] One clear focus per screen; bold limited to name and primary value per row.
- [ ] No nested cards, double borders, or unexplained dead space.
- [ ] Shared alignment, corner radii, heights, and color tokens across sibling elements.
- [ ] Filled secondary buttons, bordered inputs; selected states stay selected on hover.

**Resilience**
- [ ] Zero horizontal overflow across `320–2560 px`.
- [ ] Tested with long names, large numbers, empty state, and 100+ rows.
- [ ] Empty, loading, error, and empty-search states verified visually.
- [ ] Menus and dialogs open without clipping on the narrowest viewport.

**Accessibility**
- [ ] Core task completable by keyboard alone with visible focus throughout.
- [ ] Contrast verified in both themes; status always paired with text.
- [ ] `44 px` touch targets on touch layouts; usable at `200%` zoom; reduced motion honored.

**Evidence**
- [ ] Before/after screenshots reviewed side by side; defects fixed and re-captured.
- [ ] Automated tests executed and reported.
- [ ] Real-device testing status stated honestly.

### Console Quick Audit

Paste in browser DevTools to flag overflow, bold-text ratio, and small touch targets:

```js
(() => {
  const root = document.documentElement;
  const seen = (e) => {
    const r = e.getBoundingClientRect(), c = getComputedStyle(e);
    return r.width > 1 && r.height > 1 && c.visibility === "visible" && c.opacity !== "0";
  };
  let all = 0, bold = 0;
  const walk = document.createTreeWalker(document.body, NodeFilter.SHOW_TEXT);
  while (walk.nextNode()) {
    const n = walk.currentNode.data.trim().length;
    const el = walk.currentNode.parentElement;
    if (!n || el.closest("script, style, noscript, template") || !seen(el)) continue;
    all += n;
    if (Number(getComputedStyle(el).fontWeight) >= 650) bold += n;
  }
  const targets = "button, summary, select, textarea, input:not([type=hidden]), [role=button], [role=tab], nav a[href]";
  const small = [...document.querySelectorAll(targets)].filter((e) => {
    const box = (e.matches("[type=checkbox], [type=radio]") && e.closest("label")) || e;
    const r = box.getBoundingClientRect();
    return seen(e) && (r.width < 44 || r.height < 44);
  });
  console.log("Horizontal overflow:", Math.max(0, root.scrollWidth - root.clientWidth), "px");
  console.log("Bold text ratio:", Math.round((100 * bold) / Math.max(1, all)) + "%");
  console.log("Touch targets < 44px:", small.length, small);
})();
```
