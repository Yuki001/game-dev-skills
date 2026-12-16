---
name: gat-start
description: Inspect GAT Lite project state across overview, systems, narrative, and milestones, flag drift, recommend the next step, or route playtest and engineering feedback. Use when starting, resuming, checking status, or applying feedback in a GAT project.
---

# GAT Start

Read [workflow.md](../../references/gat-lite/workflow.md) first and follow its runtime, language, and SSOT rules.

This skill is the entry point, status panel, and feedback router. It reads only under `gat/` and tracks **design doc status only** (never downstream coding progress). Do not modify files unless the user explicitly asks you to fix drift.

## 1. Inspect `gat/`

Read `gat/roadmap.md`, `gat/systems-map.md` (if present), `gat/overview.md` (if present and no `systems-map.md`), and list filenames under `gat/narrative/`, `gat/systems/`, and `gat/milestones/`.

- For each existing milestone doc in `gat/milestones/`, read its `Systems in This Milestone` table (`pending` / `designing` / `designed` counts) and count `M{N}-S*` steps.
- Use `rg`/`grep` across `gat/systems/` and `gat/milestones/` (do **not** open every system file in a 40-system repo) to count unresolved `[Open]` tags (matching the project's decision-tag trio).

## 2. Check for Drift

Compare `gat/roadmap.md`, `gat/milestones/`, the system map, and files on disk without silently overwriting:

- `m{N}-<name>.md` exists on disk, but `roadmap.md` still says `planned` or leaves `Doc` blank.
- `roadmap.md` says `designing` or `designed`, yet `m{N}-<name>.md` is missing on disk or `Doc` is `—`.
- `roadmap.md` says `designed`, yet `m{N}-<name>.md` still has `pending`/`designing` rows or blocking `[Open]` / `[Open · M{N}]` items; conversely, every system row is `designed` with no blockers while `roadmap.md` still says `designing`.
- `roadmap.md`'s `Systems` list disagrees with `m{N}-<name>.md`'s `Systems in This Milestone` table, or orphan files exist in `gat/systems/` / `gat/milestones/` not listed in the map or roadmap (exempt retired systems kept in historical `roadmap.md` rows or `Action: Remove` rows from "missing from system map" checks).
- Broken `Doc` links (`—` is valid for `pending` and `Action: Remove` rows, and `— (retired in M{N})` is valid for historical retired-system rows), or duplicate split paths (e.g., both `combat.md` and `combat/spec.md`, inline `Systems` table + `systems-map.md`, or `narrative.md` + `narrative/*.md`).

## 3. Show Status Panel

Print a short, factual summary in the user's conversation language:

```text
GAT Status
- Overview:  gat/overview.md [present | missing] (+ systems-map.md / art.md if present)
- Roadmap:   gat/roadmap.md  [present | missing]
- Narrative: gat/narrative.md [present | N split docs | none (optional)]
- Systems:   K with docs / T total in map
- Milestones:
  - M1 <Name>  [planned | designing | designed]  (doc or —; D/S systems designed; P steps; X open)
  - M2 <Name>  ...
```

Include a concise **Drift** note only if Step 2 found an issue, and offer to fix it.

## 4. Route the Next Step (Earliest-First)

Pick one primary recommendation and mention valid alternatives:

1. **No `overview.md`** → run `$gat-brainstorm <your idea>` (or `$gat-brainstorm discuss` to explore first).
2. **`overview.md` exists, no `roadmap.md`** → offer two paths:
   - **Fast-track prototype**: hand `gat/overview.md` directly to a coding agent for a one-shot playable prototype.
   - **Staged**: run `$gat-milestone` to plan milestones.
   - *(Optional anytime)* `$gat-story` if the game is narrative-driven.
3. **Blocking drift found in Step 2** (on an earlier or target milestone) → prioritize fixing that drift (or syncing `m{N}`) before advancing to a later milestone.
4. **All milestones are `designed`** → report that design docs for all planned milestones are complete (note GAT tracks docs only, not build progress). Show the handoff pattern for any `designed` milestone that has no blocking drift from Step 2 (otherwise fix drift first): *"Implement `M{N}-S1` from `gat/milestones/m{N}-<name>.md`, building only features/rows tagged `M{N}` (including `→ M{N}` updates) for `M{N}-S1` plus any `M{N}` removals for `M{N}-S1` listed in the milestone doc, and stop once runnable to playtest."* Also offer `$gat-milestone` to plan a new stage.
5. **Otherwise, inspect the earliest non-`designed` milestone `M{N}`**:
   - If `designing` → recommend `$gat-design M{N} <next-designing-or-pending-system>` (or `$gat-design M{N} all` / `continue`; if all rows are `designed`, `$gat-design M{N}` to resolve remaining `[Open]` blockers, or `audit` if none).
   - If `planned` → recommend `$gat-design M{N}` (or `$gat-design M{N} all`). If an earlier milestone `M{K}` is `designed` (with no blocking drift), mention briefly as an alternative: if you haven't built `M{K}` yet, hand off `M{K}-S1` from `gat/milestones/m{K}-<name>.md` first. *(If a later milestone is already `designing`, list it only as an alternative.)*

## 5. Route Playtest or Engineering Feedback (if provided)

Map feedback to the **smallest** update path:

- **Tiny feel tweak** (already covered by *Left to AI Defaults*) → tune directly in code; no doc edit needed unless locking the value.
- **Single-system rule, number, or feedback change** → run `$gat-design M{N} <system> "<change>"` (updates the living system doc, milestone delta row, and neighbor systems). If you've already moved past building `M{N}`, fold it into `M{N+1}` unless intentionally revising `M{N}`.
- **Reordering or splitting stages** → run `$gat-milestone` to update `gat/roadmap.md`.
- **Global direction, pillar, look, or system-map change** → run `$gat-brainstorm "<change>"`, and note any active milestone or system doc that needs follow-up.
