# CLAUDE.md — Garmin Watch Face Project

## Project Overview

A premium Garmin watch face project built by Justin Kirkey (JK). The goal is a data-rich but design-considered face — curated information hierarchy rather than pixel-stuffed density — with a clear passive income objective.

**Primary goal:** Passive income via the Connect IQ Store. Target: break even on the $100/yr developer fee quickly, then build toward a portfolio of 3–5 faces.

**Device strategy:** Market-first, not hardware-first. JK owns a Forerunner 265 (used for testing), but the target device family is determined by market research — likely AMOLED-screen Garmin watches as a family (fr265, fr965, Venu 3, Epix Pro) given shared display capabilities. Research confirms this before any device targeting is locked in.

**Platform strategy:** Start on Garmin Connect IQ. Evaluate Wear OS / other platforms after initial Garmin launch based on traction.

**Monetization:** $4.99 one-time purchase via Garmin's Connect IQ Store (15% platform cut, $100/yr developer fee). May launch free first to build ratings, then release v2 as paid.

---

## Testing Device

| Property | Value |
|---|---|
| Device | Garmin Forerunner 265 |
| Display | 416 × 416 px AMOLED |
| Color depth | 24-bit |
| Always-on support | Yes (ambient mode) |
| Connect IQ version | 4.2+ |
| Memory budget | ~256KB heap |

> Note: fr265 is the dev/test device only. Final published face may target a broader AMOLED device family — confirmed by research.

---

## Tech Stack

- **Language:** Monkey C (Garmin Connect IQ SDK)
- **SDK:** Connect IQ SDK (latest stable)
- **IDE:** VS Code + Garmin Connect IQ extension
- **Simulator:** Connect IQ Device Simulator (local)
- **Design workflow:** HTML Canvas prototype via Claude Code → localhost preview → translate to Monkey C
- **Figma:** Optional — used for precision spec or portfolio presentation, not required to ship
- **Repo:** GitHub (`jjrkk/garmin-watchface`)
- **Version control:** GitHub Desktop for diffs/commits

---

## Design Workflow

**Browser-first, code-adjacent.** Design exploration happens as an HTML Canvas prototype at 416×416px running at localhost. This leverages JK's existing web dev workflow and gives fast visual feedback without tool switching.

1. Claude Code builds an HTML Canvas watch face simulation (416×416, black BG)
2. JK iterates visually in the browser — layout, typography, colors, field placement
3. Once a design direction is locked, Claude Code translates to Monkey C
4. Final polish pass happens in the Connect IQ Simulator
5. Figma is optional — only if a precision spec or portfolio artifact is needed

**The key caveat:** Browser rendering ≠ Monkey C rendering. Fonts and arc drawing will differ slightly. The browser prototype is for design decisions; the simulator is the source of truth for final rendering.

---

## Project Structure

```
garmin-watchface/
├── CLAUDE.md              ← You are here
├── PLAN.md                ← Phased roadmap
├── manifest.xml           ← Connect IQ app manifest
├── resources/
│   ├── drawables/         ← Fonts, images, bitmaps
│   ├── layouts/           ← Layout XML (if used)
│   └── strings/           ← Localized strings
├── source/
│   ├── WatchFaceApp.mc    ← App entry point
│   ├── WatchFaceView.mc   ← Main draw logic (onUpdate)
│   ├── DataFields.mc      ← Sensor data helpers
│   └── AmbientView.mc     ← Always-on/ambient mode
├── design/
│   ├── prototype/         ← HTML Canvas prototypes (localhost)
│   ├── concepts/          ← Any Ideogram exports if used
│   └── figma-spec.md      ← Notes from Figma pass (if done)
└── research/
    ├── competitive-audit.md
    ├── market-financial-model.md
    ├── design-brief.md
    └── references/        ← Screenshots, inspiration
```

---

## Design Goals

### Core principles
- **Black background** — AMOLED optimized (battery + contrast)
- **Clear hierarchy** — time dominant, 4–6 data fields secondary, nothing competing
- **Designer sensibility** — considered whitespace, not every pixel filled
- **Legible at a glance** — primary time readable at arm's length
- **Data-rich but curated** — beats competitors who maximize density at the cost of readability

### Target data fields (confirmed by research)
- Time (large, primary)
- Date
- Heart rate (live)
- Steps / daily goal progress
- Battery %
- Weather (temp or condition)
- Optional: distance, active calories, VO2 max

---

## Financial Model (Reference)

| Metric | Conservative | Optimistic |
|---|---|---|
| Price | $4.99 | $4.99 |
| Net per sale (after ~15% cut) | ~$4.24 | ~$4.24 |
| Annual developer fee | $100 | $100 |
| Break-even sales/yr | ~25 | ~25 |
| Year 1 sales (1 face) | 50 | 200 |
| Year 1 net revenue | ~$112 | ~$748 |
| Year 2+ (portfolio 3–5 faces) | ~$500 | ~$2,000+ |

> Portfolio strategy: 3–5 quality faces amortizes the $100/yr fee far more effectively than a single face. Build this into the roadmap from day one.

---

## Monkey C Conventions

- **Entry point:** `WatchFaceApp extends Application.AppBase`
- **Render loop:** `WatchFaceView.onUpdate(dc)` — called every second (active) or every minute (ambient)
- **Drawing:** `dc.drawText()`, `dc.drawArc()`, `dc.fillCircle()` — all pixel-coordinate based
- **Sensor data:** Via `Activity`, `ActivityMonitor`, `SensorHistory`, `Weather` modules
- **Permissions:** Declared in `manifest.xml` — request only what you use
- **Memory:** Stay well under 256KB heap. Profile in simulator.
- **Always-on mode:** Implement `WatchFaceDelegate.onEnterSleep()` / `onExitSleep()` — ambient render must be simpler, avoid full redraws

---

## Commit Conventions

Follows Conventional Commits:

```
feat: add heart rate arc visualization
fix: correct ambient mode coordinate offset
style: adjust time font size to 96px
chore: update manifest for fr265 device target
refactor: extract sensor polling to DataFields module
docs: update research/competitive-audit.md
```

---

## Build & Test Workflow

1. **Design** — HTML Canvas prototype at localhost (Claude Code)
2. **Translate** — Convert finalized design to Monkey C
3. **Build** — VS Code → "Connect IQ: Build"
4. **Simulate** — Connect IQ Simulator, fr265 device profile
5. **Test** — Active mode + ambient mode + edge cases
6. **Review** — GitHub Desktop diff
7. **Commit** — Push to GitHub

---

## Context for Claude Code

- Owner: JK — Product Design Lead, experienced with Next.js/React/Tailwind, new to Monkey C
- Preferred model: Sonnet for most tasks, Opus for architecture or after 2–3 Sonnet attempts
- Design is browser-first — HTML Canvas prototypes before Monkey C translation
- Device targeting is market-driven — fr265 is test device only, not the product constraint
- Financial viability matters — every scope decision should consider passive income sustainability
- Don't mimic Garmin's first-party face designs — policy enforced since mid-2025, faces get rejected
- Portfolio mindset from day one — single face is proof of concept, not the business
