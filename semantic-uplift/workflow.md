# semantic-uplift workflow

Rename "preserved-name" semantic tokens (from `setup`'s
faithful-migration default) to true semantic best-practice names.

Preserved names look like `semantic.color.primary`,
`semantic.color.text`, `semantic.color.background` — they reflect
whatever the consuming repo called them before migration. True
semantic names look like `semantic.color.action.primary`,
`semantic.color.text.primary`, `semantic.color.surface.background` —
they describe *intent*, not just role.

This workflow is **optional**, **opt-in**, and **disruptive** — it
rewrites token names everywhere (in `tokens.json`, in code, in Figma
variables, in manifests, in `figma.config.yaml`). Run it after the
pipeline is stable, when you want the cleaner naming.

## When to run

- User explicitly invokes: "rename tokens to semantic names",
  "semantic uplift", "make my tokens more semantic", "rename primary
  to action.primary"
- Optional follow-up to `setup`
- After `audit` reveals recurring naming-related learnings

## Required preconditions

Run `setup` and `push-system` first. Specifically:

- `/design-system/tokens.json` exists and is DTCG-valid
- `/design-system/figma.config.yaml` exists with a resolvable
  `file.key`
- Figma variables exist (run `push-system` if not)
- Component manifests exist (`*.component.yaml` files)
- Git working tree is clean (or user explicitly confirms proceeding
  on a dirty tree)

If any precondition fails, stop and tell the user what to run first.

## Loads (in this order)

1. `shared/design-system-contract.md`
2. `shared/token-format.md`
3. `shared/naming-conventions.md`
4. `shared/atomic-structure.md`
5. `shared/reuse-heuristic.md`
6. `setup/references/token-migration.md` (for naming rules + the
   tokens.ts regeneration template)
7. `setup/references/figma-config-schema.md` (to update the registry)

---

## The uplift rule book

Before proposing any renames, the AI loads this rule book. It's the
mapping from common preserved names to true semantic names. The
rules are heuristics — every proposed rename is shown to the user
and they can accept, reject, or rewrite.

### Color uplift rules

| Preserved name pattern | True semantic | Reasoning |
|---|---|---|
| `semantic.color.primary` | `semantic.color.action.primary` | "Primary" is too overloaded; clarify it's an action color |
| `semantic.color.primaryDark` | `semantic.color.action.primary.dark` (nested mode) | Roll dark variants into a `.dark` leaf |
| `semantic.color.primaryLight` | drop or merge into `.light` | "Light primary" is rarely used and creates ambiguity |
| `semantic.color.primaryAccent` | `semantic.color.action.accent` | Accent ≠ primary; promote distinctness |
| `semantic.color.text` | `semantic.color.text.primary` | Every text scale needs a baseline + variants |
| `semantic.color.textSecondary` | `semantic.color.text.secondary` | Nest under `text.*` |
| `semantic.color.textTertiary` | `semantic.color.text.tertiary` | Same |
| `semantic.color.background` | `semantic.color.surface.background` | "Background" is a surface role |
| `semantic.color.sheetBackground` | `semantic.color.surface.sheet` | Same |
| `semantic.color.backgroundSecondary` | `semantic.color.surface.elevated` | Often this is what `backgroundSecondary` means |
| `semantic.color.border` | `semantic.color.border.default` | Allow more border roles later (focus, error) |
| `semantic.color.error` | `semantic.color.feedback.error` | Group with success/warning/info |
| `semantic.color.success` | `semantic.color.feedback.success` | Same |
| `semantic.color.successLight` | `semantic.color.feedback.success.subtle` | Alpha variant → subtle |
| `semantic.color.successLighter` | `semantic.color.feedback.success.faint` | Lighter alpha |
| `semantic.color.successLightest` | `semantic.color.feedback.success.faintest` | Lightest alpha |
| `semantic.color.disabled` | `semantic.color.state.disabled` | Group with state colors |
| `semantic.color.link` | `semantic.color.action.link` | Links are an action class |
| `semantic.color.buttonText` | `semantic.color.text.onAccent` | "Text on a primary-tinted background" |
| `semantic.color.buttonTextDisabled` | `semantic.color.text.onAccent.disabled` | Same family |
| `semantic.color.buttonUnselected` | `semantic.color.surface.unselected` | A surface role |
| `semantic.color.buttonUnselectedText` | `semantic.color.text.primary` (alias) | Often this IS just primary text |
| `semantic.color.chipInactive` | `semantic.color.text.tertiary` (alias) | Same family as the inactive label color |
| `semantic.color.iconDefault` | `semantic.color.action.primary` (alias) | Frequently the same |
| `semantic.color.menuItemText` | `semantic.color.action.primary` (alias) | Same |
| `semantic.color.menuItemBackground` | `semantic.color.surface.pressed` | The hover/press surface |
| `semantic.color.backdropOverlay` | `semantic.color.surface.scrim` | Modal scrim |
| `semantic.color.shadowDefault` | `semantic.color.shadow.default` | Group under shadow |
| `semantic.color.transparent` | drop | Keep as a CSS literal; not a real token |
| `semantic.color.accentYellow` | `semantic.color.accent.yellow` | Group accents |
| `semantic.color.linearGradientPurple` | `semantic.color.accent.purple` | Same |

