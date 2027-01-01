# Sopwith Browser Remake

A web-based remake of the classic 1984/1985 Sopwith biplane game. One self-contained `index.html` — no build, no assets.

## Status

**Chunks 1–4 complete, phase-3 fidelity, phase-4 CGA look, phase-5 difficulty tune (2027-01-01), slower world tick (150ms) with a 30ms stick.** A title card waits for a key. You then start parked on the home runway (x=1270). Throttle or elevator takes off. Destroy every enemy building and every observation balloon to advance. The level counter never ends; planes get faster and buildings take one more bullet hit each level.

## Features

- 16-angle flight. Speed chases min + throttle + gravity every 4th world move. Full throttle holds a vertical climb. The world (enemies, shots, fuel) steps every 150ms. The stick is read every 30ms and the nose turns a fifth of a facing each time, so five slices still equal one facing per world move. Pixels per move are unchanged. The picture redraws every display frame.
- Parked runway (speed 0, no fuel burn). H flies home and parks. Fuel, rounds, and bombs crawl back (`max/100` per tick, bombs +1 every 20th tick). A new plane still starts full.
- Guns (200), bombs (5), fuel (9000). A bullet's speed is the plane's speed plus `10 + level` (original `initshot`). Out of fuel falls. Five crashes ends the game. Enter restarts.
- A stall starts at angle 14 and rocks 14 ↔ 10, flipping orientation every 6 ticks, until speed is back to minimum. Bail-out (Escape) drifts down; near home it parks instead of costing a plane.
- 3 computer planes (588 / 1720 / 2456). They start parked on their own pads, launch when you are airborne inside their territory and within 150px, cruise otherwise, and fly home to refuel. Their guns fire along the nose, and only when that shot would actually meet you (`swauto.c` `shoot`), not as a homing burst. Same physics as the player. No kamikaze mode — 1984 autopilot is cruise / attack / home, and "kamikaze into the ground" was a bug note, not a behavior.
- Enemy buildings shoot back from level 2 on (shorter range early). A shot is also dropped when the lead point is more than 100px aside or about 66px above, matching `isrange`. Level 1 is `gamenum` 0 and does not shoot.
- Oxen (−200) and four bird flocks (−25, and −25 per scattered bird).
- Shooting your own three buildings does not score.
- Three observation balloons (750 / 1900 / 2300). They drift in place, are worth 100, die in one hit, and shoot only from level 2 on and only downward. They are not in the 1984 object table; motion and scoring follow the SDL balloon code. The level does not advance while one is up.
- Clearing the enemy buildings and balloons adds 25 points per plane you still have, keeps the score, and starts the next level.
- Sound (S): square-wave PC-speaker style gun, bomb, crash, and an engine drone whose pitch follows speed. No samples.
- CGA 1 colors only (black, cyan, magenta, white). Sopwith 1 solid white ground, black sky. Your plane is a cyan fuselage with magenta wings; the computer's is the swap. A 19px gauge bar on the bitmap shows lives, fuel, bombs, rounds, level, and score. Chunky title, level-clear, and game-over text.
- Touching the ground without H crashes, including on your own runway. That matches `tstcrash` / `crashpln`. Only autopilot (or a bail-out near home) parks.

## Controls

- **Comma (`,`)**: Elevator up (nose up)
- **Slash (`/`)**: Elevator down (nose down)
- **X / Z**: Throttle up / down (accel 0–4)
- **Space**: Machine gun (hold, 1 shot per tick)
- **B**: Drop bomb (one per press)
- **Period (`.`)**: Flip (inverts elevator). Not on the runway.
- **H**: Autopilot home, then park
- **P**: Pause
- **S**: Sound on / off
- **Escape**: Bail out
- **Enter**: Restart after game over

## Technical

- Canvas 320×200 (original `SCR_WDTH` / `SCR_HGHT`), map 3000×200, original ground profile. The 19px status bar is drawn on the bitmap (`SBAR_HGHT`). Hidden HTML nodes still mirror the gauges for tests. Collisions stay in world pixels, on the 150ms tick. Fuel per pixel is still 1 at level flight (`burn == speed`), and the gun still fires once per tick, so a longer second does not add range or extra shots along a pass.
- 20 targets (3 friendly, 17 enemy) plus 3 balloons. A building dies on bullet hit number `level + 1` (`gamenum + 2`: 2 hits on level 1, then 3, 4, …). A bomb still destroys it in one hit. Balloons die in one hit.
- Minimum speed is `4 + level`

## Running

Open `index.html` in a browser. GitHub Pages serves this file as the site root.
