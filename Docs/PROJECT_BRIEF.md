# Case Theory — Project Brief

## One-line pitch
A grounded noir homicide detective deduction game where every case has a real truth, but incomplete evidence, pressure, lies, and player judgment can lead to strong solves, weak closes, wrongful arrests, or unresolved outcomes.

## Current build target
**Vertical Slice:** VS-01 — *The 9:14 Car*

## Player fantasy
The player is a lead homicide detective investigating an active murder case, reviewing evidence, breaking alibis, exposing contradictions, and deciding when they have truly earned the arrest.

## Core pillars
1. **Deduction over action**
2. **Truth exists, certainty does not**
3. **Uneven cases, uneven proof**
4. **Consequences matter**
5. **Replay through outcomes**

## Locked loop
1. case intake
2. evidence review
3. caseboard work
4. timeline reconstruction
5. limited follow-up actions
6. theory build
7. arrest / hold / unresolved decision
8. nuanced outcome

## Time-pressure rule
- Thinking is free.
- Active investigation costs time.
- Most cases use limited days with limited major actions.
- Command pressure should shape action choices, not reading speed.

## Signature systems
- evidence viewer
- caseboard
- timeline
- contradiction system
- theory / arrest submission
- outcome resolver

## VS-01 snapshot
### Case title
**The 9:14 Car**

### Victim
Evan Mercer, 34, owner of a small auto-detail and tint shop.

### Real offender
Noah Kessler, Evan’s employee.

### Red herring
Maya Raines, Evan’s ex-girlfriend, lies about visiting but leaves before the murder window.

### Main “aha”
Noah’s home-all-night story collapses once the player connects the 9:14 PM vehicle hit to the timeline and travel logic.

## What we are building now
- Unity project skeleton
- data-driven case content types
- runtime state models
- case loading
- evidence review flow
- board + timeline foundations
- contradiction loop
- day/action economy
- theory / outcome systems

## What we are not building now
- second full case
- open-world exploration
- driving
- combat
- procedural mysteries
- voice-acting dependency
- full murder book implementation

## Agent guidance
When in doubt, choose the option that:
- keeps the vertical slice smaller
- preserves data-driven design
- makes the case easier to test
- avoids hardcoded one-off behavior
