# Case Theory

Case Theory is a narrative homicide detective deduction game for PC / Steam.

## Current goal
Build the first playable vertical slice: **VS-01 — The 9:14 Car**.

## Vertical slice focus
- one active homicide case
- evidence review
- caseboard reasoning
- timeline reconstruction
- contradiction discovery
- limited day/action pressure
- theory / arrest submission
- nuanced outcomes

## Key docs
- `AGENTS.md` — repo instructions for Codex / coding agents
- `Docs/PROJECT_BRIEF.md` — short project summary
- `Docs/TICKETS.md` — ticket backlog and status
- `Docs/DECISIONS.md` — locked decisions and scope protections
- `Docs/Case_Theory_Master_GDD.docx` — full design reference
- `Docs/Case_Theory_Design_Update_Companion.docx` — ongoing approved updates

## Immediate implementation order
See `Docs/TICKETS.md` and begin with:
- T0001 Create Unity project skeleton
- T0002 Set up source control baseline
- T0003 Create boot scene and scene flow skeleton
- T0004 Add shared enums, constants, and ID conventions
- T0005 Create base service layer and game context

## Scope warning
Do not expand beyond the vertical slice until VS-01 is playable and reviewed.


## Unity target for T0001
- Target editor line: **Unity 6.3 LTS**
- Current repo scaffold includes the minimum `Assets`, `Packages`, `ProjectSettings`, and asmdef layout needed to begin vertical-slice implementation.
- First local Unity open should be treated as the validation pass for T0001.
