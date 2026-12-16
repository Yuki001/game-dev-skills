# GAT Lite — Game Agents Toolkit (Lite)

A minimal, `.agents/`-only game pre-production workflow built for strong models, fast human review, **and scaling from a 1-file prototype to 40–50+ systems**. It keeps GAT's core strength—**plan milestones before detailed design, then iterate with playtest feedback**—while cutting duplicate copies, engineering jargon, and forced subagent overhead.

**Merge** `gat-lite/.agents/` into your project root's `.agents/` directory (do not overwrite an existing `.agents/` folder that holds other skills, and keep `references/gat-lite/` and `assets/gat-lite/` alongside `skills/gat-*`). Choose **either** `gat/` or `gat-lite/` per project—both define `gat-brainstorm`, `gat-design`, `gat-milestone`, and `gat-story` under `.agents/skills/` and would overwrite each other. Do not copy a single `skills/gat-*` folder alone, because its relative links require `references/gat-lite/` and `assets/gat-lite/`. Works with Codex or any agent that supports `.agents/skills/`.

## Core Idea: Living `systems/` × Thin `milestones/`

Instead of multiplying `milestones × systems × 3 files` (which creates 200+ conflicting snapshots in a 40-system game), GAT Lite separates two axes:

- **Vertical — `gat/systems/` (what each system currently IS)**: one canonical living doc per designed system (1 file by default; grows to `spec.md` + `data.md` / `art.md` only when bulky). Sub-features carry inline milestone tags (`[M1]`, `[M1 → M2]`) and `data.md` rows carry a `Milestone` column, so each system's feature set per milestone is crystal clear without duplicate files.
- **Horizontal — `gat/milestones/` (what THIS milestone builds & playtests)**: one thin slice file (`m{N}-<name>.md`) created just-in-time, containing the plain-language walkthrough, tiny **Playable Steps** (`M{N}-S1`, `M{N}-S2`, …) with explicit stop-and-playtest gates, and a 1-line-per-system delta table linking into `gat/systems/`.

## How It Compares to Full `gat/`

| Area | Full `gat/` | `gat-lite/` |
|---|---|---|
| Tiny one-shot prototype | Must finish full overview + roadmap + milestone design | **1 file** (`gat/overview.md`) fast-track exit |
| Large game (40 systems, 8 milestones) | ~220–260 files (`m1/m2/m3` snapshots × `{gdd,data,art}`) | **~55 files**, created just-in-time; **1 canonical doc per system** |
| Per-milestone feature sets | Separate `m1/<sys>` and `m2/<sys>` copies that drift | Inline `[M1]` / `[M1 → M2]` tags + 1-line-per-milestone `History` (no future details written early) |
| Cross-system consistency | `O(N²)` pairwise audit across milestone docs | **Dependency-neighbor sync** (`O(degree)` upstream/downstream + text search on renames) + `$gat-design M{N} audit` |
| Human readability | Summary + prose + full bullets + lens jargon + guide tables | **2 clean layers**: plain-language/story overview first, then compact decisions & exact rules — always kept in sync |
| Strong-model friendliness | Over-specifies schemas, contracts, formulas, and code layers | **Design by exception**: write taste, rules, and edge cases; explicitly leave routine defaults to AI |
| Iteration cadence | Upfront M2–M4 skeletons, 3–6 iterations × 8 engineering fields | Just-in-time **4-column Playable Steps table** (`M1-S1`, `M1-S2`, …) with downstream stop gates |
| Human-in-the-loop | One-question-at-a-time upfront, bulk writes with no gate | **Draft-first** + compact **Review Card** before every new doc or non-trivial edit (`[Locked]` / `[Default]` / `[Open]`) |
| Execution & packaging | 4 role profiles, forced sequential subagents, `.claude/` + `.agents/` | **Single-agent default**, 1 shared `workflow.md`, `.agents/` only |

## Skills

