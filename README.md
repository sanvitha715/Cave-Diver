<div align="center">

# 🦇 Cave Diver

**An endless cave-flying survival game built in PICO-8**

Tap to rise, gravity does the rest. The cave never ends — but it does keep getting faster.

![Lua](https://img.shields.io/badge/Lua-2C2D72?style=flat&logo=lua&logoColor=white)
![PICO-8](https://img.shields.io/badge/PICO--8-000000?style=flat)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

</div>

---

## Overview

You fly a fixed position on screen while an infinite cave scrolls past you. Gravity pulls you down constantly; a tap sends you up. Touch the ceiling or the floor and the run ends.

There are no levels and no win condition. Instead the scroll speed rises continuously from the first frame, so the game gets harder every second you survive. Score accumulates at the current speed — which means the points you earn late are worth far more than the points you earn early, and pushing deeper is always the right call.

## Gameplay

| Input | Action |
| :--- | :--- |
| <kbd>↑</kbd> | Rise |
| <kbd>X</kbd> | Restart after game over |

That's the whole control scheme. There is no downward input — releasing is falling.

Each tap applies an instant upward impulse rather than continuous thrust, so altitude is managed in discrete hops. Because gravity is constant and the impulse is fixed, every jump follows the identical arc; the skill is entirely in *when* you tap, not how hard.

**Loss condition:** any part of the player overlapping the cave ceiling or floor.

## Running the game

Requires [PICO-8](https://www.lexaloffle.com/pico-8.php), a commercial fantasy console (~$15).

**Option A — cartridge image**
`cavediver_sanvi.p8.png` is a playable cartridge, not just a picture. Drag it onto a running PICO-8 window and it loads.

**Option B — source**
```
load cavediver_sanvi.p8
run
```

## Repository structure

```
Cave-Diver/
├── README.md
├── TECHNICAL.md            ← architecture, algorithms, design decisions
├── LICENSE
├── CHANGELOG.md
├── .gitignore
├── cavediver_sanvi.p8      ← game source (Lua + embedded sprite/sfx data)
└── cavediver_sanvi.p8.png  ← playable cartridge image
```

## Technical highlights

- **Infinite terrain from a fixed-size buffer** — the cave is a 128-entry queue, trimmed from the front and regrown at the back each frame, so memory use stays constant no matter how long the run lasts
- **Guaranteed-passable generation** — ceiling and floor are independent random walks, each clamped so a minimum corridor height always survives; no level can be generated that's impossible to fly through
- **Difficulty as a continuous variable** — one accelerating scroll speed replaces discrete levels, and the same variable drives scoring
- **Sprite-swap animation** — three sprites and a sign check on vertical velocity produce rise, fall, and death states with no animation system

Full explanations of each in **[TECHNICAL.md](TECHNICAL.md)**.

## Roadmap

- [ ] Round the displayed score to an integer
- [ ] Separate the score and speed HUD readouts (currently overlapping)
- [ ] Persistent high score via PICO-8 cartdata
- [ ] Cap or soften the speed ramp for a longer difficulty curve
- [ ] Collectibles in the corridor for risk/reward routing

## License

MIT — see [LICENSE](LICENSE).

<div align="center">
<sub>Built by <a href="https://github.com/sanvitha715">Sanvitha Vallem</a></sub>
</div>
