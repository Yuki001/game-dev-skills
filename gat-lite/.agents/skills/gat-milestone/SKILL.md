---
name: gat-milestone
description: Plan, revise, or reorder the one-page milestone roadmap in gat/roadmap.md before designing milestone or system details. Use after gat/overview.md is ready and the user wants staged delivery rather than a single one-shot prototype.
---

# GAT Milestone

Read [workflow.md](../../references/gat-lite/workflow.md) and [roadmap.md template](../../assets/gat-lite/templates/roadmap.md). Follow all runtime, language, writing-craft, and Review Card rules in `workflow.md`.

## 1. Validate & Read Inputs

- Require `gat/overview.md`. If missing, stop and recommend `$gat-brainstorm`.
- Also read `gat/systems-map.md` (if present — required for large system lists), `gat/narrative.md` or `gat/narrative/story.md` (if present, for story pacing/scope), `gat/roadmap.md` (if revising), and list filenames under `gat/milestones/` so existing docs and statuses are preserved.
- Do **not** require narrative docs or any doc under `gat/systems/`—planning runs before detailed system design.

## 2. Draft the Roadmap

Break the game into meaningful ordered stages (`M1`, `M2`, … — 1–2 for a tiny prototype, usually 3–5 for small/medium games; more only when a large 30–50+ system project genuinely warrants it):

- **Keep `M1` small (anti-bloat rule)**: `M1` must prove the single core feel or smallest playable loop—*never* a mini finished product with every system piled in. Push secondary mechanics, progression, polish, and real art to later milestones.
- Sequence by riskiest validation assumption first, then by `Depends on` order from the system map.
- Use exact system names from the system map in the `Systems` column. A system may appear in multiple milestones (introduced in `M1`, expanded in `M2`, etc.).
- Frame every milestone around **what the player can actually play**, plus an explicit **Deliberately left out** boundary.
- **Just-in-time rule**: Do **not** create `gat/milestones/m{N}-<name>.md` files, `gat/systems/` files, or `M{N}-S*` playable steps here—those belong in `$gat-design` when a milestone is actually worked on.
- **Never renumber milestones that already have `m{N}` docs** (`designing` / `designed`)—only renumber `planned` milestones (or append a new stage / split `M{N}` in place). If the user insists on renumbering an existing milestone, confirm first, rename its file, and run an `rg`/`grep` sweep across all of `gat/` for `M{N}`, `m{N}-`, and `M{N}-S*` references.
- Never include software architecture, file lists, coding tasks, or test plans.
- When revising an existing roadmap, preserve existing `Status` (`designing` / `designed`) and `Doc` links for milestones that already have `m{N}` docs (sync any scope changes via `$gat-design M{N} "<change>"`).
- Apply the optional `[focus]` argument if provided (e.g., *"shrink M1"* or *"append a boss milestone"*).

## 3. Pre-Write Review Card

Present a compact **Review Card** before writing, including the proposed milestone table (ID, Name, what's playable, Systems, deliberately left out) and **1–3 key scoping trade-offs** (or none for a small tweak) with recommendations—especially checking whether `M1` is small enough. Wait for confirmation.

## 4. Write `gat/roadmap.md`

Use the `roadmap.md` template (strip all `<!-- ... -->` comments and omit unused `Stage Notes` bullets):

- Start with 1–2 short, connected plain-language paragraphs in **How We Build It** explaining *why* the stages are ordered this way and what each unlocks.
- Keep `gat/roadmap.md` as the **sole owner** of milestone design status (`planned` | `designing` | `designed`).

## 5. Quiet Check & Hand Off

- Verify every named active system exists in `overview.md` / `systems-map.md` (exempt retired systems recorded in historical rows or their retiring milestone row; note any missing active ones).
- If revising an existing roadmap, flag any already-written `gat/milestones/m{N}-<name>.md` whose scope shifted, and use `rg`/`grep` to check whether optional `Planned Later` milestone tags inside `gat/systems/` became stale.
- Summarize briefly and recommend syncing any scope-shifted `m{N}` via `$gat-design M{N} "<change>"`, otherwise `$gat-design` for the earliest non-`designed` milestone (or `$gat-story` if the upcoming milestone needs story content first).
