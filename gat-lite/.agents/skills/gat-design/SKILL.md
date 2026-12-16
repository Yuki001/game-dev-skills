---
name: gat-design
description: Design or update a thin milestone slice (gat/milestones/m{N}-{name}.md with playable steps M{N}-S1...), create or update living per-system docs (gat/systems/{system}.md with [M{N}] feature tags), run neighbor sync, advance all or the next pending systems, or audit a milestone.
---

# GAT Design

Read [workflow.md](../../references/gat-lite/workflow.md), [milestone.md template](../../assets/gat-lite/templates/milestone.md), and [system.md template](../../assets/gat-lite/templates/system.md). Follow all runtime, language, Two-Layer, Milestone-Tag, Neighbor-Sync, writing-craft, and Review Card rules in `workflow.md`.

## 1. Validate Inputs & Resolve Target

- If `gat/overview.md` is missing → stop and recommend `$gat-brainstorm`.
- If `gat/roadmap.md` is missing → stop and recommend `$gat-milestone` (or note the user can prototype directly from `gat/overview.md`).
- Read `gat/overview.md`, `gat/systems-map.md` (if present), and `gat/roadmap.md`.
- Parse `[M{N}] [system | all | continue | audit] [focus]` (treat a multi-word or quoted phrase that does not match a known system name as `[focus]`, not a new `<system>`):
  - **Milestone (`M{N}`)**: if named (e.g., `M2`, `m2`, or milestone name), match in `roadmap.md` (if not found, list valid milestones and stop). If omitted:
    - If `<system>` is named: prefer the earliest `designing` or `planned` milestone listing `<system>` (else the latest `designed` milestone listing `<system>` to revise it); ask if ambiguous; otherwise follow the rules below.
    - If `audit` is run: pick the earliest `designing` milestone, else the latest `designed` milestone, else stop and suggest `$gat-design` on the earliest `planned` milestone first.
    - Otherwise: pick the sole `designing` milestone (if multiple, ask), else the earliest `planned` milestone, else (all `designed`) ask whether to refine an existing milestone (`$gat-design M{N}`) or run `$gat-milestone` to plan a new stage.
  - **Action**:
    - `audit` → run **Mode C: Milestone Audit**.
    - `all` → design the **entire** milestone in one pass: if `gat/milestones/m{N}-<name>.md` is missing, include Mode A step 1; run Mode B steps 2–3 (context reads & milestone-order check) for every `designing`/`pending` system. If `m{N}-<name>.md` already exists and 0 `designing`/`pending` rows remain, resolve any blocking `[Open]` items first (then run Mode B steps 6–8) or report `designed`. If `m{N}-<name>.md` already exists and 0 eligible rows remain (all blocked by earlier non-`designed` `M{K}`), name the earliest blocking `$gat-design M{K}` and stop. Otherwise, present **one** combined Review Card (playable steps, 1-line summary per system, and 1–3 highest-leverage questions), then after confirmation write `m{N}-<name>.md` (if needed, via Mode A step 3) and **all** eligible remaining systems (via Mode B step 5) in dependency order without pausing between systems (leaving blocked systems unchanged). Finish with Mode B steps 6–8 (sync statuses, Mode C quick sweep, and print the handoff once `M{N}` is `designed`).
    - `continue` → if `gat/milestones/m{N}-<name>.md` does not exist yet, run **Mode A** first. If 0 `designing`/`pending` rows remain, check for blocking `[Open]` items (resolve them first); only suggest handoff (alongside `audit`) when all `designed` criteria are met. Otherwise, present **only the next** eligible `designing`/`pending` system (or batch of ≤ 3 closely related small systems) in dependency order (if all remaining are blocked by earlier non-`designed` `M{K}`, recommend the earliest blocking `$gat-design M{K}` and stop), wait for confirmation and write it via **Mode B**, then pause before proposing the next batch.
    - `<system>` → run **Mode B: Single System** for that system inside `M{N}`.
    - *(none)* → if `gat/milestones/m{N}-<name>.md` does not exist yet (or `[focus]` targets the milestone itself), run **Mode A: Milestone Slice**. If it exists and has `designing`/`pending` rows, propose the next eligible `designing` or `pending` system in dependency order (or all remaining if ≤ 3 small systems; if all remaining are blocked by earlier non-`designed` `M{K}`, recommend `$gat-design M{K}` instead). Otherwise (all rows are `designed`), if blocking `[Open]` items remain, prompt to resolve them first (or run `audit` / revise `m{N}` via Mode A); only recommend handing off `M{N}-S1` when all `designed` criteria are met.

