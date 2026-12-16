# GAT Lite Workflow

Minimal game pre-production built for strong models, fast human review, and scaling from a 1-file prototype to 40–50+ systems. Write what defines taste, player experience, non-obvious rules, and boundaries; leave standard plumbing, code architecture, and implementation plans to downstream engineering (e.g., OpenSpec or Superpowers).

## Runtime & Language

- This package is self-contained inside `.agents/` (with shared files under `references/gat-lite/` and `assets/gat-lite/`). Resolve all linked references and templates relative to the current `SKILL.md`.
- Treat the directory containing `.agents/` as the repository root. Read and write project documents only under `gat/`.
- **Output language**: Write all generated `gat/` documents, Review Cards, and questions in the **user's conversation language** (translate template headings naturally when writing in a non-English language).
  - Keep short parsed tokens in **literal English** in every language so search and drift checks stay reliable: `M{N}`, `M{N}-S{K}`, `[M{N}]`, `[M{K} → M{N}]`, `planned`/`designing`/`ready`/`done`, `pending`, `New`/`Update`/`Remove`, and `Upcoming in M{N} (after M{K})`.
  - If you localize decision tags (`[Locked]`/`[Default]`/`[Open]`, e.g., `[已拍板]`/`[AI 暂定]`/`[待决定]`), pick one fixed trio on the first doc and reuse it verbatim project-wide.
- **Single-agent default**: Do reasoning, drafting, and editing directly in the main conversation so context, voice, and consistency stay intact. Only use subagents when the user asks or when reviewing/auditing a large batch (e.g., > 8 large docs at once)—never for routine drafting, hint extraction, or small 1–3 system milestones.
- **No engineering artifacts**: Never produce source code, pseudocode, software layer diagrams, code-level state machines / UML diagrams, event buses, API/I/O contracts, data schemas, file plans, coding task lists, binary assets, or test plans. (Describing player-visible phases such as attack wind-up/recovery or boss phases in plain words is encouraged.)

## Output Layout (Living `systems/` × Thin `milestones/`)

Separate **what each system currently IS** (`gat/systems/`) from **what a milestone builds and playtests** (`gat/milestones/`). Never duplicate `m1/<system>.md` and `m2/<system>.md`.

```text
gat/
  overview.md             # Global vision, plain-language read, look/feel, decisions, compact system table
  systems-map.md          # Optional: split from overview.md when > ~12 systems (canonical dependency graph)
  art.md                  # Optional: split from overview.md when global look/feel & audio grows large
  narrative.md            # Optional: global narrative (split into gat/narrative/ only when bulky)
  roadmap.md              # One-page milestone plan (sole owner of milestone status)
  systems/                # Living current truth — created just-in-time, 1 canonical path per system
    <system>.md           # Default: plain-language read + rules/numbers/look & feel + [M{N}] tags
    <system>/             # Upgrade to a folder only when adding data.md or art.md
      spec.md
      data.md             # Optional bulky catalog (with Milestone column)
      art.md              # Optional heavy visual/VFX doc (flagship art-heavy systems only)
  milestones/             # Thin horizontal slices — created just-in-time for active milestones only
    m1-<name>.md          # Plain-language read + playable steps (M1-S1…) + system delta table
```

## Two Loops & Fast-Track

1. `$gat-brainstorm [hint | discuss [topic]]` → creates/refines `gat/overview.md` (and `systems-map.md` / `art.md` if split).
   - **Fast-track exit**: For small games or early prototypes, the user may stop here and hand `gat/overview.md` directly to a coding agent for a one-shot prototype.
2. `$gat-milestone [focus]` → creates/revises `gat/roadmap.md`. Runs *before* detailed design and creates **no** `gat/milestones/m{N}-<name>.md` or `gat/systems/` files upfront.
3. `$gat-design [M{N}] [system | continue | audit] [focus]` → creates/updates the thin milestone slice `gat/milestones/m{N}-<name>.md` (with `M{N}-S1`, `M{N}-S2`, … playable steps) and creates/updates each touched system's living doc in `gat/systems/`, keeping neighboring systems synced.
4. **Downstream build & playtest** → the coding agent builds **one playable step at a time** and stops so the user can play and tune feel. Feedback flows back into `gat/systems/`, `gat/milestones/`, `gat/roadmap.md`, or `gat/overview.md`.
5. `$gat-story [hint | discuss [topic]]` → optional side-track producing `gat/narrative.md` (or `gat/narrative/`). Never blocks `M1` unless the game is story-first; run it whenever story matters.
6. `$gat-start` → inspect `gat/`, flag status drift, recommend the next step, and route playtest/engineering feedback to the smallest set of files to update.

## Naming & Single Source of Truth (SSOT)

