# System Health Metrics

What constitutes a healthy expo-figma deployment, and how to
compute the metrics displayed in `audit/workflow.md` Step 4.

## The headline metric: % healthy

A single rolled-up percentage the user can track over time. Lower
is bad; trending up is good.

```
healthy_pct =
    0.30 * manifest_coverage_pct
  + 0.20 * (1 - contract_violation_density)
  + 0.20 * validator_avg_pass_rate
  + 0.15 * (1 - drift_rate)
  + 0.15 * spec_quality_pct

manifest_coverage_pct = manifests / total_components
contract_violation_density = violations / (manifests + tokens)  capped at 1
validator_avg_pass_rate = mean of last 30 runs' pass rates per validator
drift_rate = avg unresolved drifts per sync run / total components
spec_quality_pct = manifests-with-non-empty-figma-node-id / manifests
```

Targets:
- **≥90%** healthy — system is in shape; item audits suffice
- **75–89%** — investing in cleanup pays off; surface top issues
- **<75%** — significant gaps; consider re-running `setup` or
  major workflow fixes

## Coverage metrics

### Manifest coverage

```
manifest_coverage_pct =
  count(*.component.yaml) /
  count(.tsx files under /components/{atoms,molecules,organisms,templates}/
        that look like shared components)
```

A shared component is a `.tsx` file with a default or named
PascalCase export AND that doesn't fall under exclusion rules
(tests, stories, internal helpers). Use the same heuristic as
`setup/references/manifest-generation.md` Step 1.

Surface uncovered components in the report:

```
Manifest coverage: 90% (45 / 50)

Uncovered components (missing manifest):
  - components/atoms/RareThing.tsx (added 2 weeks ago)
  - components/molecules/UnusedHelper.tsx
  ...
```

### Figma node coverage

Subset of manifest coverage: how many manifests have a non-empty
`figma.node_id`?

```
figma_node_coverage =
  count(manifests with non-empty figma.node_id) /
  count(manifests)
```

If this is < 80%, push-system hasn't been kept up to date.
Recommend running push-system.

### Sync freshness

```
freshness_pct =
  count(manifests with last_synced ≤ 14 days ago) /
  count(manifests)
```

If <70%, the user hasn't run sync recently and may be operating
on stale information.

## Contract-violation metrics

Count each type of violation:

| Violation | How to count |
|---|---|
| Hex literals outside design-system | run `no-hex-outside-design-system` validator |
| Missing accessibility props on pressables | run `accessibility` validator |
| Figma fills not bound to variables | walk Figma components, check `boundVariables.fills` for each |
| Components without manifests | (see manifest coverage above) |
| Manifests with `atomic: unknown` | grep manifests |
| Tokens with $type that's invented (not in DTCG spec) | walk tokens.json `$type` fields |

Render as a table:

```
Contract violations:
  Type                                     Count   Trend (vs last)
  ─────────────────────────────────────    ─────   ───────────────
  Hex literals outside design-system       2       ↓ (was 5)
  Missing accessibility props              1       → (was 1)
  Figma fills not bound to variables       4       ↑ (was 2)
  ...
```

The trend indicator compares to the previous audit's metrics
(stored in `figma.config.yaml.audit_history[]`).

## Validator pass rate

For each validator, track the last 30 invocations:

```yaml
# figma.config.yaml additions
audit_history:
  - timestamp: <ISO>
    validators:
      manifest-consistency: { runs: 30, passes: 30 }
      figma-variable-coverage: { runs: 30, passes: 28 }
      atomic-placement: { runs: 30, passes: 29 }
      ...
```

When workflows run validators, they append to this history. The
audit reads the last entry per validator.

Render as a list with pass rates:

```
Validator pass rate (last 30 runs):
  manifest-consistency:           100%
  figma-variable-coverage:         93%   ← below 95% threshold
  atomic-placement:                97%
  no-hex-outside-design-system:    90%   ← below threshold
  accessibility:                   97%
  typescript-passes:              100%
  eslint-passes:                   97%
```

Pass rates < 95% trigger a flag: "validator failing often →
something systemic; investigate."

## Specialist usage

Track specialist invocations from `implement-screen` runs:

```yaml
# figma.config.yaml additions
specialist_usage:
  gradient-pass:  { invocations: 6, failures: 1, last_used: <ISO> }
  motion-pass:    { invocations: 3, failures: 0, last_used: <ISO> }
  form-pass:      { invocations: 4, failures: 0, last_used: <ISO> }
  decompose-pass: { invocations: 2, failures: 0, last_used: <ISO> }
```