### Domain-named color rules

For domain-specific tokens (`featureAccent`, `featureSecondary`, `noteText`,
`categoryColors.*`, etc.), the uplift is LIGHTER — these have
real meaning and don't need to be flattened into generic semantic
categories.

| Preserved name | True semantic | Reasoning |
|---|---|---|
| `semantic.color.featureAccent` | keep as-is | Domain identity |
| `semantic.color.featureSecondary` | keep as-is | Domain identity |
| `semantic.color.featureProgressActive` | keep as-is | Domain identity |
| `semantic.color.featureProgressIdle` | keep as-is | Same |
| `semantic.color.featureCardBackground` | `semantic.color.feature.surface` (NESTED) | Move under `feature.*` for grouping |
| `semantic.color.featureAccentBackground` | `semantic.color.feature.accent.background` | Same |
| `semantic.color.featureSecondaryBackground` | `semantic.color.feature.accent.background` | Same |
| `semantic.color.featureMuted` | `semantic.color.feature.muted` | Slightly more descriptive |
| `semantic.color.noteText` | `semantic.color.note.text` | Nest |
| `semantic.color.noteBackground` | `semantic.color.note.background` | Nest |
| `semantic.color.notePlaceholder` | `semantic.color.note.placeholder` | Nest |
| `semantic.color.noteIcon` | `semantic.color.note.icon` | Nest |

### Component-tier nested overrides

`categoryColors.*`, `activeSessionCard.*`, `shinyRectangle.*`,
`poseOverlay.*` already live under `semantic.color.<component>.*`.
Uplift is **flatten or keep**:

- If the nested object describes a single component, KEEP as
  `component.<componentName>.*` (move from `semantic` to `component`
  tier). Reasoning: component-tier overrides belong in the
  component tier per `shared/token-format.md`.
- If the nested object describes a domain (e.g., `categoryColors`
  is a *map* of categories), keep under `semantic.color.categoryType.*`
  with each category as a leaf.

### Spacing / radius / typography uplift

These domains rarely need uplift — `semantic.spacing.m` is already
semantic. But if the consuming repo has weird names (e.g.
`spacing.gutter`, `radius.pill`), surface them and ask whether they
should be merged with standard names or kept.

## The workflow

### Step 0 — Confirm preconditions

Check the required preconditions listed above. If any fail, print
which one and tell the user what to run first.

### Step 1 — Read current tokens