- **IDs & filenames**: Always use `M1`, `M2`, `M3` (no leading zeros) and matching lowercase kebab-case `m1-<name>.md` (e.g., `m1-core-feel.md`). Name playable steps `M{N}-S1`, `M{N}-S2`, … Name system files lowercase kebab-case `gat/systems/<system>.md` (e.g., `combat.md`, `enemy-ai.md`).
- **System registry & dependency graph**: The **canonical** list and `Depends on` graph lives in `gat/overview.md`'s `Systems` table (or `gat/systems-map.md` once > ~12 systems) and wins on conflict. Reuse exact system names everywhere.
- **Milestone-level status** lives **only** in `gat/roadmap.md` (never store `done`/`ready` inside `gat/systems/*` or milestone headers):
  - `planned` — listed in `roadmap.md`; no `m{N}-<name>.md` on disk yet.
  - `designing` — `m{N}-<name>.md` exists, and at least one system row is still `pending`/`designing` or an `[Open]` blocker remains.
  - `ready` — `m{N}-<name>.md` exists, every system row is `ready`, and no `[Open]` blockers remain.
  - `done` — user confirmed the milestone is completed (never auto-set `done` just because design docs exist). **Whenever any skill marks `M{K}` `done`**, search `gat/systems/` (`rg`/`grep`) for `Upcoming in` previews referencing `(after M{K})` and prompt the user to promote them via `$gat-design M{N} <system>`.
- **Per-system design progress inside `M{N}`** lives **only** in `gat/milestones/m{N}-<name>.md`'s `Systems in This Milestone` table (`pending` | `designing` | `ready`).
- **Current system design** lives **only** in `gat/systems/<system>.md` (or `gat/systems/<system>/spec.md`). Never paste full system rules into `m{N}-<name>.md`—write only a 1–2 line delta summary and link to the system doc (`—` until the file exists on disk).
- **Decision status tags & `[Open]` blockers**:
  - `[Locked]` — explicitly chosen or approved by the user.
  - `[Default]` — sensible assumption filled in by the agent; accepted unless the user objects.
  - `[Open]` — genuine design call still waiting on the user.
  - Inside `gat/systems/`, attach the milestone: `[Locked · M2]`, `[Default · M1]`, `[Open · M2]`.
  - **What blocks `M{N}`**: Every `[Open]` in `m{N}-<name>.md` and every `[Open · M{N}]` in `M{N}`'s systems blocks `M{N}` from becoming `ready`. Tags for later milestones (`[Open · M{L}]` where `L > N`) do **not** block `M{N}`; if a choice is non-blocking, mark it `[Default]` instead.
- **Rename / retire a system**:
  - **Rename**: rename `gat/systems/<old>.md` (or `<old>/`) to `<new>`, then run a `rg`/`grep` sweep across all of `gat/` to update `Doc` links, `roadmap.md` `Systems`, `Depends on`, `Connections`, and prose references.
  - **Retire**: confirm first and check reverse dependents. If an earlier milestone `M{K}` listing the system is **not yet `done`**, defer deletion per the overlapping-milestones guard below (keep the file and system-map entry until `M{K}` completes). Otherwise, delete the system file/folder, remove it from the system map, keep historical milestones' and the retiring `M{N}`'s references in `roadmap.md` (exempt retired systems and `Action: Remove` rows from "missing from system map" checks), mark `Action: Remove` with `Doc: —` in `m{N}-<name>.md`, and update historical milestone `Doc` links to `— (retired in M{N})`.

## Binding Systems to Milestones (Per-Milestone Feature Sets)

A single system often grows across multiple milestones (`M1`, `M2`, `M4`). Keep its feature set unambiguous without duplicating files:

1. **Just-in-time detail**: Never write rules or numbers for future milestones early. Future features may appear *at most* as a 1-line name-only entry under `Planned Later (Not Designed Yet)`.
2. **Inline milestone tags on sub-features** (and per-system `art.md` sections if split):
   - New in `M1`: `` ### Light Attack `[M1]` ``
   - Updated later: `` ### Dash `[M1 → M2]` `` — always show **origin + latest change only** (never `[M1 → M2 → M3 → M5]`). Keep **only one** `- **Changed in M2**: ...` bullet (replacing any earlier one) and write **only the single current rule** underneath.
