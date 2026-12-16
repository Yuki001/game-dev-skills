---
name: gat-story
description: Optional side-track to draft, refine, or discuss a game's premise, world, characters, quests, dialogue, tone, and narrative delivery in gat/narrative.md (splitting into gat/narrative/ only when bulky). Never required before M1 unless the game is story-first.
---

# GAT Story

Read [workflow.md](../../references/gat-lite/workflow.md) and [narrative.md template](../../assets/gat-lite/templates/narrative.md). Follow all runtime, language, Two-Layer, writing-craft, and Review Card rules in `workflow.md`.

Also read `gat/overview.md` (if present, including its `Story Hook` and `Look, Feel & Audio`) and existing `gat/narrative.md` or `gat/narrative/*.md`. If `gat/overview.md` is missing, still allow drafting/discussing for story-first games and note that `overview.md` can follow via `$gat-brainstorm`.

## 1. Resolve Mode

- Argument **starts with** `discuss` (e.g., `discuss` or `discuss antagonist`) → **`discuss` mode** (explore only; write **no** files).
- Otherwise (`[hint]` or empty) → **`draft` mode** (create or update `gat/narrative.md` or `gat/narrative/`).

## 2. Run the Conversation

### `discuss` mode (slow, open-ended)
- Ask **one** focused question at a time, with a brief recommended answer.
- Turn abstract tone words (*"dark"*, *"emotional"*, *"mysterious"*) into concrete events, character pressures, or player-facing delivery moments (dialogue, barks, environment, item text, objectives).
- Bound branching and lore volume against scope; treat lore as production budget, not free decoration.
- Summarize settled vs. open items when stopping.

### `draft` mode (draft-first, fast)
- **If the user gave a hint, `gat/narrative.md` (or `gat/narrative/*.md`) exists, or `gat/overview.md` already has a `Story Hook`**: synthesize a coherent draft immediately with sensible `[Default]` assumptions, and show a **Review Card** plus **1–3 highest-leverage questions** (or none for a small tweak) with recommendations (e.g., narrative weight/budget, player role & stakes, tone, delivery channel, or branching scope).
- **If there is no hint, no existing narrative file, and no `Story Hook`**: ask 1–2 quick starter questions first (premise/mood, and how much story the game needs).
- Switch temporarily to single-question drilling if the user wants to unpack a character, faction, or twist.
- Wait for user confirmation before writing.

## 3. Write `gat/narrative.md` (or `gat/narrative/`)

Use the `narrative.md` template (strip all `<!-- ... -->` comments and omit unused sections):

- **Narrative stays global**—do not split narrative files per milestone. Milestone docs reference the scoped beats they actually implement.
- **Layer 1 (`The Story in Plain Words`)**: 2–4 connected, readable paragraphs capturing the story, world, tensions, and journey as a whole. No subheadings, lists, or tables. When split into `gat/narrative/`, `story.md` holds this full Layer 1 overview (other split files only need Layer 1 when narrative prose helps).
- **Layer 2**: keep everything playable and scoped. Name how the player encounters story (dialogue, barks, environment, UI, quests). Do **not** write full screenplay-length scripts unless asked, and do **not** invent gameplay mechanics here (note them as dependencies for `overview.md` / `gat/systems/`).
- Only expand into `gat/narrative/` (`story.md`, `world.md`, `characters.md`, `quests.md`, `dialogue.md` — only the needed ones) if `gat/narrative.md` grows genuinely bulky (roughly > 250–300 lines). If already split, keep editing inside `gat/narrative/`. When splitting, remove the old flat file and run an `rg`/`grep` sweep across all of `gat/` to update every link pointing to `gat/narrative.md`.
- If updating existing docs, update Layer 1 and Layer 2 together.
- If `gat/overview.md` exists and the premise/tone shifted (or its `Story Hook` isn't linked yet), keep that 2–3 line `Story Hook` aligned and link `gat/narrative.md` (or `gat/narrative/story.md` if split).

## 4. Quiet Check & Hand Off

- Check silently against `gat/overview.md` and `gat/art.md`, and use `rg`/`grep` across `gat/systems/` and `gat/milestones/` (instead of opening every file) for tone, visual motifs, or renamed narrative terms. Report only real conflicts or newly implied gameplay systems.
- Summarize briefly what is locked, defaulted, or changed, and point to the natural next step (`$gat-brainstorm`, `$gat-milestone`, or `$gat-design`).
