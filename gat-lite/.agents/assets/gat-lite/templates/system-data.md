# Data: <System Name>

> <!-- One sentence: what concrete entries live here for `<system>`. -->

<!-- Author guidance (strip all HTML comments and omit unused sections before saving).
Write in the user's conversation language and translate headings naturally.
Only create `gat/systems/<system>/data.md` when concrete entries would clutter `spec.md`.
Tag every row with the `Milestone` that introduces or last updates it (e.g., `M1`, `M2`, `M1 → M2`).
When a row is retired, delete it and log the removal in `spec.md`'s History and `m<N>`'s delta column.
If editing/removing a row while an earlier `M<K>` is not yet `done`, keep `M<K>`'s row intact and
place `> Upcoming in M<N> (after M<K>): ...` directly below the table. -->

## <Catalog Name>

<!-- Include only columns a designer/player actually cares about, with units where helpful.
Tag `[Locked]` or `[Default]` in Notes when useful. -->

| Name | Milestone | Role / feel | <!-- Param 1 --> | <!-- Param 2 --> | Notes |
|---|---|---|---|---|---|
| <!-- e.g., Training Dummy --> | `M1` | <!-- stationary target for hit feel --> | <!-- ∞ HP --> | <!-- 0 dmg --> | <!-- placeholder --> |
| <!-- e.g., Rust Hound --> | `M2` | <!-- fast chaser that punishes standing still --> | <!-- 30 HP --> | <!-- 10 dmg --> | <!-- optional --> |

### Special Case: <Name> `[M2]`

<!-- Omit unless a boss or unique entry needs behavior or visual notes beyond a table row. -->

- **Behavior**: <!-- ... -->
- **Visual / audio cue**: <!-- ... -->

## Ordering & Pacing

<!-- Omit unless wave order, encounter grouping, or progression sequence matters. Tag milestones. -->

- <!-- e.g., `[M2]` Wave 1: 2 Rust Hounds; Wave 2: 2 Rust Hounds + 1 Shield Knight -->
