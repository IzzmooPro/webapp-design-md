# webapp-design-md

A production-tested, brand-neutral `DESIGN.md` and `starter.css` guide for data-rich SaaS tools, dashboards, forms, tables, and printable business web apps.

Built around crisp steel-slate surfaces (`#e2e8f1` light / `#0d141e` dark), filled secondary buttons vs. bordered inputs, verified WCAG 2.2 AA/AAA contrast, responsive desktop/tablet/mobile rules, 15 battle-tested UI pitfalls, and a drop-in browser console audit script.

- **English:** [DESIGN.md](DESIGN.md)
- **Türkçe:** [DESIGN.tr.md](DESIGN.tr.md)
- **Drop-in CSS:** [starter.css](starter.css)

## Quick Start (60 seconds)

1. Copy `DESIGN.md` (or `DESIGN.tr.md`) and `starter.css` into your project root.
2. Add this line to your AI rule file (`CLAUDE.md`, `AGENTS.md`, etc.):
   > For UI work, read `DESIGN.md` first and follow the "AI Assistants: Read This First" section.
3. Send your assistant a starter prompt:

```text
Read DESIGN.md and apply its rules to my project screens without critiquing the doc itself.
Keep my brand colors and logo intact, reuse starter.css tokens and button/input separation,
and show the top 5 high-impact changes in "current → guide" format before editing.
```

## Verified Sample Palette (Steel Slate)

| Role | Light | Dark | Contrast |
|---|---|---|---|
| Text on surface | `#101a2a` / `#f8fafd` | `#f1f5fb` / `#182436` | `16.69:1` / `14.28:1` AAA |
| Muted text on surface | `#46556b` / `#f8fafd` | `#b3c1d4` / `#182436` | `7.24:1` / `8.55:1` AAA |
| Input border | `#76869c` / `#ffffff` | `#6d86a8` / `#1c2a3f` | `3.71:1` / `3.87:1` AA |
| Accent on white | `#1c6bd0` / `#ffffff` | — | `5.17:1` AA |
| Good badge | `#0d5c33` / `#d0f0dd` | `#b4f2cd` / `#17483a` | `6.62:1` / `8.16:1` |
| Wait badge | `#6b4700` / `#ffeab8` | `#ffe0a1` / `#4d3d1b` | `7.01:1` / `8.22:1` |
| Bad badge | `#a51526` / `#fbdcdf` | `#ffc2c2` / `#5d2532` | `6.00:1` / `7.74:1` |

## File Structure

```text
webapp-design-md/
├── DESIGN.md       # Full 16-section design guide (English)
├── DESIGN.tr.md    # Full 16-section design guide (Turkish)
├── starter.css     # Ready-to-use light/dark tokens, buttons, cards, status pills, print rules
├── README.md       # Quick start, palette summary & AI prompt
├── LICENSE         # MIT
└── .gitignore
```

## License

MIT © 2026 IzzmooPro — free to use, adapt, and share for personal and commercial projects.
