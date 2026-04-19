# T0001 — Unity Project Skeleton Notes

## Scope completed in this scaffold
- Added the first Unity-facing repository structure under `Assets/`, `Packages/`, and `ProjectSettings/`.
- Added initial assembly definitions for runtime, editor, edit-mode tests, and play-mode tests.
- Added a minimal runtime marker component and one smoke test to prove the base namespace / assembly path.
- Added content, scene, prefab, UI, and investigation-system folders aligned to the vertical-slice architecture.

## Intentional non-decisions preserved
These choices are **not locked** by T0001 and should stay flexible until the relevant tickets:
- render pipeline choice
- runtime UI system choice where it affects the broader investigation stack
- package additions beyond the minimum needed to open the project and run basic tests

## Folder map
- `Assets/CaseTheory/Content` — authored case data assets
- `Assets/CaseTheory/Scenes` — scene assets (T0003)
- `Assets/CaseTheory/Scripts/Runtime` — gameplay/runtime assemblies
- `Assets/CaseTheory/Scripts/Editor` — editor-only tooling
- `Assets/CaseTheory/Tests` — edit/play mode test assemblies
- `Assets/CaseTheory/UI` — shared UI assets
- `Assets/CaseTheory/Prefabs` — reusable prefabs

## Local validation still required
This repo-side scaffold was prepared outside the Unity Editor. Before marking T0001 fully complete, do the following locally:
1. Open the repo in Unity Hub using **Unity 6.3 LTS**.
2. Let Unity import and generate `.meta`, solution, and local cache files.
3. Confirm there are no package-resolution errors.
4. Confirm scripts compile.
5. Run the edit-mode smoke test.

## Proposed status handling
Keep T0001 as `doing` until the first successful local Unity open / compile pass is confirmed.
