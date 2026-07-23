# Technical Documentation

This document explains how Cave Diver works internally — the infinite terrain system, the generation constraints that keep levels playable, the physics model, and the reasoning behind the difficulty curve.

---

## Table of contents

1. [Architecture](#architecture)
2. [Infinite terrain from a fixed buffer](#infinite-terrain-from-a-fixed-buffer)
3. [Cave generation](#cave-generation)
4. [Physics and control](#physics-and-control)
5. [Collision detection](#collision-detection)
6. [Difficulty and scoring](#difficulty-and-scoring)
7. [Animation without an animation system](#animation-without-an-animation-system)
8. [Known issues](#known-issues)

---

## Architecture

The game maps onto PICO-8's three lifecycle callbacks:

| Callback | Frequency | Responsibility |
| :--- | :--- | :--- |
| `_init()` | Once per game/restart | Build the starting cave, place the player |
| `_update()` | 30 Hz | Scroll terrain, apply physics, test collision, ramp difficulty |
| `_draw()` | 30 Hz | Render cave, player, HUD |

State lives in two globals: `player` (position, velocity, speed, score) and `cave` (an ordered list of column descriptors). Simulation is confined to `_update()` and rendering to `_draw()`, so a dropped frame can't corrupt game state.

Restart calls `_init()` again rather than maintaining a separate reset path — the restarted game is structurally identical to a fresh one, which eliminates the class of bug where reset state drifts from initial state.

```
_init()
 ├── make_cave()      → cave = { {top, btm} }, bounds constants
 └── make_player()    → player = {x, y, dy, speed, score, sprites}

_update()
 ├── update_cave()    → trim front, regrow to 128 columns
 ├── move_player()    → gravity, jump impulse, integrate, accrue score
 ├── check_hit()      → test player box against cave columns
 └── player.speed += 0.07
```

The ordering matters. The cave scrolls *before* the player moves and collision is tested last, so the collision check always compares the player's new position against the cave's new position — never a mix of one frame's terrain and another frame's player.

---

## Infinite terrain from a fixed buffer

The cave is conceptually endless but stored in exactly 128 entries — one per screen column. Each entry holds the y-coordinate of the ceiling and the floor at that column:

```lua
cave = { {top = 5, btm = 119}, ... }
```

Scrolling is implemented as a queue operation rather than by moving anything:

```lua
-- remove the back of the cave
if (#cave > player.speed) then
  for i = 1, player.speed do
    del(cave, cave[1])
  end
end

-- add more cave
while (#cave < 128) do
  ... add(cave, col)
end
```

Columns are deleted from the front and appended at the back. Nothing is translated, no coordinates are updated, and no offset is tracked. The illusion of forward motion comes entirely from the fact that `cave[1]` is always drawn at screen x=0 — so removing the first entry shifts the entire visible world one pixel left for free.

**Why this matters:** memory use is constant regardless of run length. A player who survives ten seconds and a player who survives ten minutes occupy identical memory. On a platform with hard memory limits, an approach that grew the array as the player progressed would eventually fail; this one cannot.

The number of columns removed per frame equals the current scroll speed, which is how a single variable controls the entire sense of pace.

---

## Cave generation

Each new column is derived from its predecessor by two independent random walks:

```lua
local up  = flr(rnd(7) - 3)   -- integer in [-3, 3]
local dwn = flr(rnd(7) - 3)   -- integer in [-3, 3]

col.top = mid(3,   cave[#cave].top + up,  top)   -- top = 45
col.btm = mid(btm, cave[#cave].btm + dwn, 124)   -- btm = 85
```

Two properties make this work:

**Local coherence.** Each column deviates from its neighbour by at most 3 pixels, so the cave walls read as continuous surfaces rather than noise. Per-column randomness without reference to the previous column would produce visual static, not a cave.

**Hard clamps that guarantee playability.** This is the important one. The ceiling is clamped to the range [3, 45] and the floor to [85, 124]. Because the ceiling can never descend past y=45 and the floor can never rise above y=85, **the corridor is at least 40 pixels tall at every single column, in every possible generated cave.**

The player is 8 pixels tall. A 40-pixel minimum gap means there is always a five-body-widths-wide channel to fly through. The generator therefore cannot produce an impossible level — not rarely, but *never*, as a structural property rather than a probability.

This mirrors the approach used in [Lunar Lander](https://github.com/sanvitha715/Lunar-Lander), where terrain is also generated as a bounded random walk around a guaranteed-safe feature. In both cases the design choice is the same: rather than generating freely and then validating (which requires a retry loop and can stall), constrain the generator so invalid output is unreachable.

Ceiling and floor walk independently, which is what produces the variety — sometimes both drift the same direction and the corridor slides up or down the screen; sometimes they diverge and it opens out; sometimes they converge and it pinches to the 40-pixel minimum.

### Rendering

```lua
for i = 1, #cave do
  line(i-1, 0,   i-1, cave[i].top, top_color)
  line(i-1, 127, i-1, cave[i].btm, btm_color)
end
```

Each column draws two vertical lines — one from the top of the screen down to the ceiling height, one from the bottom up to the floor height. 256 line calls per frame fills both walls as solid masses with the corridor left as untouched background.

---

## Physics and control

```lua
gravity = 0.2
player.dy += gravity

if (btnp(2)) then
  player.dy -= 5
end

player.y += player.dy
```

This is semi-implicit Euler integration: velocity updates first, position follows using the new velocity.

The control scheme is **impulse-based, not thrust-based**. `btnp` fires only on the frame a button is newly pressed, so holding the key does nothing beyond the first frame. Each tap sets a fixed upward velocity change of 5.

The consequences of that choice:

- Every jump traces an identical parabola. Rise time to apex is `5 / 0.2 = 25 frames`, a little under a second.
- There is no way to jump higher or lower — only to jump *sooner* or *later*.
- Skill expression is purely in timing. This is what makes the game readable: a player who fails knows exactly why, because the arc is never in question.

The 5:0.2 ratio between impulse and gravity — a factor of 25 — sets the rhythm of play. A smaller ratio would demand rapid tapping; a larger one would make each tap commit the player to a long uncontrollable arc.

---

## Collision detection

```lua
for i = player.x, player.x + 7 do
  if (cave[i+1].top > player.y or cave[i+1].btm < player.y + 7) then
    game_over = true
  end
end
```

The player is treated as an 8×8 axis-aligned box. Every cave column the box spans is tested against two conditions:

| Condition | Meaning |
| :--- | :--- |
| `cave.top > player.y` | The ceiling extends below the player's top edge — overlap |
| `cave.btm < player.y + 7` | The floor rises above the player's bottom edge — overlap |

Eight columns, two comparisons each: 16 tests per frame, at exact pixel resolution. Because the cave stores one ceiling and one floor value per column, the collision boundary is precisely the drawn surface — there is no approximation and no tolerance band.

The `+1` offset converts the player's 0-indexed screen x into the cave list's 1-indexed position, since Lua tables conventionally start at 1.

**Screen bounds come for free.** There is no explicit check for flying off the top of the screen, and none is needed: the ceiling is clamped to a minimum of y=3, so any player who reaches negative y satisfies `cave.top > player.y` and dies. One constraint doing two jobs.

---

## Difficulty and scoring

```lua
player.speed += 0.07   -- every frame
player.score += player.speed
```

Both difficulty and score derive from a single accelerating variable.

**Speed** starts at 2 and rises 0.07 per frame — 2.1 per second at 30 fps. It controls how many cave columns are consumed per frame, so the world scrolls faster and faster while the jump arc stays fixed at 25 frames to apex. The player's manoeuvre isn't getting worse; the world is getting less forgiving of it.

**Score** accrues at the current speed. This ties reward directly to risk: a second survived at speed 20 is worth ten times a second survived at speed 2. The design consequence is that there's never an incentive to play conservatively — there is no safe plateau to farm, because the game will not stay at any given speed.

| Time survived | Approx. speed | Columns consumed/frame |
| :--- | :--- | :--- |
| 0s | 2 | 2 |
| 5s | 12.5 | 12 |
| 10s | 23 | 23 |
| 15s | 33.5 | 33 |

At 23 columns per frame the entire 128-column screen turns over roughly five times per second. Runs are consequently short and intense — the game is designed around repeated attempts and incremental score improvement rather than long sessions.

Whether the ramp should be gentler is an open tuning question. A lower constant, or one that decays as speed rises, would stretch the playable window considerably. The current value produces a very steep curve; that's a legitimate design choice for a score-attack game, but it's worth being deliberate about rather than accidental.

---

## Animation without an animation system

Three sprites and a single sign check produce all visual state:

```lua
if (game_over) then
  spr(player.dead, player.x, player.y)
elseif (player.dy < 0) then
  spr(player.rise, player.x, player.y)
else
  spr(player.fall, player.x, player.y)
end
```

Because `dy` is already being computed for physics, its sign is free information about what the player is doing. Negative means rising, positive means falling. No animation timer, no frame counter, no state machine — the physics variable *is* the animation state.

The sprite swap also does real communicative work: it gives immediate visual confirmation that a tap registered, on the same frame it happens, which matters in a game where mistimed taps are the primary failure mode.

---

## Known issues

**Overlapping HUD text.** Both readouts draw at the same coordinates:

```lua
print("speed:"..player.speed, 2, 2, 7)   -- always drawn
print("score:"..player.score, 2, 2, 7)   -- also drawn when alive
```

The two strings render on top of each other at (2,2), producing illegible output during play. Moving one to a different y — for example `print("score:"..player.score, 2, 10, 7)` — resolves it.

**Unrounded score display.** `player.score` accumulates fractional speed values, so it displays with a long decimal tail. Wrapping in `flr()` at print time fixes the display without changing the underlying value.

**Fractional loop bound.** `for i = 1, player.speed` uses a fractional upper bound, which Lua truncates. This works correctly — the effective scroll rate is `flr(speed)` — but the truncation is implicit rather than stated. An explicit `flr()` would make the intent legible to a reader.

---

## Possible extensions

| Feature | Approach |
| :--- | :--- |
| Persistent high score | `cartdata()` for storage that survives between sessions |
| Softened difficulty curve | Make the speed increment decay as speed rises, approaching an asymptote instead of growing without bound |
| Collectibles | Place pickups in the corridor, biased toward the tighter side of the gap — creates a risk/reward decision on every jump |
| Cave hazards | Stalactites as a third clamp-bounded value per column; the existing collision loop extends to cover them unchanged |
