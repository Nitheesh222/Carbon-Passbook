# Carbon Passbook 🧾

A carbon footprint tracker reimagined as a personal ledger — stamp in daily choices, watch a running balance move against a daily budget, and get one concrete tip on where your footprint is heaviest. Built for **Hack2Skill PromptWars — Challenge 3: Carbon Footprint Awareness Platform**.

> Most carbon trackers ask you to think in tonnes and supply chains. Carbon Passbook asks you to think in entries.

## Live demo

Open [`carbon-passbook-website.html`](./carbon-passbook-website.html) directly in a browser, or deploy it to any static host — it's a single self-contained file with no build step and no external dependencies beyond optional web fonts.

## Features

| Challenge requirement | How it's implemented |
|---|---|
| **Simple actions** | One-tap quick-log buttons across Transport, Diet, Energy, and Waste — no forms, no data entry |
| **Personalized insights** | Each week the app finds your single heaviest emitting category and surfaces one concrete swap with the actual kg figure attached |
| **Easy progress tracking** | A running balance vs. an 11kg CO2e/day target, a 7-day trend chart, a streak counter, and milestone badges |

### Additional details

- **14 logged actions** across 4 categories, each mapped to a rough CO2e delta (e.g. walking instead of driving, skipping AC, a plant-based meal vs. red meat)
- **Running balance** — tracks cumulative kg over/under budget across all logged days, not just today
- **7-day trend chart** — hand-drawn inline SVG, no charting library, so it never depends on an external script loading
- **Streaks & badges** — lightweight gamification (3-day / 7-day streaks, kg-saved milestones, days-logged milestones)
- **Persistent ledger** — entries are saved per-user via the app's storage layer and survive a page reload
- **Editable history** — remove a logged entry directly from the ledger if you made a mistake

## Design

The visual identity is a **ration-book / bank-passbook** aesthetic rather than a typical green eco-dashboard — aged paper, ink, and a single red "stamp" accent — to reinforce the idea of a carbon *budget* you spend down, not just a number you watch.

- **Display type:** `Special Elite` (typewriter/stamp feel)
- **Body type:** `IBM Plex Sans`
- **Data/mono type:** `IBM Plex Mono`
- **Palette:** aged paper `#F2ECDD`, ink `#1F2A24`, stamp red `#B33A2E`, graphite `#4A4F4D`, moss green `#5C7A5E`

## Tech

- Plain HTML, CSS, and vanilla JavaScript — no framework, no build step
- Single file (`carbon-passbook-website.html`) — deployable as-is to GitHub Pages, Netlify, Vercel, or any static host
- No external JS libraries; the trend chart is rendered as inline SVG generated at runtime
- Google Fonts loaded via `<link>` (optional — falls back gracefully to system fonts if unavailable)

## Project structure

```
.
├── carbon-passbook-website.html   # the entire app — open directly, no setup required
└── README.md
```

## Methodology notes

Emission factors used in the app are rough, illustrative estimates (e.g. ~4.6kg CO2e saved by avoiding a solo car trip, ~5kg CO2e saved by swapping a red-meat meal for a plant-based one) intended to make trade-offs *feel* tangible rather than to serve as precise accounting. The 11kg/day target is a simplified placeholder for a per-capita pathway toward 2030 climate goals. For production use, these should be replaced with region-specific emission factors from a recognized source (e.g. EPA, DEFRA, or IPCC datasets).

## Challenge details

- **Event:** Hack2Skill PromptWars — Challenge 3, "Carbon Footprint Awareness Platform"
- **Goal:** Design a solution that helps individuals understand, track, and reduce their carbon footprint
- **Evaluation deadline:** 20 June 2026
- **Challenge page:** https://hack2skill.com/event/pwvirtual1/dashboard/challenges

## License

Add your preferred license here (e.g. MIT) before publishing.
