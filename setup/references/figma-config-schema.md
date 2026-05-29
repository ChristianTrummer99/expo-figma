# figma.config.yaml Schema Reference

The schema for `/design-system/figma.config.yaml` — the per-repo
registry of Figma file metadata, page mappings, and variable
collections. Loaded by `setup/workflow.md` Step 7 and updated by
later sub-workflows.

## Purpose

This file tells the skill:

- Which Figma file backs this repo
- Where (which page) to put each atomic tier
- Which Figma variable collections hold which token types
- Which Figma components are registered (and at what node IDs)

It's the bridge between the repo's `tokens.json` + `*.component.yaml`
files and the Figma MCP server.

## Schema

```yaml
# /design-system/figma.config.yaml

# REQUIRED — set by setup
file:
  key:  <figma file key, from URL>
  url:  https://www.figma.com/file/<key>/<name>
  slug: <repo-name>-ds      # lowercase kebab-case, used in manifests
  name: <repo display name> - Design System
  created: <ISO date>
  created_by: expo-figma:setup

# REQUIRED — set by setup. Maps atomic tier names to Figma page names.
pages:
  foundations: '0. Foundations'
  atoms:       '1. Atoms'
  molecules:   '2. Molecules'
  organisms:   '3. Organisms'
  templates:   '4. Templates'
  pages:       '5. Pages'

# REQUIRED — set by setup, updated by push-system.
# One entry per Figma variable collection.
variables:
  collections:
    - name: Color
      figma_collection_id: ''   # populated by push-system
      modes: [light]            # add 'dark' when wired
      tokens:                   # populated by push-system
        # path-from-tokens.json → figma variable name
        # 'primitive.color.coral.500': 'primitive/color/coral/500'

    - name: Spacing
      figma_collection_id: ''
      modes: [default]
      tokens: {}

    - name: Radius
      figma_collection_id: ''
      modes: [default]
      tokens: {}

    - name: Typography
      figma_collection_id: ''
      modes: [default]
      tokens: {}

    - name: Shadow
      figma_collection_id: ''
      modes: [default]
      tokens: {}

    - name: Motion
      figma_collection_id: ''
      modes: [default]
      tokens: {}

# REQUIRED — set by setup. Records migration decisions so re-runs are
# idempotent and other sub-workflows can read what happened.
tokens:
  migration:
    last_migration_at: <ISO timestamp>
    source_files:                # files identified at migration time
      - constants/Theme.ts
      - design-system/tokens/primitives.ts
      - design-system/tokens/spacing.ts
      - design-system/tokens/radius.ts
      - design-system/tokens/typography.ts
      - design-system/tokens/shadows.ts
      - design-system/tokens/motion.ts
      - design-system/theme/light.ts
    source_hashes:               # for diff detection on re-run
      'constants/Theme.ts': '<sha256>'
      # ...
    primitives_lifted: []        # values promoted from semantic → primitive
      # - hex: '#F45925'
      #   name: primitive.color.coral.500
      #   promoted_from: [LightTheme.primary, LightTheme.primaryAccent]
    type_inferences: {}          # $type decisions per source path
      # 'design-system/tokens/motion.ts:Springs.pressScale': 'object+extensions'
    renames: {}                  # source path → DTCG path renames
      # 'Palette.blue.iosLight': 'primitive.color.blue.ios.light'
    semantic_aliases_added: []   # promotions made in Step 6
      # - primitive: primitive.spacing.16
      #   semantic: semantic.spacing.m
      #   was_used_in: [Button.tsx, Card.tsx, ...]
    unresolved_violations: []    # contract violations user declined to fix
    dark_mode_pending: false     # set true if theme/dark.ts existed at migration

    # Atomic-reorg first-class deferral support
    # (when user defers Step 5 of setup)
    atomic_reorg:
      status: applied | pending | partial   # 'applied' = reorg done; 'pending' = deferred; 'partial' = some moved, some not
      proposed_at: <ISO>          # when the mapping was generated
      applied_at: <ISO>           # when reorg was completed (if applied)
      broader_scope_scanned: true | false  # did inventory cover /lib /hooks beyond /components
      mapping: []                 # see schema example below
        # - from: components/Button.tsx
        #   to:   components/atoms/Button.tsx
        #   tier: atom
        #   confidence: high | medium | low
        #   reason: 'composes only RN primitives'
        #   applied: false        # gets flipped to true after move
      unclassified: []            # files agent couldn't tier — user must decide
        # - path: lib/vshape/VShape.tsx
        #   reason: 'data-coupled but no other clues; could be molecule or organism'

    # Backward-compat aliases preserved in tokens.ts
    backward_compat_aliases: []
      # - export: LightModeColors
      #   canonical: LightTheme
      #   historical_use_sites: 47

    # Style factories that had 0 call sites at migration time
    dead_factories: []
      # - createSheetStyles

# REQUIRED — set by setup, updated by push-system + atomize-component.
# Manifest-keyed registry. Source of truth still lives in the per-
# component *.component.yaml files; this is a denormalized index for
# fast lookup.
components:
  registered: 0       # count
  # When push-system or atomize-component runs, it adds entries:
  # entries:
  #   Button:
  #     atomic: atom
  #     manifest_path: components/atoms/Button.component.yaml
  #     figma_node_id: '1234:5678'
  #     last_synced: '2026-05-26T10:30:00Z'

# OPTIONAL — settings the user may tune
settings:
  promotion_threshold: 2        # learnings → shared/ after N occurrences
  reuse_threshold: 3            # rule of three
  ask_before_token_create: true # never auto-create tokens
  ask_before_component_create: true
  default_appearance: filled    # Button default
```