3. **Removed features**: Delete retired feature sections so dead rules never compete with live ones. Record the removal in `History` (`- M3: Removed ...`) and in `m3-<name>.md`'s delta column (git preserves prior snapshots).
4. **Data tables (`data.md`)**: Include a `Milestone` column (`M1`, `M2`, `M1 → M2`) on every catalog table so downstream agents know which rows belong to `M{N}`. When a row is retired, delete it and log the removal in `spec.md`'s `History` and `m{N}`'s delta column.
5. **`History`**: Keep one concise line per milestone that touched the system (append for a new milestone; update `M{N}`'s line when revising `M{N}`).
6. **Downstream filter rule**: Always keep the callout in `m{N}-<name>.md` telling downstream coding agents to implement **only** the sub-features and table rows tagged `M{N}` (including `→ M{N}` updates) **that belong to the current step** (deferring the rest of `M{N}` to later steps), **and remove** any features/rows listed as removed for `M{N}` **that belong to the current step** in `Systems in This Milestone` (and logged in `History`). When one system spans multiple steps, tag each delta item with its step (e.g., `(S2)`, `(S3)`). Treat tags `< M{N}` as existing context and ignore tags `> M{N}`.
7. **Overlapping milestones guard**: If an earlier milestone `M{K}` touches the same system and is **not yet `done`** in `roadmap.md`:
   - **Adding** a brand-new `[M{N}]` sub-feature or `data.md` row is safe (downstream building `M{K}` ignores tags `> M{K}`). Do **not** freeze Layer 1—Layer 2 tags govern build scope.
   - **Modifying or removing** an existing `M{K}` rule, `data.md` row, or the **entire system** would hide what `M{K}` needs: **warn the user**. Recommend finishing `M{K}` first. If they still want to overlap, **keep the existing heading tag unchanged** (do not bump to `→ M{N}`), keep `M{K}`'s active file/rule/row (and system-map entry) intact, and add a temporary callout `> Upcoming in M{N} (after M{K}): ...` (for deferred feature removal: `Remove this feature (keep for M{K}).`; for whole-system retirement: `Retire this entire system (keep for M{K}).` right under the system doc's title; for `data.md` rows: place the callout right below the table). Freeze Layer 1 centered on `M{K}` (plus one sentence mentioning `M{N}`) **only** while an `Upcoming` preview is held, and promote it once `M{K}` is marked `done`.

## Cross-System Sync (Scales to 40–50+ Systems)

Avoid `O(N²)` full pairwise audits on every edit. Instead, run a **Dependency-Neighbor Sync** (`O(degree)`) whenever writing or updating a system doc:

1. **Own doc**: Layer 1 ↔ Layer 2 sync, `[M{N}]` tags, `data.md` / `art.md` alignment (if split).
2. **Upstream**: `overview.md` (and `art.md` if split), relevant `narrative.md` (or `gat/narrative/`), and direct dependencies listed in `Depends on` / `Connections`.
3. **Downstream (reverse dependents)**: check existing systems that depend on this system. Open a reverse dependent in full **only** when the edit alters a shared rule, limit, or output (use `rg`/`grep` for internal tweaks; allow parallel read-only subagents if > 8 large docs).
4. **Active milestone slice**: sync the system's row (`Action`, 1–2 line delta, `Steps`, `Doc`, `Status`) and Layer 1 prose in `m{N}-<name>.md`; ensure no playable step depends on an unbuilt later step.
5. **Term rename sweep**: whenever a shared concept, resource, or term is renamed or removed, search (`rg`/`grep`) across `gat/` to update stale references across all files.
6. **Global promotion**: if a change alters a durable pillar, system boundary, dependency, or global decision, include the `overview.md` (or `systems-map.md`) update in the Review Card (or confirm before editing) rather than mutating it silently.

**Auto-fix boundary**: Quietly fix *only* broken links, renamed terms, and status/index sync—**never** rules or numbers—and confirm first if > 5 files would be modified. **Pause and surface a conflict** whenever a real design tension affects another system's intent. Never print a long checklist of passing checks. Use `$gat-design M{N} audit` for a full milestone-level check.

## Two-Layer Document Standard

Every major doc (`overview.md`, `milestone`, `system`, `narrative.md` / `gat/narrative/story.md`, and split `art.md`) has **exactly two layers** (plus at most a single-line hook under `# Title`—no extra `Summary` block above Layer 1). Pure index/catalog files (`systems-map.md`, `data.md`) skip Layer 1.

1. **Layer 1 — Plain-Language Overview (top)**: Connected, vivid paragraphs of continuous prose (or a brief story-like walkthrough of a real play session). **No subheadings, bullet lists, or tables inside Layer 1.** A human reviewer reading *only* Layer 1 must grasp the whole picture, feel, flow, and core trade-offs without mentally stitching fragments together.
2. **Layer 2 — Decisions & Exact Reference (below)**: Structured sections for precision—key decisions, non-obvious rules/edge cases, formulas (only when math exists), visual/audio feedback, playable steps, and defaults left to AI. Do not mechanically replay every sentence of Layer 1; pin down only what must stay unambiguous.

