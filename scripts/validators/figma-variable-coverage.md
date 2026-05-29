# figma-variable-coverage

**Validator scope:** the Figma file referenced in `figma.config.yaml`,
compared against `tokens.json`.

Checks that every token in `tokens.json` has a corresponding Figma
variable (or effect style, for shadows), and every Figma variable
has a corresponding token (no orphans).

## What it checks

1. **Bidirectional coverage:**
   - Every primitive + semantic token in `tokens.json` exists as a
     Figma variable in the right collection
   - Every Figma variable corresponds to a token in `tokens.json`
2. **Type compatibility** — DTCG `$type` maps correctly to Figma's
   `resolvedDataType` per the table in
   `push-system/references/variable-collections.md`.
3. **Mode coverage** — every variable has a value in every expected
   mode (`light` for Color; `default` for others).
4. **Alias integrity** — variables that reference another variable
   point at a valid ID; no dangling references.
5. **Shadow coverage** — every `$type: shadow` token has a matching
   Figma effect style.
6. **Naming alignment** — the Figma variable name matches the DTCG
   path with dots converted to slashes
   (`semantic.color.primary` → `semantic/color/primary`).
7. **Registry accuracy** —
   `figma.config.yaml.variables.collections[].tokens` map matches
   the actual Figma file state.

## Pseudo-code

```
findings = []
tokens = read(/design-system/tokens.json)
config = read(/design-system/figma.config.yaml)
figmaState = mcpReadFigma(config.file.key)
  // returns: { collections: [{ id, name, modes, variables: [{id, name, ...}] }],
  //            effectStyles: [{ id, name, ... }] }

// 1. Every code token has a Figma counterpart
tokenPaths = walk(tokens)  // list of dotted paths
for path in tokenPaths:
  domain = inferDomain(path)  // color, spacing, etc.
  expectedCollection = mapDomainToCollection(domain)
  expectedVarName = path.replace(/\./g, '/')

  if tokens.at(path).$type === 'shadow':
    style = figmaState.effectStyles.find(s => s.name === expectedVarName)
    if !style → fail(f"shadow {path} missing in Figma effect styles")
    continue

  collection = figmaState.collections.find(c => c.name === expectedCollection)
  if !collection → fail(f"collection {expectedCollection} missing in Figma")
  variable = collection.variables.find(v => v.name === expectedVarName)
  if !variable → fail(f"token {path} missing as Figma variable")

  expectedType = mapDtcgToFigma(tokens.at(path).$type)
  if variable.resolvedDataType !== expectedType →
    fail(f"type mismatch for {path}: expected {expectedType}, got {variable.resolvedDataType}")

  for mode in collection.modes:
    if !variable.hasValueForMode(mode) →
      fail(f"{path} missing value for mode {mode}")

  // Alias integrity
  for mode in collection.modes:
    value = variable.valuesByMode[mode.id]
    if isAlias(value):
      if !figmaState.lookupVariableById(value.id) →
        fail(f"{path} aliases a non-existent variable")

// 2. Every Figma variable has a code counterpart
for collection in figmaState.collections:
  for variable in collection.variables:
    dotted = variable.name.replace(/\//g, '.')
    if !pathExistsInTokens(tokens, dotted) →
      flagged(f"Figma variable {variable.name} has no token in tokens.json")
      // flagged, not failed — orphans need user decision

// 3. Registry alignment
for collection in config.variables.collections:
  if collection.figma_collection_id !== figmaState.findByName(collection.name).id →
    fail(f"figma.config.yaml has wrong collection_id for {collection.name}")
  for [path, figmaName] in collection.tokens:
    actualVar = figmaState.findVariableByName(figmaName)
    if !actualVar → fail(f"registry references missing variable {figmaName}")

return verdict
```

## Common failure modes + suggested fixes

| Failure | Fix |
|---|---|
| `token X missing as Figma variable` | Run `push-system` to push new tokens. |
| `collection Y missing in Figma` | Run `push-system`. |
| `type mismatch for X` | Likely a manual edit in Figma changed the variable type. Either change the Figma type back or update `tokens.json` `$type`. |
| `value missing for mode` | New mode added (e.g., dark) but values weren't populated. Run `push-system` to fill, or set the mode value manually in Figma. |
| `X aliases a non-existent variable` | Referenced variable was deleted in Figma. Either restore it (`push-system`) or remove the reference in `tokens.json`. |
| `shadow X missing in Figma effect styles` | Effect style was deleted. Re-run `push-system`. |
| `Figma variable Y has no token` (flagged) | An orphan variable in Figma. Decision: delete it (manual), add to `tokens.json` (manual), or leave it (do nothing). |
| `registry has wrong collection_id` | `figma.config.yaml` drifted from the Figma file. The push-system or sync workflow should fix on next run. |

## Node-level binding check (extension)

Variable coverage (above) verifies the **dictionary** — tokens ↔
variables 1:1. That isn't enough. A node can exist with a fully
populated variable dictionary AND still carry raw values on
individual properties (paddings, radii, secondary surfaces). That's
the most common source of silent drift in actual runs.

The node-level binding check walks every node under the targets
(component, screen frame, or whole file) and flags every property
in the "must be bound" set that has a raw value instead of a
variable binding. Full audit logic + per-property property list +
the Plugin API recipes live in `shared/figma-token-binding.md`.

When validating after `push-system` Step 4 or `design-screen`
Step 5: scope the audit to the newly-created/modified subtree(s).
When validating on-demand or as part of `audit` workflow: scope to
the whole file (cost is higher but it's the right cost for a periodic
health check).

A run is **PASS** only when:
- Variable coverage (above) is clean
- AND node-level binding check returns zero violations

A coverage-clean but binding-dirty result is a **FAIL**. It's the
most likely actual state — the dictionary looks right, individual
nodes are drifted.

## When to run

- After `push-system` (this is the primary verification — covers both
  dictionary and node-level binding for everything just pushed)
- After `atomize-component` Step 6 (per-component, automatic via
  Step 6d audit gate)
- After `design-screen` Step 5 (per-screen, automatic via Step 5g
  audit gate)
- After `sync` (after applying drift fixes)
- After `semantic-uplift` (after variable renames)
- On-demand: `expo-figma:audit --validate figma-variable-coverage`

## Implementation plan

This is a spec. Future implementation will be a TypeScript script
that uses the Figma MCP server to read the file state, compares
to `tokens.json` + `figma.config.yaml`, and emits the verdict.

For now, the AI runs the validator procedurally by walking the
pseudo-code.