| Skill | Purpose | Output |
|---|---|---|
| `$gat-start` | Show status, flag drift, suggest next step, or route playtest feedback | — |
| `$gat-brainstorm [hint \| discuss [topic]]` | Draft-first (or open discussion) overview, system list, look/feel, global decisions | `gat/overview.md` *(+ `systems-map.md` / `art.md` if large)* |
| `$gat-milestone [focus]` | Plan or revise the one-page milestone roadmap (no premature `m{N}` files) | `gat/roadmap.md` |
| `$gat-design [M{N}] [system \| all \| continue \| audit] [focus]` | Design the thin milestone slice, update one living system doc (with neighbor sync), write all remaining systems in one pass (`all`), step through in small batches (`continue`), or audit a milestone | `gat/milestones/m{N}-<name>.md`, `gat/systems/<system>.md` |
| `$gat-story [hint \| discuss [topic]]` | Optional global narrative (side-track; never blocks `M1` unless the game is story-first) | `gat/narrative.md` *(splits into `gat/narrative/` if bulky)* |

> Skill instructions and templates are written in English; generated `gat/` documents, Review Cards, and questions automatically follow your conversation language.

## Workflow

```text
                  ┌────────── feedback / direction shift ──────────┐
                  ▼                                                │
           $gat-brainstorm ──► gat/overview.md                     │
                  │                 │                              │
                  │                 └── (fast-track) ──► one-shot prototype
                  ▼                                                │
           $gat-milestone  ──► gat/roadmap.md                      │
                  │                                                │
                  ▼                                                │
       $gat-design [M{N}]  ──► gat/milestones/m{N}-<name>.md       │
                  │            + gat/systems/<system>.md           │
                  │                 │                              │
                  ▲                 ▼                              │
             $gat-story      downstream coding agent               │
             (optional,      (one step at a time: M{N}-S1 →        │
              anytime)        playtest & tune → M{N}-S2 → …) ──────┘
```

## Output Layout

```text
gat/
  overview.md             ← global vision, plain-language read, look/feel, key decisions, compact system table
  systems-map.md          ← optional: split from overview.md when > ~12 systems (sole dependency graph)
  art.md                  ← optional: split from overview.md when global visual direction grows large
  narrative.md            ← optional: global narrative (split into gat/narrative/ only when bulky)
  roadmap.md              ← one-page milestone plan (sole owner of milestone design status: planned/designing/designed)
  systems/                ← living current truth (created just-in-time, 1 canonical path per system)
    movement.md           ← default: 1 file (rules + numbers + look/feel + [M{N}] tags)
    combat/               ← upgraded to a folder only when adding data.md or art.md
      spec.md
      data.md             ← optional bulky catalog (with Milestone column)
      art.md              ← optional heavy visual/VFX doc (flagship art-heavy systems only)
  milestones/             ← thin slices (created just-in-time for active milestones only)
    m1-<name>.md          ← plain-language read + playable steps (M1-S1…) + system delta table
```

## Two-Layer Documents

Every major doc (`overview.md`, `milestone`, `system`, `narrative.md`, and split `art.md`) uses two deliberate layers so a human reviewer never has to stitch fragments together in their head:

1. **Plain-Language Overview (top)** — a few connected, story-like paragraphs walking through the whole experience without subheadings, lists, or tables.
2. **Decisions & Exact Reference (below)** — compact, unambiguous commitments (decisions, non-obvious rules, visual/audio feedback, playable steps, and defaults left to AI).

Whenever Layer 2 changes experience, rules, scope, or narrative, Layer 1 is updated in the same edit so the story never goes stale.

## Handing Off to Downstream Engineering

Downstream workflows (such as OpenSpec or Superpowers) own architecture, coding tasks, implementation, and tests. To keep a coding agent from bulldozing an entire milestone in one go—or building future-milestone features early—hand off **one playable step at a time**:

> *"Implement `M1-S1` from `gat/milestones/m1-core-feel.md`. Build only features/rows tagged `M1` that belong to `M1-S1`, and stop once runnable so I can playtest before moving on."*

For `M2+`, also include `→ M{N}` updates and removals **for the current step** listed in `Systems in This Milestone` (for example: *"Implement `M2-S1` from `gat/milestones/m2-enemy-loop.md`, including `→ M2` updates for `M2-S1` and any `M2` removals for `M2-S1` listed in the milestone doc."*).
