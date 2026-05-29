# audit workflow

Periodic skill + design-system maintenance. The self-improvement
loop. The workflow that turns accumulated `learnings/` into refined
`shared/` rules, surfaces under-used components and tokens, and
recommends whether to invest in conditional Phase 7 items
(Code Connect, dark mode wiring).

This is the workflow that **closes the feedback loop**. Without it,
learnings pile up unused, dead components stay around, and the
system can't tell you when it's outgrown its current shape.

## When to run

- User says: "audit the skill", "review learnings", "what's
  unused", "what should I clean up", "promote rules"
- Periodically — weekly or bi-weekly is healthy after the pipeline
  has been used regularly
- After a heavy work session that generated many learnings
- Before a major release (catch contract violations early)
- When deciding whether to upgrade Figma plan (audit surfaces the
  Code Connect cost-benefit)

`audit` is read-mostly + selectively-mutating. It never silently
modifies; every action is gated.

## Required preconditions

- The skill itself exists at `~/.claude/skills/expo-figma/`
- At least some pipeline activity has happened (otherwise nothing
  to audit)

Specifically:
- `/design-system/tokens.json` exists
- `/design-system/figma.config.yaml` exists
- Some `*.component.yaml` manifests exist
- (Optionally) `learnings/<date>-<slug>.md` files exist

If none of those exist, tell the user to run `setup` first.

## What this workflow produces

When done:

1. **Promoted rules** — `learnings/` entries that recurred
   (`seen >= promotion_threshold`) get promoted into the relevant
   `shared/` file or specialist `.md`, with user approval
2. **Pruned learnings** — old entries that haven't recurred in
   N days get removed (with user approval)
3. **Component cleanup proposals** — components with ≤1 use site
   surface as inline-candidates; orphan components (0 use sites)
   surface for deletion
4. **Token cleanup proposals** — unused tokens surface for
   removal; single-use tokens surface as not-quite-shared
5. **System health metrics** — coverage stats (manifest count,
   contract-violation count, validator pass rate), drift trend
   (from sync history), Code Connect upgrade recommendation
6. **Updated specialist passes** — if a pattern keeps surfacing
   as a learning, propose either extending an existing specialist
   or creating a new one

## Loads (in this order)

1. `shared/design-system-contract.md`
2. `shared/reuse-heuristic.md`
3. `audit/references/learning-promotion.md` (Step 1)
4. `audit/references/component-usage-analysis.md` (Step 2)
5. `audit/references/system-health-metrics.md` (Step 4)

---

## Step 0 — Preconditions + scope

Verify preconditions. Then ask the user about scope:

