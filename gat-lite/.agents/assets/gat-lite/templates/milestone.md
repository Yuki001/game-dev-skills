# M<N>: <Milestone Name>

> <!-- One sentence: what this milestone proves and lets the player experience. -->

<!-- Author guidance (strip all HTML comments and omit unused sections before saving).
Write in the user's conversation language and translate headings naturally.
This is a THIN horizontal slice: link to `gat/systems/<system>.md` — do NOT copy full system
rules here, and do NOT duplicate milestone-level status (that lives only in `gat/roadmap.md`). -->

## What This Milestone Feels Like

<!-- Layer 1 (Human Read): 2–4 connected paragraphs of plain language or story-like prose.
Walk through playing the completed milestone from start to finish: what appears on screen,
what the player does, how the game pushes back and feels in the hands, and (for M2+) what feels
new or different compared to earlier milestones. Weave key goals and sensory cues naturally into
the narrative. NO subheadings, bullet lists, or tables here. -->

## Playable Steps

> **For downstream implementation**:
> 1. Implement **one step at a time** unless the user explicitly asks to batch steps. After finishing a step, leave the game runnable and **stop** so the user can launch it, playtest, and tune feel before moving to the next step.
> 2. When reading linked docs in `gat/systems/`, implement **only** the sub-features and table rows tagged `M<N>` (including `→ M<N>` updates) **that belong to the current step** (defer the rest of `M<N>` to later steps), **and remove** any features or rows listed as removed for `M<N>` **that belong to the current step** in **Systems in This Milestone** (and logged in `History`). Treat tags `< M<N>` as existing context, and ignore any tags `> M<N>`.

<!-- Usually 3–5 tiny steps (1–2 for a very small milestone; if > 6, consider splitting the milestone
in `gat/roadmap.md`). For a multi-step M1, `M1-S1` should be the barest runnable scene/window with
placeholder visuals before layering movement or mechanics (a 1-step M1 delivers the full tiny
prototype). For M2+, reuse the existing running game. -->

| Step | What's playable | What to feel & tune before moving on | Stop — don't add yet |
|---|---|---|---|
| `M<N>-S1` | <!-- concrete player-visible state --> | <!-- feel, readability, or pacing to judge --> | <!-- explicit fence against jumping ahead --> |
| `M<N>-S2` | <!-- ... --> | <!-- ... --> | <!-- ... --> |

**Milestone done when**: <!-- One sentence describing the full end-to-end playable state. -->

## Systems in This Milestone

<!-- Sole source of truth for per-system design progress in M<N>: `pending` | `designing` | `designed` (docs only).
`Action`: `New` (first milestone containing the system) | `Update` (adds/changes/removes features) | `Remove` (retires the entire system).
Keep "What changes in M<N>" to 1–2 concrete lines; when one system spans multiple steps, tag each
delta item with its step (e.g., `(S2)`, `(S3)`). Full rules live in the linked system doc.
Set `Doc` to `—` until the file exists on disk (or `—` for `Remove`). -->

| System | Action | What changes in M<N> | Steps | Doc | Status |
|---|---|---|---|---|---|
| `combat` | `Update` | <!-- e.g., + heavy attack, + damage/death; ~ dash uses stamina (replaces cooldown) --> | `M<N>-S2` | `gat/systems/combat.md` | `pending` |

## Cross-System Decisions

<!-- Optional: choices spanning multiple systems in M<N> (single-system choices belong in that
system's own doc). Tags: `[Locked]` / `[Default]` / `[Open]`. Keep synced with Layer 1 above. -->

| Decision | Choice | Why (and what we rejected) | Status |
|---|---|---|---|
| <!-- Topic --> | <!-- Chosen direction --> | <!-- Trade-off / reason --> | `[Locked]` |

## Left to AI Defaults

<!-- Optional: milestone-wide routine details left to downstream judgment (with qualitative guardrails). -->

- <!-- e.g., Placeholder colors and simple retry overlay -->

## Scope & Context

<!-- Omit bullets that don't apply. -->

- **Out of scope**: <!-- explicit non-goals for this milestone -->
- **Narrative scope**: <!-- e.g., `gat/narrative.md` or `gat/narrative/story.md` (intro hook only) -->
- **Global art**: <!-- e.g., placeholder visuals; see `gat/overview.md` (or `gat/art.md`) -->
