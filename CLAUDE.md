# CLAUDE.md — gacha_web

Briefing for Claude. Not a human README. Read this in full before touching anything.

## What this is
A single-file browser app: `src/gacha-simulator.html`. A Gacha Drop Rate Simulator (Genshin/HSR-style mechanics) built for a non-technical friend to test.

## Source of truth
`user_requirement/REQUIREMENTS.md` is canonical. Implement R1–R9 as specified — do not invent scope. The original Thai spec is `user_requirement/image.png` (do not modify).

## Hard stack constraints (non-negotiable)
- **One file**, `src/gacha-simulator.html`. Everything inline.
- **Vanilla HTML + CSS + JS only.** No React, Vue, Tailwind, Bootstrap, jQuery, anything.
- **No build step.** No `package.json`, no `node_modules`, no bundler, no transpiler, no formatter config committed.
- **Must run under `file://`** because the end user double-clicks the file. This means:
  - No `fetch()`
  - No ES modules (`<script type="module">`)
  - No service workers
  - No external `<link rel="stylesheet">` or `<script src="...">` — no CDNs
- No runtime network calls of any kind.

If a feature seems to need any of the above, pick a different implementation.

## End user
A non-technical friend. Their workflow: receive the file → double-click → use it. Optimize for "just works on open." Never tell them to run a server or install anything.

## How to run / test
- **Manual**: double-click `src/gacha-simulator.html`, or open it in a browser. App loads instantly.
- **Math test harness**: open with `?test=1` appended to the URL. A `runTests()` block runs statistical assertions (rate distribution, pity correctness, Monte Carlo vs closed form) and renders PASS/FAIL. Header turns green if all pass.

## Theme (game-company aesthetic)
- Dark mode default. Background deep navy / near-black (`#0e1326` or `#1a1f3a`). Off-white text.
- Rarity colors (preserve these mappings):
  - SSR → gold / amber (`#ffb938`)
  - SR  → purple (`#b072ff`)
  - R   → blue (`#4ea8ff`)
  - N   → gray (`#9aa0b4`)
- One vibrant accent (cyan or magenta) for buttons/highlights, used consistently.
- SSR pulls get subtle glow via CSS `box-shadow` / radial-gradient. No JS animation libraries.
- Charts (R9) are hand-rolled inline SVG. No chart libraries.

## Pity model (R9) — Hoyoverse-style
- **Hard pity (SSR)**: configurable threshold `N` (default 90). Pull `N` is forced SSR. Counter resets on any SSR.
- **Soft pity (SSR)**: configurable threshold `S` (default 74). From pull `S+1`, the SSR rate ramps linearly each pull until 100% at `N`.
- **SR pity**: every 10 consecutive non-SR-or-higher pulls forces the 10th to be SR or higher.
- **Out of scope**: 50/50 featured-item mechanic, persistence across reload.

## Watch-outs
- Rate inputs must validate to sum = 100 before any pull. Block pulls otherwise.
- `pull({paid})` is the single mutator for draws. Pity counters and free-roll bookkeeping live inside it — don't bypass.
- Test tolerances are calibrated for the chosen sample sizes. **Don't relax a tolerance to make a flaky test pass** — investigate root cause first (RNG bias? off-by-one in pity counter? wrong closed-form?).
- The `runTests()` block runs many pulls; keep it under a couple seconds on a typical laptop. If it gets slow, reduce trials before reducing assertion strictness.
- CSV export must use a `Blob` + `<a download>` click — no server, no upload.
- Every UI state must be re-derivable from `state`. Keep one source of truth; `render()` is idempotent.

## Commits
Only on explicit user request. Repo is `https://github.com/Karntapong/gacha_web.git` (`origin/main`).

## File layout
```
gacha_web/
├── CLAUDE.md                       ← this file
├── src/
│   ├── gacha-simulator.html        ← v1 (preserved as reference)
│   └── gacha-simulator-v2.html     ← v2 (canonical — linear UI + money-based R7)
└── user_requirement/
    ├── REQUIREMENTS.md             ← canonical spec
    └── image.png                   ← original Thai screenshot (do not modify)
```

## Versioning
- **v2 is canonical going forward.** Linear single-column UI, R7 reframed as "if I top up $X, what's my P(SSR)?" (Genshin-style two-tier $→gems→pulls).
- **v1 is preserved as-is** so the friend can compare against the original grid layout. Do not edit v1.
- For future revisions, prefer creating `*-v3.html` (etc.) rather than overwriting v2. Small fixes (typos, real bugs) can edit in place.
