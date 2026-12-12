# Flux Merge — One-Thumb Cascade Drop-Merge & Daily 60-Drop Sprint

> **Play Official PWA (with offline caching & Daily Streak):** [https://apps.takefox.com/fluxmerge](https://apps.takefox.com/fluxmerge)  
> **GitHub Pages Mirror:** [https://chmy1985012.github.io/fluxmerge/](https://chmy1985012.github.io/fluxmerge/)

**Flux Merge** is a zero-dependency, single-file HTML5 Canvas + procedural Web Audio puzzle roguelite built for one-thumb portrait play on mobile and instant keyboard/mouse play on desktop.

## Core Mechanics

- **5×7 Column Drop-Merge**: Tap any column (or glide and release) to drop numbered orbs (`2, 4, 8, 16, 32`). Orthogonal matches slam-merge (`2+2 → 4`) and trigger gravity-driven chain cascades (`×1.5`, `×2.0`, ...).
- **T-Junction Super Merges**: Connecting 3+ matching orbs in an L, T, or cross cluster absorbs the entire cluster and jumps **+1 extra tier** (`4` + two `4`s → `16`) with bonus score multipliers.
- **Special Tiles**:
  - **Wild Prism (`★`)**: Upgrades the highest-value adjacent orb by +1 tier.
  - **Pulse Bomb (`💥`)**: Clears low-tier `2 / 4 / 8` clutter in a 3×3 radius and cracks adjacent ice.
  - **Cracked Ice (`❄`)**: Adjacent merges shatter it into a free `16` or `32` orb.
- **Relic Drafts**: Draft 1 of 3 run-warping relics (*Prism Pulse*, *T-Junction Mastery*, *Chain Reactor*, *Column Purge*, *Gravity Magnet*, *Swap Overclock*, *Emergency Purge*).
- **Two Modes**:
  - **Daily 60-Drop Sprint**: Deterministic UTC-date `mulberry32` seed so every player gets the exact same 60-orb sequence and Relic offers, plus a 1-tap Emoji Score Card.
  - **Endless Surge**: Escalating base spawns and telegraphed Surge/Ice pressure.

## Controls

- **Mobile / Touch**: Tap a column to drop, or press and slide across columns to preview exact landing cells and merge arcs; drag up to the `HOLD` slot to swap.
- **Desktop**: `1`–`5` keys drop directly into columns 1–5; `←`/`→` + `Space`/`↓` aim and drop; `H` or `Shift` swaps `HOLD`; `M` toggles audio; `R` restarts.

## More Zero-Ad FocusPlay Apps & Games

- [FocusPlay Suite ($19 Lifetime Pro — Zero Subscriptions)](https://apps.takefox.com)
- [Spark Ricochet](https://apps.takefox.com/sparkricochet) · [Orbit Sling](https://apps.takefox.com/orbitsling) · [Echo Loop](https://apps.takefox.com/echoloop)
- [TakeFox Instant PDF & Tax Fixers](https://tools.takefox.com)
