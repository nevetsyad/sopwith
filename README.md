# Sopwith Browser Remake

A web-based remake of the classic 1984/1985 Sopwith biplane game. One self-contained `index.html` — no build, no assets.

## Status

**Chunks 1–4 complete, 2026-12-31.** You start parked on the home runway (x=1270). Throttle or elevator takes off. Destroy every enemy building to advance. The level counter never ends; planes get faster and buildings take more hits.

## Features

- 16-angle flight. Speed chases min + throttle + gravity every 4th tick. Full throttle holds a vertical climb.
- Parked runway (speed 0, no fuel burn). H flies home and parks. Instant refuel on the pad.
- Guns (200), bombs (5), fuel (9000). Out of fuel falls. Five crashes ends the game. Enter restarts.
- Stall locks the nose down. Bail-out (Escape) drifts down; near home it parks instead of costing a plane.
- 3 computer planes (588 / 1720 / 2456). They cruise their territory, attack when you are airborne nearby, and fly home to refuel. Same physics as the player.
- Enemy buildings shoot back from level 2 on (shorter range early, 150px from level 7). Level 1 is `gamenum` 0 and does not shoot.
- Oxen (−200) and four bird flocks (−25, and −25 per scattered bird).
- Shooting your own three buildings does not score.
- Clearing the enemy buildings adds 25 points per plane you still have, keeps the score, and starts the next level.
- Sound (S): synthesized gun, bomb, crash, and an engine drone whose pitch follows speed. No external audio files.

No balloons and no kamikaze runs — those are not in the 1984/85 game.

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

- Canvas 300×200, map 3000×200, original ground profile
- 20 targets (3 friendly, 17 enemy). Hits are `10 * (level + 1)`
- Minimum speed is `4 + level`

## Running

Open `index.html` in a browser. GitHub Pages serves this file as the site root.
