# Decision Log

## D-001 — Project direction
- Status: Accepted
- Decision: Build a parking escape + passenger boarding puzzle for Android-first distribution, with browser-first development and testing.
- Rationale: Fast iteration while preserving an Android release path.

## D-002 — Technology
- Status: Accepted provisionally
- Decision: TypeScript + Phaser 3 for gameplay, Capacitor for Android packaging.
- Constraint: Keep game rules independent of Phaser and Capacitor so the rendering/platform layer can be replaced.

## D-003 — Visual direction
- Status: Accepted provisionally
- Decision: Lightweight cartoon 2.5D/isometric appearance.
- Rationale: Better perceived depth without the cost and performance risk of full 3D.

## D-004 — Boarding order
- Status: Accepted
- Decision: Consecutive Boarding. A vehicle boards only matching-color passengers at the very front of the queue. Stop at the first different color or when capacity is reached. Never skip passengers.
- Rationale: Makes queue order and move planning central to the puzzle.

## D-005 — MVP scope
- Status: Accepted
- Decision: 10 levels, 3 colors, 2 vehicle capacities, 3 waiting slots, restart, local progress, offline play.
- Rationale: Validate the core loop before adding progression or monetization.

## D-006 — Waiting vehicle re-boarding
- Status: Open — blocking level authoring
- Proposed rule: A partially filled vehicle occupies a waiting slot and cannot board again in the MVP.
- Why open: The earlier concept did not specify whether a waiting vehicle can return to the queue. This changes level solvability and puzzle strategy.
- Required: Confirm before finalizing level data and win conditions.

## D-007 — Vehicle movement geometry
- Status: Open — implementation detail
- Proposed rule: Grid-based vehicles with fixed orientation and one permitted movement axis; a clear path to the boarding/exit lane is required.
