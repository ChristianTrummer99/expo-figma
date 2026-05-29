# Design System Contract

The rules every `expo-figma` sub-workflow loads before running. These
make AI ↔ Figma ↔ Code deterministic across calls.

## The four parts

A working design system contract has four parts:

1. **Tokens with values** — single source of truth in `tokens.json`
   (DTCG format), bound to Figma variables and code constants. See
   `token-format.md`.
2. **Component mappings** — every shared component has a
   `.component.yaml` manifest co-located with its code, declaring
   Figma node ID + code path + variants + tokens used. The manifest
   is the abstracted source of truth. See manifest schema below.
3. **Naming conventions** — Figma component names match code component
   names 1:1. Variant property names match React prop names exactly.
   See `naming-conventions.md`.
4. **Atomic structure** — strict 5-tier (atom → molecule → organism →
   template → page) in both Figma pages and `/components/` folders.
   See `atomic-structure.md`.

## What this enables

- AI can read a Figma frame and resolve every node to a real component
  and a real set of tokens — no re-derivation each call.
- Pushing code → Figma is deterministic: tokens become variables,
  components become library instances, both keyed by manifest.
- Drift detection works: hash Figma state + code state, compare to
  manifest, surface mismatches.
- The whole pipeline is portable across repos because the contract
  travels with the skill.

## Hard rules (always enforced)

These are checked by validators and treated as gates, not warnings.

**Code rules**
- No hex literals in code outside `/design-system/`
- No px/pt literals outside `/design-system/` (use spacing tokens)
- No bespoke colors / fonts / shadows — only via `useTheme()` or
  imported tokens
- Every pressable component declares `accessibilityRole` and
  `accessibilityLabel`
- All generated code passes `tsc --noEmit` and ESLint