---

## Mode A: Milestone Slice (`gat/milestones/m{N}-<name>.md`)

1. Read `gat/narrative.md` (or `gat/narrative/story.md`, if relevant) and existing `m{N}-<name>.md` (if revising). Determine each system's `Action` from `roadmap.md` (`New` = first milestone containing that system; `Update` = appeared in an earlier milestone; `Remove` = retiring the system)—preserve existing `Action` when revising. Check which system files already exist on disk (`gat/systems/<system>.md` or `<system>/spec.md`).
2. **Pre-write Review Card (mandatory)** showing:
   - Target milestone (`M{N}`) and 2–3 plain sentences on what it delivers.
   - Proposed **Playable Steps** (`M{N}-S1` → `M{N}-S2` → …, 1 short line each; usually 3–5 tiny steps). For a multi-step `M1`, `M1-S1` is the barest runnable scene/window with placeholder visuals (no need to invent a fake `boot` or `input` system; a 1-step `M1` delivers the full tiny prototype); for `M2+`, reuse the existing running game. If > 6 steps are needed, warn and suggest splitting in `roadmap.md`.
   - Proposed `Systems in This Milestone` list (`New` / `Update` / `Remove` + 1-line `M{N}` change) in dependency order.
   - **Small-milestone shortcut**: if `M{N}` has **≤ 3 small systems**, you may run Mode B steps 2–3 (context reads & milestone-order check) first and offer to confirm and write `m{N}-<name>.md` *and* those system docs together in one combined Review Card. After writing all systems, run Mode B steps 6–8 (sync statuses, sweep, and print the handoff) instead of step 5 below.
   - 1–3 key scoping questions (or none for a small tweak) with recommended options.
3. After confirmation, write `gat/milestones/m{N}-<name>.md` using `milestone.md` template:
   - Keep it **thin**—do **not** paste full system rules here. Set `Doc` to the existing file path if on disk, or `—` until created (and `—` for `Remove`).
   - Keep the **downstream implementation callout** (one step at a time + implement only tags `M{N}` / `→ M{N}` belonging to the current step + remove only `M{N}` removals belonging to the current step). Tag delta items with their step when one system spans multiple steps.
   - Set new system rows to `pending`. When revising, preserve status **only** for rows whose `M{N}` scope is unchanged—reset rows with material scope changes to `designing` (or `pending` if unwritten) so they are re-synced before handoff.
   - Update Layer 1 (`What This Milestone Feels Like`) and Layer 2 together.
4. Update `gat/roadmap.md`: set `Doc` to `gat/milestones/m{N}-<name>.md`, sync `Systems` if the milestone's system set changed, and set `Status` to `designed` if all rows are already `designed` with no blocking `[Open]` items; otherwise `designing`.
5. If `M{N}` is now `designed`, run a quick Mode C sweep and print Mode B step 8's handoff. Else if 0 eligible `designing`/`pending` rows remain, prompt to resolve blocking `[Open]` items (or finish the earliest blocking `$gat-design M{K}`). Otherwise suggest `$gat-design M{N} <next-eligible-system>` (or `$gat-design M{N} all` / `continue`).

---

## Mode B: Single System (`gat/systems/<system>.md`)

1. Ensure `gat/milestones/m{N}-<name>.md` exists first (if not, run Mode A first or use the small-milestone shortcut). Confirm in the Review Card if `<system>` is not yet in the system map (with `Depends on`) or not yet listed in `M{N}` (flag scope creep if it was scheduled for a later milestone).
2. Read focused context (do **not** dump 40 unrelated systems):
   - Existing `gat/systems/<system>.md` (or `gat/systems/<system>/spec.md`, `data.md`, `art.md`) if updating.
   - `gat/milestones/m{N}-<name>.md`, `gat/art.md`, and relevant `gat/narrative.md` (or `gat/narrative/`) if present.
   - **Direct dependencies** listed in `Depends on` (if their docs exist) + note **reverse dependents** (existing systems that depend on `<system>`).
