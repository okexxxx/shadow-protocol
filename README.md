[![Best Stealth Game badge](https://make.fun/badge/best-stealth-game-20261216-1200.svg)](https://make.fun/bounty/best-stealth-game-20261216-1200)
[![Rank badge](https://make.fun/badge/best-stealth-game-20261216-1200/okexxxx/shadow-protocol/rank.svg)](https://make.fun/bounty/best-stealth-game-20261216-1200)
[![Reward badge](https://make.fun/badge/best-stealth-game-20261216-1200/okexxxx/shadow-protocol/reward.svg)](https://make.fun/bounty/best-stealth-game-20261216-1200)

[make.fun bounty](https://make.fun/bounty/best-stealth-game-20261216-1200)

# SHADOW PROTOCOL — Stealth Game

Browser stealth game built for the make.fun bounty
`best-stealth-game-20261216-1200` (closes 19 Dec 2026, 19:00 WIB).

## Play
Open `game/index.html` in any browser. No build step, no dependencies — one file.

## How to play
- **Move:** WASD / Arrow keys / touch joystick (mobile)
- **Sneak:** hold SHIFT (or SNEAK button) — slower, but guards spot you
  from a shorter range and the detection meter fills slower
- **Goal:** collect all intel ◆ in the sector, then reach the green EXIT
- **Guards** patrol set routes and pause to look around. Their yellow
  vision cones are clipped by walls — break line of sight to stay hidden.
  The red alert bar fills while you are seen; full bar (or touching a
  guard) means caught.
- **R** restart level · **M** mute

## Features
- 3 hand-designed levels, escalating guard count/speed (3 → 4 → 5 guards)
- Guard AI: waypoint patrols, look-around pauses, raycast vision cones
  occluded by walls, distance/sneak-scaled detection meter
- Locked extraction until all intel is collected
- Score system (intel + time bonus), HUD, alert bar, particles
- WebAudio sound effects (pickup, alarm, win/lose, footsteps), no assets
- Mobile friendly: virtual joystick + sneak button, responsive canvas

## License
MIT
