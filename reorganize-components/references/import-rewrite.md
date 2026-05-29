# Import-Rewrite Reference

Every shape of import that the workflow must detect and rewrite when a
component moves. Loaded by `reorganize-components/workflow.md` during
every per-unit move in Phases 1–4.

Incomplete import-rewrite coverage is the #1 source of post-reorg
bugs. tsc catches most but not all — `jest.mock()` strings, dynamic
imports, and non-code refs slip through.

## Contents

- [The general problem](#the-general-problem)
- Import shapes 1–13: every TS/JS variant the rewriter handles
  - 1. Standard named imports
  - 2. Default imports
  - 3. Type-only imports
  - 4. Namespace imports
  - 5. Side-effect imports
  - 6. Multi-line imports
  - 7. Dynamic imports
  - 8. `require()` calls
  - 9. `jest.mock()` strings (silent-failure risk — read closely)
  - 10. Re-exports
  - 11. Relative paths (and why pre-flight normalization matters)
  - 12. Path-mapped imports (non-`@/` aliases)
  - 13. Babel module-resolver aliases
- [Non-code reference shapes](#non-code-reference-shapes) — Markdown, JSON config, linter ignore files
- [Rewrite procedure](#rewrite-procedure-per-moved-component)
- [Validation after rewrite](#validation-after-rewrite)
- [Edge cases](#edge-cases)
- [Failure modes](#failure-modes)

## The general problem

When a component file moves from `components/auth/LoginForm.tsx` to
`components/organisms/LoginForm.tsx`, every reference to the old path
across the repo must update. The references come in many shapes.

## Import shapes to detect

### 1. Standard named imports

```ts
import { LoginForm } from '@/components/auth/LoginForm';
import { LoginForm, type LoginFormProps } from '@/components/auth/LoginForm';
import { LoginForm as Form } from '@/components/auth/LoginForm';
```

Regex pattern:

```
/import\s+(?:type\s+)?\{[^}]*\}\s+from\s+(['"])(.*?)\1/g
```

### 2. Default imports

```ts
import LoginForm from '@/components/auth/LoginForm';
import LoginForm, { type LoginFormProps } from '@/components/auth/LoginForm';
```

Regex:

```
/import\s+\w+(?:\s*,\s*\{[^}]*\})?\s+from\s+(['"])(.*?)\1/g
```

### 3. Type-only imports

```ts
import type { LoginFormProps } from '@/components/auth/LoginForm';
import { type LoginForm } from '@/components/auth/LoginForm';
```

Caught by the type-aware regex in #1.

### 4. Namespace imports

```ts
import * as LoginFormModule from '@/components/auth/LoginForm';
```

Regex:

```
/import\s+\*\s+as\s+\w+\s+from\s+(['"])(.*?)\1/g
```

### 5. Side-effect imports

```ts
import '@/components/auth/LoginForm';
```

Regex:

```
/import\s+(['"])(.*?)\1/g
```

### 6. Multi-line imports

```ts
import {
  LoginForm,
  LoginFormProps,
  LOGIN_FORM_DEFAULTS,
} from '@/components/auth/LoginForm';
```

Single-line regexes fail. Use a more permissive pattern:

```
/import\s+(?:type\s+)?\{[\s\S]*?\}\s+from\s+(['"])(.*?)\1/g
```

The `[\s\S]*?` (dotall) handles newlines.

### 7. Dynamic imports

```ts
const { LoginForm } = await import('@/components/auth/LoginForm');
const LoginForm = (await import('@/components/auth/LoginForm')).default;
```

Regex:

```
/import\s*\(\s*(['"])(.*?)\1\s*\)/g
```

### 8. `require()` (less common in TS but exists)

```ts
const { LoginForm } = require('@/components/auth/LoginForm');
```

Regex:

```
/require\s*\(\s*(['"])(.*?)\1\s*\)/g
```

### 9. `jest.mock()` strings

```ts
jest.mock('@/components/auth/LoginForm');
jest.mock('@/components/auth/LoginForm', () => ({ ... }));
```

Critical: jest.mock with the wrong path becomes a silent no-op
mock. The test passes but the real component renders. **Must detect.**

Regex:

```
/jest\.(?:mock|unmock|doMock|dontMock)\s*\(\s*(['"])(.*?)\1/g
```

### 10. Re-exports

```ts
export { LoginForm } from '@/components/auth/LoginForm';
export * from '@/components/auth/LoginForm';
export type { LoginFormProps } from '@/components/auth/LoginForm';
```

Regex:

```
/export\s+(?:type\s+)?\{[^}]*\}\s+from\s+(['"])(.*?)\1/g
/export\s+\*\s+from\s+(['"])(.*?)\1/g
```

### 11. Relative paths

```ts
import { FormField } from './FormField';
import { Button } from '../Button';
import { Spacing } from '../../design-system/tokens';
```

**Pre-flight (Phase 0.6) should have converted all relative paths to
`@/` absolute paths**. If you encounter a relative path during a
per-unit move, the pre-flight skill either wasn't run or missed
something — surface as a problem rather than guessing.

If you must handle them: compute the resolved absolute path
(filesystem-relative to the file being read), then check against the
moving file's old path.

### 12. Path-mapped imports (non-`@/` aliases)

```ts
import { LoginForm } from '~components/auth/LoginForm';
```

Some repos use `~` or other prefixes. Check `tsconfig.json` and
`babel.config.js` for `paths`/`alias` settings. Rewrite accordingly.

### 13. Babel module-resolver aliases

Check `babel.config.js` for `babel-plugin-module-resolver` setup. If
present, the alias mapping may reference component paths:

```js
{
  plugins: [
    ['module-resolver', {
      alias: {
        '@auth/LoginForm': './components/auth/LoginForm'
      }
    }]
  ]
}
```

If found, the alias values need updating to point at new locations.

## Non-code reference shapes

### Markdown / MDX

Storybook stories, ADRs, READMEs may reference paths:

```md
See [`LoginForm`](../components/auth/LoginForm.tsx).
```

Regex (looser, since markdown links vary):

```
/\(([^)]*)(?:components\/[^)]+)\)/g
/`(@?\/components\/[^`]+)`/g
```

Grep `.md`, `.mdx` files across the repo.

### JSON config

`jest.config.js`, `tsconfig.json` `paths`, `metro.config.js` resolver
settings may reference paths. Inspect for `auth/LoginForm` substrings
when moving.

### Linter / formatter ignore files

`.eslintignore`, `.prettierignore` may have explicit paths. Update if
present.

## Rewrite procedure (per moved component)

1. **Compute old + new path** in `@/` form.
   - Old: `@/components/auth/LoginForm`
   - New: `@/components/organisms/LoginForm`

2. **Grep for old path** across the repo (use the union of all
   import shapes above):
   ```
   grep -rln "components/auth/LoginForm" --include="*.ts" --include="*.tsx" \
       --include="*.js" --include="*.json" --include="*.md" --include="*.mdx"
   ```

3. **For each hit**, read the file and rewrite. Use a precise
   string replace (not regex with the path baked in — strings vary in
   quoting). Strategy: find the literal old path with its surrounding
   quote, replace with the new path keeping the same quote.

4. **Verify quote type preserved**: don't accidentally normalize
   single quotes to double.

5. **Run `tsc --noEmit`** scoped to changed files (or full repo for
   safety).

6. **Run `eslint`** on changed files if `eslint-plugin-import` is
   present — catches dynamic-import path errors tsc misses.

## Validation after rewrite

| Check | How |
|---|---|
| No remaining references to old path | `grep -rln "<old-path>" .` returns empty |
| New path resolves | tsc passes |
| jest.mock paths updated | grep jest.mock strings for old path |
| Babel alias values updated | manual inspect `babel.config.js` |
| Non-code refs updated | grep `.md` / `.mdx` for old path |

If grep returns any hit on the old path, surface — do not silently
continue.

## Edge cases

### Same-named files in old and new location

If the old path was `components/auth/Header` and the new path is
`components/organisms/Header`, but `components/organisms/Header.tsx`
already exists (different component), name-collision (Phase 0.3)
should have caught it. If it slipped through, halt.

### Reexport chains

`components/index.ts` re-exports from `components/auth/index.ts` which
re-exports `LoginForm`. After moving `LoginForm`, both index files
need updates.

Detect by following re-export chains during sibling detection.

### Path is referenced inside the component itself

Self-references like `useEffect(() => log('LoginForm rendered'))` are
strings, not paths — fine. But `const PATH = '@/components/auth/LoginForm'`
followed by a `import(PATH)` is a runtime reference that tsc won't
catch. Surface to user during the rewrite.

### Circular imports introduced by move

The reorg shouldn't create cycles, but if it does, ESLint's
`import/no-cycle` rule catches them. Set up if not present.

## Failure modes

| Situation | Response |
|---|---|
| Grep returns hits in unexpected file types | Surface; user decides whether to include the file in the rewrite |
| Rewrite would change a string that's not actually an import | Halt; require user confirmation (precise string-replace strategy should avoid this, but be safe) |
| jest.mock path uses a variable, not a literal | Surface; user must update by hand |
| Babel alias config references old path | Surface; rewrite by hand to avoid breaking other builds |
| Re-export chain has > 3 hops | Halt and surface — the indirection itself is a smell |
