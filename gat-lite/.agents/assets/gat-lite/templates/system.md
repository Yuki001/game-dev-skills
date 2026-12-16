# System: <System Name>

> <!-- One sentence: what this system does for the player and where its boundary sits. -->

<!-- Author guidance (strip all HTML comments and omit unused sections before saving).
Write in the user's conversation language and translate headings naturally.
This is a LIVING document holding the single current design of this system — never store
`done`/`ready` milestone status here (that lives only in `gat/roadmap.md`).
Do NOT design rules/numbers for future milestones early; write only what has been reached so far.
Upgrade to `gat/systems/<system>/spec.md` + `data.md` and/or `art.md` only when bulky. -->

## How It Feels in Plain Words

<!-- Layer 1 (Human Read): 1–4 connected paragraphs of plain language or story-like prose.
Describe how the player experiences this system AS OF the latest designed milestone: when they
encounter it, what they do and weigh, how it responds, and how its rules and feedback fit together.
NO subheadings, bullet lists, or tables here. A reader reading ONLY this section should understand
the whole system without piecing together the sections below. -->

## Features & Feel

<!-- Tag every sub-feature heading with its milestone:
  - New: `` `[M1]` `` or `` `[M2]` ``
  - Updated later: `` `[M1 → M2]` `` (origin + latest change ONLY, never a long chain)
Write ONLY the single current rule underneath (keep only one "Changed in M<N>" bullet, replacing
any earlier one). Delete completely retired feature sections and log them in History.
If an earlier milestone `M<K>` is still not `done` and you must preview an `M<N>` edit or removal
of an existing rule, KEEP the existing heading tag and `M<K>`'s rule intact, and add
`> Upcoming in M<N> (after M<K>): ...` until `M<K>` completes.
Combine gameplay rules, numbers/formulas (when math exists), and look/sound/feedback together. -->

### <Feature Name> `[M1]`

<!-- 1–2 plain sentences explaining what the player experiences. -->

- **Rules & edge cases**: <!-- only non-obvious rules, limits, and failure/interruption cases -->
- **Numbers / formula**: <!-- omit if no meaningful math; add one concrete example for any formula -->
- **Look, sound & feedback**: <!-- what the player sees/hears on action, success, or failure; say "placeholder visuals" when real art isn't due yet -->

### <Updated Feature Name> `[M1 → M2]`

- **Changed in M2**: <!-- one short line: what replaced the earlier behavior -->
- **Rules & edge cases**: <!-- current rule only -->
- **Look, sound & feedback**: <!-- current feedback only -->

## Planned Later (Not Designed Yet)

<!-- Optional: 1-line name-only signposts for future milestones so nobody designs or builds them
early. Never write rules, numbers, or detailed specs here. Omit if none. -->

- `M4`: <!-- e.g., parry / perfect guard, weapon switching -->

## Key Decisions

<!-- Choices owned by this system. Include the milestone in the tag:
`[Locked · M2]` / `[Default · M1]` / `[Open · M2]`. Keep synced with Layer 1 above. -->

| Decision | Choice | Why (and what we rejected) | Status |
|---|---|---|---|
| <!-- Topic --> | <!-- Chosen direction --> | <!-- Trade-off / reason --> | `[Locked · M1]` |

## Connections

<!-- Plain player-facing interactions (NOT event buses or code contracts).
Must match `Depends on` in `gat/overview.md` (or `gat/systems-map.md`). Omit empty bullets. -->

- **Depends on**: <!-- e.g., `stamina` — checks and spends stamina when dashing -->
- **Affects** *(optional)*: <!-- descriptive only (not a required reverse-edge index), e.g., `enemy` — deals damage and knockback -->
- **Related files**: <!-- omit unless split: `./data.md`, `./art.md`, or `gat/narrative.md` (or `gat/narrative/`) -->

## Left to AI Defaults

<!-- Routine details the downstream agent should pick using good judgment (with brief guardrails). -->

- <!-- e.g., Exact acceleration curve and input buffer window (aim for snappy, forgiving feel) -->

## History

<!-- One concise line per milestone (append for new milestones; update M<N>'s line when revising M<N>). -->

- `M1`: <!-- e.g., 3-hit light attack, cooldown-based dash, hit feedback -->
