# normalize-imports workflow

Convert every relative import (`'../foo'`, `'../../foo/bar'`,
`'./foo'`) in the consuming repo to absolute (`'@/foo'`) form,
repo-wide. Idempotent. Safe to run standalone or as a phase of
`reorganize-components`.

## Why

Relative imports become **wrong silently** when the source file moves
to a different folder depth. `import x from '../utils'` resolves
differently from `components/Button.tsx` than from
`components/atoms/Button.tsx`. tsc may catch the new error, or — if
the path happens to still resolve to *something* — may silently
import the wrong module.

Absolute imports (`'@/utils'`) resolve identically regardless of the
importer's depth. Converting up-front is the single most impactful
safety mitigation before any file move.

## When to run

- Standalone: any time the repo's relative imports are inconsistent
  or fragile
- Phase 0.6 of `reorganize-components` — before any component moves
- Periodically as a hygiene pass

## What this workflow produces

- Every `'./...'`, `'../...'`, `'../../...'` import in `.ts` /
  `.tsx` / `.js` files becomes `'@/...'` (or whichever alias
  prefix `tsconfig.json` configures)
- Co-located imports (siblings in the same dir) are preserved as
  relative when they're truly intra-unit — see "Edge cases"
- No behavior change — all imports resolve to the same modules they
  did before

## Loads

- `tsconfig.json` (and any extended bases) to discover the alias
  prefix
- `babel.config.js` to check for `babel-plugin-module-resolver` configs

## Procedure

### Step 1 — Discover the alias prefix

Read `tsconfig.json`. Look at `compilerOptions.paths`:

```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./*"]
    }
  }
}
```

The prefix is `@`. The base resolves to the repo root.

If multiple aliases exist (`@/`, `~/`, etc.), use the one with the
broadest base (`["./*"]`). Surface a choice if ambiguous.

If no aliases configured: **add `@/* → ./*`** as part of this
workflow. Surface the proposed `tsconfig.json` edit before applying.

### Step 2 — Confirm Babel / Metro / Jest agree

For React Native, ensure `babel.config.js` has
`babel-plugin-module-resolver` configured with the same alias, AND
`metro.config.js` and `jest.config.js` (if present) don't disagree.

If `babel-plugin-module-resolver` isn't present, add it:

```js
{
  plugins: [
    ['module-resolver', {
      root: ['./'],
      alias: { '@': './' }
    }]
  ]
}
```

Surface to user; require approval to add a dependency.

### Step 3 — Enumerate files

Glob `.ts`, `.tsx`, `.js` across:

- `components/`, `app/`, `lib/`, `hooks/`, `screens/`, `views/`, `ui/`,
  `src/` if present
- Skip: `node_modules/`, `.expo/`, `dist/`, `build/`, generated
  files

### Step 4 — Parse imports per file

Per file, find every import / require / re-export / jest.mock /
dynamic import statement (per `reorganize-components/references/import-rewrite.md`).

For each, if the path is relative (`./` or `../`):

1. **Resolve** to a repo-root-relative path:
   - File at `components/auth/LoginForm.tsx`
   - Imports `'../FormField'`
   - Resolved: `components/FormField`

2. **Construct the absolute alias path**:
   - `@/components/FormField`

3. **Decide if conversion is right** (see "What to keep relative"
   below).

4. **If yes**: queue the rewrite.

### Step 5 — Apply rewrites

For each queued rewrite:

1. Replace the relative path string with the absolute one,
   preserving the surrounding quote style (single vs double).
2. Track the file in the changeset.

### Step 6 — Verify

After all rewrites:

1. `tsc --noEmit` — must pass (modulo baseline errors)
2. `eslint --quiet` if configured

If new errors appear, halt and surface. Likely a misresolved path or
a Babel/Metro mismatch.

### Step 7 — Commit

```
git add -A
git commit -m "expo-figma normalize-imports: relative → @/ ($COUNT files)"
```

Single commit, since this is a mechanical pass.

## What to keep relative

Not all relative imports should be absolute-ified:

### Co-located siblings within a "unit"

If `components/Foo/Foo.tsx` imports `./Foo.styles`, keep relative.
The sibling will always travel with the unit.

Heuristic: if the imported file is in the same directory AND has the
same basename prefix (`Foo.tsx` ↔ `Foo.styles.ts`), keep relative.

### `index.ts` re-exports of immediate children

```ts
// components/feature-a/index.ts
export * from './OrganismA';
export * from './ChatHeader';
```

Keep relative. The index re-exports its directory.

### Inline same-folder utilities

```ts
// components/auth/LoginForm.tsx
import { validateEmail } from './validators';
```

Judgement call. If `validators.ts` is single-component utility, keep
relative (it travels with). If it's shared across the auth dir, lift
to a shared location and absolute-ify.

Default: **convert to absolute** unless the heuristics above match.

## Idempotency

Running on already-normalized code is a no-op. Detection:

- A `from '@/...'` import already absolute → skip
- A `from '../...'` import → candidate for conversion
- A `from './...'` import → apply "keep relative" heuristics

## Failure modes

| Situation | Response |
|---|---|
| tsconfig has no `@/*` alias | Propose adding it; require user approval |
| Babel module-resolver missing | Propose adding the dep + config; require approval |
| Resolved absolute path doesn't exist | Halt; the relative path was already broken — surface for user |
| Two aliases conflict (e.g., `@/foo` and `~/foo` both valid) | Surface; ask user which to standardize |
| tsc fails after rewrite | Halt; usually indicates a Metro/Babel config divergence — fix before retrying |
| File is auto-generated and shouldn't be touched | Detect via "@generated" header or `.gitignore` glob; skip with note |
| Repo uses non-standard alias (`#/`, `app/`) | Use whatever the tsconfig says; don't force `@/` |

## Edge cases

### Test files importing `../__mocks__/foo`

Convention varies. Typically keep relative (test files travel
together). If `__mocks__` is shared, convert.

### Storybook config imports

`.storybook/main.ts` may import `../components/...`. Convert.

### TS path aliases pointing OUT of the repo

Unusual but possible (`@shared/*` → `../shared/*`). Don't touch
these — they're cross-repo dependencies.

### Aliased imports that route THROUGH `@/`

`@/components/index.ts` → `@/components/atoms/Button.tsx`. The
import in app code stays at `@/components` level; the index re-export
within is already covered by the "keep relative for index" rule.

## What this workflow does NOT do

- Doesn't change the component layout
- Doesn't enforce any naming conventions
- Doesn't generate manifests
- Doesn't add new dependencies without user approval (only proposes)
- Doesn't touch dependency imports (`from 'react-native'` etc.)
- Doesn't reformat code beyond the import line
