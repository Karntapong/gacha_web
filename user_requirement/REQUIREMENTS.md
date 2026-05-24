# Gacha Drop Rate Simulator — Requirements

> Source: `user_requirement/image.png` (Thai). This file is the canonical English transcription with testable acceptance criteria.

## Project Overview

| Field | Value |
|---|---|
| Project name | Gacha Drop Rate Simulator |
| Description | Web simulator for gacha / loot box mechanics — rates, item pool, drop outcomes |
| Difficulty | Easy → medium (suitable for AI-assisted HTML/CSS/JS coding) |
| Goal | Practice using AI + tools to design logic, UI, validation, simulation, and verify result correctness |
| Final output | `gacha-simulator.html` — single file, runs in browser, no build step |
| Estimated time | Half a day to 1 day (longer if Advanced/Bonus included) |

## UI / Theme Constraints

- Single HTML file (`gacha-simulator.html`) — no build step, no bundler
- No CSS/JS frameworks (no Tailwind, no React, no Vue, no Bootstrap)
- Vanilla HTML + CSS + JS only
- All interactivity inline; no external network calls at runtime

### Visual Theme — game-company aesthetic

- **Dark mode default** (gacha/game-UI convention)
- Background: deep navy / near-black (e.g. `#0e1326`, `#1a1f3a`)
- Foreground text: off-white / soft gray
- **Rarity color palette** (standard gacha convention):
  - SSR → gold / amber (e.g. `#ffb938`)
  - SR  → purple (e.g. `#b072ff`)
  - R   → blue (e.g. `#4ea8ff`)
  - N   → gray (e.g. `#9aa0b4`)
- Accent color for buttons / highlights: one vibrant tone (cyan or magenta), used consistently
- Subtle glow / gradient on SSR pulls is welcome (CSS `box-shadow` / radial-gradient — no JS animation libs)
- Typography: clean sans-serif (system font stack is fine); a bolder/decorative weight is OK for headings

---

## Must Have

### R1. Rate Setting
Configure drop rates for the four rarities (SSR / SR / R / N).

**Acceptance criteria**
- [ ] User can enter a numeric rate for each of SSR, SR, R, N
- [ ] UI shows the current sum of rates live
- [ ] Pulls are blocked (and an error shown) when sum ≠ 100
- [ ] Rates persist for the session (until page reload)

### R2. Item Pool Management
Add / remove items, each tagged with one of SSR / SR / R / N.

**Acceptance criteria**
- [ ] User can add an item by entering a name and selecting a rarity, then clicking "+ Add Item"
- [ ] User can remove any item from the pool
- [ ] Each item is associated with exactly one rarity
- [ ] UI displays the full item list grouped or labeled by rarity

### R3. Single Simulation
One pull at a time, honoring the configured rates.

**Acceptance criteria**
- [ ] Pressing the "Pull" button performs exactly one draw
- [ ] Drawn rarity probability matches configured rates (verifiable empirically over many pulls)
- [ ] Within the chosen rarity, an item is selected uniformly at random from items of that rarity
- [ ] If a rarity has rate > 0 but no items, validation (R6) prevents the pull

### R4. Result Display
Visible feedback after each pull and a running session view.

**Acceptance criteria**
- [ ] Shows the most recently drawn item (name + rarity, colored per the theme)
- [ ] Running summary: counts per rarity (SSR/SR/R/N) for this session
- [ ] Table of every draw this session (index, rarity, item name)

### R5. Export CSV
Download results without a server.

**Acceptance criteria**
- [ ] User can export all draws from this session as a CSV file
- [ ] User can export the Player POV (R7) summary as a CSV file
- [ ] Export uses a browser download (Blob + `<a download>`); no network calls
- [ ] CSV columns are clearly named (e.g. `index,rarity,item`)

### R6. Validation
Block bad states before they cause garbage data.

**Acceptance criteria**
- [ ] Rates that don't sum to 100 → pulls blocked, message shown
- [ ] Empty item pool → pulls blocked
- [ ] Any rarity with rate > 0 but zero items → pulls blocked, message identifies the rarity
- [ ] Negative or non-numeric rate inputs are rejected at input time

---

## Advanced

### R7. Player POV Simulator
Monte Carlo: "if I pull N times, what are my odds of getting an SSR?"

**Acceptance criteria**
- [ ] User inputs N (number of pulls per trial)
- [ ] Simulator runs many trials (e.g. 10,000) of N pulls each
- [ ] Reports the probability of getting **≥ 1 SSR** within N pulls
- [ ] Result is shown as a percentage with at least 2-decimal precision
- [ ] Uses the currently configured rates (and pity, if R9 is implemented)

### R8. Free Roll Rule
"Every X paid pulls grants Y free pulls automatically."

**Acceptance criteria**
- [ ] User configures X (paid pulls required) and Y (free pulls granted)
- [ ] A paid-pull counter increments only on paid pulls
- [ ] When the paid-pull counter reaches X, the user is granted Y free pulls; counter resets to 0
- [ ] Free pulls do **not** count toward the next batch (only paid pulls do)
- [ ] UI clearly distinguishes paid vs. free pulls in the history / current state

---

## Bonus

### R9. Pity / History / Chart
Pity model based on Hoyoverse (Genshin Impact / Honkai: Star Rail).

**Pity acceptance criteria**
- [ ] **Hard pity (SSR)**: configurable threshold `N` (default 90). On the Nth consecutive pull without an SSR, the pull is forced to SSR. Counter resets to 0 on any SSR.
- [ ] **Soft pity (SSR)**: configurable soft threshold `S` (default 74). Starting at pull `S+1`, the SSR rate increases linearly each subsequent pull until reaching 100% at pull `N`. Below `S`, the base SSR rate from R1 applies unchanged.
- [ ] **SR pity**: every 10 consecutive pulls without SR-or-higher forces the 10th to be SR or higher. Counter resets on any SR or SSR hit.
- [ ] Pity counters are visible in the UI and update live.

**History / Chart / Insight acceptance criteria**
- [ ] **History view**: session-scoped table of all pulls (index, rarity, item)
- [ ] **Chart**: rarity distribution (bar chart) of pulls this session — vanilla canvas or inline SVG, no chart libs
- [ ] **Insight panel**: longest dry streak between SSRs + current pity counter

**Out of scope for R9**
- 50/50 featured-item mechanic
- Persistence across page reload (session-only state is fine)
