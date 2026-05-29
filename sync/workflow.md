# sync workflow

Detect drift between Figma and code via the manifest state-hash
records. Classify each drift. Surface a sync report with proposed
resolutions. Apply on user approval, one row at a time.

This is the workflow that **closes the loop**. Without it, Figma
and code accumulate divergence over time. With it, drift becomes
visible and resolvable.

`sync` is intentionally pull-based: it scans on demand, doesn't
run as a webhook or cron. The user runs it when they want to
reconcile.

## When to run

- User says: "sync Figma with code", "check for drift", "what's
  changed", "what's different between Figma and code"
- After a sprint of designer-driven Figma changes
- After a code refactor that touched tokens or shared components
- As part of a CI workflow (later — currently runs interactively)
- Before `audit` so it can include drift metrics in the report

## Required preconditions

- `/design-system/tokens.json` exists
- `/design-system/figma.config.yaml` has a resolvable `file.key`
- At least one `*.component.yaml` manifest exists with non-empty
  `figma.node_id`
- `figma:figma-use` skill available

If preconditions fail, direct user to run `setup` + `push-system`.

## What this workflow produces

When done:

1. **A sync report** listing every detected drift with its
   classification and proposed resolution
2. **Applied changes** for any row the user approved:
   - `tokens.json` updates (token-only Figma drift → push to code)
   - Figma variable updates (code-only token drift → push to Figma)
   - Code rewrites (Figma visual or structural drift → propose via
     atomize-component's "edit variant" branch)
   - Figma component updates (code-only structural drift → propose
     via push-system targeted at single component)
3. **Refreshed manifests** (state_hash + last_synced bumped)
4. **Updated `figma.config.yaml.variables.collections[].tokens`**
   if token names or values changed
5. **Optionally: a learnings entry** if conflicts surfaced patterns
   worth capturing

## Loads (in this order)

1. `shared/design-system-contract.md`
2. `shared/token-format.md`
3. `shared/naming-conventions.md`
4. `shared/atomic-structure.md`
5. `shared/reuse-heuristic.md`
6. `sync/references/hash-computation.md` (Step 2)
7. `sync/references/drift-classification.md` (Step 3)
8. `sync/references/resolution-actions.md` (Step 6)

---

## Session state file

Like `implement-screen`, `sync` is interruptible. It writes session
state to:

```
<consuming-repo>/.expo-figma/session.json
```

Schema additions for sync runs:

```json
{
  "workflow": "sync",
  "started_at": "<ISO>",
  "scope": "all | tokens-only | components-only | specific-list",
  "scope_filter": ["<component names>" if scope = specific-list],
  "state": "step-2-hashing | step-4-report | step-6-apply | complete",
  "drift_table": [ /* full classified drift list */ ],
  "decisions": [ /* per-row user choices */ ],
  "applied_rows": [ /* completed actions for rollback */ ],
  "remaining_rows": [ /* in-flight or queued */ ]
}
```

Re-running `sync` after an interruption resumes from `state`.

---

## Step 0 — Preconditions + scope

Verify preconditions. Then ask the user about scope:

> sync — what's in scope?
>   (a) Everything (tokens + every component manifest)
>   (b) Tokens only
>   (c) Components only
>   (d) A specific list (you provide names)

Default if no answer: `(a) Everything`.

Persist scope to the session file.

## Step 1 — Inventory both sides

Read the canonical state from BOTH sides:

**Code side:**
- `tokens.json` (full token tree)
- All `*.component.yaml` manifests in scope
- The code files referenced by each manifest's `code.path`

**Figma side** (via MCP):
- All variables in the file's collections (one fetch, cached)
- All component-sets referenced by manifests (one fetch per
  manifest's `figma.node_id`)
- All effect styles (for shadow tokens)
- All text styles (for typography tokens that became Figma text
  styles)

This is a heavy read pass. Cache aggressively. Use the same
batching approach as `figma-mcp-reading.md` (Plugin API script)
when the per-manifest fetch list is long.

## Step 2 — Compute current hashes

Load `sync/references/hash-computation.md`. Brief:

For each component manifest:

1. Compute `currentFigmaHash` from the live Figma component-set
   properties (canonical serialization of variants + fills +
   strokes + effects + bound variables)
2. Compute `currentCodeHash` from the current code file contents
   (SHA-256 of UTF-8 bytes, with a normalized line-ending pass)
3. Compare against the manifest's `state_hash.figma` and
   `state_hash.code`

For tokens:

1. Hash each Figma variable's current value + name
2. Hash each `tokens.json` entry's value + path
3. Compare against the registry in
   `figma.config.yaml.variables.collections[].tokens`

## Step 3 — Classify each drift

Load `sync/references/drift-classification.md`. For each item with
a hash mismatch, classify:

| Last-known | Figma now | Code now | Classification |
|---|---|---|---|
| equal | unchanged | unchanged | NO-DRIFT (skip) |
| equal | changed | unchanged | FIGMA-ONLY |
| equal | unchanged | changed | CODE-ONLY |
| equal | changed | changed (different) | CONFLICT |
| equal | changed | changed (matching) | RECONVERGED (skip; update manifest) |

For FIGMA-ONLY drifts, sub-classify by what changed:
- Token value change (a color/spacing variable's value differs)
  → `TOKEN-VALUE`
- Component visual change (fill/stroke/padding/radius differs)
  → `COMPONENT-VISUAL`
- Component structural change (new variant, renamed property,
  added/removed slot) → `COMPONENT-STRUCTURAL`

For CODE-ONLY drifts:
- Token added/removed/value in `tokens.json` → `TOKEN-CODE`
- Component file edited (props, JSX) but Figma unchanged →
  `COMPONENT-CODE`

For CONFLICT: both sides moved in incompatible ways. No
auto-resolution possible.

For RECONVERGED: both sides moved but landed at the same final
state. The state_hash is stale; refresh it; no action needed.

Each classified drift becomes a row in the drift table.

## Step 4 — Build the sync report

Render the drift table as a structured report:

```
sync report — 23 drifts detected

TOKEN DRIFT (4):

  1. [FIGMA-ONLY · TOKEN-VALUE]
     primitive.color.coral.500
     Last-known:  #F45925
     Figma now:   #FF5733
     Code now:    #F45925 (unchanged)
     → Proposal: pull Figma value → update tokens.json

  2. [CODE-ONLY · TOKEN-CODE]
     semantic.color.surface.warm  (NEW in code)
     Figma:       does not exist
     Code:        added 2 days ago in tokens.json
     → Proposal: push to Figma → create variable

  3. [CONFLICT]
     semantic.color.text.primary
     Last-known:  {primitive.color.neutral.1000}  (#000000)
     Figma now:   #1A1A1A (raw value, broke variable binding)
     Code now:    {primitive.color.neutral.900} (#333333)
     → Both sides changed. Pick: keep Figma / keep code / new value

  4. ...

COMPONENT DRIFT (19):

 12. [FIGMA-ONLY · COMPONENT-VISUAL]
     Button (atoms/Button)
     Property:    fills.color
     Last-known:  semantic.color.action.primary
     Figma now:   semantic.color.action.accent
     Code now:    semantic.color.action.primary
     → Proposal: pull → update code to use action.accent

 13. [FIGMA-ONLY · COMPONENT-STRUCTURAL]
     FormField (molecules/FormField)
     Change:      new variant value 'Size = compact'
     Code now:    variant size: 'sm' | 'md' | 'lg' (no 'compact')
     → Proposal: invoke atomize-component to add 'compact' variant
       to FormField

 14. [CODE-ONLY · COMPONENT-CODE]
     OrganismA (organisms/OrganismA)
     Change:      prop renamed 'currentValue' → 'featureCount'
     Figma:       still references 'currentValue'
     → Proposal: push to Figma — update component property name
       in the OrganismA component-set

 15. ...

Apply: 1 (yes/no/edit), 2 (...), 3 (manual), ...
```

The report is grouped by drift category for scannability. Each row
has a proposal that the user accepts, rejects, or rewrites.

## Step 5 — User decisions

Per-row, the user can:

- **Accept** (the default proposal applies)
- **Reject** (skip this row; log to learnings if it recurs)
- **Edit** (provide a different resolution — e.g., for a conflict)
- **Defer** (skip but mark for next sync run)

User can also batch-accept by category:
- "accept all token-only drifts pulling Figma → code"
- "accept all component-code drifts pushing code → Figma"

Persist decisions to the session file before applying.

## Step 6 — Apply approved actions

Load `sync/references/resolution-actions.md`. Process the
decisions in this order (to minimize cross-action conflicts):

1. **Token-side resolutions first.** Token values changing affects
   how components resolve later. Apply token updates before
   component updates.
2. **Code-side then Figma-side per category.** Don't interleave —
   complete all code writes for category X before moving to
   Figma writes for category X.
3. **Component structural changes delegate to atomize-component**
   (its "Adding a variant" branch); never write component code
   directly from sync.
4. **Component visual / property changes delegate to push-system**
   (when pushing code → Figma) or modify code locally per the
   simple "value swap" pattern.

After each action:

- Take a snapshot (in case of subsequent failure)
- Run targeted validators (tsc on touched files, etc.)
- On failure: pause, surface the issue, ask the user whether to
  roll back the action or continue

## Step 7 — Update manifests

After all applied actions succeed:

- For each touched manifest: recompute `state_hash.figma` and
  `state_hash.code`; update `last_synced` to the current ISO
  timestamp
- Update `figma.config.yaml.variables.collections[].tokens` if any
  token names/values changed
- Update `figma.config.yaml.components.entries[<name>].last_synced`
  for touched components

## Step 8 — Final report

```
sync complete.

Pulled (Figma → code):
  ✅ primitive.color.coral.500: #F45925 → #FF5733
  ✅ Button.tsx: fills.color now references action.accent
  ✅ ... (12 rows)

Pushed (code → Figma):
  ✅ Created variable: semantic.color.surface.warm
  ✅ Renamed OrganismA property: currentValue → featureCount
  ✅ ... (6 rows)

Delegated (to other workflows):
  ✅ atomize-component: added 'compact' variant to FormField
  ✅ ... (2 rows)

Skipped (you deferred):
  - 2 conflicts
  - 1 row marked manual

Manifests refreshed: 15
figma.config.yaml updated: yes

Next steps:
  - Verify visually in the app + in Figma
  - Run sync again later to catch new drifts
  - The 2 conflicts will surface again unless you resolve them
```

## Failure modes

| If… | Then… |
|---|---|
| Preconditions fail | Stop at Step 0. Tell user. |
| Figma file unreachable | Stop at Step 1. Don't modify anything. |
| A manifest's `figma.node_id` no longer resolves in Figma | Surface as a special drift: "Figma node deleted." Options: re-create from code (push-system) / orphan + remove manifest / defer |
| Hash mismatch but the actual change is whitespace/formatting only | The normalized hash (per `hash-computation.md`) ignores formatting; should rarely fire. If it does, treat as RECONVERGED. |
| Validator fails after an applied action | Pause; user picks rollback (per `resolution-actions.md` rollback section) or continue |
| Recursive `atomize-component` invocation cancels mid-flow | The parent sync surfaces the partial state and asks user to skip / abort / retry |
| Concurrent modification (someone else edits Figma during sync) | Detect on apply (re-read Figma node; if it changed since Step 2, surface). User decides whether to override or restart sync |
| Network failure during Figma writes | Pause; retry that single write with backoff; if persistent, log and skip |
| User aborts mid-flow | Apply rollback for already-applied rows; restore from snapshots; preserve session file for resume |

## Idempotency

A second `sync` run on the same repo:

- Reads the same canonical state (re-fetches Figma)
- Re-classifies each drift
- Drifts that were RESOLVED in the previous run no longer appear
  (the state_hash matches now)
- Drifts that were DEFERRED reappear
- Drifts that were applied in the previous run AND have not been
  modified since don't reappear

Re-running after a partial run: reads the session file, resumes
from `state`, surfaces "X rows remained from the previous run;
continue?" before adding any new drifts to the queue.

## What this workflow does NOT do

- Does NOT auto-resolve conflicts. Always asks the user.
- Does NOT modify the Figma file's STRUCTURE silently (page
  renames, new pages, etc.). Only variables + components in scope.
- Does NOT delete tokens or components without explicit user
  approval (the report shows them; user clicks accept).
- Does NOT run on a schedule. Pull-based, user-invoked.
- Does NOT compare visual appearance pixel-by-pixel. Hash-based
  on properties.
- Does NOT modify code outside `/components/` and `/design-system/`.
  Screens in `/app/` are out of scope for `sync` (they change all
  the time; `implement-screen` handles them).

## Why hash-based, not diff-based

A property diff requires tracking ALL Figma property values over
time (expensive). A hash collapses every property into a single
fingerprint per side. When the hash differs, we re-read the full
property set to diagnose what changed. This is the same pattern
as Git's content-addressable store.

The cost: false positives if the hash is computed differently
across runs (e.g., property ordering changes). The hash function
canonicalizes property order before hashing — see
`sync/references/hash-computation.md`.

## Performance expectations

For a repo with:
- 50 components
- 150 tokens
- 1 Figma file with ~250 variables and ~50 component-sets

Expected runtime: 2–5 minutes. Most of the time is Figma MCP
reads (network-bound). Hash computation + diff is fast. Apply
operations vary based on how many drifts the user approves.

For repos with 200+ components, expect 10–15 minutes; the
workflow runs in batches and surfaces progress.
