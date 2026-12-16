---
name: gat-brainstorm
description: Draft or refine a game concept, visual/audio direction, player-facing system map with dependencies, and key global decisions into gat/overview.md (and gat/systems-map.md / gat/art.md when large), or hold a discussion-only brainstorm.
---

# GAT Brainstorm

Read [workflow.md](../../references/gat-lite/workflow.md) and [overview.md template](../../assets/gat-lite/templates/overview.md). Follow all runtime, language, Two-Layer, writing-craft, and Review Card rules in `workflow.md`.

Also read existing `gat/overview.md`, `gat/systems-map.md`, and `gat/art.md` if present (plus `gat/roadmap.md` and `gat/narrative.md` or `gat/narrative/story.md` briefly so revisions stay consistent). Never re-ask anything already answered in those files.

## 1. Resolve Mode

- Argument **starts with** `discuss` (e.g., `discuss` or `discuss combat loop`) → **`discuss` mode** (explore only; write **no** files).
- Otherwise (`[hint]` or empty) → **`draft` mode** (create or update `gat/overview.md`).

## 2. Run the Conversation

### `discuss` mode (slow, open-ended)
- Ask **one** focused question at a time, with a brief recommended answer.
- Follow the user's energy (starting from the optional topic if provided); do not march through a rigid checklist.
- Drill into vague adjectives (*"fun"*, *"impactful"*, *"cozy"*) and reference shortcuts (*"like Hades"*) until they turn into concrete player actions, choices, stakes, or sensory cues.
- When a system is proposed, clarify its boundary (*what does it NOT own?*).
- Point out tensions directly and resolve them. When stopping, summarize settled vs. open items and suggest `$gat-brainstorm` (without `discuss`) when ready to write.

### `draft` mode (draft-first, fast)
- **If the user gave a hint, or `gat/overview.md` already exists**: synthesize a coherent proposal immediately instead of running a long interview. Fill routine gaps with sensible `[Default]` choices, and show a **Review Card** plus **1–3 highest-leverage questions** (or none for a small tweak) that genuinely swing the game (e.g., core verb/feel, distinctive hook, scope/first playable goal, visual/audio mood, system boundaries, or a real design tension). Give a recommended option for each.
- **If there is no hint and no `gat/overview.md`**: ask 1–2 quick starter questions first (what kind of game/feeling they want, or a reference point). Do not invent a game out of thin air.
- If the user wants to slow down and unpack one topic, switch temporarily to single-question drilling, then present the updated **Review Card**.
- Wait for user confirmation before writing.

Apply core lenses naturally (never dump as a checklist or cite framework jargon): player fantasy & core verb, short & session loop, risk/reward & failure, clear non-overlapping system boundaries, visual identity & readability (including without color alone), audio/motion feel, scope & non-goals, and whether story matters now.

## 3. Write `gat/overview.md` (and optional split files)

Use the `overview.md` template (strip all `<!-- ... -->` comments and omit unused sections):

- **Layer 1 (`The Game in Plain Words`)**: 2–4 vivid, connected paragraphs walking through a real play session so a human reader grasps the entire game without piecing together the sections below. No subheadings, lists, or tables.
- **Layer 2**:
  - Keep **Systems** strictly player-facing (`movement`, `combat`, `shop`, …—never `input`, `state`, `save`, `analytics`, or architecture layers) with concise `Depends on` entries. If the game has **more than ~12 systems** (or `gat/systems-map.md` already exists), place the table in `gat/systems-map.md` with a player-facing `Domain` column (`Core` / `Combat` / `World` / `Progression` / `UI`, etc.), remove the table from `overview.md`, and leave a link. Preserve existing `Doc` links when revising.
  - Keep **Look, Feel & Audio** concrete and concise (extract global look, feel & audio to `gat/art.md` using the Two-Layer standard only if it grows large, removing the moved details from `overview.md` and leaving a link).
  - Record durable choices and rejected alternatives in **Key Decisions** with `[Locked]` / `[Default]` / `[Open]`.
  - Include **Left to AI Defaults** when the user plans to hand `overview.md` straight to a coding agent for a prototype.
  - Omit **Story Hook** for abstract games; if `gat/narrative.md` (or `gat/narrative/`) already exists, link it instead of duplicating lore.
- If renaming or retiring an existing system, follow the **Rename / retire a system** rule in `workflow.md` (after confirming in the Review Card).
- If updating existing files, update Layer 1 and Layer 2 together so they never drift.

## 4. Quiet Check & Hand Off

- Check silently against `gat/roadmap.md` and `gat/narrative.md` (or `gat/narrative/`), and use `rg`/`grep` across `gat/systems/` and `gat/milestones/` (instead of opening every file) whenever a term, system, or shared constraint changed. Report only real conflicts or docs made stale by this change.
- Reply with a short summary of what is locked, defaulted, or changed, and invite the user to skim *The Game in Plain Words* for the quick full read.
- Offer clear next steps:
  - **Fast-track**: hand `gat/overview.md` straight to a coding agent for a one-shot prototype.
  - **Staged**: run `$gat-milestone` to plan milestones.
  - **Optional**: run `$gat-story` if narrative matters now.
