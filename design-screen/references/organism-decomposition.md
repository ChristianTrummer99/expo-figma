# Organism Decomposition Reference

The rule for classifying organisms as **cross-screen** (build standalone
Figma component) vs **one-screen** (compose inline during design-screen).
Loaded by `design-screen/workflow.md`.

## The rule

For each component classified as `organism` in the spec, ask:

> **"Is this component visually rendered in ≥2 different screens?"**

- **Yes** → cross-screen organism. Build a standalone Figma component
  via `atomize-component`. The Figma library carries it as a reusable
  asset designers can drop into any screen.
- **No** (exactly 1 screen, no plausible reuse) → one-screen organism.
  Code-only. The screen's Figma frame composes the organism's
  constituent molecules + atoms inline. The Figma library does NOT
  carry a standalone component for it.

This rule exists because creating a Figma component for a one-screen
organism produces a dead library asset — visible to every designer
in the asset panel, but unused. The cumulative noise from many such
dead assets degrades the library's usability faster than the dead
assets themselves add value.

## Why both classifications still get a `.tsx` file

In code, BOTH classes get their own `.tsx` file under
`/components/organisms/`. The code abstraction is always worth it:

- One-screen organisms still benefit from the composition wrapper
  for testability, readability, prop encapsulation, and future-
  reusability.
- Cross-screen organisms benefit MORE because their reuse spans
  files, but the wrapper rationale doesn't change.

The classification decision is **only about Figma**:

| Classification | Code (`.tsx`) | Manifest (`.component.yaml`) | Figma representation |
|---|---|---|---|
| Cross-screen organism | ✅ | ✅ with `figma.node_id` populated | Standalone component on Organisms page |
| One-screen organism   | ✅ | ✅ with `figma.node_id: ''`         | Inline composition inside screen frame |

The manifest exists either way (so `sync` / drift detection still
works on code-side changes). The `figma.node_id` is empty for
one-screen organisms — that's the signal.

## Examples (illustrative — drawn from a recorded run)

| Organism (spec) | Used in screens | Classification | Reason |
|---|---|---|---|
| `OrganismB` | Screens 1, 2, 3, 5 | **Cross-screen** | Reuse is the whole point |
| `EntryActionList` | Screen 1 only | **One-screen** | The "3 entry actions" pattern is hub-specific |
| `OrganismE` | Screen 1 only | **One-screen** | Always paired with the items data shape on the hub |
| `LibrarySection` | Screen 1 only | **One-screen** | Library presentation is hub-specific |
| `ItemSequenceList` | Screens 3, 5, 6 | **Cross-screen** | Reusable across edit / review / empty states |
| `FeatureHeader` | Screens 3, 5, 6 | **Cross-screen** | Same header on all item-edit surfaces |

If `OrganismE` becomes used on a Profile tab in the future,
re-classify and build the Figma component then. Defer until reuse
materializes.

## Gray areas + how to resolve

### "Could be reused — not sure yet"

Default to **one-screen**. Wait for the second usage to materialize.
Building the Figma component speculatively costs more than building
it later when a real second caller exists.

### "Used in 1 screen but in 2+ visual states"

(Example: a card that appears expanded on one screen and collapsed
on another within the SAME screen file.) Still one-screen — the
states are variants of the same composition site.

### "Used in 1 screen now but the spec says we'll add it to Screen X later"

Build now if the second screen is in the same feature-build chain
(same planning doc). Defer if it's a different feature's planning
doc — that's speculation about future work that may not happen.

### "Lives in a shared layout container (header, tab bar, modal shell)"

Almost always cross-screen — those containers are themselves reused.
Treat them as the structural support of multiple screens.

### "Could be an organism OR a molecule"

That's a separate question — answer via `shared/atomic-structure.md`
composition rules first. Tier classification comes before
cross-screen-vs-one-screen.

## Decision record

When the workflow makes this decision, record it on the manifest:

```yaml
# components/organisms/OrganismE.component.yaml
name: OrganismE
atomic: organism
atomic_intent: feature-internal    # one-screen
figma:
  node_id: ''                       # intentionally empty — one-screen
  file: 'example-ds'
decomposition_note: |
  Classified as one-screen organism during the the feature
  feature-build chain run (2026-05-27). Used only on the ScreenA.
  Promote to cross-screen + push to Figma if a second screen ever
  needs the same "section header + list of item cards + empty
  state" composition.
```

The `decomposition_note` is the audit trail. When `sync` runs and
sees a `node_id: ''` on an organism manifest, it reads the note to
distinguish "intentionally inline" from "not pushed yet."

## Failure modes

| Situation | Response |
|---|---|
| Spec is ambiguous on which screens use the organism | Halt at Step 2. Ask user to confirm. |
| User wants to build all organisms as standalone Figma components anyway | Respect, but capture the deviation in the run's telemetry. (Library bloat is a long-term concern.) |
| Re-classification needed after the feature ships | Update the manifest's `decomposition_note`, run `atomize-component` to push the organism to Figma, update `figma.node_id`. No revert needed. |