Read `/design-system/tokens.json`. Build the full token tree
in memory. Note which tokens are at `semantic.*` (candidates for
uplift) vs. `primitive.*` (skip — primitives don't get uplifted).

### Step 2 — Build the proposed rename map

For each token at `semantic.*`:

1. Walk the rule book in order; the first matching pattern wins.
2. If no rule matches, classify by name shape:
   - Single-word generic name (`primary`, `text`, `background`) →
     ask user; suggest a nested form
   - Compound camelCase (`textSecondary`, `buttonText`) → propose
     splitting at the camel boundary
   - Domain-prefixed (`feature*`, `note*`, `session*`) → propose
     nesting under the domain key
3. **Look up usage** in the consuming repo:
   - Grep call sites: `Colors.primary`, `Colors.text`, etc.
   - Count usage per token
   - Walk `*.component.yaml` `tokens_used` lists; count manifest
     references
4. Show the proposed map to the user with usage counts:

```
Proposed semantic uplift (47 tokens):

  semantic.color.primary           → semantic.color.action.primary
    Used at: 23 code call sites, 14 component manifests
    Rule: standard ("primary" → action.primary)

  semantic.color.text              → semantic.color.text.primary
    Used at: 89 code call sites, 31 manifests
    Rule: standard (every text scale gets .primary baseline)

  semantic.color.background        → semantic.color.surface.background
    Used at: 31 code call sites, 18 manifests
    Rule: standard ("background" → surface.background)

  semantic.color.featureAccent       → (no change — domain identity)
  semantic.color.categoryColors → (no change — nested map)
  semantic.color.transparent       → (DROP — not a real token)

  ⚠️  Ambiguous (need your call):
  semantic.color.buttonUnselected  → semantic.color.surface.unselected ?
                                  OR semantic.color.surface.button.unselected ?
  Used at: 8 code call sites, 4 manifests

Accept all / select / edit / cancel?
```

### Step 3 — User reviews and approves

The user can:
- **Accept all** — apply every proposed rename
- **Select** — pick which to apply (per-row toggle)
- **Edit** — propose a different target name for a row
- **Cancel** — exit cleanly; nothing changed

Block until the user explicitly approves the final map.

### Step 4 — Git checkpoint (strongly recommended)

Advise:

> Semantic uplift will rewrite 47 tokens across:
>   - tokens.json (47 keys)
>   - tokens.ts (regenerated)
>   - 234 code call sites (estimated)
>   - 51 component manifests
>   - 47 Figma variables (via MCP)
>   - figma.config.yaml
>
> Strongly recommend committing first:
>   git add -A && git commit -m "pre-semantic-uplift checkpoint"

Don't auto-commit. If the user declines, warn and proceed.

### Step 5 — Apply renames atomically

This step is destructive and crosses multiple surfaces. Order:

#### 5a. Rewrite `tokens.json`

For each rename `old → new`:
- Move the leaf from `old` path to `new` path
- Update any internal `{old.path}` reference in `tokens.json` to
  `{new.path}` (semantic→semantic refs do exist for "alias-only"
  tokens)

After all renames, validate:
- No duplicate paths
- All `{ref}` references still resolve
- DTCG `$type` markers intact

If validation fails: roll back the in-memory tree, surface the
conflict, ask the user to resolve.

#### 5b. Regenerate `tokens.ts`

Use the template from `setup/references/token-migration.md` →
"`tokens.ts` typed re-export (complete template)". This rebuilds
the typed re-export from the new `tokens.json`.

The `LightTheme` / `DarkTheme` exports MUST match the new shape.
If a consumer was reading `Colors.primary` and we just renamed to
`Colors.action.primary`, the call sites need to be rewritten
(next step) — `tokens.ts` no longer exposes the old name.

#### 5c. Rewrite code call sites

For each rename, run a typed find-and-replace across `/components/`
and `/app/`:

- Find: `Colors.<old.path>` (the dotted access ending in the
  renamed token)
  - e.g. `Colors.primary` for rename `primary → action.primary`
- Replace: `Colors.<new.path>`
  - e.g. `Colors.action.primary`

Handle these access patterns:
- Direct: `Colors.primary` → `Colors.action.primary`
- Destructured: `const { primary } = useTheme()` → 
  `const { action } = useTheme(); /* use action.primary */`
  (when destructure happens, surface to the user — destructuring
  blocks clean find-and-replace; either rewrite the destructure
  or skip and inline that file manually)
- Backtick interpolation: `` `${Colors.primary}10` `` → 
  `` `${Colors.action.primary}10` ``
- Spread: `...colors.categoryColors` → 
  `...colors.categoryType` (if renamed)

Run `tsc --noEmit` after the batch. **Block on failure.** Surface
the broken file(s); ask the user to resolve before continuing.

#### 5d. Rewrite component manifests

For each `*.component.yaml`:
- Walk `tokens_used`
- Replace any entry matching an old token path with the new path
- Bump `last_synced` to current ISO timestamp
- Recompute `state_hash.code` (the file content changed)

#### 5e. Update Figma variables

Load `figma:figma-use` (mandatory prerequisite). Call `use_figma`
with the file's `fileKey` and a Plugin API script that renames
each variable:

```js
// Input: an array of { oldPath, newPath } pairs derived from the
// approved rename map. Each path is a Figma variable name like
// 'semantic/color/primary' (dotted token path → slash-separated
// Figma variable name).

const renames = INPUT_RENAMES; // injected by caller

const results = [];
for (const { oldPath, newPath } of renames) {
  // Find the variable by name across collections
  const collections = figma.variables.getLocalVariableCollections();
  let found = null;
  for (const c of collections) {
    for (const id of c.variableIds) {
      const v = figma.variables.getVariableById(id);
      if (v && v.name === oldPath) { found = v; break; }
    }
    if (found) break;
  }
  if (!found) {
    results.push({ oldPath, status: 'not-found' });
    continue;
  }
  // Check for naming collision
  const collision = figma.variables
    .getLocalVariables()
    .find(v => v.name === newPath);
  if (collision && collision.id !== found.id) {
    results.push({ oldPath, status: 'collision', existing: collision.id });
    continue;
  }
  found.name = newPath;
  results.push({ oldPath, newPath, status: 'renamed' });
}
return results;
```

After the call, inspect the result array:
- `renamed` count should equal the proposed rename count
- `not-found` entries: surface to user. Variable may have been
  deleted or never pushed (run `push-system` first).
- `collision` entries: stop. The user must resolve the naming
  conflict before re-running.

#### 5f. Update `figma.config.yaml`

In `variables.collections[].tokens`, rename each entry's KEY (the
DTCG path) and VALUE (the Figma variable name):

