# Game Design Document

## 1. Overview

Taxi Jam is a mobile-first casual logic puzzle. The player frees vehicles from a blocked parking layout and uses them to board a waiting passenger queue. The challenge is move ordering, queue order, vehicle capacity, and limited waiting slots.

## 2. Design pillars

1. Readable at a glance: vehicle direction, exit path, capacity, passenger color, and waiting capacity must be obvious.
2. Short satisfying puzzles: a level should be understandable quickly and solvable in a few deliberate moves.
3. Fair failure: the player should understand why a move failed and be able to restart immediately.
4. Low-end device support: avoid expensive 3D rendering and keep animation lightweight.
5. Offline-first: core play and progress must work without network access.

## 3. Core rules

### 3.1 Parking
- Vehicles occupy defined cells on a rectangular grid.
- Each vehicle has a fixed orientation, length, and permitted movement axis.
- A vehicle may move toward the exit only if its swept path is clear.
- The initial MVP uses a single clearly marked exit lane. Additional exits are deferred.

### 3.2 Passenger queue — Consecutive Boarding
- Passengers form one ordered queue.
- A vehicle boards passengers only while the queue front passenger has the same color as the vehicle.
- Boarding stops immediately at the first passenger with a different color.
- Boarding also stops when vehicle capacity is reached.
- The queue order is preserved; passengers are never skipped.
- A vehicle with no passengers boarded must not consume a waiting slot. The move is rejected with clear feedback if it cannot board anyone.
- A partially filled vehicle occupies one waiting slot.
- A full vehicle exits and frees its waiting slot (if it had one).
- Waiting slots are limited. A move that would require a new slot when none is free is illegal.

### 3.3 Level completion and failure
- A level is complete when all passengers are boarded and all required vehicles have exited.
- A level is failed when no legal move remains and the level is incomplete, or when the player attempts an action that would exceed waiting capacity and chooses to continue only if the game design later adds explicit fail-on-overflow. MVP behavior: reject the move and explain the full waiting area; do not silently fail the level.
- Restart restores the exact authored initial state.

## 4. Important unresolved rule details

These must be resolved in implementation tests before authoring the full level pack:
- Whether a vehicle that boards fewer than its capacity may remain in a waiting bay and later receive more passengers. Proposed MVP rule: no; boarding happens once per dispatch. If not full, it waits and cannot board again until a later explicit mechanic is designed. This needs a product decision before final level design.
- Whether a vehicle must have a clear route to the exit before boarding starts, or can enter a boarding bay from the parking grid. Proposed: the path to the boarding position must be clear.
- Whether a vehicle can leave with zero passengers. Proposed: no.

## 5. MVP content
- 10 handcrafted levels.
- 3 colors, each represented by color plus a distinct icon/pattern for accessibility.
- 2 vehicle capacities (small and large).
- 3 waiting slots.
- Tutorial hints in the first two levels.
- Restart and level selection.

## 6. UX requirements
- Portrait orientation first.
- Large touch targets.
- No reliance on color alone: use symbols/patterns as secondary identifiers.
- Clear visual preview of vehicle direction and exit lane.
- Immediate feedback for blocked movement, incompatible queue front, and full waiting area.
- Respect safe areas and avoid accidental page scrolling while playing.

## 7. Out of scope
Online play, accounts, social features, city simulation, destination routing, upgrades, shop, ads, in-app purchases, and heavy 3D art.
