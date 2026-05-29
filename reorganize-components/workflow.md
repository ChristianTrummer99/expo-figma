# reorganize-components workflow

Move every shared component in the consuming repo into the
contract-required 5-tier atomic folder layout
(`/components/{atoms,molecules,organisms,templates}/`), rewriting all
import sites, generating manifests, and committing per micro-cycle so
every move is independently revertable.

This workflow is opinionated, slow, and safety-first. It expects to
take many turns and many commits. That is the design — see
`shared/atomic-structure.md` for why this contract matters and why
half-done is worse than not-started.

## When to run

- User says: "reorganize components", "do the atomic reorg",
  "move components into atomic folders", "atomic-structure migration"
- After `expo-figma:setup` has run but Step 5 was deferred (typical)
- Before `expo-figma:push-system`, since push-system reads atomic tiers
  from component paths
- After a major component-adding spree, to bring new flat components
  into the atomic layout (idempotent re-run)

## What this workflow produces

When done, the consuming repo has:

1. Every shared component lives under `/components/<tier>/<Name>.tsx`
2. Every co-located sibling (`.styles.ts`, `useFoo.ts`, `.test.tsx`)
   moved with its component
3. Every import site rewritten — absolute (`@/`) and relative variants,
   `import type`, `jest.mock` strings, non-code references
4. Every shared component has a `<Component>.component.yaml` manifest
5. Old feature subdirs (`auth/`, `session/`, `features/`, etc.) removed
6. `atomic-placement` validator passes for all tiers
7. `figma.config.yaml.tokens.migration.atomic_reorg.status = 'complete'`
8. Auto-commits per micro-cycle for perfect revertability

## Loads (in order, as phases need them)

Always at workflow start:

1. `shared/design-system-contract.md`
2. `shared/atomic-structure.md`
3. `shared/naming-conventions.md`
4. `shared/reuse-heuristic.md`
5. `reorganize-components/references/discovery.md`

Loaded by phase as needed:

| Phase | Additional refs |
|---|---|
| 0 | `sibling-detection.md`, `name-collision.md`, `dead-and-buried.md` |
| 1–4 | `import-rewrite.md`, `atomic-placement-validator.md`, `per-tier-checklist.md` |
| 1.8, 2.8, 3.8, 4.8 | `setup/references/manifest-generation.md` |
| 5 | `atomic-placement-validator.md` (full repo pass) |

---

## Phase 0 — Pre-flight (one-time, mandatory)

Single user approval gate at the end. All discovery + cleanup decisions
batched into one decision.

### 0.1 Discovery

Load `references/discovery.md` and follow its procedure. Result: a
classified list of every `.tsx` file in the repo, bucketed as:

- `shared-component` — candidate for reorg
- `screen` — already in `/app/`, stays
- `context-provider` — skip (per manifest spec)
- `hook` — skip
- `utility` — skip
- `buried-component-candidate` — inline component inside a hook/util
  file; surface for user, do not auto-extract

### 0.2 Sibling detection

Load `references/sibling-detection.md`. For each `shared-component`,
detect co-located files (`Foo.styles.ts`, `useFoo.ts`, `Foo.types.ts`,
`Foo.test.tsx`, `Foo.stories.tsx`). Bind them to the unit so they move
together.

### 0.3 Name-collision detection

Load `references/name-collision.md`. Project the proposed final paths
(`/components/<tier>/<Name>.tsx`). Surface duplicate-name groups and
propose renames.

### 0.4 Dead-code + buried-component detection

Load `references/dead-and-buried.md`. Identify:

- Shared components with **0 importers** — flag for delete-or-keep
- Components defined inline in hook/util files — flag for extract-or-leave

Both surface to the user; never auto-act.

### 0.5 Classification proposal

Tier each `shared-component` per `shared/atomic-structure.md` decision
rules (composition + naming + data shape + sub-dir hints). Output a
tier-grouped proposal table.

### 0.6 Normalize imports

Invoke `expo-figma:normalize-imports` (the companion workflow) to
convert all relative imports (`'../foo'`, `'../../foo'`) to absolute
(`'@/foo'`) repo-wide. Relative imports become wrong silently when the
source file moves to a different depth — converting up front is the
single most impactful safety step.

Persist completion in
`figma.config.yaml.tokens.migration.atomic_reorg.normalize_imports_at`.

### 0.7 USER GATE — approve full proposal

Show the user a consolidated approval form:

```
Atomic reorganization plan
──────────────────────────

Discovery:
  components/  155 files       shared-component
  app/         27 files        screen (no action)
  lib/         1 file          context-provider (skip)
  hooks/       3 files         hook (skip)
  Buried candidates:           1 (FavoriteButton inside useFeatureModals.tsx)
  Dead components (0 imps):    2 (FauxLoader2, SwipeableComponent)

Classification (155 files):
  atoms       22    [list shown on expansion]
  molecules   24    [...]
  organisms   100   [...]
  templates   9     [...]

Name collisions to resolve (3):
  Header.tsx     in auth/, session/, features/
    → rename to AuthHeader, MoleculeF, MoleculeB

Approve plan?  [yes / edit per-tier / edit collisions / abort]
```

### 0.8 Commit pre-flight

```
git add -A
git commit -m "expo-figma reorg: pre-flight (discovery + normalize + renames)"
```

Records: classification snapshot in
`figma.config.yaml.tokens.migration.atomic_reorg.classification`,
renames applied in `.renames_applied`, dead-component decisions in
`.dead_decisions`.

---

## Phase 1 — Atoms

Move atoms first. They have the smallest dependency footprint
(compose only RN primitives) and they're the foundation every other
tier imports.

Load `references/import-rewrite.md`, `references/atomic-placement-validator.md`,
`references/per-tier-checklist.md`.

### Per-unit micro-cycle (1–3 atom-units per cycle)

A "unit" = one component + all its co-located siblings.

For each atom-unit:

1. **Identify importers.** Grep for the source path across all `.ts*`,
   `.md`, `.mdx`, `.json` files. Cover every import shape per
   `import-rewrite.md`.

2. **`git mv` the unit.** Move the `.tsx` file and every sibling
   (`.styles.ts`, `useFoo.ts`, `.test.tsx`, `.stories.tsx`,
   `.types.ts`). Use `git mv` not `mv` — preserves blame/log.

3. **Rewrite importers.** Update every import path. Cover edge cases
   per `import-rewrite.md`. Includes `jest.mock('...')` strings and
   any non-code refs.

4. **Update or delete sibling-dir index files.** If
   `components/auth/index.ts` re-exports the moved file, update or
   remove the line. If the sibling dir becomes empty, delete the
   `index.ts` entirely.

5. **Verify.** Run `tsc --noEmit` and `eslint --quiet` on the changed
   files. Fail-fast on any new error.

6. **Auto-commit.**
   ```
   git add -A
   git commit -m "expo-figma reorg: atom <Name>"
   ```

7. **Update progress.** Append to
   `figma.config.yaml.tokens.migration.atomic_reorg.completed_units`.

Repeat until all atoms are moved.

### 1.7 Tier-level validation

Run `atomic-placement` validator scoped to atoms (per
`references/atomic-placement-validator.md`):

- No atom imports from `/components/molecules/`, `/organisms/`, or
  `/templates/`
- No atom imports another atom (same-tier violation — atoms compose
  only RN primitives per `shared/atomic-structure.md`)
- No new cycles introduced

**Hard-stop on violation.** Surface the violation + fix suggestion.
Do not proceed to manifests until resolved.

### 1.8 Atom manifests

Load `setup/references/manifest-generation.md`. For each moved atom,
generate `<Component>.component.yaml`.

Batch user approval per tier ("approve all atom manifests").

### 1.9 Tier commit

```
git add -A
git commit -m "expo-figma reorg: atom manifests + tier complete"
```

---

## Phase 2 — Molecules

Same pattern as Phase 1, applied to molecules.

Validator additions:

- No molecule imports from `/organisms/` or `/templates/`
- A molecule that imports another molecule is allowed but flagged for
  review per `shared/atomic-structure.md` ("rarely other molecules — flag
  and reconsider")

---

## Phase 3 — Organisms

Same pattern. Validator additions:

- No organism imports from `/templates/`
- **Same-tier composition violations are common here** — hard-stop and
  surface fix suggestions

---

## Phase 4 — Templates

Same pattern. Validator additions:

- Templates can compose other templates (e.g., tab layouts) — allowed

---

## Phase 5 — Final cleanup

### 5.1 Remove empty feature subdirs

After all moves, the old feature subdirs (`auth/`, `session/`,
`features/`, `sheets/`, `vshape/`, `session-generation/`, `profile/`,
`common/`, `ui/`) should be empty. Remove them:

```
for dir in auth session features sheets vshape session-generation profile common ui; do
  rmdir components/$dir 2>/dev/null
done
```

If `rmdir` fails (dir not empty), inspect what's left — likely a
sibling that wasn't moved with its component, or an orphaned
`.DS_Store` / `index.ts`. Resolve before continuing.

### 5.2 Final repo-wide validation

Run `atomic-placement` validator across the whole repo. All tiers
should pass.

Run `tsc --noEmit` and `eslint` for a final clean check.

### 5.3 Update config

In `figma.config.yaml.tokens.migration.atomic_reorg`:

```yaml
status: 'complete'
completed_at: '<ISO date>'
units_moved: <count>
renames_applied: <count>
dead_components_removed: <count>
buried_components_extracted: <count>
```

### 5.4 Final commit

```
git add -A
git commit -m "expo-figma reorg: cleanup + finalize"
```

---

## Idempotency rules

Re-running on a partially-completed reorg must be safe and useful:

- **Phase 0** discovery always runs. Compares against
  `atomic_reorg.classification` to surface drift (e.g., new components
  added since last run).
- **Phase 0.6** `normalize-imports` is itself idempotent — running it
  on already-normalized code is a no-op.
- **Phases 1–4** read `atomic_reorg.completed_units` and skip units
  already moved. New units (added since last run) get classified +
  moved.
- **Phase 5** cleanup is no-op if dirs already removed and config
  already marked complete.

To force a fresh run, the user deletes
`figma.config.yaml.tokens.migration.atomic_reorg.completed_units`.

## Resumability

The skill can be interrupted at any micro-cycle boundary. Re-invoking
picks up where it left off, since each completed unit was committed.

## Failure modes

| If… | Then… |
|---|---|
| Discovery finds component in unexpected location | Surface to user. Don't auto-classify. User decides whether to include or skip. |
| Sibling detection misses a co-located file | tsc catches the broken sibling import. Halt micro-cycle, surface the orphan, ask user to manually pair before retrying. |
| Name-collision rename declined | Halt at user gate. Cannot proceed without resolution. |
| `normalize-imports` produces a tsc regression | Halt. Likely a path resolves differently. Inspect with user. |
| Atom imports another component during move | Same-tier violation — hard-stop. Surface fix suggestion (promote, inline, or reclassify). |
| Manifest generation can't parse a component | Mark `atomic: unknown` and require user choice before tier completes. |
| `git mv` fails (file already gone, untracked, etc.) | Surface. Don't fabricate. |
| User aborts mid-tier | The last commit is the resume point. Safe. |

## Validators run

Continuously, between micro-cycles + at phase ends:

- `atomic-placement` — folder tier matches manifest tier; no same-tier
  or higher-tier imports
- `manifest-consistency` — manifest's `code.path` resolves; `figma.file`
  matches `figma.config.yaml.file.slug`
- `naming-convention` — component name = file name = manifest name

For Phase 2 (where validators don't exist yet), these are scripted in
`scripts/validators/` under the skill.

## What this workflow does NOT do

- Doesn't classify or move files in `/app/` (those are pages per spec)
- Doesn't extract buried components — only surfaces them
- Doesn't push to Figma — that's `expo-figma:push-system`
- Doesn't refactor component internals — only moves + import rewrites
- Doesn't change behavior — every move is a pure relocation

## Where state lives (and where it doesn't)

The skill directory itself stays read-only during a run. All
per-run state lives in the **consuming repo**, under
`design-system/figma.config.yaml` → `tokens.migration.atomic_reorg.*`.
This includes:

- `classification` — the proposed tier per discovered component
- `completed_units` — append-on-commit progress log
- `tiers_complete` — per-tier completion timestamps
- `renames_applied` — pre-collision rename history
- `dead_decisions`, `buried_decisions` — user choices on dead /
  buried components
- `violations_resolved`, `warnings` — validator outputs
- `baseline_tsc_errors` — pre-run tsc baseline for comparison
- `normalize_imports_at` — Phase 0.6 completion timestamp

Why it matters: a skill that writes state into its own directory
collides between repos (every Expo project using this skill would
share state). Keeping state in the consuming repo means each repo
gets its own progress log, idempotent re-runs work per repo, and
the skill stays portable.

Ephemeral state during a single run (e.g., the classification
proposal blob before user approval) is fine in `/tmp/` — that gets
cleaned up by the OS and isn't load-bearing across runs.

**Never write to** `~/.claude/skills/expo-figma/**` during a run.
The only writes to the skill directory happen during the `audit`
workflow's learning-promotion step (a deliberate skill-maintenance
pass) or when a human edits the skill.