> audit — what's in scope?
>   (a) Everything (learnings + components + tokens + health)
>   (b) Learnings only (promote/prune; don't touch repo)
>   (c) Components only (find unused/orphan components)
>   (d) Tokens only
>   (e) Skill health metrics only (no proposed changes)

Default: `(a) Everything`.

Most users running audit for the first time should pick `(a)` to
get a complete picture. Subsequent runs can target what changed.

## Step 1 — Audit learnings

Load `audit/references/learning-promotion.md`. Walk every file in
`~/.claude/skills/expo-figma/learnings/`. For each:

1. **Read the frontmatter:** `trigger`, `failure`, `rule`, `seen`,
   `first_seen`, `last_seen`, `promoted`.
2. **Skip if already promoted** (the file should have been
   deleted; surface as a leftover for cleanup).
3. **Classify by status:**
   - **Ready to promote** — `seen >= promotion_threshold` (default
     2) AND `last_seen` is recent (≤30 days)
   - **Stale** — `seen < promotion_threshold` AND `last_seen`
     is older than 90 days
   - **Active** — recent but not yet meeting promotion threshold
   - **Specialist candidate** — `seen >= 4` AND the pattern is
     specific enough to warrant its own specialist (heuristic
     described in `learning-promotion.md`)

For ready-to-promote learnings, prepare a proposal:

```
Promote learning 2026-05-25-gradient-angle-rounding.md?

  Trigger:    'when generating LinearGradient code with angled fills'
  Rule:       'snap angles within 1° of cardinal directions; preserve
               exact angles otherwise'
  Seen:       3 times (2026-05-25, 2026-05-26, 2026-05-26)

  Proposed promotion target:
  → append to: implement-screen/specialists/gradient-pass.md
                section "Codified pitfalls" / "Pitfall 6"

  Show me the addition / Approve / Reject / Edit destination / Defer
```

For stale learnings:

```
Prune stale learning 2025-12-01-some-edge-case.md?

  Trigger:    'when ...'
  Last seen:  5 months ago, only once total
  → Suggest: delete (it's been quiet)

  Delete / Keep / Defer
```

For specialist candidates:

```
Multiple learnings reference 'animated gradient' patterns:
  - 2026-05-20-animated-gradient-stops.md (seen 2)
  - 2026-05-23-animated-gradient-direction.md (seen 3)
  - 2026-05-25-animated-gradient-loop.md (seen 2)

Suggested action: create a new specialist
                  implement-screen/specialists/animated-gradient-pass.md
                  (or extend gradient-pass.md to handle motion)

  Create new / Extend gradient-pass / Defer
```

## Step 2 — Component usage analysis

Load `audit/references/component-usage-analysis.md`. For each
`*.component.yaml` manifest:

1. **Count use sites in the consuming repo.** Scan all `.tsx`
   files; count imports of the component.
2. **Classify:**
   - **Healthy** — used in 3+ places (per rule of three)
   - **Borderline** — used in 2 places (could still be worth
     keeping)
   - **Unused-single** — used in only 1 place (inline candidate
     per the inverse rule)
   - **Orphan** — used in 0 places (no production callers; ready
     to delete OR it's a fresh component about to be used)

3. **Build proposals:**

For unused-single (>30 days since `last_synced` to avoid flagging
newly-created components):

```
Component candidate for inlining: <Name>
  Path:       components/molecules/SomeRow.tsx
  Created:    8 weeks ago
  Use sites:  1 (app/(tabs)/me.tsx:42)

  Suggested: inline this component into its single call site.
  The rule-of-three doesn't trigger for it.

  Inline / Keep / Defer
```

For orphans:

```
Orphan component: <Name>
  Path:        components/molecules/UnusedThing.tsx
  Created:     12 weeks ago
  Use sites:   0
  Figma:       still in the library

  Suggested: delete code + manifest + Figma component.

  Delete / Keep / Defer (will surface again next audit)
```

**Don't auto-delete.** Components are user-facing API. Always ask.

## Step 3 — Token usage analysis

Walk `tokens.json` + the figma.config.yaml registry. For each token:

1. **Count code references:** grep for `colors.<path>` (and
   equivalent for spacing/radius/etc.) across `/components/` and
   `/app/`.
2. **Count Figma references:** check `figma.config.yaml.variables.collections[].tokens`
   for the token's presence; if mapped, also check whether any
   Figma component-set binds to it via the live MCP variable
   bindings.
3. **Classify:**
   - **Used in both** — fine
   - **Code-only** — defined in code but no Figma variable maps
     to it (orphan code-side token; should be pushed)
   - **Figma-only** — defined as a Figma variable but no
     `tokens.json` entry (orphan Figma-side; should be imported or
     deleted)
   - **Unused-both** — 0 code references AND 0 Figma references
     (truly orphan; safe to remove)
   - **Single-use** — 1 reference total (might be a one-off
     disguised as a token)

4. **Propose actions:**

```
Unused tokens (0 references on either side):
  - semantic.color.surface.deprecated-something
  - primitive.spacing.huge

Suggested: delete from tokens.json + Figma variables.

Delete all / Keep all / Pick per-row
```

```
Single-use tokens (might not need to be tokens):
  - semantic.color.feature.overlay   (used at: OrganismA.tsx:78)
  - semantic.radius.giant                  (used at: HeroSection.tsx:14)

Suggested: surface as candidates for inlining the value at the
call site (if the token isn't going to be reused elsewhere).
Note: many "single-use" tokens are intentional brand expressions
— ASK the user before suggesting removal.

Review per-row.
```

## Step 4 — Skill + system health metrics

Load `audit/references/system-health-metrics.md`. Generate a
metrics block:

```
expo-figma — system health report
─────────────────────────────────────────────

Coverage:
  Manifests / total components:       45 / 50  (90%)
  Manifests with figma.node_id set:   42 / 45  (93%)
  Manifests with last_synced <14 days: 38 / 45  (84%)
  Manifests with atomic = unknown:    1
  Components with no manifest:        5

Token health:
  Total tokens in tokens.json:        147
  Tokens with Figma variable counterpart: 141
  Tokens with 0 code refs:            3
  Tokens with 1 code ref:             8
  Tokens with 10+ code refs:          22

Contract violations:
  Components with hex literals:       2
  Components missing accessibility props: 1
  Figma fills not bound to variables: 4

Validator pass rate (last 30 runs):
  manifest-consistency:      30/30  (100%)
  figma-variable-coverage:   28/30  (93%)
  atomic-placement:          29/30  (97%)
  no-hex-outside-design-system: 27/30  (90%)
  accessibility:             29/30  (97%)
  typescript-passes:         30/30  (100%)
  eslint-passes:             29/30  (97%)

Specialist usage (last 30 implement-screen runs):
  gradient-pass:   6 invocations (1 failure → learning captured)
  motion-pass:     3 invocations
  form-pass:       4 invocations
  decompose-pass:  2 invocations

Drift trend (last 5 sync runs):
  Avg drifts per run:        4.4
  Trend:                     decreasing (was 6.2 a month ago)
  CONFLICT rate:             8%
  Auto-applicable rate:      72%
```

## Step 5 — Code Connect upgrade recommendation

If the consuming repo has been using the pipeline for ≥30 days
(check `figma.config.yaml.file.created`), generate a Code Connect
upgrade recommendation:

Pull the metrics that matter for the decision:

- **Wrong-component pain rate:** count of CONFLICT and
  COMPONENT-STRUCTURAL drifts in the last 30 sync runs that
  required user intervention (these are the ones Code Connect
  would have made deterministic)
- **Manifest-resolution name-fallback rate:** how often did
  `implement-screen` fall back to name-based resolution (vs.
  node-ID)? High fallback rate = node IDs are stale or missing,
  which Code Connect handles automatically

Render:

```
Code Connect upgrade recommendation
─────────────────────────────────────

After 30 days of pipeline use:

  Wrong-component incidents:  1 (very low — pipeline works without)
  Name-fallback resolutions:  4% of total resolutions
  Implementer correction rate: ~5% of generations needed manual
                              fixup for mis-resolved components

Verdict: **NO upgrade needed yet.** The manifest approach
covers ~95% of what Code Connect would provide. Re-check in
30 more days; if rates climb above 15%, reconsider.

Cost estimate if upgraded:
  $<X>/month per dev for Figma Org plan
  Setup time: ~1 day to write *.figma.tsx for ~50 components
```

If the recommendation shifts in the user's favor at a future
audit, the report will say so.

## Step 6 — Build the audit report

Render all proposals in one structured report grouped by section:

```
audit report
================

LEARNINGS (Step 1)
  Ready to promote: 4
  Stale (prune): 2
  Active (no action): 7
  Specialist candidates: 1
  → [details per row…]

COMPONENTS (Step 2)
  Orphans: 2
  Single-use inline candidates: 3
  → [details…]

TOKENS (Step 3)
  Unused: 5
  Single-use review: 8
  → [details…]

HEALTH (Step 4)
  [the metrics block]

CODE CONNECT (Step 5)
  Verdict: <recommendation>

Total proposed actions: 17 (you decide per-row)
```

## Step 7 — User decisions + apply

Each proposal is one of: approve / reject / edit / defer.

Apply in this order:

1. Stale learning prunes (safe — just file deletes from
   `~/.claude/skills/expo-figma/learnings/`)
2. Learning promotions (rewrites to `shared/<file>.md` or
   `specialists/<name>.md`)
3. Specialist creations (new file in
   `implement-screen/specialists/`)
4. Token cleanups (modify `tokens.json`, Figma variables;
   propagates via sync rules)
5. Component cleanups (delete code, manifest, Figma component)
6. Manifest fixes (atomic-unknown resolutions, etc.)

Each action takes a snapshot (per the rollback pattern from
Phase 4). Validate after each batch.

If any action fails: pause; offer rollback.

## Step 8 — Final report

```
audit complete.

Promoted: 4 learnings
  ✅ 2026-05-25-gradient-angle-rounding → gradient-pass.md
  ✅ 2026-05-22-empty-text-style → token-format.md
  ✅ ...

Pruned: 2 stale learnings
  ✅ 2025-12-01-edge-case-A
  ✅ 2025-12-03-edge-case-B

Created: 1 new specialist
  ✅ implement-screen/specialists/animated-gradient-pass.md
       (extracted from 3 related learnings)

Removed: 5 unused tokens
  ✅ tokens.json updated
  ✅ Figma variables deleted
  ✅ 0 code references to fix

Inlined: 2 single-use components
  ✅ Manifest + code + Figma component removed for:
       components/molecules/SomeRow.tsx → call site at me.tsx:42
       components/molecules/SomeBar.tsx → call site at chat.tsx:18

Deferred: 7 proposals (will resurface next audit)

System health: 92% (was 88% last audit) ↑

Next steps:
  - Pipeline is healthy; no immediate action
  - Code Connect upgrade: not yet — reassess in 30 days
  - Consider running audit again in 2 weeks
```

## Failure modes

| If… | Then… |
|---|---|
| Preconditions fail | Stop at Step 0. Tell user. |
| Learnings dir doesn't exist | Skip Step 1 with a note ("no learnings yet — run more workflows first") |
| Specialist file write fails | Pause; offer rollback of THAT promotion; continue with others |
| Token deletion would break code (validator catches it) | Pause; user picks rollback or override |
| Component deletion would orphan imports | Pause; surface the orphaned import sites; user picks |
| Concurrent edit (someone else modifies a `shared/` file during audit) | Re-read the file before promoting; merge or surface conflict |
| User cancels mid-flow | Apply rollback for completed actions; preserve session file for resume |

## Idempotency

A re-run of audit:

- Re-reads `learnings/` (some may have been added since)
- Re-counts component / token use sites (some may have changed)
- Already-promoted learnings: the file is gone; nothing to do
- Already-pruned learnings: gone; nothing to do
- Components / tokens that were proposed for removal but
  user deferred: re-surface

## What this workflow does NOT do

- Does NOT modify the consuming repo's code beyond the proposals
  the user approves
- Does NOT silently delete anything — every removal asks
- Does NOT promote a learning that hasn't recurred (the
  threshold matters)
- Does NOT touch Figma's PAGE structure (only variables +
  components in scope)
- Does NOT make the Code Connect upgrade decision for the user —
  only surfaces the metrics

## Why this is a separate workflow

The pipeline's other workflows are reactive — they respond to user
intent (design X, implement Y, sync Z). Audit is the proactive
counterpart — it walks the accumulated state and asks "what's
healthy, what needs attention, what should we promote?"

Without it, learnings rot, dead components accumulate, and the
system can't tell you when it's outgrown its current shape. With
it, the design system gets itemly groomed and the skill itself
improves over time.

This is the workflow that justifies the "self-improving" claim
in the SKILL.md description. Without audit, every workflow runs
fresh against the same rules forever. With audit, the rules
evolve based on what actually happens.
