# FACTORY.md

## Seats
| Seat | Role | Harness | Model |
|---|---|---|---|
| Express Lead | Reads the spec, plans, assigns work, decides when done | Claude Code | to be confirmed |
| Express Author | Writes code and run instructions | Claude Code | to be confirmed |
| Express Reviewer | Independently verifies work against a checklist | Claude Code | to be confirmed |

Mandates are in `mandates/` and describe how a seat works, not what any particular task needs.

## Design choices
- **Spec to checklist.** The Lead turns the spec into a numbered checklist so review has a fixed target beyond the shipped tests.
- **Adversarial review.** The Reviewer rejects a first draft unless it has concrete evidence, so review changes outcomes.
- **Separation of duties.** The Reviewer never edits code, so every catch is visible in the room.
- **Self-check before handoff.** The Author runs its own code first, which saves round trips.

## How bad work is caught and recovered
Reviewer finds a failing item, reports evidence to Lead and Author by @handle, Author fixes, Reviewer re-checks. No example is recorded because the run did not take place.

## Cost and time
No model spend: the run did not happen. Seats were set up in BAND Desktop (the room "New Session" has the three seats).

## What went wrong (honest account)
- Claude Code failed to install on Windows (EBUSY error), so BAND's plugin could not be installed.
- No paid Claude plan or API key was available.
- Result: no stage was built and no hand-written code is submitted in its place.

## Reuse
The mandates are task-agnostic and can be pointed at any specification-driven build.
