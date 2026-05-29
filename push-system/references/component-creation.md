# Component Creation Reference

Detailed algorithm for creating Figma components from code component
manifests. Loaded by `push-system/workflow.md` Step 4.

## Per-component procedure

For each `*.component.yaml` in the consuming repo:

### 1. Read the manifest

Parse the YAML. Expect:

- `name`, `atomic`, `figma.node_id`, `figma.file`
- `code.path`, `code.exports`
- `variants[]`, `slots[]`, `tokens_used[]`
- `state_hash`, `last_synced`

### 2. Determine target Figma page

Use `figma.config.yaml.pages.ids[<atomic>]`:

```
manifest.atomic         pages.ids key
─────────────────       ────────────────
atom                    atoms
molecule                molecules
organism                organisms
template                templates
```

If the page ID is missing in `figma.config.yaml`: error. The user
either skipped `setup` Step 9 or the file structure has drifted —
direct them to re-run `setup`.

### 3. Decide create vs. update vs. skip

```
if manifest.figma.node_id is empty:
  → CREATE (no node exists yet)
else if node ID doesn't resolve in Figma:
  → CREATE (node was deleted in Figma)
  warn user that the previous node is gone
else if state_hash.code matches current file content:
  → SKIP (already up to date)
else:
  → UPDATE (code changed since last push)
```

### 4. Read the code to extract structure

Read `code.path` (the `.tsx` file). Pull out:

- The JSX return tree (for visual structure)
- The default export's props interface (sanity-check variants
  against manifest)
- The style sheet (for spacing/radius/color cues — these map to
  variable bindings)
- Any `accessibilityRole`, `accessibilityLabel` props (for
  annotations)

The skill doesn't need to render the JSX visually; it just needs
enough cues to set up the right Figma node structure
(auto-layout direction, padding, etc.).

### 5. Call `figma-generate-library`

Load `figma:figma-generate-library` (it's a prerequisite skill).
Hand it:

```
Inputs:
  - target file key (from figma.config.yaml.file.key)
  - target page id (from step 2)
  - component name (manifest.name)
  - variants (manifest.variants)
  - slots (manifest.slots)
  - code reference (path + relevant excerpt)
  - variable bindings map:
      for each token in manifest.tokens_used:
        token DTCG path → figma variable id (from
        figma.config.yaml.variables.collections[].tokens lookup)
  - shadow effect style ids (if applicable)
```

`figma-generate-library` will:

- Create a component-set if not exists; or find the existing one
  by name + page
- Create one variant frame per cartesian product of variant values
- Apply auto-layout based on JSX structure cues
- Set fills, strokes, padding, radius using the variable bindings
  (NOT raw values)
- Apply effect styles for shadows
- Wire instance-swap properties for slots (if a slot points to
  another atom, e.g. FormField → Input)

The skill returns the new/updated `componentSetId`.

### 6. Update manifest

Write back to the manifest:

```yaml
figma:
  node_id: <componentSetId from step 5>
  file: <slug from figma.config.yaml>

last_synced: <ISO timestamp>

state_hash:
  figma: <hash of relevant figma node properties — see below>
  code: <hash of code.path file contents>
```

### 7. Compute state hashes

The Figma hash is a SHA-256 of the relevant component-set properties
serialized as canonical JSON:

```
{
  name: <componentSet.name>,
  variants: [{ key: prop, values: [...] }, ...],
  fills: <flattened fill descriptors>,
  strokes: <flattened stroke descriptors>,
  effects: <effect style references>,
  bound_variables: <map of property → variableId>,
}
```

The code hash is SHA-256 of the `code.path` file contents (raw
UTF-8 bytes).

Both hashes are what `sync` later reads to detect drift.

## Creation order across components

Push components in this order:

1. All atoms
2. All molecules
3. All organisms
4. All templates

Reason: molecules embed atoms via instance-swap. The atom's
`componentSetId` must exist before the molecule can reference it.

The skill also tracks a within-tier dependency graph: if
component A's manifest declares a slot that swaps to component B,
B must be pushed before A. Topo-sort within each tier.

## Variant property naming in Figma

Manifest format:

```yaml
variants:
  - prop: variant
    figma_property: Variant
    values: [primary, option, back, submit, secondary]
  - prop: disabled
    figma_property: Disabled
    values: [true, false]
```

In Figma:
- Variant property name = `figma_property` (Title Case is the
  Figma convention)
- Variant property values = exact strings from `values` (lowercase
  for enums; `True`/`False` for booleans — Figma's convention)

When `figma-generate-library` creates the component-set, it uses
the `figma_property` and `values` from the manifest verbatim.

## Slot handling

```yaml
slots:
  - prop: children
    figma_layer: Label
  - prop: icon
    figma_layer: Icon
```

For each slot, the skill creates a layer inside the component at
the named position. If the slot has an `instance_swap_target`
(pointing to another component-set, e.g. `figma_layer: Icon,
instance_swap: components/atoms/Icon`):

- Create the layer as an INSTANCE node
- Set its master to the target component-set
- Expose the instance via the variant set's
  `componentPropertyDefinitions` so consumers can swap

If a slot doesn't have `instance_swap_target`, it's a layout slot
— just create a frame/text node at the named position.

## Annotation handling

Manifests can record `accessibility` and `behavior` notes that
should surface in the Figma component description:

```yaml
accessibility:
  role: button
  label: 'derived from {label} prop'
  keyboard:
    Enter: triggers onPress
    Space: triggers onPress
behavior:
  - 'haptic feedback on press (Light impact)'
  - 'scale to 0.95 on press in, spring back on release'
rn_notes:
  - 'uses TouchableOpacity, not Pressable (legacy)'
```

These get serialized as a markdown block in the component's
description field on the Figma side:

```markdown
## Accessibility
- Role: button
- Label: derived from {label} prop
- Keyboard: Enter/Space triggers onPress

## Behavior
- Haptic feedback on press (Light impact)
- Scale to 0.95 on press in, spring back on release

## RN Notes
- Uses TouchableOpacity, not Pressable (legacy)
```

The setup workflow's manifest generation doesn't auto-populate
these fields (it just leaves them empty). They're filled in by
`atomize-component` later or by the user manually.

## Conflict handling

If a component-set already exists in Figma with the same name but
on a different page (e.g., user moved it manually):

- Surface to user
- Ask: move-back (use the manifest's atomic page) / keep-Figma
  (update the manifest's `atomic` to match Figma's page)
- Default: ask, never auto-resolve

If a variant property name in Figma differs from the manifest
(e.g., Figma has `Type`, manifest has `Variant`):

- Surface; ask user which is authoritative
- Don't auto-rename

## When a component has no manifest

Skip it. `push-system` only pushes components with manifests. If
the user wants to push a manifest-less component, they need to:

1. Generate the manifest via `setup` (re-run, which detects new
   `.tsx` files), OR
2. Hand-write the manifest, OR
3. Use `atomize-component` to create the component AND its manifest
   from scratch (the future inverse-direction workflow)

## What this workflow does NOT do

- Does not create components in Figma from a description (that's
  `atomize-component`)
- Does not auto-name variants for the user (manifest is authoritative)
- Does not handle component DELETION in Figma (surfaces orphans
  but never deletes)
- Does not render the component visually pixel-perfect — it
  produces a correctly-structured component-set with bound
  variables; visual fidelity comes from designers iterating in Figma
