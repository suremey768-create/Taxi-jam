# Technical Architecture

## Goals
- Deterministic game rules that can be tested without a browser or Phaser.
- Phaser is responsible for rendering, animation, and translating player input into game commands.
- Capacitor is a packaging/runtime adapter, not part of the rules layer.
- Local persistence is versioned and validated.
- No network dependency in the MVP.

## Dependency direction

```text
UI / Phaser scenes
       |
       v
Application actions (select vehicle, dispatch, restart)
       |
       v
Pure domain rules (parking, queue, boarding, waiting slots, win state)
       |
       v
Typed level data and immutable state
```

The domain layer must not import Phaser, DOM APIs, Capacitor, or browser storage.

## Proposed source layout

- `src/domain/`: types, state transitions, invariants, rule errors.
- `src/application/`: commands/use cases and level session orchestration.
- `src/content/levels/`: authored, versioned level definitions.
- `src/platform/`: persistence adapter and platform-specific integrations.
- `src/game/`: Phaser configuration, scenes, rendering, animation, input.
- `src/ui/`: menus, pause, level-complete and error feedback.
- `tests/domain/`: pure deterministic tests.
- `tests/levels/`: level schema, invariants, and solvability validation.

## State transition contract

A player action is submitted as a command. The domain layer returns either:
- a rejected result with a stable reason code and no state mutation; or
- an accepted result containing the next state and domain events for the presentation layer.

Rendering must never decide whether a move is legal. Animation completion must never determine whether a move succeeded.

## Level data

Level definitions are data, not scene code. Validate dimensions, vehicle bounds, overlap, passenger colors, capacities, waiting-slot count, and solvability before shipping a level.

## Persistence

Persist only stable game progress in the MVP: schema version, unlocked level, completed levels, and optional settings. The active puzzle state can restart from the level definition unless later user research demonstrates a need for mid-level resume.

## Performance
- Prefer Canvas/WebGL rendering through Phaser with simple geometry and atlases.
- Avoid full 3D assets and expensive post-processing.
- Use object pooling only if profiling shows allocation/GC problems.
- Establish performance baselines on a low-end Android device before adding visual effects.

## Android packaging
Capacitor wraps the web build. Keep orientation, safe areas, Android back behavior, pause/resume, and offline asset loading behind platform integration tests. Browser preview remains the fastest iteration loop.
