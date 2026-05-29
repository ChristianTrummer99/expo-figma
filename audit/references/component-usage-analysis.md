# Component Usage Analysis

How to count actual use sites of a component across the consuming
repo. Loaded by `audit/workflow.md` Step 2.

The goal: find components that have outlived their justification
(0 or 1 use sites — the inverse of the rule of three).

## What counts as a "use site"

A use site is an actual JSX usage of the component, not a mere
import. Examples:

- `<Button onPress={...} />` — counts (1 use site)
- `import { Button } from '@/components/atoms/Button'` without
  any JSX use — does NOT count (dead import)
- `const ButtonAlias = Button;` — does NOT count by itself; only
  counts where `ButtonAlias` is actually rendered
- Re-exports (`export { Button } from '...'`) — does NOT count

## Counting algorithm

```
function countUseSites(componentName, repoRoot):
  files = glob(repoRoot, '**/*.tsx', exclude=['node_modules', 'dist', '__tests__'])
  count = 0
  callSites = []

  for file in files:
    ast = parseTsx(file)
    for jsxElement in walkJsx(ast):
      if jsxElement.openingElement.name === componentName:
        count++
        callSites.push({ file, line: jsxElement.line })

  return { count, callSites }
```

Use a proper TypeScript AST walker (not grep). Grep over-counts
(catches imports + comments) and under-counts (misses JSX in
template literals or strings).

## Aliased imports

When a file does:

```tsx
import { Button as MyButton } from '@/components/atoms/Button';
<MyButton />;
```

The use site is `<MyButton />`, not `<Button />`. Track the
alias map per file during AST walk; when an aliased name is
rendered, count it for the original component.

## Counting in templates and screens

`/app/<screen>.tsx` files definitely contain use sites and must
be walked.

`/components/<tier>/<X>.tsx` files also count — molecules
composing atoms, organisms composing molecules, etc.

Tests (`__tests__/` or `*.test.tsx`) DO NOT count. Tests rendering
a component doesn't mean it's in production.

Stories (`*.stories.tsx`) DO NOT count for the same reason.

## Classification thresholds

| Use site count | Classification | Default proposal |
|---|---|---|
| 0 | Orphan | Surface for deletion |
| 1 | Single-use | Surface as inline candidate |
| 2 | Borderline | Note; no action |
| 3+ | Healthy | No surface |

The thresholds are tied to the rule-of-three. A component with
3+ use sites is doing its job. Below that, it MAY have outlived
its justification — but the user always decides.

## Exceptions — don't propose action for

### Recently-created components

If `manifest.last_synced` is < 30 days ago, the component is
fresh. It may be on its way to being used; surfacing it as orphan
or single-use is noisy.

Default: skip components with `last_synced < 30 days` from the
orphan/single-use analysis. Show in the metrics block as
"recently created" but don't propose action.

### Templates

Templates (`atomic: template`) frequently have 0–1 use sites by
design — they're layout shells used by ONE screen each. The
rule-of-three doesn't apply.

Default: skip `atomic: template` from inline-candidate proposals.
Surface only TRUE orphans (0 use sites AND no screen file
references the template via Expo router) for removal.

### Atoms that are part of a public design language

Sometimes an atom is created BEFORE its consumers (designing
ahead). User flags these manually with a field in the manifest:

```yaml
audit:
  surface_as_unused: false
  reason: 'public atom — keeping for design system completeness'
```

The audit respects this flag.

## What happens on "inline" approval

For a single-use component proposed for inlining:

1. Read the component's source code
2. Read the call site
3. Inline the component's JSX subtree at the call site
4. Inline the component's styles into the call site's StyleSheet
5. Remove the component file
6. Remove the manifest
7. Optionally remove the Figma component-set (ask user; default:
   yes if no other Figma instances exist)
8. Update `figma.config.yaml.components.entries` (remove)
9. Update `figma.config.yaml.variables.collections[].tokens` if
   the inlining changes token references (usually no)

After inlining, run validators on the touched files.

## What happens on "delete" approval (orphan)

For an orphan component proposed for deletion:

1. Delete the code file (`<Component>.tsx`)
2. Delete the manifest (`<Component>.component.yaml`)
3. Optionally delete the Figma component-set (default: yes)
4. Optionally delete sibling files (`.test.tsx`, `.stories.tsx`,
   `.figma.tsx`)
5. Update `figma.config.yaml.components.entries` (remove)
6. Check `tokens.json` for tokens that were ONLY used by this
   component — surface those for cleanup in Step 3

After deletion, run validators (mostly to catch dangling imports
elsewhere — should be none if the component truly had 0 use
sites, but defensive).

## Sub-cases

### Component used only in tests

If a component has 0 production use sites BUT is rendered in
tests, treat as orphan; the test should be deleted along with the
component.

### Component re-exported from an index

If `/components/atoms/index.ts` does `export { Button } from
'./Button'`, the index has an "import" but no JSX. The audit
walks the index AST to recognize re-exports and ignores them.

If `Button` has 0 JSX use sites elsewhere, even via the index,
it's still orphan. The index re-export becomes stale and gets
cleaned up too.

### Aliased re-exports

`/components/index.ts`:
```ts
export { Button as PrimaryButton } from './atoms/Button';
```

If `PrimaryButton` has JSX use sites somewhere, the use site
count for `Button` is non-zero (counted via alias trace).

## Performance

For a repo with ~50 components and ~200 `.tsx` files:

- AST parse all files: 2–5 seconds (one-time)
- Per-component count: ~50ms each, ~2.5 seconds total
- Total audit Step 2 time: ~5–10 seconds

Cache the AST parses within an audit session. Re-runs that scan
the same files don't reparse.

## When a count seems wrong

If the user sees a component flagged as orphan that they "know is
used", check:

- Is the use site inside `__tests__` or `*.stories.tsx`? (Doesn't
  count)
- Is the use site inside a dynamic import / lazy load? (Walker
  should catch but might miss)
- Is the use site behind a feature flag? (Still counts — JSX is
  JSX whether or not it renders)
- Did the user rename the import recently? (The audit re-scans
  fresh each run, so this should not matter)

If the user disagrees with the orphan flag, they defer or add
`audit.surface_as_unused: false` to the manifest with a reason.
