# push-system workflow

Push a consuming repo's design system into Figma: tokens become Figma
variables, components inventory becomes Figma component-sets organized
into the atomic 5-tier page structure.

This is **AI → Figma**, and the most write-heavy workflow in the
skill. It can take 10+ minutes on a system with 50+ components.

## When to run

- After `setup` succeeds (it's the natural follow-up)
- User says: "push my design system to Figma", "populate the Figma
  file", "create the Figma library", "sync code → Figma"
- On re-run, only changed tokens/components are pushed (idempotent)

## Required preconditions

Setup must have produced:

- `/design-system/tokens.json` (DTCG)
- `/design-system/figma.config.yaml` with a resolvable `file.key`
- At least one `*.component.yaml` manifest in
  `/components/{atoms,molecules,organisms,templates}/`
- The Figma file exists with the 5-tier page structure

If any precondition fails, stop and tell the user to run `setup`
first.

## Loads (in this order)

1. `shared/design-system-contract.md`
2. `shared/token-format.md`
3. `shared/naming-conventions.md`
4. `shared/atomic-structure.md`
5. `shared/reuse-heuristic.md`
6. `shared/figma-token-binding.md` — **MANDATORY** for Steps 3–4; defines the no-raw-values hard rule + post-build audit gate
7. `push-system/references/variable-collections.md`
8. `push-system/references/component-creation.md`

---

## What this workflow produces

When done, the Figma file contains:

1. **Variable collections** — one per token domain (Color, Spacing,
   Radius, Typography, Shadow, Motion), with one mode (`light` for
   color; `default` for the rest)
2. **Variables** — every primitive + semantic token from
   `tokens.json` exists as a Figma variable. Semantic variables
   alias primitives.
3. **Component-sets** — one per code component with a manifest,
   placed on the correct atomic page (`1. Atoms`, `2. Molecules`,
   etc.), with variants matching the manifest.
4. **Variable bindings** — each component's fills, strokes, padding,
   radius, etc. reference variables, not raw values.
5. **Component annotations** — `accessibilityRole`, behavior notes,
   RN-specific quirks pulled from the manifest into Figma node
   descriptions.
6. **Updated `figma.config.yaml`** —
   `variables.collections[].figma_collection_id` and `tokens` map
   filled in; `components.entries` populated with `figma_node_id`
   per component.
7. **Updated component manifests** — each
   `<Component>.component.yaml` gets a non-empty `figma.node_id`
   and refreshed `state_hash`.

---

## Step 0 — Preconditions + scope

Verify the preconditions above. Also verify required tools:

- `figma:figma-use` is in the available-skills list (mandatory
  prerequisite for any `use_figma` MCP call)
- `figma:figma-generate-library` is in the available-skills list
  (this workflow uses it as a primitive for actual library creation)

If anything's missing, stop and tell the user how to fix.

## Step 1 — Read the canonical state

Read:

- `/design-system/tokens.json` — the full token tree
- `/design-system/figma.config.yaml` — file key, page IDs,
  existing collection mappings (if any)
- All `*.component.yaml` files under `/components/` — build a
  component registry: name → atomic tier → manifest path → variants

Build an in-memory representation; no writes yet.

## Step 2 — Diff against current Figma state

Use the Figma MCP server (read mode) to fetch the current state of
the Figma file:

- Existing variable collections, with IDs and modes
- Existing variables per collection, with names and current values
- Existing components per page, with names and variant properties

Diff against the canonical state from Step 1. Build a transformation
plan:

```
push-system — diff against Figma state

Variables to create: 147
Variables to update: 12 (drifted values)
Variables to delete: 3 (in Figma but not in tokens.json)

Components to create: 38
Components to update: 12 (manifests drifted)
Components to delete: 0 (the workflow never auto-deletes
  components; it surfaces them as candidates for user removal)

Estimated time: 8–12 minutes (lots of write_figma calls)

Proceed? (yes / select / no)
```

### Step 2a — Surface drift before pushing

If "Variables to update" or "Components to update" is non-zero:

- Print a table of each drift (name, Figma value, code value)
- Ask user per-row: "code wins" (push code → Figma) / "Figma wins"
  (pull Figma → code, deferred to `sync`) / "skip"
- Persist the per-row decisions in
  `figma.config.yaml.tokens.drift_decisions`

Default if user just says "go": code wins on push-system (it IS
the push direction).

## Step 3 — Push variables

Load `push-system/references/variable-collections.md` for the full
algorithm. Brief:

For each token domain, ensure the right collection exists in Figma:

```
domain         Figma collection name   modes
─────────────  ─────────────────────   ─────────
color          Color                   [light]    (add 'dark' Phase 7)
spacing        Spacing                 [default]
radius         Radius                  [default]
typography     Typography              [default]
shadow         Shadow                  [default]
motion         Motion                  [default]
```

Load `figma:figma-use`. Call `use_figma` with the file's `fileKey`
and a Plugin API script that:

1. For each missing collection: create it via
   `figma.variables.createVariableCollection(name)`
2. For each existing-but-renamed-mode collection: rename modes
3. For each variable in `tokens.json`:
   - Skip if exists with matching value
   - If missing: create via
     `figma.variables.createVariable(name, collectionId, type)`
     - Map DTCG `$type` to Figma's `resolvedDataType`:
       - `color` → `COLOR`
       - `dimension`, `fontSize`, `lineHeight` → `FLOAT`
       - `fontWeight` → `FLOAT`
       - `fontFamily` → `STRING`
       - `duration` → `FLOAT`
       - `cubicBezier` → `STRING` (encoded JSON; Figma doesn't have
         a native curve type)
       - `shadow` → not natively supported; store as a Figma
         **effect style** instead (separate API)
   - If exists but drifted: set value via
     `variable.setValueForMode(modeId, newValue)`
   - If `$value` is a reference `{path.to.token}`: bind via
     `variable.setValueForMode(modeId, { type: 'VARIABLE_ALIAS',
     id: referencedVariableId })`

The order matters: create primitives first (they have no
references), then semantic (which may reference primitives), then
component-tier (which may reference semantic). The skill builds a
topo sort based on `{ref}` dependencies.

Return the variable IDs back to the caller. Write them into
`figma.config.yaml.variables.collections[].tokens`:

```yaml
collections:
  - name: Color
    figma_collection_id: 'VariableCollectionId:1:2'
    modes: [light]
    tokens:
      'primitive.color.coral.500': 'primitive/color/coral/500'
      'semantic.color.primary': 'semantic/color/primary'
      # ...
```

### Edge case: shadow tokens

DTCG `$type: shadow` doesn't map to a Figma variable. Instead:

- Create a Figma **effect style** per shadow token
- Name format: `<token-path>` (e.g., `primitive/shadow/medium`)
- Store the mapping under
  `figma.config.yaml.styles.shadows[<token-path>] = <styleId>`
- Components that consume shadows will apply the effect style by ID
  in Step 4

### Edge case: motion tokens (springs, etc.)

Figma has no motion variable type. The skill writes these to the
file as a JSON-encoded string variable under `Motion` collection
for the historical record:

```
Motion / primitive.motion.spring.pressScale = STRING
  '{"damping":18,"stiffness":220,"mass":1}'
```

Components referencing motion tokens won't actually USE this in
Figma (Figma doesn't simulate Reanimated). It's documentation only.

## Step 4 — Push components

Load `push-system/references/component-creation.md` for the full
algorithm. Brief:

For each component manifest:

1. **Look up the target page** in `figma.config.yaml.pages.ids`
   based on `manifest.atomic` (atom → atoms page ID, etc.).
2. **Skip if `manifest.figma.node_id` is non-empty** AND the node
   resolves in Figma AND no drift detected.
3. **Otherwise, create or update:**

Load `figma:figma-generate-library` (the primary library-creation
skill). Pass it:

- The manifest (variants, slots, atomic tier, tokens_used)
- The target page ID
- The variable IDs (from Step 3) for binding
- The component's source code (so it can extract structure cues)

`figma-generate-library` will:
- Create a component-set if not exists
- Create variants matching `manifest.variants`
- Set fills/strokes/padding/radius using the variable IDs from
  Step 3
- Apply the right shadow effect style if `tokens_used` includes a
  shadow token
- Write component annotations from the manifest's accessibility +
  behavior notes

Capture the returned `componentSetId`. Write it back to:
- `manifest.figma.node_id`
- `figma.config.yaml.components.entries[<Name>].figma_node_id`

### Per-component token-binding audit (MANDATORY)

Before moving to the next component, run the post-build audit from
`shared/figma-token-binding.md` on the just-created component subtree.

If the audit returns violations (any property carrying a raw value
instead of a variable / style binding):

1. **Halt this component's push.** Do NOT mark it complete; do NOT
   move to the next component.
2. Surface each violation to the user with the proposed resolution
   (snap to existing token, add a new token, or refine
   `figma-generate-library`'s call args).
3. Re-bind, re-run audit, repeat until clean.
4. Only then update the manifest hashes (next sub-step) and proceed.

This gate exists because `figma-generate-library` (the primitive
push-system calls into) sometimes produces nodes with partial binding
coverage — typically the obvious properties (text color, primary
background) get bound and secondary properties (paddings, secondary
surfaces, sub-element radii) drift to raw values. The audit catches
this before the manifest records a misleading state hash.

### Refresh manifest state hashes

After each push, recompute:

```yaml
state_hash:
  figma: <hash of relevant Figma node properties>
  code: <hash of the .tsx file contents>
last_synced: <ISO timestamp>
```

These hashes are what `sync` reads later to detect drift.

### Component creation order

Create in atomic order: atoms → molecules → organisms → templates.

Reason: molecule components use **instance swap** props to embed
atoms (e.g., FormField has a slot for an Input atom). The instance
swap target must exist before the molecule can reference it.

## Step 5 — Run validators

Load validators from `scripts/validators/`. Run:

- `manifest-consistency.ts` — every manifest has a non-empty
  `figma.node_id`, every `code.path` resolves, `tokens_used` paths
  exist in `tokens.json`
- `figma-variable-coverage.ts` — every variable in
  `figma.config.yaml` resolves in the Figma file; counts match
- `atomic-placement.ts` — atoms don't import from molecules+;
  molecules don't import from organisms+; etc. (folder-based check)

If any validator fails:

- Print the failures with file paths and line numbers
- Record each failure in `learnings/<date>-<slug>.md` (so `audit`
  can promote them later)
- Do NOT roll back — push-system writes are incremental, not
  transactional. Surface the failures and let the user decide.

## Step 6 — Final report

```
push-system complete.

Variables:
  ✅ 147 created (Color: 89, Spacing: 16, Radius: 7, Typography: 22,
      Shadow: 4, Motion: 9)
  ✅ 12 updated (drifted values resolved to code)
  ⚠️  3 deleted from Figma (not in tokens.json; you confirmed)

Components:
  ✅ 38 created
       Atoms: 12, Molecules: 15, Organisms: 9, Templates: 2
  ✅ 12 updated (manifest drift)
  ✅ 51 manifests refreshed (figma.node_id + state_hash)

Effect styles:
  ✅ 4 shadow styles created

figma.config.yaml: updated
  - variables.collections: 6 entries with figma_collection_id +
    tokens map
  - components.registered: 51

Validators:
  ✅ manifest-consistency
  ✅ figma-variable-coverage
  ✅ atomic-placement

Figma file:
  https://figma.com/file/<key>/Example---Design-System

Next steps:
  - Open the Figma file and verify the library looks right
  - (Optional) Run expo-figma:semantic-uplift to rename to true
    semantic names
  - Use expo-figma:atomize-component / :design-screen to design
    new things in Figma
  - Use expo-figma:implement-screen to generate code from Figma
```

## Idempotency

Re-runs:

- Read `figma.config.yaml.variables.collections[].tokens` and skip
  every token already mapped to an existing Figma variable with
  matching value
- Skip every component whose manifest `figma.node_id` resolves AND
  `state_hash.code` matches the current file
- Skip every shadow whose effect style exists
- Surface ALL drift (Figma side, code side) before any writes

## Failure modes

| If… | Then… |
|---|---|
| Preconditions fail | Stop at Step 0. Tell user to run `setup`. |
| Figma file unreachable (auth, network) | Stop. Print error. Don't modify anything. |
| Variable creation hits a name collision | Skip that variable; warn; ask user to resolve (likely a manual rename in Figma or a token-name change in `tokens.json`) |
| Variable alias resolution fails (referenced variable doesn't exist yet) | Topo-sort issue. The skill should always create primitives before semantics. If this fires, surface the broken alias path. |
| `figma-generate-library` fails on a specific component | Skip that component; record in `learnings/`; continue with others. |
| Shadow effect style creation fails | Same as above. |
| Validator fails | Print failures; don't roll back; let user decide. |
| Run interrupted mid-flight | Re-run is safe — idempotency rules ensure already-pushed items are skipped. The partial `figma.config.yaml` updates persist. |
| Push hits Figma rate limits | Pause and retry with exponential backoff. Surface to user if backoff exceeds 5 minutes. |

## Why this is a separate workflow from `setup`

Two reasons:

1. **Risk separation.** `setup` is local-repo-only (no Figma writes).
   `push-system` writes heavily to Figma. Splitting means `setup`
   can be re-run safely without touching Figma, and `push-system`
   doesn't risk re-migrating tokens.
2. **Scoping.** Many consuming repos won't immediately want a
   Figma library — they may just want token migration + atomic
   reorg first. `setup` gives them that; `push-system` is the
   commitment to Figma.
