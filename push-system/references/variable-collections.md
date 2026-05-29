# Variable Collection Reference

Detailed algorithm for creating and updating Figma variable
collections from a DTCG `tokens.json`. Loaded by `push-system/workflow.md`
Step 3.

## The six standard collections

Every consuming repo's Figma file gets these six collections:

| Collection | Modes | DTCG types it holds |
|---|---|---|
| `Color` | `light` (add `dark` Phase 7) | `color` |
| `Spacing` | `default` | `dimension` (spacing-domain values) |
| `Radius` | `default` | `dimension` (radius-domain values) |
| `Typography` | `default` | `fontSize`, `fontWeight`, `lineHeight`, `fontFamily`, plus `semantic.text.*` compound styles |
| `Shadow` | n/a (effect styles, not variables) | `shadow` |
| `Motion` | `default` | `duration`, `cubicBezier`, plus `motion.spring.*` JSON-encoded |

If `tokens.json` has additional domains beyond these (rare), surface
to the user and ask whether to create new collections.

## Domain routing

Walk `tokens.json` top-down. For each leaf token, route to a
collection based on the path:

```
Path starts with                  Collection
────────────────────────────      ──────────
*.color.*                         Color
*.spacing.*                       Spacing
*.radius.*                        Radius
*.font.*                          Typography
*.text.*                          Typography
*.shadow.*                        Shadow (effect style, not variable)
*.duration.*                      Motion
*.motion.*                        Motion
```

The pattern matches at any tier (`primitive.color.*`, `semantic.color.*`,
`component.button.background.*` all route to Color).

## DTCG → Figma type mapping

| DTCG `$type` | Figma `resolvedDataType` |
|---|---|
| `color` | `COLOR` |
| `dimension` | `FLOAT` (strip `px`) |
| `fontSize` | `FLOAT` (strip `px`) |
| `fontWeight` | `FLOAT` |
| `lineHeight` | `FLOAT` |
| `fontFamily` | `STRING` (Platform.select object → store iOS value; warn that Android is RN-only) |
| `duration` | `FLOAT` (strip `ms`) |
| `cubicBezier` | `STRING` (JSON-encoded array) |
| `shadow` | (NOT a variable — Figma effect style) |
| `object` (motion spring with $extensions) | `STRING` (JSON-encoded) |

## Variable creation algorithm

```
For each domain D in ['color', 'spacing', 'radius', 'font',
                       'duration', 'motion', 'text']:

  collection = findOrCreateCollection(D)

  // First pass: create all PRIMITIVE variables (no references)
  For each token T in tokens.json where T.path startsWith 'primitive.D':
    if T not already in collection:
      var = collection.createVariable(name=T.path, type=mapType(T.$type))
      var.setValueForMode(mode='light' or 'default', value=T.$value)
    record(var.id) in mapping

  // Second pass: create SEMANTIC variables (may reference primitives)
  For each token T in tokens.json where T.path startsWith 'semantic.D':
    if T not already in collection:
      var = collection.createVariable(name=T.path, type=mapType(T.$type))
      if T.$value is a reference '{ref}':
        ref_id = mapping[T.$value path]
        var.setValueForMode(mode, { type: 'VARIABLE_ALIAS', id: ref_id })
      else:
        var.setValueForMode(mode, T.$value)
    record(var.id)

  // Third pass: component-tier variables (may reference semantic)
  Same logic, references map to semantic var IDs.
```

## Variable naming inside Figma

The DTCG dotted path becomes a Figma variable name with slashes:

```
primitive.color.coral.500   →   primitive/color/coral/500
semantic.color.action.primary →  semantic/color/action/primary
```

Figma groups variables visually by slash, so `primitive/color/coral/500`
appears nested under primitive → color → coral → 500 in the UI.

## Mode handling

For the `Color` collection, the skill creates a `light` mode on
first push. Adding `dark` mode is deferred to Phase 7.

Other collections use a single `default` mode (Figma requires
exactly one mode per collection minimum). The skill creates
`default` if no mode exists.

If the file already has different mode names than expected:

- Don't auto-rename modes (they may have side effects on other
  consumers)
- Surface to user; ask whether to add new modes or use existing ones

## Updating existing variables

When `push-system` detects a variable exists but its value drifted:

1. Confirm the drift direction with the user (code wins by default
   on push-system)
2. Call `variable.setValueForMode(modeId, newValue)`
3. Re-resolve any `{ref}` aliases by looking up the new referent ID

## Renaming a variable (don't do it here)

Variable RENAMES are the domain of `semantic-uplift`, not
`push-system`. If the skill detects a variable exists with an old
DTCG name that no longer matches `tokens.json`:

- Surface to user: "this variable exists under the old name X; the
  current token is named Y. Want to rename now? (this is what
  `semantic-uplift` does)"
- Default: skip and warn

## Shadow handling (effect styles, not variables)

`$type: shadow` doesn't map to Figma variables. Instead:

```
For each shadow token T in tokens.json:
  if T not already a Figma effect style with name T.path:
    style = figma.createEffectStyle()
    style.name = T.path.replace(/\./g, '/')  // e.g. primitive/shadow/medium
    style.effects = [{
      type: 'DROP_SHADOW',
      color: T.$value.color,
      offset: { x: T.$value.offsetX, y: T.$value.offsetY },
      radius: T.$value.blur,
      spread: T.$value.spread ?? 0,
      visible: true,
      blendMode: 'NORMAL',
    }]
  record(style.id) in figma.config.yaml.styles.shadows
```

Components that consume shadow tokens (e.g., a `OrganismA`
component) apply the effect style by ID, not by variable.

## Topo sort for references

`{ref}` aliases must point at already-created variables. The skill
builds a dependency graph from `tokens.json`:

```
'semantic.color.action.primary' → '{primitive.color.coral.500}'
'primitive.color.coral.500' → (no ref)
```

Then sorts so primitives are pushed before semantics that
reference them. If a cycle is detected (shouldn't happen with the
three-tier rule, but possible with bad authoring), surface it and
stop.

## Cleanup: variables in Figma but not in `tokens.json`

If `push-system` finds Figma variables that don't match any token
in `tokens.json`:

- Print them as candidates for deletion
- Ask user per-variable: delete / keep (orphan) / move to a new
  token in `tokens.json`
- Default: keep (the safest choice — manual cleanup later)

Never auto-delete variables. They may be referenced by Figma
components the skill hasn't crawled yet.
