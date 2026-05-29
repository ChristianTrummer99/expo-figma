# Manifest Resolution

How to turn a Figma node into a code import. Loaded by
`implement-screen/workflow.md` Step 4.

## Goals

For every component instance in the Figma frame, produce:

```
{
  figma_node_id: '123:456',
  figma_main_component_id: '4:128',
  figma_variant_props: { Variant: 'primary', Disabled: 'false' },

  resolved: true,
  resolution_strategy: 'manifest-by-node-id',
  confidence: 'high',

  code_path: 'components/atoms/Button.tsx',
  code_import: "import { Button } from '@/components/atoms/Button'",
  code_invocation: '<Button variant="primary" disabled={false}>{label}</Button>',
}
```

This becomes a lookup table the main agent uses during code
generation in Step 7.

## Resolution strategies (in priority order)

### 1. By node ID (highest confidence)

Walk every `*.component.yaml` in the consuming repo. If
`figma.node_id` exactly matches the instance's `mainComponent.id`,
that's the match. Read the manifest, build the resolution record.

This is the canonical path. If `push-system` ran on the consuming
repo, most/all components should match here.

#### What `figma.node_id` stores: the component-SET ID

Manifests store the COMPONENT-SET node ID (the parent that holds all
variant frames), NOT a specific variant's node ID. When the Figma
MCP returns `instance.mainComponent`, that field points to a VARIANT
frame (not the set). To match:

```
candidateId = instance.mainComponent.id
if instance.mainComponent.parent && instance.mainComponent.parent.type === 'COMPONENT_SET':
  candidateId = instance.mainComponent.parent.id  // promote to the set ID
findManifestByNodeId(candidateId)
```

This is what push-system writes (the set ID, not the variant). If
a manifest was hand-edited to a variant ID by mistake, the match
will fail silently — surface as a warning and direct user to
`push-system` to refresh.

### 2. By name (medium confidence)

If no node-ID match, fall back to matching by component name:

- Instance's `mainComponent.name` = `Button`
- Search `*.component.yaml` for `name: Button`

Surface as medium-confidence — there's a chance the name match is
spurious (two different `Button`s) or that the Figma component
drifted from its mapped manifest.

Records a warning that push-system should be re-run:

> Resolved Button by name (no node-ID match). Run
> expo-figma:push-system to refresh manifest mappings.

### 3. By visual structure (low confidence, last resort)

If neither node ID nor name matches, the instance might be from
an OLDER version of a component (e.g., user duplicated a component
and edited it in Figma). The resolver could try to match by
structural similarity (variant property names + slot layer names)
but this is unreliable.

Default behavior: don't try structural matching. Surface as
"unresolved" and let the user decide.

## Per-instance resolution algorithm

```
for instance in frame.componentInstances:
  // 1. Try node ID
  manifest = findManifestByFigmaNodeId(instance.mainComponent.id)
  if manifest:
    return resolve(instance, manifest, strategy='node-id', confidence='high')

  // 2. Try name
  manifest = findManifestByName(instance.mainComponent.name)
  if manifest:
    warn("name-based fallback for ${instance.mainComponent.name}")
    return resolve(instance, manifest, strategy='name', confidence='medium')

  // 3. Surface as unresolved
  return {
    figma_node_id: instance.id,
    resolved: false,
    candidates: searchSimilarManifests(instance),
    user_decision_needed: true,
  }
```

## Variant prop translation

When a manifest is found, translate Figma variant properties to
React props using the manifest's variant declaration:

```yaml
# Manifest snippet
variants:
  - prop: variant
    figma_property: Variant
    values: [primary, option, back, submit, secondary]
  - prop: disabled
    figma_property: Disabled
    values: [true, false]
```

Figma instance with `Variant=primary, Disabled=false` →
React props `variant="primary" disabled={false}`.

For boolean variants: convert string `'true'`/`'false'` to actual
booleans (so `disabled` becomes a JSX `disabled={false}`, not
`disabled="false"`).

For enum variants: keep as string literals (`variant="primary"`).

## Slot resolution

When the manifest declares slots:

```yaml
slots:
  - prop: children
    figma_layer: Label
  - prop: leadingIcon
    figma_layer: Icon
```

For each slot:
- Find the matching figma_layer inside the instance
- Read its content:
  - Text node → string literal (`label="Submit"`)
  - Instance node → recursively resolve as a nested component
  - Vector / icon → either map to an icon-name prop OR a JSX
    expression with the icon component

Slot resolution is recursive: a slot containing a Component
instance triggers another resolve call.

## Text node resolution

Text nodes that AREN'T in a slot become standalone text in the
generated code. Resolve them to a `TextStyles.*` token:

1. Read the text node's font properties (family, size, weight,
   lineHeight)
2. Walk `semantic.text.*` in `tokens.json`; find the entry that
   matches all four
3. If exact match: use the token (e.g., `TextStyles.bodyM`)
4. If close but not exact: surface as a near-match. Ask user
   whether to use the closest token or create a new one
5. If no match: propose a new text style token via the
   atomize-component token flow

## Color resolution

For each fill/stroke/text color on a node:

