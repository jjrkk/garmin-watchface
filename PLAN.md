# PLAN.md — Garmin Watch Face Project Roadmap

## Status: Phase 0 — Setup

---

## Phase 0: Project Setup ← YOU ARE HERE

**Goal:** Repo, SDK, and tooling ready to build.

### Tasks
- [ ] Create GitHub repo: `jjrkk/garmin-watchface`
- [ ] Install Connect IQ SDK (latest stable) from developer.garmin.com/connect-iq
- [ ] Install VS Code Connect IQ extension (Garmin)
- [ ] Configure SDK to target Forerunner 265 (fr265) as dev/test device
- [ ] Run "Hello World" watch face in simulator to confirm setup
- [ ] Add `CLAUDE.md` and `PLAN.md` to repo root
- [ ] Initial commit: `chore: init project with CLAUDE.md and PLAN.md`

### Tools
- Terminal: SDK install, `connectiq` CLI
- VS Code: Connect IQ extension
- GitHub Desktop: initial commit
- Claude Chat: planning and guidance

---

## Phase 1: Market Research & Financial Viability

**Goal:** Data-driven answers to three questions before writing a line of production code:
1. Which Garmin device family/segment is the right target?
2. Is there a genuine wedge opportunity in the paid watch face market?
3. What does a realistic financial model look like — can this cover the $100/yr fee and generate meaningful passive income?

### Tasks

**Market sizing**
- [ ] Research Garmin's total active user base and wearable growth trends
- [ ] Identify top device families by install count in Connect IQ store
- [ ] Map AMOLED device family (fr265, fr965, Venu 3, Epix Pro) — screen specs, user overlap, SDK compatibility
- [ ] Assess saturation of the paid watch face market: how many paid faces exist? What are their ratings, reviews, install counts?

**Competitive audit**
- [ ] Scrape/search top-rated Garmin watch faces across all AMOLED devices
- [ ] Categorize: design style, data fields shown, price, rating, install count, update frequency
- [ ] Identify the design gap — what are users asking for in reviews that isn't being delivered?
- [ ] Note: avoid mimicking Garmin's own first-party designs (policy enforced since mid-2025)

**Financial model**
- [ ] Estimate realistic install counts for a new entrant (top 10%, median, bottom 10% of new paid faces)
- [ ] Model revenue at $4.99 across those scenarios
- [ ] Factor in $100/yr developer fee
- [ ] Determine break-even threshold and time-to-profitability
- [ ] Assess portfolio strategy: does 3–5 faces materially improve ROI?
- [ ] Go/no-go decision: proceed to build, or pivot approach

**Community & sentiment**
- [ ] Reddit (r/Garmin, r/GarminWatches): what do users love/hate about existing faces?
- [ ] Connect IQ developer forums: what do builders say about revenue, discoverability, review process?

### Output
- `research/competitive-audit.md` — structured competitor analysis
- `research/market-financial-model.md` — financial model with scenarios
- `research/design-brief.md` — target device family, target user, design principles, feature set

---

## Phase 2: Design Concept (Browser-First)

**Goal:** Pick a differentiated visual direction via fast browser prototyping, without Figma or Ideogram as prerequisites.

### Tasks
- [ ] Claude Code builds an HTML Canvas watch face simulator at 416×416 (black BG, mock data)
- [ ] Iterate on 3–5 layout/visual directions in the browser via localhost
- [ ] Review concepts against competitive audit findings — what's genuinely different?
- [ ] Narrow to 1 direction to build in Monkey C
- [ ] Screenshot / record final prototype state → save to `design/prototype/`
- [ ] Optional: open Figma (MCP) for a precision spec pass if needed before Monkey C translation
- [ ] Write `design/figma-spec.md` if Figma pass done

### Tools
- Claude Code + localhost: primary design exploration tool
- Figma MCP: optional polish/spec pass
- Claude Chat: design critique and competitive direction check

### Output
Chosen design direction in `design/prototype/` + optional Figma spec

---

## Phase 3: Core Build — Active Mode

**Goal:** A working, rendered watch face in the Connect IQ simulator showing all target data fields.

### Tasks
- [ ] Scaffold Connect IQ project: `manifest.xml`, `WatchFaceApp.mc`, `WatchFaceView.mc`
- [ ] Translate browser prototype to Monkey C (coordinates, colors, layout)
- [ ] Render static time (large, primary)
- [ ] Render date
- [ ] Wire up heart rate field (live sensor data)
- [ ] Wire up step count + daily goal progress
- [ ] Wire up battery percentage
- [ ] Wire up weather (temperature)
- [ ] Test all fields in simulator — happy path
- [ ] Implement graceful fallbacks: missing HR, no weather, permissions denied

