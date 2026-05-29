# Dead & Buried Components Reference

Detect components that the reorg should NOT auto-move. Loaded by
`reorganize-components/workflow.md` Phase 0.4.

Two categories:

1. **Dead components** — declared and exported, but no module
   imports them. Net-zero use.
2. **Buried components** — defined inline inside a hook, utility, or
   another component file. Not separately exported as a shared
   component, but structurally one.

Both surface for user decision. The reorg workflow **never
auto-deletes** dead components and **never auto-extracts** buried
ones.

## Dead-component detection

### Procedure

For each `shared-component` (from `discovery.md`):

1. Compute the component's exported name(s).
2. Grep the repo for imports of that name from the component's path.
3. Count distinct importer files (excluding the component's own
   test/stories siblings).
4. If count == 0, the component is dead.

### Caveats

- **Tests and stories don't count as importers.** A component used
  only by `Foo.test.tsx` is dead in production terms.
- **Re-exports may mask imports.** If `components/feature-a/index.ts`
  re-exports `OrganismA` and consumers import from
  `'@/components/features'`, the grep needs to count those too.
  Resolve re-export chains.
- **Dynamic imports** can hide consumers. If a string-keyed dynamic
  import like `await import('@/components/${name}')` exists anywhere,
  flag for manual review.

### Report

```
Dead components (0 importers): 2

  components/FauxLoader2.tsx
    - exports: FauxLoader2
    - last touched in git: 2025-03-14
    - has tests: no
    - suggestion: delete

  components/SwipeableComponent.tsx
    - exports: SwipeableComponent
    - last touched in git: 2025-02-08
    - has tests: yes (SwipeableComponent.test.tsx — also dead)
    - suggestion: delete

  For each, decide:
    [delete] - rm + remove tests + remove any storybook entries
    [keep]   - classify and move anyway; future-use placeholder
    [skip]   - leave in place, don't touch this run
```

### Applying user decision

| Decision | Action |
|---|---|
| `delete` | `git rm` the component + its siblings; commit individually: `expo-figma reorg: delete dead component <Name>` |
| `keep` | Classify and include in the reorg as if it had importers |
| `skip` | Add to `figma.config.yaml.tokens.migration.atomic_reorg.dead_decisions.skip` and exclude from this run; re-prompt on next run |

## Buried-component detection

A buried component is a capitalized JSX-returning function defined
inside a file that the discovery classifier put in `hook` or
`utility`.

### Procedure

For each file classified as `hook` or `utility` (from `discovery.md`):

1. Parse function declarations:
   - `function <PascalName>(...)`
   - `const <PascalName> = (...) =>` (arrow)
2. For each PascalName, check if the body contains JSX (`return <`,
   `<Foo`, etc.).
3. If yes, it's a buried-component-candidate.

Also detect inline-rendered anonymous components:

- `const NoNameRow = () => <View><Text>...</Text></View>` inside a
  larger render function — these are anonymous functional renders
  that could be promoted but typically shouldn't.

Skip purely-functional or non-JSX functions (utility helpers).

### Heuristics for "should this be extracted?"

Not every buried component should be extracted. Surface to user with
analysis:

| Indicator | Suggests |
|---|---|
| Used in >1 place inside the file | Maybe extract |
| Used in exactly 1 place inside the file | Inline-only; don't extract |
| Has its own props | Maybe extract |
| Returns trivial JSX (`<Text>{x}</Text>`) | Don't extract — too small |
| Has internal state (`useState`) | Lean extract |
| Is exported from the file | Extract (it's already shared) |

### Report

```
Buried-component candidates: 1

  FavoriteButton  in  hooks/useFeatureModals.tsx
    - exported: false
    - used in: 1 site inside the hook (line 89)
    - has props: yes ({ exampleId?: string })
    - has state: no
    - returns JSX: yes
    - LOC: 23

    Analysis: small inline component, single use site, only props are
    flat strings. Extracting buys little.

    Suggestion: leave embedded.

  Decisions:
    [extract] FavoriteButton  → components/atoms/FavoriteButton.tsx
    [leave]   FavoriteButton  stays inline (default if not chosen)
```

### Applying user decision

| Decision | Action |
|---|---|
| `extract` | Create a new file at proposed path. Move the function body. Rewrite the source file to import the new component. Generate a manifest. Commit as a separate reorg-prep step BEFORE Phase 0.8. |
| `leave` | Note in `figma.config.yaml.tokens.migration.atomic_reorg.buried_decisions.leave` |

Extraction is non-trivial — it's effectively a refactor, not a
mechanical move. The skill performs it but surfaces the diff for
explicit user approval before committing.

## When to NOT surface

These don't count as buried-candidates and shouldn't be reported:

- Functions exported as `React.memo`-wrapped (already first-class)
- Functions named with non-PascalCase
- Functions that are render-prop bodies passed as args
- Functions inside a component file's local scope where the parent IS
  the component (e.g., a helper inside `Button.tsx` that returns
  partial JSX — that's the component's internals, not a buried
  component)

## Idempotency

Decisions persist in
`figma.config.yaml.tokens.migration.atomic_reorg.dead_decisions` and
`.buried_decisions`. Re-running discovery surfaces only NEW
candidates (e.g., components that have been added/dropped since last
run).

## Failure modes

| Situation | Response |
|---|---|
| Dead-detection finds a component used only in storybook | Don't auto-delete. Surface with a "storybook-only" note. |
| Buried component uses outer-scope variables | Surface; extraction is harder. Recommend `leave` unless user is sure. |
| User declines decision (no choice) | Default to `skip` for dead, `leave` for buried. Re-prompt next run. |
