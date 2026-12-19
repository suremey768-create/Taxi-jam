# Taxi Jam

A mobile-first, offline casual puzzle game combining parking-lot escape puzzles with consecutive passenger boarding.

## Product direction

- Primary target: Android phones.
- Development workflow: browser-first for fast iteration, packaged for Android with Capacitor.
- Game framework: Phaser 3 + TypeScript.
- Visual direction: lightweight 2.5D cartoon/isometric presentation.
- Initial mode: single-player and offline.

## Core loop

1. The player selects a vehicle whose exit path is clear.
2. The vehicle moves to the boarding position.
3. It boards only the consecutive passengers at the front of the queue whose color matches the vehicle.
4. Boarding stops at the first passenger with a different color or when capacity is reached.
5. A full vehicle leaves the level. A partially filled vehicle occupies a waiting slot.
6. The player solves the level by choosing a safe sequence of vehicle moves.

## MVP scope

- 10 authored levels.
- 3 passenger/vehicle colors.
- 2 vehicle capacities.
- 3 waiting slots.
- Restart level and local progress persistence.
- Touch-first input and responsive browser preview.
- Automated tests for rules and level solvability.

## Explicit non-goals for MVP

No online multiplayer, city-driving simulation, destination routing, shop, monetization, live events, or heavy 3D assets.

## Development principles

- Keep game rules independent from rendering and platform APIs.
- Treat levels as validated data, not hard-coded scene logic.
- Test game rules before investing in visual polish.
- Keep the game playable offline.
- Do not claim a level is solvable until a solver or exhaustive validation confirms it.

## Project status

M0 — product definition and technical foundation. See [docs/GDD.md](docs/GDD.md), [docs/DECISIONS.md](docs/DECISIONS.md), [docs/ROADMAP.md](docs/ROADMAP.md), and [docs/TEST-PLAN.md](docs/TEST-PLAN.md).
