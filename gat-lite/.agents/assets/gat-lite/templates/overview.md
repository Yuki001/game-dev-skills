# <Game Title>

> <!-- One sentence: what the game is, who the player is, and the core hook. -->

<!-- Author guidance (strip all HTML comments and omit unused sections before saving).
Write in the user's conversation language and translate headings naturally. -->

## The Game in Plain Words

<!-- Layer 1 (Human Read): 2–4 connected paragraphs of plain language or story-like prose.
Walk through a typical session from the player's eyes: what they see, what they do and choose,
how the game responds, what makes it distinctive, and why they want to keep playing.
Weave key design choices and their reasons naturally into the prose.
NO subheadings, bullet lists, or tables here. A reader reading ONLY this section should grasp
the whole game without piecing together the sections below. -->

## Snapshot

- **Genre & feel**: <!-- e.g., top-down action roguelite, snappy and tense -->
- **Platform & controls**: <!-- e.g., PC (keyboard + mouse), mobile touch -->
- **Core loop**: <!-- moment-to-moment → session → long-term (omit long-term if absent) -->
- **References**: <!-- Game X: adopt [what]; avoid [what] -->
- **First playable goal**: <!-- what the very first prototype should prove -->
- **Out of scope / non-goals**: <!-- what this game is explicitly NOT trying to be -->

## Systems

<!-- Canonical source of truth for the system list and `Depends on` dependency graph (wins on conflict).
Name player-facing systems (e.g., movement, combat, shop, crafting) — never code plumbing
like input, state, save, or analytics, and never architecture layers (Foundation/Core/Feature).
If this grows past ~12 systems, move this table into `gat/systems-map.md` (adding a player-facing
`Domain` column such as Core / Combat / World / Progression / UI), remove it here, and leave a link. -->

| System | What it gives the player | Depends on | Priority | Doc |
|---|---|---|---|---|
| `movement` | <!-- one short sentence --> | none | <!-- Core / Later / Nice-to-have --> | — |

## Look, Feel & Audio

<!-- Keep concise; omit bullets that don't matter yet. Extract global look, feel & audio to
`gat/art.md` (removing the moved details here) only if this grows large. -->

- **Visual identity & mood**: <!-- first impression, style, camera/perspective -->
- **Color, light & readability**: <!-- palette cues, what must pop visually (not by color alone) -->
- **Motion & audio character**: <!-- weight, rhythm, juice, sound tone -->
- **Avoid**: <!-- visual or tonal traps to steer clear of -->

## Key Decisions

<!-- Sole home for durable global choices. Tags: `[Locked]` / `[Default]` / `[Open]`.
Keep synced with "The Game in Plain Words" above whenever a decision changes. -->

| Decision | Choice | Why (and what we rejected) | Status |
|---|---|---|---|
| <!-- Topic --> | <!-- Chosen direction --> | <!-- Trade-off / reason --> | `[Locked]` |

## Left to AI Defaults

<!-- Optional: especially useful when handing `overview.md` straight to a coding agent for a
fast-track one-shot prototype. Omit if not needed. -->

- <!-- e.g., Placeholder art colors, menu layout, and standard pause/restart behavior -->

## Story Hook

<!-- Omit for abstract/non-narrative games. Keep to 2–3 lines; full narrative lives in
`gat/narrative.md` (or `gat/narrative/`) if/when created. -->

- **Premise & tone**: <!-- central situation and mood -->
- **How the player meets it**: <!-- dialogue, environment, item text, barks, etc. -->