1. If the Figma node has a `boundVariables[fills][0]` reference:
   - The reference is a Figma variable ID
   - Look up the variable name (e.g., `semantic/color/text/primary`)
   - Convert slashes to dots → `semantic.color.text.primary`
   - That's the code path: `colors.text.primary` (via useTheme)
2. If the Figma node has a raw color (no variable binding):
   - This is a contract violation in the Figma file
   - Log to `learnings/<date>-contract-violation-fig-color.md`
   - Find the **nearest token** in `tokens.json` by value (see
     algorithm below)
   - Emit the code with the nearest token + a `// TODO: bind in Figma` comment
   - Surface to user in the final report

### "Nearest token" algorithm (colors)

To find the nearest color token to a raw Figma color:

1. Convert the Figma color (sRGB float 0–1) to a hex string.
2. For each `$type: color` token in `tokens.json`, parse the value
   to RGB.
3. For each candidate, compute the CIE76 ΔE distance:
   - Convert both colors sRGB → CIELAB (use the standard D65
     illuminant)
   - ΔE = sqrt((L1−L2)² + (a1−a2)² + (b1−b2)²)
4. Pick the token with the smallest ΔE.
5. Decision:
   - **ΔE ≤ 2** — visually indistinguishable; use the token without
     warning
   - **ΔE ≤ 5** — very close; use the token + minor warning
   - **ΔE ≤ 10** — close; use the token + recommend the user
     verify or propose a new token
   - **ΔE > 10** — too far; propose a new token via the
     atomize-component token-creation flow (don't auto-emit)

### "Nearest token" algorithm (dimensions)

For spacing / radius / size values:

1. Parse the Figma value as a number (in CSS px).
2. For each `$type: dimension` token in `tokens.json`, parse the
   value.
3. Pick the token with the smallest absolute difference.
4. Decision:
   - Exact match → use the token
   - Within ±1 px → use the token + minor warning ("rounded from N")
   - Within ±4 px → use the token + warning
   - Beyond ±4 px → propose a new token

The thresholds (ΔE=2/5/10 for colors, ±1/±4 px for dimensions) are
the default; they can be tuned in
`figma.config.yaml.settings.nearest_token_thresholds`.

## Spacing / padding / radius resolution

Auto-layout properties on Figma nodes (`paddingLeft`, `gap`,
`cornerRadius`, etc.) follow the same pattern:

- If bound to a variable → look up the variable name → convert
  to dotted path → emit as `Spacing.<x>` or `BorderRadius.<x>`
- If raw value → log violation, find nearest token, emit with TODO

## When to update vs. leave a manifest

If resolution shows a manifest is stale (e.g., the Figma component
gained a new variant that's not in the manifest):

- Surface to user:

  > The Figma Button component has a new variant "ghost" that
  > isn't in components/atoms/Button.component.yaml. Update the
  > manifest now, OR proceed with the screen using only existing
  > variants?

- If user says update: re-run push-system or a manifest refresh
- If user says proceed: use the existing variants, skip the new
  one's instances (they'll resolve as unresolved)

Don't auto-modify manifests during implement-screen. The workflow
is screen-generation, not manifest-maintenance.

## Detached instances — contract violation

If an INSTANCE node has `mainComponent: null`, it's a DETACHED
component — the user separated it from its source. This is a
contract violation per `shared/design-system-contract.md` ("Every
component used is a library instance — no detached components").

The resolver:

1. Records a contract violation (logs to `learnings/`)
2. Reads the detached node's visual structure as if it were a raw
   frame (i.e., inline its content into the screen, not a
   component reference)
3. Adds it to the reuse-extraction candidates (Step 5) — if the
   detached pattern appears 3+ times, the user gets a chance to
   re-componentize
4. Surfaces in the final report:

   > ⚠️ 3 detached instances found at <node IDs>. These are
   > Figma contract violations. Either re-link them in Figma to
   > their source components, or use `atomize-component` to make
   > the detached structure a proper component.

## Unresolved instances — what to do

When a Figma instance has no matching manifest AND user wants to
proceed:

1. **Inline the structure.** The main agent reads the instance's
   visual structure from Figma and generates inline JSX (View +
   Text + styling).
2. **Flag for reuse extraction.** Add the inlined structure to the
   reuse-candidate list (Step 5). If it appears 3+ times, the
   user will be asked whether to extract.
3. **Record the unresolved name** in the screen file's leading
   comment block:
   ```tsx
   // unresolved Figma instances inlined in this file:
   //   - 'CustomBadge' at figma:123:456
   //   - 'CustomBadge' at figma:123:789
   //   - 'CustomBadge' at figma:123:899
   // → reuse candidate; consider expo-figma:atomize-component
   //   to extract as a proper molecule
   ```

This keeps the screen working while flagging the technical-debt
for cleanup.

## The resolution table

After Step 4 finishes, the workflow has a complete table:

```
Total Figma nodes: 142
  Resolved (high confidence): 89
  Resolved (medium — name fallback): 12
  Unresolved (asked user): 8 — user chose to inline all
  Text nodes resolved to text styles: 24
  Fills resolved to color tokens: 31
  Violations (raw values in Figma): 3 — logged
```

The main agent uses this table during Step 7 code generation.
Specialists also receive relevant subsets.
