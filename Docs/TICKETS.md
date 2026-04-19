# Case Theory — Ticket Index

## Status legend
- `todo` — not started
- `doing` — currently in progress
- `done` — completed and verified
- `blocked` — waiting on a dependency or decision
- `deferred` — intentionally pushed later

## Working rules
- Work one ticket at a time.
- Update status when starting and finishing.
- Add completion notes and follow-ups under the ticket.
- Do not expand scope silently.

---

# Active implementation order

## Immediate start sequence
1. **T0001** Create Unity project skeleton
2. **T0002** Set up source control baseline
3. **T0003** Create boot scene and scene flow skeleton
4. **T0004** Add shared enums, constants, and ID conventions
5. **T0005** Create base service layer and game context
6. **T0006** Implement `CaseDefinition`
7. **T0007** Implement `CharacterDefinition` and `LocationDefinition`
8. **T0008** Implement `EvidenceDefinition`
9. **T0014** Create runtime state models
10. **T0015** Build case initialization pipeline

---

# Ticket backlog

## Phase 0 — Foundation

### T0001 — Create Unity project skeleton
**Status:** doing
**Goal:** Establish the base project structure.
**Includes:** Unity LTS project, folder structure, assembly definitions, base namespaces, initial scenes folder.
**Accept when:** Project opens cleanly, code compiles, folder layout matches the architecture plan.
**Notes:** Repo-side scaffold added. Awaiting first local Unity 6.3 LTS open/compile validation before marking done. See `Docs/T0001_NOTES.md`.

### T0002 — Set up source control baseline
**Status:** todo
**Goal:** Make the repo clean and safe to build on.
**Includes:** `.gitignore`, repo hygiene, initial README, branching / commit notes.
**Accept when:** No generated junk is committed and repo opens cleanly after clone.

### T0003 — Create boot scene and scene flow skeleton
**Status:** todo
**Goal:** Establish the minimal scene structure.
**Includes:** Boot scene, Main Desk scene, Investigation scene, Outcome scene, simple scene transition helper.
**Accept when:** Scenes can be loaded in sequence without manual editor work.

### T0004 — Add shared enums, constants, and ID conventions
**Status:** todo
**Goal:** Lock shared code-facing types early.
**Includes:** Evidence category, contradiction category, outcome type, character role, ID guidance/helper.
**Accept when:** Shared types compile and are referenced from one common source.

### T0005 — Create base service layer and game context
**Status:** todo
**Goal:** Establish central service bootstrapping.
**Includes:** Service registration pattern, case loader stub, save service stub, event bus/signal stub.
**Accept when:** Services initialize once without hard scene references.

## Phase 1 — Data Backbone

### T0006 — Implement `CaseDefinition` ScriptableObject
**Status:** todo
**Goal:** Create the root case asset.
**Includes:** Case metadata, victim/suspect refs, starting evidence list, timeline window, day/action settings.
**Accept when:** A case asset can be created and inspected cleanly.

### T0007 — Implement `CharacterDefinition` and `LocationDefinition`
**Status:** todo
**Goal:** Support people and places as data.
**Includes:** IDs, display fields, portraits, role tags, location fields, travel-link-ready structure.
**Accept when:** VS-01 people and locations can be authored.

### T0008 — Implement `EvidenceDefinition`
**Status:** todo
**Goal:** Make evidence data-driven.
**Includes:** Summary text, full content body, category/type, media refs, tags, related character/location IDs.
**Accept when:** Text and image evidence can be authored without code changes.

### T0009 — Implement `StatementDefinition`
**Status:** todo
**Goal:** Separate interviews/statements from general evidence.
**Includes:** Speaker ref, statement entries, phase/stage field, claim tags, contradiction hooks.
**Accept when:** Initial and follow-up statements can exist for one character.

### T0010 — Implement `TimelineEventDefinition`
**Status:** todo
**Goal:** Author timeline events as standalone content.
**Includes:** Event title, time type, confidence type, linked evidence/character/location, theory tags.
**Accept when:** VS-01 major events can be authored in data.

### T0011 — Implement `ContradictionDefinition`
**Status:** todo
**Goal:** Author contradictions directly in content.
**Includes:** Claim source, conflict source, optional support, category, strength, unlock fields.
**Accept when:** Maya and Noah contradictions are representable without hardcoded rules.

### T0012 — Implement `ActionDefinition`
**Status:** todo
**Goal:** Represent time-cost actions as content.
**Includes:** Day availability, prerequisites, time cost, unlock results, repeatability rules.
**Accept when:** VS-01 day actions are authorable entirely in data.