```yaml
# Before:
tokens:
  'semantic.color.primary': 'semantic/color/primary'

# After:
tokens:
  'semantic.color.action.primary': 'semantic/color/action/primary'
```

In `components.entries`, no token-name references — that data lives
in per-manifest `tokens_used`, already updated in 5d.

Append to `tokens.uplifts`:

```yaml
tokens:
  uplifts:
    - at: <ISO timestamp>
      renames:
        'semantic.color.primary': 'semantic.color.action.primary'
        'semantic.color.text': 'semantic.color.text.primary'
        # ... full map
      reason: 'user-requested semantic uplift'
      reverted: false
```

### Step 6 — Validate the new state

Run validators (Phase 2+):

- `tsc --noEmit` — no broken imports, no missing properties
- ESLint — clean
- `manifest-consistency` — every manifest's `tokens_used` paths
  resolve in the new `tokens.json`
- `figma-variable-coverage` — every variable in `figma.config.yaml`
  exists in Figma; counts match
- `no-hex-outside-design-system` — no regressions

If anything fails: surface what's broken. Offer to roll back via
git (if a checkpoint exists) or to drop into manual cleanup mode.

### Step 7 — Final report

```
expo-figma semantic-uplift complete.

Renamed: 42 tokens
Updated:
  ✅ tokens.json
  ✅ tokens.ts (regenerated)
  ✅ 234 code call sites
  ✅ 51 component manifests
  ✅ 42 Figma variables
  ✅ figma.config.yaml

Skipped (you rejected): 5 tokens (kept as-is)
Dropped (you confirmed): 0 tokens

Warnings:
  - 3 destructuring patterns found in:
      components/molecules/FormField.tsx:42
      components/organisms/OrganismA.tsx:18
      app/(tabs)/me.tsx:91
    These were rewritten as inline access. Review the diff to
    confirm the rewrites read naturally.

Validators:
  ✅ tsc --noEmit
  ✅ eslint
  ✅ manifest-consistency
  ✅ figma-variable-coverage
  ✅ no-hex-outside-design-system

Next steps:
  - Review the diff: git diff HEAD~1
  - If anything reads awkwardly, edit by hand
  - Run expo-figma:sync to verify Figma + code are aligned
```

## Failure modes

| If… | Then… |
|---|---|
| Preconditions fail | Stop at Step 0. Tell user what to run first. |
| User cancels at Step 3 | Exit cleanly. Nothing changed. |
| `tokens.json` validation fails (duplicate, ref break) | Roll back in-memory; show the conflict; ask user to resolve. |
| `tsc --noEmit` fails after code rewrite | Surface the broken file(s); pause. Don't proceed to Figma rewrites until code typechecks. |
| Figma variable not found during 5e | Surface; if many: ask user whether to run `push-system` first. |
| Figma rename hits a collision | Stop. The user must resolve (rename the conflicting variable manually or pick a different target name). |
| Validation fails in Step 6 | Surface the failure; offer rollback (if git checkpoint exists). |
| User wants to undo after success | Direct them to `git revert` the uplift commit (we wrote the checkpoint advisory in Step 4 for this reason). |

## Idempotency

Each uplift pass:
- Reads `tokens.uplifts` from `figma.config.yaml`
- Skips any rename whose source path doesn't exist anymore (already
  applied or never existed)
- Surfaces only NEW renames not in the history

Re-running after a partial failure resumes from where validation
broke (the rename map persists in `figma.config.yaml` until the run
completes).

## Why this is a separate workflow (not part of `setup`)

Two reasons:

1. **Risk isolation.** `setup` is already disruptive (cut clean,
   reorg, primitive promotion). Adding token renames on top makes
   the first run unrecoverable if anything fails. Splitting it out
   means users can do `setup` first, verify everything works, then
   `semantic-uplift` when ready.
2. **Optional by design.** Some consuming repos have well-named
   tokens from day one (`action.primary`, not `primary`). They
   don't need this workflow. `setup`'s "preserve names" default
   means they're already in good shape.
