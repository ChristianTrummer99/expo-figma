# Drift Classification

How `sync/workflow.md` Step 3 classifies each detected drift.
Loaded after `hash-computation.md` has produced the diff.

## The top-level classification matrix

| Last-known hash | Figma now | Code now | Classification |
|---|---|---|---|
| equal | unchanged | unchanged | NO-DRIFT (skip) |
| equal | changed | unchanged | FIGMA-ONLY |
| equal | unchanged | changed | CODE-ONLY |
| equal | changed | changed (different) | CONFLICT |
| equal | changed | changed (matching) | RECONVERGED (refresh state_hash; skip) |

## FIGMA-ONLY sub-classifications

### TOKEN-VALUE

A Figma variable's value changed; the same token in `tokens.json`
is unchanged. Most common case — designers tweak colors in Figma.

**Default proposal:** pull the new value into `tokens.json`,
regenerate `tokens.ts`, run validators on touched code.

**Auto-applicable?** YES, with user approval. The token's value
change propagates to every component using it.

### TOKEN-RENAMED-FIGMA

A Figma variable was renamed; the same token in `tokens.json`
has the old name. Rare.

**Default proposal:** route through `semantic-uplift` workflow,
which knows how to rename tokens across both sides. Show user
the rename map.

**Auto-applicable?** NO. Always asks for confirmation per token.

### COMPONENT-VISUAL

A component's visual properties changed in Figma (fills, strokes,
padding, radius, text styles) but the structure is the same. The
code component renders the old visual.

**Default proposal:** update the code's references to use the new
token bindings. If the change is JUST a token rebind (e.g., the
Figma component now uses `action.accent` instead of
`action.primary`), the code fix is small. If the change is a raw
value (contract violation in Figma), surface separately.

**Auto-applicable?** YES if the change is variable-rebinding only.
NO if the change is a raw value (the new value needs to become a
token first).

### COMPONENT-STRUCTURAL

A Figma component-set gained/lost/renamed a variant property,
slot, or component property. The code's prop signature no longer
matches.

**Default proposal:** delegate to `atomize-component`'s
"Adding a variant to an existing component" branch. Pass the
existing manifest + the new Figma structure as inputs.

**Auto-applicable?** NO. Structural changes require user review
(props are public API).

### COMPONENT-METADATA

Only the Figma component's description annotation changed. The
code doesn't usually need updating — but the manifest's
accessibility/behavior notes may need to be refreshed.

**Default proposal:** offer to update the manifest's
`accessibility` and `behavior` fields from the new annotation.

**Auto-applicable?** YES (low-risk; manifests-only update).

## CODE-ONLY sub-classifications

### TOKEN-CODE

A token was added/removed/value-changed in `tokens.json` but the
Figma variable wasn't updated. Usually happens after a manual
edit to `tokens.json` or a partial `setup` run.

**Default proposal:** push the new value to the Figma variable
(or create the variable if it doesn't exist).

**Auto-applicable?** YES if the variable already exists. NO if a
new variable needs to be created (the Figma collection might not
have a slot; user confirms).

### COMPONENT-CODE

A component's code was edited (new prop, removed prop, renamed
prop) but the Figma component-set is unchanged. Usually happens
during a refactor.

**Default proposal:** delegate to `push-system` targeted at the
single component. Update Figma's variant properties / slots to
match the new code shape.

**Auto-applicable?** NO. Props are visible to designers — they
should know about the change. Always asks.

### COMPONENT-CODE-REMOVED

The code file at `manifest.code.path` no longer exists (deleted
during a refactor) but the manifest still references it.

**Default proposal:** offer:
- Delete the manifest + the Figma component (full removal)
- Recreate the code file from the manifest's variants/slots (full
  recovery via `atomize-component` editing branch)
- Defer (keep both; assume user is mid-refactor)

**Auto-applicable?** NO. Always asks.

## CONFLICT sub-classifications

When both sides changed and to different end-states:

### CONFLICT-TOKEN-VALUE

Both Figma and code changed a token's value to different values.

**Default proposal:** show a 3-way diff (last-known | Figma now |
Code now) and ask user to pick one or enter a new value.

### CONFLICT-COMPONENT-VISUAL

Both Figma and code changed visual properties to different values.

**Default proposal:** show the per-property diff. User picks per
property or per-component which side wins.

### CONFLICT-COMPONENT-STRUCTURAL

Both Figma and code changed the component's variant set / slot
structure.

**Default proposal:** treat as a structural redesign. Recommend
the user pick a winner (probably the more recent change) and
delegate to atomize-component to bring the other side in line.

In rare cases the changes are compatible (Figma added variant
"ghost"; code added prop `tooltip: string`). The classifier can
detect this: walk both sides' changes, check for actual conflict
at the property level. If no conflict, treat as additive — both
changes get merged.

## RECONVERGED handling

Hash mismatch but the actual state is the same on both sides.
Causes:

- A round-trip happened (user pulled a Figma change, then a
  designer manually re-applied the same change on the other side)
- A non-canonical reordering changed the hash but not the meaning
  (rare — the hash function canonicalizes)

**Action:** refresh `state_hash.figma` and `state_hash.code` on
the manifest to the current values. Don't surface as a drift in
the report.

## Special cases

### Figma node deleted

A manifest has `figma.node_id` but the node no longer resolves in
Figma. Treated as a special drift: `FIGMA-NODE-MISSING`.

**Options:**
- Push to Figma (recreate from code via push-system targeted)
- Orphan the manifest (mark `figma.node_id` empty, leave code)
- Remove the manifest entirely

### Code file moved

The `code.path` no longer exists, but a file at a different path
matches the same component (e.g., same name, similar structure).

Detection: hash-walk all candidate `.tsx` files looking for one
whose hash MATCHES the manifest's `state_hash.code`. If found,
treat as `CODE-MOVED`. Proposal: update the manifest's path.

### Manifest with `figma.node_id` empty

The component has never been pushed. Not a drift — it's a pending
operation. Surface as `NEVER-PUSHED`:

> OrganismA (organisms/OrganismA) has no figma.node_id.
> Push to Figma now? (yes / defer)

### Tokens defined in Figma but not registered in figma.config.yaml.variables.collections[].tokens

These are "orphan" Figma variables — they exist in the file but
aren't tracked by the skill. Could be:

- User manually added them in Figma
- Created by a previous tool / migration
- Left over from deletions

Surface as `TOKEN-ORPHAN-FIGMA`:

> 4 orphan Figma variables found:
>   - <name 1>
>   - <name 2>
>
> Options per row: import into tokens.json / delete from Figma /
> ignore (keep but don't track)

## Sort order in the sync report

Group drifts by priority:

1. CONFLICT (most urgent — needs user judgment)
2. FIGMA-NODE-MISSING (broken state)
3. COMPONENT-STRUCTURAL (changes public API)
4. TOKEN-RENAMED-* (changes public API)
5. COMPONENT-VISUAL
6. TOKEN-VALUE
7. COMPONENT-METADATA
8. COMPONENT-CODE (lower because it's usually intentional and the
   user knows about it)
9. NEVER-PUSHED
10. ORPHAN-FIGMA

Within each category, sort alphabetically by name.

This puts the things requiring most thought at the top of the
report.
