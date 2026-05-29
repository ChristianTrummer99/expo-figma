# Discovery Reference

Comprehensive `.tsx` discovery across the consuming repo. Loaded by
`reorganize-components/workflow.md` Phase 0.1.

The goal: find every `.tsx` file in the repo, classify each into
exactly one bucket, and report. **Never assume** components live only
in `/components/` — the existence of components in unexpected
locations is itself signal.

## Locations to inspect

Mandatory:

- `/components/**`
- `/app/**`
- `/lib/**`
- `/hooks/**`

Configurable (look for and include if present):

- `/screens/**`
- `/views/**`
- `/ui/**`
- `/src/**`
- Any directory the user identifies via `figma.config.yaml.settings.extra_component_dirs`

Excluded always:

- `/node_modules/`
- `**/__tests__/**`
- `**/*.test.tsx`
- `**/*.stories.tsx`
- `/dist/`, `/build/`, `/ios/`, `/android/`
- Anything in `.gitignore`

## Per-file classification

For every `.tsx` file found, classify into exactly one bucket. Apply
heuristics in order — first match wins.

### 1. `screen`

The file is an Expo Router screen.

Heuristics:

- Path starts with `/app/`
- AND default-exports a function component

Per `shared/atomic-structure.md`, pages live in `/app/`. Screens
stay where they are; no action in this reorg.

### 2. `context-provider`

The file's primary export is a React context provider, not a
renderable component.

Heuristics:

- Filename ends with `Context.tsx` or `Provider.tsx`
- OR file contains `createContext(` AND exports a `Provider`-suffixed
  component
- AND the provider's only JSX is `<X.Provider value={...}>{children}</X.Provider>`

Per `manifest-generation.md` "Counter-procedure", context providers
get no manifest. Skip from reorg.

### 3. `hook`

The file is a React hook, possibly with embedded JSX helpers.

Heuristics:

- Filename starts with `use` and matches `use[A-Z]`
- OR file's only exports are functions matching `use[A-Z]\w*`
- File extension is `.tsx` because the hook returns JSX or contains
  JSX-returning helper sub-components

Hooks are skipped from reorg. Note: if a hook contains an inline
component (a capitalized JSX-returning function), flag it as
`buried-component-candidate` (see #6 below) — the hook itself remains
classified as `hook`.

### 4. `utility`

The file exports non-component utilities. Rare for `.tsx` but
possible.

Heuristics:

- No default export AND
- No exported function name is PascalCase AND
- No JSX in any exported function body

Skip from reorg.

### 5. `shared-component`

The file is a reusable component intended for use in multiple sites.
**The reorg target.**

Heuristics (all should hold):

- Has a default export OR a named export with PascalCase
- The exported function returns JSX
- Path is NOT in `/app/`
- Does NOT match the earlier buckets (context, hook, utility)

This is the union of "everything in `/components/`" PLUS any
PascalCase-exporting `.tsx` files outside `/components/` and `/app/`.

### 6. `buried-component-candidate`

A capitalized JSX-returning function defined inside a file that's
otherwise classified as `hook` or `utility`.

Heuristics:

- File is classified as `hook` or `utility`
- File contains a function declaration `function <PascalName>(...) {`
  or `const <PascalName> = (...) =>` AND
- That function body contains a `return <` (JSX) AND
- The component is referenced elsewhere in the file (used by the
  hook) OR exported from the file

Examples to expect:

- `FavoriteButton` inside `hooks/useFeatureModals.tsx`

**Action**: surface to user as an extraction candidate. Do NOT
auto-extract — the user decides whether to lift the component into
`/components/<tier>/<Name>.tsx` or leave embedded.

## Discovery procedure

1. **Glob** `.tsx` files across mandatory + configured locations,
   honoring exclusions.

2. **Per file**: read the imports and exports (top of file is usually
   sufficient — first ~50 lines). Apply heuristics in order.

3. **Buried sub-component scan**: for every `hook` and `utility` file,
   scan the full file for capitalized JSX-returning functions.

4. **Build the report.**

## Report format

Render as a table for the user, grouped by bucket:

```
Component discovery — /Users/.../consuming-repo

shared-component (155):
  components/Button.tsx
  components/FormField.tsx
  components/auth/LoginForm.tsx
  ... (152 more)

screen (27):
  app/settings.tsx
  app/onboarding.tsx
  app/(tabs)/me.tsx
  ... (24 more)

context-provider (skip — 2):
  lib/context/AuthContext.tsx
  hooks/ThemeContext.tsx

hook (skip — 2):
  hooks/useFeatureModals.tsx
  hooks/useExampleSheet.tsx

utility (skip — 0):

buried-component-candidate (1):
  FavoriteButton  in  hooks/useFeatureModals.tsx
    → exported? false
    → used by: useFeatureModals (one site)
    → suggestion: leave embedded; extract only if needed elsewhere

Files inspected: 188
Bucketed: 188 (no unclassified)
```

If any file ends up unbucketed (none of the heuristics matched),
**halt and surface** rather than guessing. The repo probably has an
unusual pattern that deserves explicit handling.

## Edge cases

### Multi-component files

`export { Card, CardHeader, CardBody }` — one file, three components.

Classification: **count the file as one unit** under the dominant
component (typically the first PascalCase export, often used as the
filename). Note all exports in the discovery report.

Per `manifest-generation.md`, the manifest can list multiple exports
under `code.exports`.

### Forwarded refs

`forwardRef<Ref, Props>((props, ref) => ...)`

Classification: treat as a shared component. The display name comes
from the assignment target (`const Foo = forwardRef(...)`).

### HOC wrappers

`memo(Foo)`, `observer(Foo)`

Classification: unwrap. Use the inner component's identity.

### `.ios.tsx` / `.android.tsx` / `.web.tsx` platform variants

Heuristic: a file `Foo.ios.tsx` is a platform-specific implementation
of `Foo`. Bind it as a **sibling** of `Foo.tsx` (see
`sibling-detection.md`).

If `Foo.tsx` doesn't exist but `Foo.ios.tsx` and `Foo.android.tsx`
both do, the dominant name is `Foo` and both move together as the
unit.

### Files in non-standard locations

If a `.tsx` file exists in e.g. `/utils/charts/` or `/widgets/`,
flag for user. Either include in reorg (add to
`settings.extra_component_dirs`) or skip (mark as `utility`).