3. **Milestone-order check**:
   - **Earlier `M{K}` not `designed`**: if `M{K} < M{N}` lists `<system>` and is still `planned`/`designing`, **do not edit `gat/systems/<system>` yet**—finish `M{K}`'s design first (they may still leave `<system>` `pending` with a 1-line note in `m{N}-<name>.md`, or use a separate git branch if parallel work is unavoidable). If `M{K}`'s design *is* `designed`, remind briefly in the Review Card that GAT tracks docs only (ensure `M{K}` is committed in git if overwriting a shared rule before `M{K}` is built).
   - **Later `M{L} > M{N}`** (when revisiting an earlier milestone): if a later milestone already touched `<system>`, warn and recommend folding the change into the latest active/next milestone instead (or check `M{L}` carefully before editing).
4. **Pre-write Review Card (mandatory)**:
   - Which milestone + system (`New` / `Update` / `Remove`), and whether `[focus]` narrows the edit.
   - Sub-features for `M{N}` (`+ new [M{N}]`, `~ updated [M{K} → M{N}]`, `- removed`), scoped strictly to `M{N}` (do not detail future milestones!).
   - Key calls (≤ 5 bullets tagged `[Locked]` / `[Default]` / `[Open]`) covering rules, numbers, look/sound/feedback, and any durable global change to promote into `gat/overview.md` (or `systems-map.md`).
   - Whether to create/update `data.md` (bulky catalogs only) or `art.md` (flagship art-heavy systems only).
   - 1–3 questions (or none for a small tweak) with recommended options.
