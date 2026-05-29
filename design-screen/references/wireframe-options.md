# Wireframe Options Reference

Before any Figma build, generate **2–3 text/ASCII wireframe alternatives**
for each screen and let the user pick. Loaded by
`design-screen/workflow.md`.

This step exists because the agent's default is to compose ONE layout —
whichever falls out of the shopping list — and ship it. That produces
designs without visual hierarchy choices and forces the user to do
critique-by-iteration against a fully-built Figma, which is expensive.
Wireframes are free.

## When to run

After Step 2.5 (screen-shell audit) and before Step 3 (per-atom
visual-language search). The wireframe choice affects which atoms get
needed — a card-grid variant needs different atoms than a menu-row
variant — so the picked wireframe is the input to Step 3, not the
other way around.

Run once per screen in the feature (not once per feature).

## What a "wireframe" is in this context

A text artifact — ASCII box art preferred — that conveys:

- **Layout structure**: what sits where on the screen
- **Visual hierarchy**: which element gets the most emphasis
- **Section composition**: how content groups
- **Emphasis trade-offs**: which user state the variant optimizes for

Not required:
- Exact pixel dimensions
- Token-level styling decisions
- Per-element copy

The wireframe is a *choice tool*, not a spec. The picked wireframe
becomes the input to design-screen (Step 6), which then makes the
token-level decisions.

## Generating the variants

For each screen, generate **2–3 variants** that genuinely differ in
visual hierarchy. NOT 3 variations of the same layout — 3 *different
takes* on what to emphasize.

Per variant, output:
1. Title naming the emphasis (e.g., "Hero-first", "List-dense", "Tile grid")
2. ASCII frame showing the layout
3. **"Emphasis"** bullet — what the eye lands on first
4. **"Hierarchy"** bullet — the order of weight
5. **"When this works"** bullet — which user state / use case it optimizes for
6. **"Weakness"** bullet — what it gives up

A comparison table at the end with 5–6 axes (visual weight on, best
for, density, etc.) lets the user compare at a glance.

## Picking variants that meaningfully differ

To avoid generating 3 versions of the same idea, vary along these axes
between variants:

- **What's the hero?** Different element gets primary visual weight
- **Section order**: Different content order down the page
- **Container choice**: Cards vs lists vs grid vs tiles for the same data
- **Density**: Compact (more sections visible) vs Generous (more whitespace)
- **Empty-state strategy**: Hero CTA vs inline text vs collapse-the-section
- **Surface count**: One scroll vs segmented switcher vs modal-and-list

Pick 2–3 axes to vary. Each variant should land at a meaningfully
different point along ≥1 axis.

## User reconciliation

After generating, present all variants in one pass. The user picks:
- A single variant
- A mix of variants ("Variant A's top + Variant B's list")
- "Try again" with different constraints

If user picks a mix, the agent synthesizes the merge into a single
agreed wireframe before proceeding.

**Don't proceed to Step 3 (per-atom search) until the wireframe is
agreed.** The atom shopping list depends on the layout choice.

## Example output format

```
## Variant A — "Settings-style list"

[ASCII frame]

**Emphasis:** entry actions
**Hierarchy:** entry actions → My Items → Library
**When this works:** returning users who already know what they want
**Weakness:** feels like a config screen, not a feature
```

Three variants + a comparison table = ~150–250 lines of output.
Should fit in a single response.

## Caveats

- **Don't generate wireframes for trivial screens** — a screen with
  one section and one CTA doesn't have meaningful layout variants.
  Skip Step 2.7 for those (note in the workflow telemetry that this
  screen was "trivial — no wireframe options").
- **Don't generate wireframes for screens whose layout is determined
  by an existing convention** — e.g., a settings sub-screen that
  must follow the settings convention has no meaningful variants.
- **Don't make all 3 variants nearly identical** — if you can't think
  of 3 meaningfully different takes, generate 2 and say so.

## What this prevents

| Failure | Without wireframes | With wireframes |
|---|---|---|
| Agent builds the first layout it can think of, user dislikes it, full Figma rebuild required | High cost | Low — variants caught it before Figma |
| User and agent disagree about which content gets visual weight | Surfaces during Figma critique (expensive to fix) | Surfaces during wireframe critique (cheap to fix) |
| Screen 6 ships with no exploration of alternatives | 100% likelihood | 0% — variants are mandatory |

## Idempotency

If wireframes already exist for a screen (e.g., from a prior session,
cached in `prompts/<feature>-wireframes-screen<N>.md` or similar), the
agent reads them, surfaces the prior pick to the user, and asks
whether to re-explore or proceed with the cached pick.