## Field rules

### `file.slug`

Lowercase kebab-case, no whitespace, no special chars except `-`.
Derived from `package.json` `name` field:

- `"Example Repo"` → slug `example-ds`
- `"@org/my-app"` → slug `my-app-ds` (strip scope)
- `"my_app"` → slug `my-app-ds` (underscore → hyphen)

Used in `*.component.yaml` `figma.file` field so manifests know which
Figma file they belong to. Stable across renames — pick once, never
change without a sync pass.

### `pages`

The keys are fixed: `foundations | atoms | molecules | organisms |
templates | pages`. The values are the Figma page name strings.

The default naming uses `<n>. <Tier>` (`'0. Foundations'`, etc.) for
sort order. If the user has different conventions, they can change
the values — the skill always references pages by key, not by name.

### `variables.collections`

One collection per token domain. Names are fixed: `Color`, `Spacing`,
`Radius`, `Typography`, `Shadow`, `Motion`. Setup creates the entries
with empty `figma_collection_id` and `tokens: {}`. Push-system fills
both in.

Setup may add additional empty collections if `tokens.json` has
domains beyond the six above (rare). Don't remove a collection
without coordinating with push-system.

### `variables.collections[].modes`

For Color, this starts at `[light]`. When dark mode wires up (Phase 7),
add `'dark'` — push-system will provision the second mode in Figma
and bind dark values.

For other domains (Spacing, Radius, etc.), `[default]` is the only
mode, since spacing values don't change between light and dark.

### `components`

The `components` field is initially `{ registered: 0 }`. Push-system
appends `entries:` mapping component name → registry data. The per-
component manifest (`.component.yaml`) remains the source of truth;
this is just a denormalized lookup.

### `settings`

User-tunable knobs. Setup writes the defaults. If the user has
preferences (e.g., `reuse_threshold: 5`), they can hand-edit. The
skill reads these on every invocation.

## Validation rules

`manifest-consistency` validator (Phase 2) checks that:

1. `file.key` is non-empty and resolvable via Figma MCP
2. `pages` has all six required keys
3. Every component in `components.entries` (when populated) has a
   matching `.component.yaml` file on disk
4. Every `.component.yaml` in the repo with a non-empty
   `figma.node_id` has a matching entry in `components.entries`

Drift between `figma.config.yaml` and on-disk manifests is surfaced
by the `sync` workflow.

## What goes in this file vs. per-component manifests

| Lives in `figma.config.yaml` | Lives in `<Component>.component.yaml` |
|---|---|
| Figma file key, URL, slug | Per-component Figma node ID |
| Page name mapping | Atomic tier |
| Variable collection IDs | Per-component variants + slots |
| User settings | Per-component tokens_used |
| Component registry (denormalized) | Per-component state_hash |

Rule of thumb: anything that's repo-wide goes here; anything per-
component goes in the per-component manifest.

## Sample populated config (post-push-system)

For reference, what this looks like after `push-system` runs:

```yaml
file:
  key: 'aBcDeFgHiJ123'
  url: https://www.figma.com/file/aBcDeFgHiJ123/Example---Design-System
  slug: example-ds
  name: Example - Design System
  created: '2026-05-26'
  created_by: expo-figma:setup

pages:
  foundations: '0. Foundations'
  atoms:       '1. Atoms'
  molecules:   '2. Molecules'
  organisms:   '3. Organisms'
  templates:   '4. Templates'
  pages:       '5. Pages'

variables:
  collections:
    - name: Color
      figma_collection_id: 'VariableCollectionId:1:2'
      modes: [light]
      tokens:
        'primitive.color.coral.500': 'primitive/color/coral/500'
        'primitive.color.neutral.0': 'primitive/color/neutral/0'
        'semantic.color.action.primary': 'semantic/color/action/primary'
        # ... 145 more
    - name: Spacing
      figma_collection_id: 'VariableCollectionId:1:3'
      modes: [default]
      tokens:
        'primitive.spacing.4': 'primitive/spacing/4'
        # ...
    # ... 4 more collections

components:
  registered: 42
  entries:
    Button:
      atomic: atom
      manifest_path: components/atoms/Button.component.yaml
      figma_node_id: '4:128'
      last_synced: '2026-05-26T10:30:00Z'
    FormField:
      atomic: molecule
      manifest_path: components/molecules/FormField.component.yaml
      figma_node_id: '4:256'
      last_synced: '2026-05-26T10:30:00Z'
    # ... 40 more

settings:
  promotion_threshold: 2
  reuse_threshold: 3
  ask_before_token_create: true
  ask_before_component_create: true
  default_appearance: filled
```
