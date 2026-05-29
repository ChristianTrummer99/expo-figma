# Per-Tier Checklist Reference

Defines what "tier done" means before the workflow proceeds to the
next tier. Loaded by `reorganize-components/workflow.md` Phases 1.7,
2.7, 3.7, 4.7.

The reorg workflow is sequential by tier (atoms → molecules →
organisms → templates). A tier is only "done" when every item in this
checklist passes. **No partial tiers**. If the checklist fails, halt
and resolve before the next tier starts.

## Definition of "tier done"

For tier T (one of `atoms`, `molecules`, `organisms`, `templates`):

### 1. All planned units moved

Every component classified as T in
`figma.config.yaml.tokens.migration.atomic_reorg.classification.<T>`
must appear in
`figma.config.yaml.tokens.migration.atomic_reorg.completed_units`.

Check: compare lengths + verify each unit was committed.

### 2. Old feature subdirs cleared of T components

After the moves, no T-classified component should still live in
old feature subdirs (`auth/`, `session/`, etc.).

Check:

```
for file in <T-classified-files>; do
  current_path=$(realpath "$file" 2>/dev/null || echo "missing")
  expected_prefix="components/<T>/"
  if [[ "$current_path" != *"$expected_prefix"* ]]; then
    echo "Misplaced: $file (still at $current_path)"
  fi
done
```

Halt on any misplacement.

### 3. Atomic-placement validator passes for T

Run the validator (per `atomic-placement-validator.md`) scoped to
the just-completed tier T. Must surface zero hard-stops.

Specifically:

- For T = atoms: no `atoms/<X>.tsx` imports any other `components/*`
- For T = molecules: no `molecules/<X>.tsx` imports from `organisms/`
  or `templates/`. Same-tier (molecule → molecule) is warned, not
  blocked.
- For T = organisms: no `organisms/<X>.tsx` imports from `templates/`.
  Same-tier (organism → organism) is **hard-blocked**.
- For T = templates: no restriction within atomic tier.

### 4. tsc --noEmit passes

Full repo tsc must pass (modulo any pre-existing errors documented in
`figma.config.yaml.tokens.migration.atomic_reorg.baseline_tsc_errors`).

The baseline is captured during Phase 0 — re-running tsc and
comparing surfaces ONLY new errors.

### 5. ESLint passes (if configured)

If the repo has an ESLint config:

```
npx eslint --quiet 'components/<T>/**/*.tsx'
```

Zero errors. Warnings allowed but logged.

### 6. All T manifests generated (after step 1.7 → 1.8)

Every moved T-unit has a `<Component>.component.yaml` next to its
`.tsx`. Manifests have:

- `atomic: <T>`
- `code.path: components/<T>/<Name>.tsx`
- `figma.node_id: ''` (push-system fills later)
- `last_synced: <today>`

Check: glob `components/<T>/*.tsx` + verify a paired
`.component.yaml` for each.

### 7. Old feature-dir index.ts files updated or deleted

For each feature subdir that had a `components/<feature>/index.ts`
re-exporting some T-components:

- If T-components were re-exported, remove their lines from the
  index
- If the index is now empty after T-components leave, mark for
  Phase 5 deletion (not yet — other tiers may still be re-exported)

### 8. No remaining references to old paths

Grep the whole repo for any T-component's old path. Must return zero
hits.

```
for unit in <moved-T-units>; do
  grep -rln "components/<feature>/<unit>" --include="*.ts" --include="*.tsx" .
done
```

If anything returns, that's an import-rewrite miss — halt.

### 9. Auto-commit for the tier's manifest pass

```
git log --oneline | head -1
```

Should be the latest tier-completion commit. If not, something
slipped through commits — surface.

### 10. Progress recorded

`figma.config.yaml.tokens.migration.atomic_reorg.tiers_complete`
appends the tier T with a completion timestamp.

```yaml
tiers_complete:
  atoms:
    completed_at: '<ISO>'
    units_moved: 22
    manifests_generated: 22
  # molecules:    will appear after Phase 2
```

## Tier-completion report

After all 10 checks pass:

```
Tier complete: atoms

  Units moved:       22
  Siblings moved:    35  (in addition to primary .tsx files)
  Importers updated: 87
  Manifests:         22
  Renames applied:   3 (recorded in figma.config.yaml)
  Same-tier warns:   0  (atoms forbidden)
  Validator status:  PASS
  tsc status:        PASS (5 baseline errors unchanged)
  eslint status:     PASS
  Commits:           23  (1 per unit + 1 tier-finalization)

  Next: Phase 2 — molecules (24 units expected)

  Continue? [yes / pause / abort]
```

The user can pause between tiers if they want a checkpoint.

## When a checklist item fails

| Item | Failure → action |
|---|---|
| 1 (units moved) | Halt. Identify missing units. Resume their micro-cycle. |
| 2 (old dirs clear) | Halt. The orphaned file likely had a name collision miss. Manual placement. |
| 3 (validator) | Hard-stop per `atomic-placement-validator.md`. Apply fix option. |
| 4 (tsc) | Halt. New errors are real — usually a missed import rewrite. Locate via grep. |
| 5 (eslint) | Halt. Inspect specific lint errors. |
| 6 (manifests) | Re-run manifest generation for missing units. |
| 7 (index.ts) | Update/delete the index. Re-grep for stale re-exports. |
| 8 (old paths) | Find the missed file. Apply rewrite. |
| 9 (commits) | Surface the uncommitted state. User reviews + commits. |
| 10 (progress record) | Append the entry. |

## Idempotency

If a tier is already marked complete in `tiers_complete`, the
checklist is a no-op re-verification. New components added since
last run get picked up by Phase 0 discovery on re-run.

## Edge cases

### Zero units in a tier

If discovery surfaces 0 templates, the templates tier completes
immediately with empty progress.

### Tier has only warnings (molecule → molecule)

Warnings allowed. Logged in `atomic_reorg.warnings`. Tier proceeds.

### Manifest generation fails for a unit

Mark that unit `atomic: unknown` and block tier completion until the
user resolves.
