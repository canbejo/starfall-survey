[![make.fun · best-space-exploration-game-20261204-1200](https://make.fun/badge/best-space-exploration-game-20261204-1200.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)
[![rank](https://make.fun/badge/best-space-exploration-game-20261204-1200/canbejo/starfall-survey/rank.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)
[![reward](https://make.fun/badge/best-space-exploration-game-20261204-1200/canbejo/starfall-survey/reward.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)

Built for [make.fun](https://make.fun/bounty/best-space-exploration-game-20261204-1200).

# STARFALL SURVEY

Pilot the deep-space survey corvette **RV-09 Albatross** across a procedurally seeded star system. Plot fuel-efficient courses among 14 distinct planetary sites, manage Fuel and Hull integrity, weigh arrival anomalies, and return to **Helios Anchorage** with your cartographic findings.

## Rules & Objective

- **Chart 8 of 14 Planetary Sites**: Approach any unsurveyed planet, moon, nebula node, or derelict citadel and initiate an orbital survey. Each site yields Science, logs an original scientific discovery in the **Survey Log**, and may siphon bonus Fuel or salvage Hull alloys.
- **Arrival Anomalies**: Surveying a site can trigger orbital encounters (Drifting Survey Hulk, Charged Ion Storm, Ancient Supply Cache, Gravity Well Anomaly, Crystalline Meteor Stream) with tactical risk-reward choices.
- **Return to Helios Anchorage**: Once 8 sites are charted, fly back to **Helios Anchorage** and dock before **Fuel** or **Hull** reaches `0`. A one-time emergency top-off (+25 Fuel, +20 Hull) is available at Helios Anchorage if needed earlier in the expedition.
- **Scoring**:
  `Total Score = Science + (Remaining Fuel × 5) + (Remaining Hull × 4) + Time Bonus (+140 per extra site beyond 8)`
- **Seeds & Difficulty**: Pick any integer sector seed (`1–9999`) or use the preset tiers (`01 Standard`, `07 Hazard`, `42 Deep`) to regenerate orbital layouts, hazard profiles, and science multipliers.

## Controls

| Input | Action |
| --- | --- |
| `W` `A` `S` `D` or Arrow Keys | Manual ion thrust with smooth inertial physics |
| Left Click on Star Map | Plot autopilot course (click a planet or station to lock onto its orbit) |
| `Space` or `E` | Survey nearby planetary site / Dock at Helios Anchorage |
| `Shift` | Retro-brake stabilizer |
| `M` | Toggle procedural WebAudio sound effects and ambient hum |
| `R` | Return to Sector Setup / Restart |

## Running Locally

Open `game/index.html` directly in any desktop browser (fully offline, zero external assets or dependencies).

To build the make.fun output directory and `dossier.json`:

```bash
MAKEFUN_OUTPUT_DIR=/tmp/out-space node main.ts
```
