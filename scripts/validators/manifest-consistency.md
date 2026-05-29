# manifest-consistency

**Validator scope:** all `*.component.yaml` files in the consuming repo.

Checks that every component manifest is well-formed and that its
references resolve in both directions (code ↔ Figma).

## What it checks

1. **YAML parses** — every `*.component.yaml` file is valid YAML.
2. **Required fields present:**
   - `name` — non-empty string, PascalCase
   - `atomic` — one of `atom | molecule | organism | template`
   - `figma.file` — non-empty string (matches
     `figma.config.yaml.file.slug`)
   - `figma.node_id` — present (may be empty string until
     `push-system` runs)
   - `code.path` — non-empty string
   - `code.exports` — non-empty array
   - `last_synced` — ISO date or timestamp
3. **`code.path` resolves** — the file exists at the consuming repo
   root.
4. **`name` matches file name** — `<Name>.tsx` lives at `code.path`.
5. **`code.exports` are real exports** — parse the `.tsx` file; each
   name in `exports` is exported (default or named).
6. **`atomic` matches folder location** — if `code.path` is
   `components/atoms/X.tsx`, `atomic` must be `atom`. Same for
   molecules/organisms/templates.
7. **`tokens_used` paths resolve** — every path exists in
   `/design-system/tokens.json`.
8. **`figma.node_id` (when non-empty) resolves** — the node exists
   in the Figma file referenced by `figma.file`.
9. **`figma.node_id` is registered** in
   `figma.config.yaml.components.entries[<name>]`.
10. **State hashes valid** — `state_hash.figma` and `state_hash.code`
    are SHA-256 hex strings (or empty before first sync).

## Pseudo-code

```
findings = []
for each *.component.yaml in components/**:
  try parse yaml; on fail → fail(target=file, "yaml parse error")
  m = parsed manifest

  for each required field f:
    if missing → fail(target=file, f"missing required field: {f}")

  if !fileExists(m.code.path) → fail(target=m.code.path, "missing")

  fileBaseName = basename(m.code.path).replace('.tsx', '')
  if fileBaseName !== m.name → fail("name/file mismatch")

  exports = parseExports(m.code.path)
  for e in m.code.exports:
    if e not in exports → fail(f"declared export {e} not found in code")

  expectedTier = inferTierFromPath(m.code.path)
    // atoms/ → atom, molecules/ → molecule, etc.
  if expectedTier && expectedTier !== m.atomic →
    fail("atomic field doesn't match folder location")

  for t in m.tokens_used:
    if !pathExistsInTokensJson(t) →
      fail(f"token {t} not found in tokens.json")

  if m.figma.node_id is non-empty:
    if !figmaNodeExists(m.figma.file, m.figma.node_id) →
      fail("figma.node_id doesn't resolve")
    if not registered in figma.config.yaml.components.entries →
      fail("manifest claims a figma node but isn't in registry")

  if state_hash.figma is non-empty and !isHexSha256(state_hash.figma) →
    fail("invalid figma state_hash format")
  same for state_hash.code

return verdict (pass if no findings, fail otherwise)
```

## Common failure modes + suggested fixes

| Failure | Fix |
|---|---|
| `yaml parse error` | User edited the manifest by hand and broke YAML. Show the parse error location. |
| `missing required field: figma.file` | Manifest was generated before `figma.config.yaml` existed. Re-run `setup`. |
| `code.path doesn't resolve` | File was renamed or deleted. Either rename the manifest's path field or delete the manifest. |
| `name/file mismatch` | User renamed the component file but not the manifest. Sync the names. |
| `atomic field doesn't match folder location` | Either the manifest is wrong (update it) or the file is in the wrong folder (reorg). |
| `token X not found in tokens.json` | Either the token was removed from `tokens.json` (manifest is stale) or the manifest names a token that never existed (typo). |
| `figma.node_id doesn't resolve` | Either the Figma component was deleted (re-run `push-system`) or the manifest has stale data. |

## When to run

- After `setup` (initial check)
- After `push-system` (ensures all manifests are now mapped)
- After `sync` (verify drift resolution didn't break anything)
- On-demand: `expo-figma:audit --validate manifest-consistency`

## Implementation plan

This is a spec. The implementation will be a TypeScript file that:

1. Globs `**/*.component.yaml` from the consuming repo root
2. Reads `/design-system/tokens.json` and
   `/design-system/figma.config.yaml`
3. For Figma node existence checks, uses the Figma MCP server (read
   mode)
4. Returns a `ValidatorVerdict` per the interface in this directory's
   `README.md`

The AI can run this validator procedurally NOW by following the
pseudo-code above. Convert to a script when speed matters.