**Figma rules** (enforced at every Figma write — see `shared/figma-token-binding.md`)
- Every fill, stroke, and text color references a variable. **Raw values halt the workflow.**
- Every spacing, radius, size references a number variable. **Raw values halt the workflow.**
- Every typography token reference uses a registered text style (preferred) or a per-property variable binding. **Inline font sizes/families halt the workflow.**
- Every shadow uses a registered effect style (DTCG `$type: shadow` doesn't map to a variable; shadows are styles).
- Every component used is a library instance (no detached components)
- Component name in Figma = component name in code (PascalCase, 1:1)
- Variant property name in Figma maps to a React prop (manifest
  records the mapping)
- **After every Figma write batch**, the post-build audit defined in
  `shared/figma-token-binding.md` runs on the new subtree. The user
  never reviews a screenshot of a Figma artifact that hasn't passed
  the audit.

**Process rules**
- AI never creates a new shared component without asking the user
  (rule of three + always-ask; see `reuse-heuristic.md`)
- AI never creates a new token without proposing the value and asking
  the user (`token-format.md` → "Writing tokens")
- AI never silently overwrites a manifest — sync workflow gates that

## Component manifest schema

Every shared component has a manifest co-located with the code:
`<Component>.component.yaml`.

```yaml
name: Button              # PascalCase, matches Figma + code 1:1
atomic: atom              # atom | molecule | organism | template
atomic_intent: design-system  # design-system | feature-internal | legacy | illustration
                          # (see "atomic_intent" section below)
figma:
  node_id: '1234:5678'    # the Figma component-set node ID
                          # — '' (empty) is legal for one-screen organisms
                          #   that compose inline; pair with decomposition_note
  file: 'example-ds'       # Figma file slug
code:
  path: components/atoms/Button.tsx
  exports: [Button]
variants:                 # Figma variant property ↔ React prop mapping
  - prop: variant         # React prop name
    figma_property: Variant
    values: [primary, option, back, submit, secondary]
  - prop: appearance
    figma_property: Appearance
    values: [filled, outline]
  - prop: disabled
    figma_property: Disabled
    values: [true, false]
component_properties:     # NEW: Figma component-properties that don't drive variants
  - name: Disabled        # exposed name (Figma's actual storage key is suffixed)
    type: BOOLEAN         # BOOLEAN | TEXT | INSTANCE_SWAP
    default: false
    note: 'code applies opacity 0.5; not a variant axis to avoid matrix explosion'
slots:                    # children / instance-swap slots
  - prop: children
    figma_layer: Label
tokens_used:              # semantic tokens consumed by this component
  - semantic.color.action.primary
  - semantic.color.text.onAccent
  - semantic.spacing.m
  - semantic.radius.large
variant_specs:            # NEW: per-variant concrete visual specs for sync/drift
  primary:   { height: 56, padding: 16, radius: 12, fill: primary, text: buttonText, ... }
  option:    { height: auto, padding_h: 16, padding_v: 24, ..., selected: '2px primary border + bold text' }
  back:      { height: 44, padding_h: 16, radius: 0, fill: transparent, ... }
atomized_from:            # NEW: bespoke pattern this atom replaces (if any)
  factory: design-system/styles/fullWidthActionButton.ts
  callers_eligible_for_migration: 45
  status: 'co-existing — factory still in use; callers migrate one-by-one when touched'
sourced_from:             # NEW: visual-language search result (when no factory exists)
  file: components/organisms/SomeExistingPattern.tsx
  pattern: 'pill CTA — sourced via atomize-component visual-language-search'
workflow_history:         # NEW: telemetry of which workflow(s) created/modified this
  - { date: '2026-05-27', step: 'atomize-component', via: 'expo-figma chain-A' }
last_synced: '2026-05-25T10:30:00Z'
state_hash:               # for drift detection
  figma: a3f8...
  code: c91d...
decomposition_note: |     # NEW: rationale for non-default classification decisions
  Free-form text. Required when:
  - atomic_intent != design-system
  - figma.node_id is intentionally empty (one-screen organism — see
    design-screen/references/organism-decomposition.md)
  - The component was built via a non-standard path
```

The manifest is the abstracted source of truth that both Figma and
code reference. Sync workflows hash both sides and compare against
`state_hash` to detect drift.

### `atomic_intent` values

The structural `atomic` tier classification (atom/molecule/organism/
template) describes WHAT the component is. `atomic_intent` describes
WHY it exists and how it should be treated:

| Value | When to use | Implications |
|---|---|---|
| `design-system` | Reusable building block, intended to be discovered + composed by other features | Pushed to Figma; appears in the library; counted in design-system metrics |
| `feature-internal` | Structurally atomic/molecular but only used inside one feature; not meant for reuse | Has a manifest (for sync) but `figma.node_id` is typically empty; not pushed to the library as a discoverable asset |
| `legacy` | Exists but slated for replacement by a newer atom | Drives the audit workflow's "migrate to <NewName>" surfacing |
| `illustration` | One-off visual asset (large SVGs, hero images) that is structurally simple but not a reusable design-system unit | Excluded from atom counts; not pushed to Figma as a component |

Default if unspecified: `design-system`. Always set explicitly for
`feature-internal`, `legacy`, and `illustration` so downstream
workflows (push-system, design-screen, audit) classify correctly.

### `variant_specs` purpose

Captures the concrete per-variant visual contract that the code
implements. This is the discovery work that grounds future rebuilds
— sync workflows can detect when the code's rendering has drifted
from these specs, and a future agent rebuilding the Figma component
doesn't have to re-derive the spec from the .tsx source.

Always populate `variant_specs` when running `atomize-component` for
a component with 2+ variants. Skip for variant-less components.

### `atomized_from` vs `sourced_from`

Two distinct fields capturing different provenance:

- **`atomized_from`**: this atom was promoted from an existing
  style-factory or repeated pattern. Names the factory + caller count.
  Drives the `audit` workflow's "ripe-for-migration" surfacing.
- **`sourced_from`**: this atom's visual identity was drawn from an
  existing component (visual-language-search hit) but didn't replace
  a factory. Documents the visual lineage without implying migration
  work.

A component can have neither (built fresh), one, or rarely both.

## Loading order for sub-workflows

Sub-workflows always load these `shared/` files into context first:

1. `design-system-contract.md` (this file)
2. `token-format.md`
3. `naming-conventions.md`
4. `atomic-structure.md`
5. `reuse-heuristic.md`

Sub-workflow-specific context (specialists, templates) loads after
the shared set.
