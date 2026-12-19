# Test Plan

## Rule-level tests
- Vehicle cannot move through an occupied cell.
- Vehicle cannot move against its allowed axis.
- Vehicle can move when the full swept path is clear.
- Boarding consumes only matching passengers from the queue front.
- Boarding stops at the first mismatched passenger.
- Boarding stops at vehicle capacity.
- Queue order is preserved after boarding.
- A partially filled vehicle consumes exactly one waiting slot.
- A full vehicle exits and releases its waiting slot.
- A new waiting vehicle cannot enter when all waiting slots are occupied.
- An incompatible queue front causes no passenger to be skipped.
- Restart restores the initial level state exactly.
- Completion is detected only when all required passengers and vehicles are resolved.

## Level validation
Every authored level must:
- Have a valid initial state with no overlapping vehicles.
- Have valid vehicle coordinates, orientation, length, color, and capacity.
- Have a passenger count compatible with the intended level rules.
- Be solvable under the exact production rules.
- Have at least one solution and no unintended dead-end caused by malformed data.

## UI and device checks
- Portrait phone layout at narrow and tall aspect ratios.
- Touch targets are large enough for one-handed play.
- Drag/tap interactions do not scroll the page.
- UI respects Android safe areas.
- Pause/resume does not corrupt state.
- Progress survives app restart.
- Core gameplay works with network disabled.
- Performance is measured on a low-end Android device; target smooth 60 FPS where hardware permits.

## Release gate
No release candidate until rule tests, level validation, persistence tests, and real-device smoke tests pass.
