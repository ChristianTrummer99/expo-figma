# Learning Promotion

How to decide whether a learning is ready for promotion, where to
promote it, and how to format the promoted rule. Loaded by
`audit/workflow.md` Step 1.

## What a learning looks like

Each learning is a markdown file at
`~/.claude/skills/expo-figma/learnings/<YYYY-MM-DD>-<slug>.md`:

```yaml
---
trigger: 'when generating LinearGradient with angled fills'
failure: 'gradient angle was 47° but specialist emitted 45°, breaking the design'
rule: 'preserve exact angles; only snap within 1° of cardinal directions'
seen: 3
first_seen: 2026-05-25
last_seen: 2026-05-26
promoted: false
suggested_target: 'implement-screen/specialists/gradient-pass.md'
---

## Context

(Free-form description of the failure scenario.)
```

## Promotion threshold

A learning is **ready to promote** when:

- `seen >= promotion_threshold` (default 2, configurable in
  `figma.config.yaml.settings.promotion_threshold`)
- `last_seen` is recent (≤30 days)
- `promoted: false`

A learning seen ≥2 times in a month is more than coincidence —
it's a real pattern the skill should encode.

## Promotion targets — decision tree

For a ready-to-promote learning, decide the destination:

1. **Is the rule about a token format / DTCG conformance?**
   → `shared/token-format.md`

2. **Is the rule about naming?**
   → `shared/naming-conventions.md`

3. **Is the rule about atomic structure / what counts as which
   tier?**
   → `shared/atomic-structure.md`

4. **Is the rule about when to extract vs. inline?**
   → `shared/reuse-heuristic.md`

5. **Is the rule about a specific specialist's domain?**
   → `implement-screen/specialists/<which-pass>.md`
   (gradient → gradient-pass; motion → motion-pass; form → form-pass;
   decompose → decompose-pass)

6. **Is the rule about a specific workflow's process?**
   → `<workflow-name>/workflow.md`

7. **Is the rule a recurring contract violation pattern?**
   → `shared/design-system-contract.md` (the "hard rules" or
   validators sections)

8. **None of the above** → ask the user.

The learning's `suggested_target` field is a hint; the audit
walks the decision tree to either confirm or override.

## Formatting promoted rules

When promoting a learning, the rule gets added to the target file
in a specific section, formatted consistently.

### Promoting to `specialists/<pass>.md`

Append under the "## Codified pitfalls" section as a new sub-section:

```markdown
### Pitfall N: <short label>

<rule, expanded to a paragraph or two with reasoning>

Example failure:
<the original `failure` field, paraphrased>

(Promoted from learning <YYYY-MM-DD>-<slug>; seen N times.)
```

Number the pitfall (N) as the next in the existing sequence.

### Promoting to `shared/design-system-contract.md`

Append under the appropriate hard-rules section:

```markdown
- <the rule, as a single declarative line>
```

If the rule needs more explanation, add a sub-bullet:

```markdown
- <rule headline>
  - <expanded reasoning, code example, etc.>
```

### Promoting to `shared/token-format.md` or `naming-conventions.md`

Add as a new bullet in the relevant section, or extend an existing
table with a new row.

### Promoting to a workflow's `workflow.md`

Append under the "## Codified pitfalls" section (create the
section if it doesn't exist).

## Specialist candidates — when learnings warrant a NEW specialist

Sometimes multiple learnings cluster around a new failure domain
the existing specialists don't cover. Heuristic:

- ≥3 separate learnings reference related patterns (e.g.,
  "animated gradients", "color theory", "RTL layout")
- The patterns don't fit cleanly into any existing specialist
- The combined `seen` count across the cluster is ≥8

When detected, propose creating a new specialist:

```
Multiple learnings cluster around 'animated gradients':
  - 2026-05-20-animated-gradient-stops.md (seen 2)
  - 2026-05-23-animated-gradient-direction.md (seen 3)
  - 2026-05-25-animated-gradient-loop.md (seen 2)
  Combined seen: 7

The existing gradient-pass and motion-pass don't fully cover this
intersection — animated gradients have unique pitfalls (need
react-native-skia or animated SVG; can't use expo-linear-gradient).

Suggested action:
  → Create implement-screen/specialists/animated-gradient-pass.md
  → Update complexity-routing.md to fire it when both gradient
    AND motion annotations are present on the same node
  → Migrate the 3 learnings into the new specialist's
    "Codified pitfalls" section

Or:
  → Extend gradient-pass.md to handle motion (less work but
    crowds the existing specialist)
```

User decides which path. If creating a new specialist:

1. Generate a template `<new-pass>.md` from the existing
   specialist template structure
2. Migrate the related learnings as Codified Pitfalls
3. Update `complexity-routing.md` to add the new trigger
4. Update `implement-screen/workflow.md` Step 7 routing table
5. Delete the migrated learnings

## Pruning stale learnings

A learning is **stale** when:

- `seen < promotion_threshold` (never recurred enough to matter)
- `last_seen` is older than 90 days (configurable)
- `promoted: false`

Stale learnings are evidence of one-off problems that didn't
repeat. Pruning them keeps the `learnings/` directory focused on
real recurring patterns.

Proposed action: delete the file. The user approves.

If a stale learning has `seen >= 2` but is still old (e.g., last
seen 5 months ago), it's POSSIBLE the issue was fixed by a
previous promotion or that the workflow drifted enough that the
pattern doesn't surface. Surface separately:

```
Stale-but-recurrent learning:
  2026-01-15-old-gradient-issue.md
  Seen 3 times, but last 4 months ago
  → Probably fixed by promotion of related learning
     2026-04-10-gradient-snapping.md
  Confirm prune?
```

## When to skip / defer

User can defer any promotion or prune. Deferred learnings
re-surface in the next audit. Use cases for deferring:

- Promotion target unclear; need more thought
- The rule conflicts with an existing rule; need to reconcile
- Mid-iteration of a larger refactor; don't want to lock in
  rules yet

Persist deferral in the learning file as `deferred: <date>`. The
next audit surfaces these with the deferral noted.

## Edge cases

### A learning whose target file doesn't exist

If `suggested_target` points to a non-existent file (e.g., the
file was renamed since the learning was captured), surface and
let the user pick a new target.

### A learning that contradicts an existing rule

If the proposed rule contradicts something already in the target
file:

- Surface both rules to the user
- Ask: which wins? (The new one, the old one, a merged version?)
- Persist the resolution; both the old and the new rule's
  underlying learnings might be evidence — decide carefully.

### A learning marked `promoted: true` but the file still exists

Audit deletes the file after a successful promotion. If it's
still there with `promoted: true`, treat as leftover; offer to
delete.

### Conflicting promotions in the same audit run

If two learnings would both write to the same line / section of
the same file: apply sequentially, with the user reviewing the
second one in the context of the first having been applied.

## Tracking promotion history

After a promotion, the rule should know where it came from. Add a
provenance line:

```markdown
(Promoted from learning 2026-05-25-gradient-angle-rounding; seen 3
times.)
```

This lets future audits trace a rule back to its origin if
needed. Also useful when the rule needs to be revisited — the
provenance shows when and why it was added.
