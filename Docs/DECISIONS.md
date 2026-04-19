# Case Theory — Decisions Log

This file records locked design and technical decisions so implementation does not drift.

---

## D-0001 — Vertical slice first
**Status:** locked
**Decision:** Build only the vertical slice first: VS-01 — *The 9:14 Car*.
**Why:** Proves the concept without scope explosion.

## D-0002 — Deduction over action
**Status:** locked
**Decision:** The game is reasoning-driven, not combat-, chase-, or exploration-driven.
**Why:** Matches the project fantasy and keeps the scope shippable.

## D-0003 — Thinking is free, active investigation costs time
**Status:** locked
**Decision:** Reading and reviewing evidence is free; new investigative moves consume limited day actions.
**Why:** Creates believable case pressure without punishing careful reading.

## D-0004 — Day/action pressure instead of real-time timer
**Status:** locked
**Decision:** Use limited investigation days and major actions per day, with command pressure beats.
**Why:** Supports urgency and prioritization without turning the game into a speed-reading exercise.

## D-0005 — Caseboard is core gameplay, not decoration
**Status:** locked
**Decision:** The board must be a reasoning workspace with meaningful node states and links.
**Why:** It is one of the game’s signature systems.

## D-0006 — Timeline is a proof tool
**Status:** locked
**Decision:** The timeline must support alibi testing, movement feasibility, and disputed events.
**Why:** Time is one of the strongest investigative levers in the game.

## D-0007 — Contradictions are authored, not improvised
**Status:** locked
**Decision:** Valid contradictions should come from authored content definitions, not fuzzy runtime guesswork.
**Why:** Keeps the logic debuggable, fair, and case-driven.

## D-0008 — Truth and proof are separate
**Status:** locked
**Decision:** Outcome evaluation must distinguish between getting the right offender and actually supporting the case well.
**Why:** This is central to the game’s identity and replay value.

## D-0009 — Data-driven content architecture
**Status:** locked
**Decision:** Cases should be content, not code. Use ScriptableObjects for authored assets and runtime state models for saves/progress.
**Why:** Makes future cases scalable and avoids hardcoded case logic.

## D-0010 — Stable readable IDs
**Status:** locked
**Decision:** All major authored content should use stable readable IDs.
**Why:** Needed for save integrity, debugging, unlock logic, and content safety.

## D-0011 — Use Codex app as primary build command center
**Status:** locked
**Decision:** Use the Codex Windows app as the main orchestration tool, with VS Code open alongside it for inspection and direct edits.
**Why:** Best fit for parallel ticket execution, review, and repo-guided agent workflow.

## D-0012 — Root AGENTS.md is required
**Status:** locked
**Decision:** The repo should include a root `AGENTS.md` plus small helper docs for agent grounding.
**Why:** Keeps coding agents aligned with scope, architecture, and ticket order.

## D-0013 — Full murder book is deferred
**Status:** locked
**Decision:** The murder book / case management history is planned later and should integrate with runtime events, but should not delay the vertical slice.
**Why:** Valuable for long-term play and cold-case framing, but not required to prove the core loop.

## D-0014 — Out of scope protections
**Status:** locked
**Decision:** Do not add a second case, open-world systems, driving, combat, procedural mysteries, or voice-acting dependency during the vertical slice.
**Why:** Protects the first playable from collapsing under ambition.

---

## Open decision template
Use this format for future entries:

### D-XXXX — Title
**Status:** proposed | locked | superseded
**Decision:**
**Why:**
**Impact:**
**Supersedes:** optional
