# Atomic-Placement Validator Reference

Validator rules enforced between tiers and at workflow end. Loaded by
`reorganize-components/workflow.md` Phases 1.7, 2.7, 3.7, 4.7, and
5.2.

Atomic placement is a hard contract per `shared/atomic-structure.md`.
The validator's job is to catch violations the moment a tier
completes, before manifests get generated and before the next tier
starts. **Same-tier and higher-tier composition violations are
hard-stops** — surface a fix suggestion and halt.

## Rules

### R1 — Folder tier matches manifest tier

For every component file at `components/<tier>/<Name>.tsx`, if a
manifest `<Name>.component.yaml` exists, its `atomic:` field must
equal `<tier>`.

Mismatch indicates a botched move or stale manifest.

### R2 — No higher-tier imports

Strict composition direction. Allowed and forbidden:

| Component at | May import from | Must not import from |
|---|---|---|
| `atoms/` | RN primitives, external libs only | `molecules/`, `organisms/`, `templates/`, any same-tier `atoms/` |
| `molecules/` | `atoms/`, RN primitives, external libs | `organisms/`, `templates/` |
| `organisms/` | `molecules/`, `atoms/`, RN primitives, external libs | `templates/` |
| `templates/` | `organisms/`, `molecules/`, `atoms/`, RN primitives | (no higher tier) |

### R3 — Same-tier composition

| Tier | Same-tier compose? |
|---|---|
| `atoms/` | **Forbidden** (atoms compose only RN primitives) |
| `molecules/` | Allowed but **flagged** (per `shared/atomic-structure.md`: "rarely other molecules — flag and reconsider") |
| `organisms/` | **Forbidden** (signals a tier-promotion candidate or duplication) |
| `templates/` | Allowed (templates can compose templates, e.g. tab layouts) |

### R4 — No cycles

No import cycle within `/components/`. ESLint `import/no-cycle` if
available; otherwise traverse the import graph from each tier.

### R5 — `/app/` may compose anything

Pages (in `/app/`) can compose from any tier. No restriction.

### R6 — Components don't escape the contract

A component file outside `components/<tier>/` (e.g., orphaned in
`components/` flat, or back in a feature dir) is a contract
violation. Discovery should have caught it; the validator double-checks.

## Detection procedure

For a given scope (a tier, or full repo):

1. **Enumerate components** under the scope.
2. **Parse imports** from each `.tsx` file (read top of file or use a
   light AST).
3. **Resolve each import**: ignore RN/external; for `@/components/*`
   imports, extract the target tier from the path.
4. **Apply rules R1–R6**.
5. **Collect violations** with file+line refs.

## Violation report format

For each violation:

```
[R3 same-tier] components/atoms/Button.tsx
  imports @/components/atoms/Icon at line 4

  Why this is forbidden:
    Atoms compose only RN primitives. Importing another atom (Icon)
    means Button is structurally a molecule, not an atom.

  Fix options:
    (a) Promote Button to molecule:
        git mv components/atoms/Button.tsx components/molecules/Button.tsx
        + update Button.component.yaml: atomic: molecule
        + rewrite importers

    (b) Inline the Icon usage:
        Replace <Icon name="x"/> with a direct primitive call
        (e.g., <Ionicons name="x"/>) inside Button

    (c) Reconsider Icon:
        If Icon is just a wrapper around Ionicons with no logic,
        delete Icon and use Ionicons directly everywhere.

  Hard-stop: tier cannot be marked complete until resolved.
```

Always give 2–3 actionable fix options. Pick the right depth: novice
users want concrete shell commands; experienced users want the
options enumerated.

## When to hard-stop vs warn

| Rule | Action |
|---|---|
| R1 mismatch | Hard-stop (data inconsistency) |
| R2 violation (higher tier import) | Hard-stop |
| R3 same-tier on atoms | Hard-stop |
| R3 same-tier on organisms | Hard-stop |
| R3 same-tier on molecules | Warn + log (allowed but noted) |
| R3 same-tier on templates | OK (no action) |
| R4 cycle | Hard-stop |
| R6 misplaced component | Hard-stop |

Hard-stops require user input. Warns get appended to
`figma.config.yaml.tokens.migration.atomic_reorg.warnings` for
review later.

## How fixes get applied

After the user picks a fix option:

### Promote (move up a tier)

1. `git mv` the file to the higher tier
2. Update the manifest's `atomic:` field
3. Rewrite all importers (which still work since `@/components/<old>/<Name>`
   is now `@/components/<new>/<Name>` — different tier, same name)
4. Re-run validator on the new tier
5. Commit:
   ```
   git commit -m "expo-figma reorg: promote Button atom→molecule (composition fix)"
   ```

### Inline / delete

1. Refactor the component to remove the forbidden import
2. tsc + lint
3. Commit:
   ```
   git commit -m "expo-figma reorg: inline Icon in Button (atom composition fix)"
   ```

### Reclassify (no move, manifest only)

If the file is in the right place per its actual composition but
the manifest was wrong:

1. Update the manifest's `atomic:` field
2. Commit:
   ```
   git commit -m "expo-figma reorg: reclassify Button.component.yaml (manifest fix)"
   ```

## Idempotency

Validator passes are stateless — running twice gives the same answer.

Resolved violations are tracked in
`figma.config.yaml.tokens.migration.atomic_reorg.violations_resolved`
so re-runs of the reorg workflow can confirm the fix stuck.

## Edge cases

### External libraries with same-tier-looking imports

`import { Button } from 'react-native-paper'` — not an atomic
violation. The validator ignores non-`@/components/*` imports.

### Type-only imports

```ts
import type { ButtonProps } from '@/components/atoms/Button';
```

A type import IS still a structural dependency per the atomic
contract. Treat the same as a value import.

### Re-export through index

If `components/atoms/Button.tsx` is reached via
`components/atoms/index.ts`, the validator follows the index resolution
and judges by the ultimate source file's tier (which is the same
tier — index is co-located).

### Dynamic imports

`await import('@/components/molecules/Foo')` from an atom is still a
violation. Treat the same as static.

### Pre-existing violations from before reorg

The validator surfaces all violations, including ones that existed
before the reorg started (e.g., a flat-layout component that
imported another flat-layout component, both now sitting at the
wrong tier). The reorg is the moment of truth — pre-existing
violations don't get grandfathered.

## Failure modes

| Situation | Response |
|---|---|
| Validator finds violations in not-yet-moved files | Expected during mid-reorg. Scope the validator to the just-completed tier. |
| ESLint `import/no-cycle` not configured | Use a fallback graph traversal in the validator |
| Fix option declined; user chooses "later" | Halt. Tier cannot complete. User must resolve or revert the offending move. |
| Fix introduces a NEW violation (uncommon but possible) | Re-validate after fix; iterate until clean |
