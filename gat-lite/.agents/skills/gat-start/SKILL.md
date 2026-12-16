---
name: gat-start
description: Inspect GAT Lite project state across overview, systems, narrative, and milestones, flag drift or stale previews, recommend the next step, or route playtest and engineering feedback. Use when starting, resuming, checking status, or applying feedback in a GAT project.
---

# GAT Start

Read [workflow.md](../../references/gat-lite/workflow.md) first and follow its runtime, language, and SSOT rules.

This skill is the entry point, status panel, and feedback router. It reads only under `gat/`. Do not modify files unless the user explicitly asks you to fix drift or mark a milestone `done`.

## 1. Inspect `gat/`

Read `gat/roadmap.md`, `gat/systems-map.md` (if present), `gat/overview.md` (if present and no `systems-map.md`), and list filenames under `gat/narrative/`, `gat/systems/`, and `gat/milestones/`.

- For each existing milestone doc in `gat/milestones/`, read its `Systems in This Milestone` table (`pending` / `designing` / `ready` counts) and count `M{N}-S*` steps.
- Use `rg`/`grep` across `gat/systems/` and `gat/milestones/` (do **not** open every system file in a 40-system repo) to count unresolved `[Open]` tags (matching the project's decision-tag trio) and locate `Upcoming in M{N} (after M{K})` preview callouts.

## 2. Check for Drift

Compare `gat/roadmap.md`, `gat/milestones/`, the system map, and files on disk without silently overwriting:

- `m{N}-<name>.md` exists on disk, but `roadmap.md` still says `planned` or leaves `Doc` blank.
- `roadmap.md` says `designing`, `ready`, or `done`, yet `m{N}-<name>.md` is missing on disk or `Doc` is `—`.
- `roadmap.md` says `ready`, yet `m{N}-<name>.md` still has `pending`/`designing` rows or blocking `[Open]` / `[Open · M{N}]` items; conversely, every system row is `ready` with no blockers while `roadmap.md` still says `designing`.
- `roadmap.md`'s `Systems` list disagrees with `m{N}-<name>.md`'s `Systems in This Milestone` table, or orphan files exist in `gat/systems/` / `gat/milestones/` not listed in the map or roadmap (exempt retired systems kept in historical `roadmap.md` rows or `Action: Remove` rows from "missing from system map" checks).
- Broken `Doc` links (`—` is valid for `pending` rows with no file yet, and `— (retired in M{N})` is valid for retired systems), or duplicate split paths (e.g., both `combat.md` and `combat/spec.md`, inline `Systems` table + `systems-map.md`, or `narrative.md` + `narrative/*.md`).
- An `Upcoming in M{N} (after M{K})` preview remains in `gat/systems/` even though `M{K}` is now `done` (offer to promote it via `$gat-design M{N} <system>`).

## 3. Show Status Panel

Print a short, factual summary in the user's conversation language:

```text
GAT Status
- Overview:  gat/overview.md [present | missing] (+ systems-map.md / art.md if present)
- Roadmap:   gat/roadmap.md  [present | missing]
- Narrative: gat/narrative.md [present | N split docs | none (optional)]
- Systems:   K designed / T total in map
- Milestones:
  - M1 <Name>  [planned | designing | ready | done]  (doc or —; R/S systems ready; P steps; X open)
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
3. **All milestones are `done`** → ask whether to wrap up or run `$gat-milestone` to plan the next stage.
4. **Otherwise, inspect the earliest non-`done` milestone `M{N}`**:
   - If `designing` → recommend `$gat-design M{N} <next-designing-or-pending-system>` (or `$gat-design M{N} continue` / `$gat-design M{N} audit` if all rows are `ready`).
   - If `planned` → recommend `$gat-design M{N}` (or `$gat-design`). *(If a later milestone is `designing` and blocked on `M{N}`, finish `M{N}` first; list the later milestone only as an alternative.)*
   - If `ready` → **only** recommend handoff when `M{N}` actually satisfies all `ready` criteria with no blocking drift from Step 2 (otherwise recommend fixing the drift or resolving blockers first). When valid, give a ready-to-paste handoff line: implement `M{N}-S1` from `gat/milestones/m{N}-<name>.md`, building only features/rows tagged `M{N}` (including `→ M{N}` updates) for `M{N}-S1` plus any `M{N}` removals for `M{N}-S1` listed in the milestone doc, and stop once runnable to playtest and tune feel. Mention they can proceed to subsequent steps (if > 1) and mark `M{N}` `done` once all steps pass playtest. *(If a later milestone is `designing`—especially if blocked via `Upcoming in`—still prioritize finishing/marking `M{N}` `done` first, and list the later milestone as an alternative.)*

## 5. Route Playtest or Engineering Feedback (if provided)

Map feedback to the **smallest** update path:

- **Tiny feel tweak** (already covered by *Left to AI Defaults*) → tune directly in code; no doc edit needed unless locking the value.
- **Single-system rule, number, or feedback change** → run `$gat-design M{N} <system> "<change>"` (updates the living system doc, milestone delta row, and neighbor systems). If `M{N}` is already `done`, fold it into `M{N+1}` unless intentionally revisiting `M{N}`.
- **Marking a milestone `done` or reordering/splitting stages** → update `gat/roadmap.md` (directly after quick confirmation for a status flip—then scan `gat/systems/` for `Upcoming in` previews referencing `(after M{N})` per `workflow.md`—or via `$gat-milestone` for re-staging).
- **Global direction, pillar, look, or system-map change** → run `$gat-brainstorm "<change>"`, and note any active milestone or system doc that needs follow-up.
