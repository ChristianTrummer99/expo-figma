# Hash Computation

How `sync/workflow.md` Step 2 computes deterministic hashes of
both Figma and code state. The hash is the key to drift detection.

## Hash properties we need

- **Deterministic.** Same input always produces the same hash.
- **Property-order-independent.** Don't change because JSON keys
  serialize in different order.
- **Whitespace-insensitive** (for code). Don't fire on prettier
  reformatting alone.
- **Content-aware.** Two different VALUES with the same JSON
  representation should hash the same.

We use SHA-256 hex strings. 256 bits is overkill; collisions are
mathematically impossible at this scale.

## Code hash

For each component's `code.path`:

```
function hashCode(filePath):
  contents = readFile(filePath, encoding='utf-8')
  normalized = normalizeCode(contents)
  return sha256(normalized).hexdigest()

function normalizeCode(source):
  # Normalize line endings
  source = source.replace('\r\n', '\n')
  # Strip trailing whitespace per line
  source = source.split('\n').map(line => line.rstrip()).join('\n')
  # Trim leading/trailing whitespace of file
  source = source.strip() + '\n'
  return source
```

We do NOT strip:
- Comments — they carry intent
- Import order — it can semantically matter
- JSX whitespace inside elements — affects rendered output

Optionally: a stricter `normalizeCodeAst` mode parses the file
with the TypeScript compiler API and serializes the AST. This is
truly whitespace/comment-insensitive but slow and over-strict for
our needs. Default: the simple normalization above.

## Figma component hash

For a component-set node, hash a canonical serialization of:

```yaml
- name (PascalCase identifier)
- variantProperties (sorted by property name):
    - name
    - type (VARIANT | BOOLEAN)
    - values (sorted)
- description (the markdown annotation block)
- componentPropertyDefinitions (sorted):
    - name
    - type (TEXT | INSTANCE_SWAP | BOOLEAN | VARIANT)
    - defaultValue
- per-variant frame fingerprint (one entry per variant):
    - variant values (sorted)
    - fillBindings (sorted by property): { property: variableName }
    - strokeBindings (sorted)
    - paddingBindings (top, right, bottom, left)
    - cornerRadiusBinding
    - itemSpacingBinding
    - effectStyleIds (sorted)
    - textBindings (sorted by text node id): { fontFamilyVar, fontSizeVar, fontWeightVar, lineHeightVar, colorVar }
```

We do NOT include:
- Pixel-exact positions of nodes (variants can have different
  layouts; auto-layout handles positioning)
- Node IDs (volatile across Figma sessions)
- Hidden / locked node state (cosmetic)

```
function hashFigmaComponent(componentSet):
  serialized = canonicalSerialize(componentSet)
  return sha256(serialized).hexdigest()

function canonicalSerialize(componentSet):
  # Recursive serializer that:
  # 1. Sorts object keys alphabetically
  # 2. Uses a fixed JSON encoding (e.g., no spaces between commas)
  # 3. Resolves variable bindings to their VARIABLE NAMES (not IDs)
  #    so renames in Figma don't cause spurious hash changes
  return JSON.stringify(buildFingerprint(componentSet), sortedKeys=true)
```

## Token hash

For a single `tokens.json` entry:

```
function hashToken(path, entry):
  canonical = {
    path: path,
    type: entry.$type,
    value: resolveRefIfNeeded(entry.$value),
    description: entry.$description,
  }
  return sha256(canonicalSerialize(canonical)).hexdigest()
```

For Figma variables:

```
function hashFigmaVariable(variable):
  canonical = {
    name: variable.name,
    resolvedType: variable.resolvedDataType,
    valuesByMode: orderedMap(variable.valuesByMode),
    description: variable.description,
  }
  return sha256(canonicalSerialize(canonical)).hexdigest()
```

## Manifest's stored state_hash

The manifest stores BOTH hashes — one for Figma, one for code:

