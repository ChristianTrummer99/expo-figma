# atomic-placement

**Validator scope:** the consuming repo's `/components/` folder.

Checks that the atomic-design dependency direction is preserved:
atoms can't import from molecules, molecules can't import from
organisms, etc. This is a structural invariant of the design
system — violations indicate either a misclassified component or
broken layering.

## What it checks

1. **Folder = manifest agreement.** Every `.tsx` under
   `/components/atoms/` has `atomic: atom` in its manifest.
   Same for molecules/organisms/templates.
2. **Dependency direction.** A component's imports respect the
   atomic ordering:

   ```
   atom can import from:        external pkgs only (no /components/*)
   molecule can import from:    /components/atoms/*
   organism can import from:    /components/{atoms,molecules}/*
   template can import from:    /components/{atoms,molecules,organisms}/*
   page (in /app/) can import:  /components/* (any tier)
   ```

3. **No same-tier nesting.** Atoms can't import other atoms (would
   mean it's actually a molecule); molecules can't import other
   molecules; organisms can't import other organisms.
   *(Templates can compose templates — exception for layout
   composition.)*
4. **No "screens" inside `/components/`.** If a file under
   `/components/` looks like a page (heavy data fetching, route
   awareness via `useLocalSearchParams`, etc.), flag it for
   relocation to `/app/`.

## Pseudo-code

```
findings = []
manifestsByPath = readAllManifests('/components/**/*.component.yaml')

for path, manifest in manifestsByPath:
  // 1. Folder = manifest
  folderTier = inferTierFromPath(manifest.code.path)
  if folderTier && folderTier !== manifest.atomic:
    fail(target=manifest.code.path,
         f"folder says {folderTier}, manifest says {manifest.atomic}")

  // 2. Dependency direction
  imports = parseImports(manifest.code.path)
  for imp in imports:
    if !imp.startsWith('@/components/') && !isRelativeComponentImport(imp):
      continue  // external package, fine
    importedTier = inferTierFromPath(imp)
    if !importedTier: continue  // import doesn't resolve to a tier — flag separately

    if !canImport(manifest.atomic, importedTier):
      fail(target=manifest.code.path,
           f"{manifest.atomic} imports from {importedTier} (forbidden) at line {imp.line}")

  // 3. No same-tier nesting (except templates)
  if manifest.atomic !== 'template':
    for imp in imports:
      importedTier = inferTierFromPath(imp)
      if importedTier === manifest.atomic:
        flagged(target=manifest.code.path,
                f"{manifest.atomic} imports another {manifest.atomic} — should be promoted to {nextTier(manifest.atomic)}")

  // 4. Page-like components in /components/
  if manifest.atomic in ['atom', 'molecule', 'organism', 'template']:
    sourceCode = readFile(manifest.code.path)
    if usesRouterHooks(sourceCode):
      flagged(target=manifest.code.path,
              "uses router hooks (useLocalSearchParams, etc.) — does this belong in /app/?")
    if hasHeavyDataFetching(sourceCode):
      flagged(target=manifest.code.path,
              "fetches data directly — typically a page-level concern")

function canImport(from, to):
  rank = { atom: 1, molecule: 2, organism: 3, template: 4 }
  return rank[from] > rank[to]

function nextTier(t):
  return { atom: 'molecule', molecule: 'organism', organism: 'template' }[t]
```

## Common failure modes + suggested fixes

| Failure | Fix |
|---|---|
| `atom imports from molecules` | Either the file is misclassified (it's actually a molecule — update the manifest + move to `/molecules/`), OR the imported molecule should be inlined back to a primitive. |
| `folder says atom, manifest says molecule` | Out of sync. Either move the file to `/molecules/` or update the manifest. |
| `atom imports another atom` (flagged) | Suggests promotion to molecule. User decides. |
| `uses router hooks` (flagged) | Move to `/app/` if it's actually a screen; or remove the hook dependency. |

## Edge cases

- **External packages**: imports from `react`, `react-native`,
  `@expo/vector-icons`, `@gluestack-ui/themed`, etc., are never
  violations. They're outside the atomic system.
- **Type-only imports**: `import type { X } from '...'` is always
  fine regardless of tier (types are erased at runtime).
- **Hooks**: importing a hook from a higher tier is generally fine
  if the hook is pure (no JSX). The validator handles this by
  checking whether the imported symbol is a component or a hook —
  hooks are exempt.
- **Templates composing templates**: explicitly allowed (e.g., a
  tab layout template composing a screen template).

## When to run

- After `setup` (validates the initial reorg landed correctly)
- After any code change that touches `/components/*` imports
- On-demand: `expo-figma:audit --validate atomic-placement`

## Implementation plan

This is a spec. Future implementation:

1. Walk `/components/**/*.tsx`
2. Parse imports via a TypeScript-aware AST tool (e.g.,
   `@babel/parser` or `typescript` compiler API)
3. For each import, resolve the path to a tier
4. Apply the rules above
5. Emit a `ValidatorVerdict`

Until then, the AI runs procedurally — grep is sufficient for
most checks, and the AI reads each file to confirm.
