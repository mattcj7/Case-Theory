# AGENTS.md

## Project identity
Case Theory is a single-player homicide detective deduction game for PC / Steam. The immediate goal is to build the **vertical slice only**: **VS-01 — The 9:14 Car**.

This repository should support a grounded noir investigation game focused on:
- evidence review
- caseboard reasoning
- timeline reconstruction
- contradiction discovery
- limited day/action case pressure
- theory / arrest submission
- nuanced case outcomes

## Current phase
We are in **vertical slice implementation**.

Build only what is needed to make VS-01 playable from start to finish.

## Source-of-truth documents
Read these before making meaningful changes:
1. `Docs/PROJECT_BRIEF.md` — short agent-friendly summary
2. `Docs/TICKETS.md` — active backlog and ticket order
3. `Docs/DECISIONS.md` — locked design and technical decisions
4. `Docs/Case_Theory_Master_GDD.docx` — full design reference
5. `Docs/Case_Theory_Design_Update_Companion.docx` — approved changes / deferred ideas

If there is a conflict, follow this order:
- newest explicit user instruction in chat
- `Docs/DECISIONS.md`
- `Docs/TICKETS.md`
- `Docs/PROJECT_BRIEF.md`
- Master GDD

## Scope rules
### In scope for the vertical slice
- one authored case: VS-01 — The 9:14 Car
- desk / intake / investigation / outcome flow
- data-driven case loading
- evidence viewer
- caseboard
- timeline
- contradiction system
- day/action economy
- theory / arrest submission
- nuanced outcome evaluation
- save/load for active case state
- validation tooling needed to keep content safe

### Explicitly out of scope unless the user later approves it
- second full case
- open-world exploration
- driving
- combat or chase systems
- procedural case generation
- voice acting dependency
- full prosecutor simulation layer
- full murder book implementation
- deep cold-case framework
- advanced custom editor tools unless justified by current ticket

## Core design rules
- **Deduction over action.** Do not add action-game mechanics.
- **Truth exists, certainty does not.** The systems must preserve ambiguity until case resolution.
- **Thinking is free.** Reading and reviewing evidence should not consume day actions.
- **Active investigation costs time.** New investigative moves should consume limited actions.
- **Truth and proof are separate.** The right suspect with weak support should resolve differently from a strong case.
- **Cases are content, not code.** Prefer data-driven implementations over case-specific hardcoding.

## Implementation priorities
Build in this general order unless a ticket says otherwise:
1. project skeleton and shared foundations
2. content asset types and runtime state
3. case loading backbone
4. evidence review
5. caseboard
6. timeline
7. contradictions
8. day/action economy
9. theory / arrest submission
10. outcome resolution
11. VS-01 content pass
12. save/load and validation
13. polish only after the loop works

## Unity / architecture rules
- Use the current Unity LTS selected for the project.
- Prefer small, composable services over giant manager classes.
- Keep authored content separate from runtime state.
- Never mutate ScriptableObject-authored source content at runtime.
- Use stable readable IDs for all major authored assets.
- Prefer event-driven communication or clean service calls over tight scene-object coupling.
- UI should bind through presenters / view-models where practical, not directly to raw assets.
- Avoid one-off case logic inside UI scripts.

## Coding standards
- Favor clarity over cleverness.
- Keep classes focused and named plainly.
- Use explicit null / missing-data handling.
- Add comments where intent is non-obvious, not for trivial lines.
- Do not introduce large third-party dependencies without clear need.
- Leave the codebase compiling at the end of each ticket.

## Ticket workflow
- Work **one ticket at a time**.
- Before starting, read the relevant ticket entry in `Docs/TICKETS.md`.
- If a ticket implies a design choice that is not locked, add a short note to `Docs/TICKETS.md` or `Docs/DECISIONS.md` and stop for user direction.
- If you complete a ticket, update its status and add a short completion note.
- If you discover follow-up work, add it under the ticket’s follow-up section instead of doing unapproved scope expansion.

## Testing / verification expectations
For every completed ticket:
- project compiles
- the changed feature works in-editor
- obvious edge cases are handled
- any manual test steps are documented in the ticket notes

When relevant, verify:
- data loads from authored assets
- runtime state is preserved correctly
- unlock conditions behave as expected
- no existing case flow was broken

## Output expectations for agent work
When finishing a ticket:
1. summarize what changed
2. list files added/modified
3. note how it was tested
4. note any follow-ups
5. update `Docs/TICKETS.md`

## When to pause and ask for direction
Pause instead of guessing if:
- the work would add a new feature area outside the vertical slice scope
- the ticket conflicts with a locked design rule
- a content or architecture choice would significantly affect future cases
- the correct behavior is ambiguous and not covered by current docs

## Repository hygiene
- keep docs and implementation aligned
- do not leave throwaway debug content in main scenes
- do not rename stable IDs casually
- do not silently cut ticket requirements

## Long-range note
The murder book / case management history is a later planned system and should be designed to integrate cleanly with runtime events, but should not delay the vertical slice.