5. After confirmation, write/update the living system doc (or follow the **Retire** rule in `workflow.md` if `Action` is `Remove`):
   - **Path**: use `gat/systems/<system>/spec.md` if the system is already a folder; otherwise `gat/systems/<system>.md`. Upgrade to a folder (`spec.md` + `data.md` via [system-data.md template](../../assets/gat-lite/templates/system-data.md) and/or `art.md` using Two-Layer + `[M{N}]` tags) **only** when bulky. Remove the old flat file and sweep all `gat/` links with `rg`/`grep`.
   - **Layer 1 (`How It Feels in Plain Words`)**: 1–4 connected paragraphs describing the system as of the latest designed milestone. No subheadings, lists, or tables.
   - **Layer 2**:
     - Tag every sub-feature heading `[M{N}]` or `[M{origin} → M{N}]` (origin + latest change only). Write **only** the single current rule underneath and keep **only one** `- **Changed in M{N}**: ...` bullet (replacing any earlier one). Put future milestones only as 1-line name-only entries under `Planned Later`.
     - Delete completely retired feature sections and log the removal in `History`.
     - Combine rules, key numbers/formulas (only when math exists), and look/sound/feedback together per sub-feature. Say *"placeholder visuals"* when real art isn't due yet.
     - Tag decisions with milestone (e.g., `[Locked · M{N}]`). Never store milestone status here.
     - Put routine tuning, curves, and placeholder details in `Left to AI Defaults`.
     - Update `History` (append one line for a new milestone; update `M{N}`'s line when revising `M{N}`).
     - In `data.md` (if used), tag every row with `Milestone` (`M{N}`, `M{origin} → M{N}`); delete retired rows and log them in `spec.md`'s `History` and `m{N}`'s delta column.
   - Always check Layer 1 and update it whenever experience, rules, or scope changed.
6. **Sync indexes & statuses**:
   - In `gat/overview.md` (or `gat/systems-map.md`): ensure `<system>` and its `Depends on` are current, and set `Doc` to its exact path (or remove if retired). Apply any confirmed global promotion to `gat/overview.md` (Layer 1 + Layer 2).
   - In `gat/milestones/m{N}-<name>.md`: insert or update `<system>`'s row (`Action`, 1–2 line delta with step tags if spanning multiple steps, `Steps`, `Doc`, and `Status`: `designing` if `[Open · M{N}]` blockers remain, else `designed`), and refresh `m{N}`'s Layer 1 prose if experience/scope changed.
   - In `gat/roadmap.md`: ensure `Doc` points to `gat/milestones/m{N}-<name>.md`, sync `Systems` if `<system>` was added or dropped from scope (keep retired systems in the retiring `M{N}` row and earlier milestones' rows); set `M{N}` to `designed` once **every** system row in `m{N}-<name>.md` is `designed` and no blocking `[Open]` / `[Open · M{N}]` items remain; otherwise `designing`.
7. **Dependency-Neighbor Sync (`O(degree)`)**:
   - Check direct dependencies, `overview.md`/`art.md`, and relevant `narrative.md` (or `gat/narrative/`).
   - For **reverse dependents**, open a doc in full **only** when this edit alters a shared rule, limit, or output (use `rg`/`grep` for internal tweaks; allow parallel read-only subagents if > 8 large docs).
   - If any shared term, resource, or feature name changed or was removed, run `rg`/`grep` across `gat/` for stale references.
   - Respect `workflow.md`'s **Auto-fix boundary** (quietly fix *only* broken links, renamed terms, and status/index sync—never rules/numbers; confirm first if > 5 files). Pause and ask on real design conflicts.
   - If this was the **last** `pending`/`designing` system in `M{N}` and `M{N}` is now `designed`, run a quick sweep equivalent to Mode C.
8. **Hand off**:
   - Concise summary of changes, quiet mechanical syncs, `m{N}` / `roadmap.md` status, and any blocking `[Open]` items.
   - If eligible `designing`/`pending` systems remain in `M{N}` → suggest `$gat-design M{N} <next-eligible-system>` (or `$gat-design M{N} all` / `continue`).
   - Else if `M{N}` is still `designing` → point to the earliest blocking `$gat-design M{K}` (if rows are blocked) or prompt to resolve remaining blocking `[Open]` items in `m{N}`.
   - If `M{N}` is `designed` → state that `M{N}`'s design docs are complete and give the copy-pasteable handoff (adapting the "before moving on" phrase for 1-step milestones):
     > *"Implement `M{N}-S1` from `gat/milestones/m{N}-<name>.md`. Build only features/rows tagged `M{N}` (including `→ M{N}` updates) for `M{N}-S1`, plus any `M{N}` removals for `M{N}-S1` listed in the milestone doc. Stop once runnable so I can playtest and tune feel before moving on."*

---

## Mode C: Milestone Audit (`$gat-design M{N} audit`)

If `gat/milestones/m{N}-<name>.md` does not exist yet, stop and suggest running `$gat-design M{N}` first.

Otherwise inspect `gat/milestones/m{N}-<name>.md`, every existing system doc it lists (plus their `data.md`/`art.md`; skip deleted docs for retired systems), and their reverse dependents across `gat/systems/` (for > 8 large docs, you may optionally split read-only checks across parallel subagents). Verify:

1. **Terminology & shared numbers**: same concept, same name; no contradictory values (use `rg`/`grep` across `gat/`).
2. **Ownership & connections**: no two systems claim the same behavior; `Connections` `Depends on` matches the canonical system map.
3. **Milestone tags, removals & steps**: every non-`pending` delta in `m{N}-<name>.md` matches a `[M{N}]` / `[M{origin} → M{N}]` tag in the system doc (for historical deltas later superseded by `M{L} > M{N}`, verify via `History` instead; for removals, accept a matching `M{N}` removal line in `History` or `Action: Remove` for a retired system), and vice versa for still-active `M{N}` changes; no playable step quietly needs a later step.
4. **Two-Layer & global alignment**: Layer 1 matches Layer 2; no contradictions with `overview.md`, `art.md`, or `narrative.md` (or `gat/narrative/`).
5. **Status & links**: `roadmap.md` and `m{N}-<name>.md` statuses, `Systems` list, and `Doc` paths are accurate.

Respect `workflow.md`'s **Auto-fix boundary** (fix *only* broken links, renamed terms, and status/index sync—never rules/numbers; confirm if > 5 files), and present genuine design conflicts for the user's call.
