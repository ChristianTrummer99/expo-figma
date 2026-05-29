# Sibling Detection Reference

Identify co-located files that belong to a component, so the unit
moves as one. Loaded by `reorganize-components/workflow.md` Phase 0.2
and consulted during every per-unit move in Phases 1–4.

A "unit" = the `.tsx` component file + every sibling that pairs with
it. Moving the `.tsx` alone leaves orphan files and broken sibling
imports.

## Sibling file patterns

Given a component file `<Name>.tsx` in directory `D`, scan `D` for:

| Sibling filename | What it is | Action |
|---|---|---|
| `<Name>.styles.ts` / `<Name>.styles.tsx` | Externalized style factory or StyleSheet | Move with unit |
| `<Name>.types.ts` / `<Name>.types.tsx` | Type-only re-exports for the component | Move with unit |
| `<Name>.test.tsx` / `<Name>.test.ts` | Component tests | Move with unit |
| `<Name>.stories.tsx` / `<Name>.stories.ts` | Storybook stories | Move with unit |
| `<Name>.figma.tsx` / `<Name>.figma.ts` | Code Connect template | Move with unit |
| `use<Name>.ts` / `use<Name>.tsx` | Component-scoped hook | Move with unit IF only the component imports it; surface otherwise |
| `<Name>.constants.ts` | Component-only constants | Move with unit |
| `<Name>.ios.tsx` / `<Name>.android.tsx` / `<Name>.web.tsx` | Platform variants | Move with unit |
| `<Name>.component.yaml` | Manifest (rare pre-reorg) | Move with unit |
| `index.ts` (re-exporting just this component) | Pass-through | See section below |

## Sibling-only-vs-shared check

For `use<Name>.ts` and `<Name>.constants.ts`:

- If the hook/constants file is imported **only** by `<Name>.tsx` and
  `<Name>.test.tsx`: move with unit
- If it's imported by other components or modules: **do not move** —
  it's a shared resource. Surface to user. Likely belongs in
  `/lib/hooks/` or `/lib/constants/` and the imports should be updated
  before the reorg.

Check via grep:

```
grep -rl "useFoo" --include="*.ts" --include="*.tsx" components/ app/ lib/ hooks/
```

If the only hits are the component, the test, and the hook's own
file → move with unit.

## `index.ts` handling

Two patterns to detect:

### Component-folder pattern (rare in this template)

```
components/Button/
  index.ts         ← re-exports Button + types
  Button.tsx
  Button.styles.ts
  Button.test.tsx
```

Here the **whole directory** is the unit. Move the directory wholesale
(or flatten into `components/<tier>/Button.tsx` + siblings; user
decides during pre-flight).

### Sibling-dir pattern (typical)

```
components/feature-a/
  index.ts         ← re-exports many components
  OrganismA.tsx
  ChatHeader.tsx
  ...
```

The `index.ts` is **shared across components** in the dir. When a
component moves out:

1. Update `index.ts` to remove its re-export line
2. After all components leave the dir, delete the `index.ts`
3. Rewrite anywhere that imports from `'@/components/features'` (no
   filename) to import directly from the new path

See `import-rewrite.md` for the import-rewrite mechanics.

## Detection procedure

1. **Identify component file**: `<Name>.tsx`
2. **Glob siblings in same dir**: `<Name>.*`
3. **Filter to known patterns** per the table above
4. **For ambiguous matches** (e.g., `useFoo.ts`): apply the
   sibling-only-vs-shared check
5. **Record the unit** with all bound siblings

## Output (per unit)

```
unit: Button
  primary:  components/Button.tsx
  siblings:
    - components/Button.test.tsx     (test)
    - components/Button.stories.tsx  (stories)
  shared (not in unit):
    - components/common/useFooHelper.ts  (imported by 3 other components)
```

## Edge cases

### Sibling exists but component file doesn't

If `Foo.test.tsx` exists but `Foo.tsx` doesn't, the test is orphan.
Surface to user; do not auto-include in any move.

### Component file exists but expected sibling missing

Normal — most components have no siblings. Just move the `.tsx`.

### Platform variants without base

`Foo.ios.tsx` + `Foo.android.tsx` but no `Foo.tsx`. The unit's
primary is the platform pair; bind both as siblings of a virtual
"Foo" base. The new path becomes `components/<tier>/Foo.ios.tsx` and
`components/<tier>/Foo.android.tsx`.

### Multi-component file

`components/Card.tsx` exports `Card`, `CardHeader`, `CardBody`. Tests
might be split: `Card.test.tsx`, `CardHeader.test.tsx`. Bind all tests
sharing the prefix as siblings of the multi-component unit.

### Generated files

If a sibling file has a "GENERATED" header comment or matches a
`.gitignore` glob, surface but do not auto-move — the user may
regenerate it post-move.

## Failure modes

| Situation | Response |
|---|---|
| Sibling has a same-named clash at destination | Halt — name collision should have been caught in Phase 0.3 |
| Sibling imports from another sibling using a relative path that won't survive the move | Halt — `normalize-imports` (Phase 0.6) should have prevented this; if not, run it on this unit first |
| Generated file in unit | Surface to user; require explicit "yes move" |
| `useFoo` imported by exactly one external module | Surface as ambiguous; let user decide whether to move with unit or refactor first |
