# Project Instructions

## What this project is

A static, dependency-light collection of browser games, math tools, and HTML experiments for kids. No build step, no framework, no `package.json` — open `index.html` in a browser and it runs.

## Stack & layout

- Vanilla **HTML5 / CSS3 / ES6+**, HTML5 **Canvas** for the games. No bundler, no framework.
- `index.html` — the hub / navigation page.
- `games/` — each game is a **single self-contained `.html`** (embedded CSS + JS): `mountain_dung_dodger`, `elemental_warrior`, `fifteen_puzzle`, `tetris`, `birds_vs_robots`.
- `math/` — shared, reusable modules the games import via relative paths (`<script src="../math/...">`):
  - `mathTests.js` — the `MathTests` class; grade 1–5 problem generator.
  - `mathSessionUI.js` — `createMathSessionUI(options)` factory: the shared problem-render → feedback → progress-bar → 1500 ms cadence → finish loop. Each game passes its own DOM ids and an `onFinish(summary)` callback.
  - `livesReward.js` — `livesRewardFromSession(player, summary)`: lives bookkeeping for the two platformers (3 correct → +1 life capped at 5, 2 → no change, else → −1 floored at 1).
  - `test_math.html` — standalone testing interface for the math module.
- `_vendored/shell/page-foot/` — build-identity footer, vendored verbatim from project-scaffolding (never edit; re-vendor). `index.html` fills it from `version.json`, which `python scripts/write_version.py` generates (git-ignored); without it the footer stays empty.
- `funstuff/` — standalone HTML experiments, each with its own `*.README.md`.

## Internal architecture

[`docs/architecture.mmd`](docs/architecture.mmd) is a hand-authored Mermaid diagram of this repo's own internal structure (`index.html`'s links into `games/` and `funstuff/`, and each game's imports from the shared `math/` modules). Update it in the same PR as any material structural change (a new game, a new shared math module, a new external dependency) — same anti-staleness contract as a `.fleet.toml` `description` field. It is not auto-generated and there is no gate that checks it for drift.

## Conventions

- **Reuse the `math/` modules — don't re-inline.** The session loop and lives logic were deliberately factored out of the games into `mathSessionUI.js` / `livesReward.js` (they had been byte-for-byte duplicated). Extend the shared helper; never paste a fresh copy into a game.
- Games wire their submit button via `addEventListener` against the factory's returned handlers — **no global aliasing**.
- Canvas games use the standard `update()` → `draw()` → `requestAnimationFrame()` loop and a simple string game-state machine (`'start'`, `'playing'`, `'math'`, `'gameover'`).
- **Mobile-first**: large touch controls, viewport locked against zoom, 60 FPS target.
- Dependencies are per-game (Tetris: Tone.js + Tailwind + Press Start 2P; Birds vs Robots: Tailwind + Press Start 2P; the rest are vanilla). A third-party `<script>` is either pinned with an `integrity` hash and `crossorigin="anonymous"`, or served from `vendor/` when its CDN sends no CORS header (Tailwind) — see `vendor/README.md`. Keep new games dependency-free unless there's a real need.
- **Adding a game:** drop the `.html` in `games/`, wire any math through the shared modules, and link it from `index.html`.

## Running locally

Static site — open `index.html` directly, or serve it so relative module paths resolve cleanly:

```bash
python -m http.server 8000   # then http://localhost:8000/
```

Test the math module at `http://localhost:8000/math/test_math.html`.

## Git
*Restated deliberately: agents reaching this repo through `AGENTS.md` alone never see the machine config.*

Conventional commit prefixes (`feat:` `fix:` `refactor:` `docs:` `chore:`). Never add `Co-Authored-By: Claude` or any AI-attribution trailer. Don't commit or push unless asked.

## Naming

Before naming anything, read the fleet glossary (`docs/fleet-glossary.md`) and this repo's `GLOSSARY.md`. The glossary ratchet (`scripts/glossary_ratchet.py`) in the gate fails a new use of a word either lists under _Avoid_.

The gate is `python scripts/run_ratchets.py` (Python 3.11 or newer); run it before shipping. Its security stage (`docs/security-ratchet.md`) needs `ruff` importable by that interpreter, and `semgrep` and `gitleaks` on `PATH`; the baseline `.ratchets/security.json` is empty, so any new finding fails. `pip-audit` is left out of `tools` because the repo has no Python dependencies. Never put markup built from text into `innerHTML`: set `textContent` or build nodes.