### Tools
- Claude Code: all scaffolding and feature building
- VS Code + Connect IQ Simulator: build and test
- GitHub Desktop: commit after each working feature

### Output
Working watch face in simulator, active mode fully functional

---

## Phase 4: Ambient / Always-On Mode

**Goal:** A simplified, battery-efficient version of the face for always-on display.

### Tasks
- [ ] Implement `AmbientView.mc`
- [ ] Show: time only (or time + date) in low-power mode
- [ ] Remove animations, reduce color depth if needed
- [ ] Test ambient mode in simulator
- [ ] Test ambient ↔ active mode transitions

### Tools
- Claude Code: ambient mode implementation
- Connect IQ Simulator: ambient mode testing toggle

### Output
`AmbientView.mc` committed and working in simulator

---

## Phase 5: Polish & Performance

**Goal:** Production-quality rendering, no jank, no crashes.

### Tasks
- [ ] Visual polish pass: spacing, font sizing, alignment, color refinement
- [ ] Memory profiling in simulator (stay well under 256KB heap)
- [ ] Performance: ensure `onUpdate()` stays fast (< 50ms)
- [ ] Edge case testing: very low battery, midnight rollover, HR dropout, no GPS
- [ ] Optional: Figma MCP design QA pass — compare rendered output to spec, fix deltas
- [ ] Optional: add one differentiating feature (custom arc, animated element, accent color setting)

### Tools
- Claude Code: polish and optimization
- Figma MCP: design QA (optional)
- Claude Chat: design critique

### Output
Simulator-passing, polished build. Ready for real device testing.

---

## Phase 6: Device Testing

**Goal:** Confirm it works great on the actual Forerunner 265.

### Tasks
- [ ] Sideload to Forerunner 265 via Garmin Connect / USB
- [ ] Real-world test: outdoor lighting, workout context, glanceability
- [ ] Check ambient mode on real AMOLED display
- [ ] Fix any device-specific rendering issues

### Tools
- Physical Forerunner 265
- Garmin Connect app for sideloading

---

## Phase 7: Multi-Device Expansion (if warranted)

**Goal:** Extend the face to the full AMOLED device family identified in Phase 1 research.

### Tasks
- [ ] Confirm device list: fr265, fr965, Venu 3, Epix Pro (or as research determined)
- [ ] Test each device profile in simulator — layout adjustments for resolution differences
- [ ] Update `manifest.xml` to declare all target devices
- [ ] Regression test on fr265 after changes

> Note: only proceed if Phase 1 research confirms multi-device support materially increases install potential vs. build effort.

---

## Phase 8: Publish

**Goal:** Listed in the Connect IQ Store, generating passive income.

### Tasks
- [ ] Finalize pricing: free vs. $4.99 (revisit after Phase 5 — use financial model from Phase 1)
- [ ] If paid: complete Garmin merchant onboarding ($100/yr fee, Adyen payout setup)
- [ ] Write store listing: name, description, keywords (search-optimized)
- [ ] Create 1–3 store screenshots at 416×416
- [ ] Submit via developer.garmin.com
- [ ] Monitor review process (typically a few days)
- [ ] Post-launch: share on r/Garmin, r/GarminWatches for organic discoverability

### Tools
- Claude Chat: store listing copy
- Claude Code: generate/export screenshots
- Garmin Developer Portal: submission

---

## Phase 9: Portfolio Expansion

**Goal:** 3–5 faces to amortize the developer fee and build meaningful passive income.

### Tasks
- [ ] Revisit financial model after Face 1 launch — actual vs. projected
- [ ] Identify second face concept (different visual style or target user)
- [ ] Repeat Phases 2–8 with learnings from Face 1
- [ ] Consider Wear OS expansion if Garmin traction warrants broader reach

---

## Open Questions

- [ ] **Which device family?** AMOLED Garmin watches seem right — Phase 1 research confirms
- [ ] **Paid or free launch?** Revisit after Phase 5 — free builds ratings faster, paid tests willingness to pay
- [ ] **How many data fields?** Target 5–6; Phase 1 research confirms what users actually want
- [ ] **Customization settings?** (toggle fields, accent color picker) — adds build time but increases perceived value and store rating
- [ ] **Wear OS?** Only after Garmin launch has proven the concept — different SDK, different market

---

## Notes

- Garmin's own faces now compete in the store at $4.99 — do not mimic Garmin's first-party designs (policy enforced since mid-2025, faces get rejected)
- Connect+ subscription may eventually bundle faces — evaluate platform risk before heavy portfolio investment
- Successful indie strategy: launch free to build ratings/installs, then release v2 as paid
- Portfolio of 3–5 faces is more financially sustainable than betting on a single face