**Sync rule**: Whenever you edit Layer 2, **check** Layer 1 in the same edit and rewrite it whenever player experience, rules, scope, or narrative actually changed (pure `Doc` link, status, or cosmetic metadata edits do not require rewriting Layer 1). If a contradiction is ever discovered, Layer 2 is the binding commitment and Layer 1 is immediately rewritten to match.

## Writing Craft & Anti-Patterns

- **Audience**: A human game creator making calls, plus a downstream AI engineer honoring intent. Keep prose natural, crisp, and concrete.
- **Player-facing, not plumbing**: Organize by what the player does, sees, and feels (`movement`, `combat`, `shop`), not code modules (`input`, `state`, `save`, `analytics`) or architectural layers (`Foundation/Core/Feature/Presentation`).
- **Replace adjectives with moments**: Never leave "fun", "impactful", "smooth", "deep", "cozy", or "dark" unexplained—describe what the player sees, hears, chooses, or risks.
- **Design by exception**: Strong models know genre conventions. Specify only what defines this game's identity or is easy to guess wrong. Put routine numbers, curves, spacing, and placeholder art in **Left to AI Defaults** with brief qualitative guardrails.
- **No template-filling or noise**: Omit any optional section that doesn't apply. Strip all `<!-- ... -->` guidance comments before saving. Never paste glossary/guide tables, `Last Updated` boilerplate, or `Working Rules` sections into output docs.
- **No textbook name-dropping**: Apply good design judgment without citing framework jargon (e.g., MDA, SDT, Hick's Law, Kano Model) in documents.
- **Be honest about scope and tension**: Push back politely on vague ideas, overlapping system ownership, hidden contradictions, or bloated milestones.

## Human-in-the-Loop: Pre-Write Review Card

Before creating or making a non-trivial edit to any `gat/` file, show a compact **Review Card** (~10–18 lines, excluding embedded tables) in chat and wait for confirmation:

```markdown
**Review Card — <Doc or Action>**
- **In plain words**: <2–3 sentences describing what this delivers or changes>
- **Key calls**:
  - `[Locked]` <choice>
  - `[Default]` <choice> — <short reason>
  - `[Open]` <unresolved tension>
- **Files**: <create/update paths>
- **Needs your call**:
  1. <Question>? (Recommended: <option> — <why>)
  <!-- 1–3 questions max, or "None — reply OK to write." -->
```

Keep it easy to answer in one line (e.g., *"1B, 2A, rest OK"*). Use a structured choice UI only for a genuine 2–3 option decision. After saving, reply with a short summary of what changed (including any quiet mechanical syncs), remind the user that Layer 1 gives the quick full read, and state the concrete next step.

## Playable Steps & Stop Gate

Inside each `gat/milestones/m{N}-<name>.md`, split the milestone into **3–5 tiny, independently playable steps** (`M{N}-S1`, `M{N}-S2`, …; 1–2 for a tiny milestone; if > 6, consider splitting the milestone in `roadmap.md`). Each step is one small increment (e.g., *empty scene* → *movement & feel* → *core action & feedback* → *minimal win/lose loop*). For a **multi-step** `M1`, make `M1-S1` the barest runnable scene/window with placeholder visuals (no need to invent a fake `boot` or `input` system; a 1-step `M1` delivers the full tiny prototype); for `M2+`, reuse the existing running game.

## Split-on-Demand Rules

Start with the fewest files possible and split only when a doc becomes awkward to scan (roughly > 250–300 lines) or accumulates bulky repetitive entries. **Whenever a split removes a flat file, run an `rg`/`grep` sweep across all of `gat/`** to update every link pointing to the deleted path (including historical `m{K}` docs, `overview.md`, and `systems/`):

- `gat/overview.md` → extract `gat/systems-map.md` when > ~12 systems (columns: `Domain | System | What it gives the player | Depends on | Priority | Doc`), and/or `gat/art.md` when global look, feel & audio grows large. Remove the moved table/details from `overview.md` and leave a link.
- `gat/narrative.md` → expand into `gat/narrative/` (`story.md`, `world.md`, `characters.md`, `quests.md`, `dialogue.md` — only the needed ones) only for story-heavy games. `story.md` holds the full Layer 1 overview (other split files only need Layer 1 when narrative prose helps). Remove the old flat file and sweep links.
- `gat/systems/<system>.md` → move to `gat/systems/<system>/spec.md` + `data.md` (bulky catalogs) and/or + `art.md` (flagship art-heavy systems only, using the Two-Layer standard and `[M{N}]` tags). Remove the old flat file, keep writing `spec.md` on future edits, link child files from `spec.md`, and sweep all `gat/` links.