```yaml
state_hash:
  figma: 'a3f8...'   # hash of the Figma component-set
  code:  'c91d...'   # hash of the .tsx file
```

These are written by:
- `push-system` after creating/updating a Figma component
- `atomize-component` after creating a new component
- `implement-screen` if it modifies a touched component (rare)
- `sync` after applying any drift resolution
- `audit` only when refreshing baselines

## Drift detection comparison

For each manifest, compute current hashes, compare:

```
diff = {
  figma_drift: manifest.state_hash.figma !== currentFigmaHash,
  code_drift:  manifest.state_hash.code  !== currentCodeHash,
}
```

Both drift = CONFLICT or RECONVERGED.
One drift = FIGMA-ONLY or CODE-ONLY.
Neither drift = NO-DRIFT.

To distinguish CONFLICT from RECONVERGED in the both-drift case:
re-derive the SHOULD-BE state from both sides:

- If code was meant to render `Button` with `action.primary` fill,
  AND Figma's Button now has `action.primary` fill (matching),
  they reconverged — both sides moved to the same target
- If they differ at the property level, it's a conflict

This requires walking the component property comparison, not just
hashes. The sync workflow does this on demand for both-drift
cases only.

## Hash sub-categories for drift sub-classification

When FIGMA-ONLY drift is detected, sub-classify by computing
component-LEVEL sub-hashes:

```yaml
sub_hash:
  variants:    hash of the variantProperties only
  styles:      hash of fills/strokes/effects across variants
  layout:      hash of padding/spacing/radius
  text:        hash of textBindings
  description: hash of the annotation
```

Compare sub-hashes against the manifest's stored ones (if
present). The first differing sub-hash classifies the drift:

| Differing sub-hash | Sub-classification |
|---|---|
| `variants` only | COMPONENT-STRUCTURAL (variant added/removed/renamed) |
| `styles` only | COMPONENT-VISUAL |
| `layout` only | COMPONENT-VISUAL (layout properties) |
| `text` only | COMPONENT-VISUAL (text styles) |
| `description` only | COMPONENT-METADATA (annotation drift; usually not actionable) |
| Multiple | COMPONENT-STRUCTURAL (assume structural; safer) |

## Token sub-categories for drift sub-classification

For tokens, sub-classify by the field that differs:

| Differing field | Sub-classification |
|---|---|
| `value` only | TOKEN-VALUE (most common) |
| `name` (Figma renamed; code path stayed same) | TOKEN-RENAMED-FIGMA |
| `path` (tokens.json renamed; Figma stayed same) | TOKEN-RENAMED-CODE |
| `$type` changed | TOKEN-TYPE-CHANGE (rare; often a mistake) |
| Token only on Figma side, not in tokens.json | TOKEN-ORPHAN-FIGMA |
| Token only in tokens.json, not on Figma side | TOKEN-CODE (need push) |

## Performance

For a 50-component, 150-token repo:

| Operation | Time |
|---|---|
| Read all `tokens.json` | < 100ms |
| Read all manifests | < 500ms |
| Read all code files | < 2s |
| Read all Figma variables (MCP) | 2–4s |
| Read all Figma component-sets (MCP) | 10–30s (depends on file size) |
| Compute all hashes | < 500ms |
| Diff | < 100ms |

The bottleneck is the Figma MCP reads. Batch them via the Plugin
API where possible (return everything from one script call rather
than N round-trips).

## When the hash function changes

If we modify the hash function (e.g., add a new sub-category),
all existing manifests' state_hash values become stale on next
sync. To avoid surfacing 100% of components as drifted:

- Bump a `hash_version` field in `figma.config.yaml.settings`
- On sync, if the manifest's stored version is older, treat as
  "needs refresh, not drifted" — recompute and update without
  surfacing as a drift
- After refresh, normal drift detection resumes

This is a one-time cost when the hash function evolves.