### T0013 — Implement `TheoryDefinition` and `OutcomeDefinition`
**Status:** todo
**Goal:** Make theory submission and endings case-driven.
**Includes:** Suspect options, motive options, sequence options, support count rules, outcome payloads.
**Accept when:** VS-01 theory menu and outcomes are authored from assets.

## Phase 2 — Runtime State

### T0014 — Create runtime state models
**Status:** todo
**Goal:** Separate live player state from authored assets.
**Includes:** Case, evidence, timeline, contradiction, and theory runtime state models.
**Accept when:** Runtime state can be created without mutating authored assets.

### T0015 — Build case initialization pipeline
**Status:** todo
**Goal:** Load a case and produce its starting runtime state.
**Includes:** Case loader implementation, initial day setup, starting evidence discovery, suspect hydration.
**Accept when:** VS-01 loads into a valid initial runtime state.

### T0016 — Create generic condition framework
**Status:** todo
**Goal:** Support unlock logic without spaghetti.
**Includes:** Evidence-discovered, action-completed, contradiction-found, and day-reached conditions.
**Accept when:** Multiple unlocks are driven by shared conditions.

### T0017 — Create unlock/effect framework
**Status:** todo
**Goal:** Resolve what content/actions become available.
**Includes:** Unlock evidence, statements, actions, timeline events.
**Accept when:** Action completion can reveal new content without case-specific code.

## Phase 3 — Desk / Intake / Navigation

### T0018 — Build Main Desk screen
**Status:** todo
### T0019 — Build case intake screen
**Status:** todo
### T0020 — Build shared top-level investigation navigation
**Status:** todo

## Phase 4 — Evidence Viewer

### T0021 — Build evidence list panel
**Status:** todo
### T0022 — Build evidence detail viewer
**Status:** todo
### T0023 — Add evidence tagging and suspicion markers
**Status:** todo
### T0024 — Add pin to board and add to timeline actions
**Status:** todo

## Phase 5 — Caseboard

### T0025 — Build caseboard canvas and node rendering
**Status:** todo
### T0026 — Add node dragging, grouping, and simple status states
**Status:** todo
### T0027 — Add link creation between nodes
**Status:** todo
### T0028 — Add board filters and detail drill-in
**Status:** todo

## Phase 6 — Timeline

### T0029 — Build timeline screen and lane structure
**Status:** todo
### T0030 — Add timeline event placement and state display
**Status:** todo
### T0031 — Add location/travel-time comparison support
**Status:** todo
### T0032 — Add disputed event marking and source jump-back
**Status:** todo

## Phase 7 — Contradictions

### T0033 — Build contradiction assembly UI
**Status:** todo
### T0034 — Implement contradiction validation logic
**Status:** todo
### T0035 — Add contradiction cards and gameplay effects
**Status:** todo

## Phase 8 — Action Economy / Day Flow

### T0036 — Build action selection screen
**Status:** todo
### T0037 — Implement action completion and result delivery
**Status:** todo
### T0038 — Implement day advancement and supervisor pressure beats
**Status:** todo

## Phase 9 — Theory / Arrest Submission

### T0039 — Build theory submission screen
**Status:** todo
### T0040 — Add arrest / hold / unresolved decision flow
**Status:** todo
### T0041 — Add pre-submission review and warning state
**Status:** todo

## Phase 10 — Outcome Resolver

### T0042 — Implement outcome evaluation logic
**Status:** todo
### T0043 — Build outcome reveal screen
**Status:** todo
### T0044 — Connect replay hooks and case completion state
**Status:** todo

## Phase 11 — VS-01 Content Authoring

### T0045 — Author VS-01 core characters and locations
**Status:** todo
### T0046 — Author VS-01 initial evidence packet
**Status:** todo
### T0047 — Author VS-01 follow-up evidence and records
**Status:** todo
### T0048 — Author VS-01 timeline events and contradictions
**Status:** todo
### T0049 — Author VS-01 actions and day schedule
**Status:** todo
### T0050 — Author VS-01 theory options and outcomes
**Status:** todo

## Phase 12 — Validation / Save / Polish

### T0051 — Implement save/load for active case state
**Status:** todo
### T0052 — Build case validation tools
**Status:** todo
### T0053 — UX polish pass for evidence, board, timeline, and theory flow
**Status:** todo
### T0054 — Create review-ready vertical slice build
**Status:** todo

---

## Immediate next ticket
**T0001 — Create Unity project skeleton**

When starting work, set this to `doing` and record:
- date started
- branch name if used
- short plan
- completion notes when done