A specialist with high invocation count + high failure rate
suggests the specialist needs refinement (the audit surfaces
relevant learnings).

A specialist with zero invocations in 60 days suggests the router
is over-engineering or the specialist is for a case that doesn't
come up. Could be removed; surface for review (don't auto-remove
— specialists are reusable knowledge artifacts).

## Drift trend

From the sync history stored in
`figma.config.yaml.sync_history[]`:

```yaml
sync_history:
  - timestamp: <ISO>
    drifts_total: 14
    drifts_by_class:
      FIGMA-ONLY-TOKEN-VALUE: 4
      FIGMA-ONLY-COMPONENT-VISUAL: 3
      CODE-ONLY-COMPONENT-CODE: 2
      CONFLICT: 5
    auto_applied: 9
    deferred: 3
    rolled_back: 0
```

Compute trends:
- Average drifts per sync over last 5 syncs
- CONFLICT rate (CONFLICT / total drifts)
- Auto-applicable rate (auto_applied / total drifts)
- Trend direction (last 5 vs. previous 5)

Render:

```
Drift trend (last 5 sync runs):
  Avg drifts per run:     4.4   ↓ (was 6.2)
  CONFLICT rate:          8%    ↓ (was 14%)
  Auto-applicable rate:   72%   ↑ (was 65%)
  Verdict: improving — pipeline catching up on backlog
```

A high CONFLICT rate means Figma and code are diverging in
incompatible ways — surface as a process issue (designers and
developers not coordinating).

## Code Connect recommendation

The audit computes:

- **wrong_component_rate** = COMPONENT-STRUCTURAL drifts that
  resulted in user manual fixup in the last 30 days / total
  implement-screen runs in last 30 days
- **name_fallback_rate** = manifest resolutions via name (not
  node-ID) / total resolutions
- **manual_correction_rate** = generations the user manually
  edited within 24 hours of generation / total generations
  (estimated from git log)

Thresholds for "consider upgrading":

| Metric | Stay on Pro | Consider Org (Code Connect) |
|---|---|---|
| wrong_component_rate | < 5% | ≥ 15% |
| name_fallback_rate | < 10% | ≥ 25% |
| manual_correction_rate | < 8% | ≥ 20% |

If ANY of the three exceeds the upgrade threshold:

```
Code Connect upgrade recommendation: CONSIDER UPGRADING.

  wrong_component_rate:     18%  (above 15% threshold)
  name_fallback_rate:        9%  (within threshold)
  manual_correction_rate:   23%  (above 20% threshold)

Reasoning: 2 of 3 "pain" metrics exceed thresholds. Upgrading to
Figma Org would let Code Connect resolve these deterministically.

Expected impact:
  - wrong-component incidents → near-zero
  - manual correction rate → ~5%
  - implement-screen success rate (no rework): 95%+ (currently ~77%)

Estimated cost: $<X>/seat/month + ~1 day to write .figma.tsx files

Decision: yours.
```

If all three are within thresholds:

```
Code Connect upgrade recommendation: NOT YET.

The manifest approach is covering ~95% of what Code Connect
would. Re-check in 30 days.
```

## Persisting metrics

After each audit run, persist the computed metrics to
`figma.config.yaml.audit_history[]` (capped at the last 12
entries to prevent the file from bloating):

```yaml
audit_history:
  - timestamp: '2026-05-26T...'
    healthy_pct: 92
    coverage_pct: 90
    contract_violations: 7
    validator_pass_rate_avg: 0.97
    drift_rate: 0.05
    ...
```

This lets the NEXT audit compute trends (current vs. previous).

## Per-period summaries

If the user wants a long-term view:

```
Health over last 90 days:
  90 days ago:    78%
  60 days ago:    82%
  30 days ago:    87%
  today:          92%
  Trend:          improving by ~5pp/month
```

Render as a sparkline if the terminal supports it; otherwise
a text trend table.

## Anti-metrics — don't track these

- **Lines of code** — irrelevant; doesn't measure quality
- **Number of commits** — irrelevant
- **Average file size** — proxy for the wrong thing
- **Number of components** — bigger isn't better; what matters is
  whether the right components exist with the right usage

Track ONLY things tied to the design system contract +
pipeline correctness.
