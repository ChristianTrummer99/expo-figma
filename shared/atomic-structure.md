# Atomic Structure

Strict 5-tier atomic design, mirrored exactly between Figma pages and
code folders. This isn't just organizational — it's how AI classifies
components when designing or implementing.

## The tiers

| Tier | Figma page | Code folder | Definition |
|---|---|---|---|
| 0 — Foundations | `0. Foundations` | `/design-system/` | Tokens visualized: color swatches, type ramp, spacing scale, radius scale, shadow examples. No components. |
| 1 — Atoms | `1. Atoms` | `/components/atoms/` | Indivisible primitives. Button, Text, Icon, Avatar, Badge, Divider, Input. |
| 2 — Molecules | `2. Molecules` | `/components/molecules/` | Tightly-coupled small groups of atoms. FormField (Label+Input+Error), Chip (Icon+Text+dismiss), SetItem. |
| 3 — Organisms | `3. Organisms` | `/components/organisms/` | Self-contained units with multiple molecules and/or atoms. Often own state. OrganismA, OrganismD, OrganismC. |
| 4 — Templates | `4. Templates` | `/components/templates/` | Reusable screen layouts without real content. ChecklistTemplate, SettingsTemplate. Define spatial structure. |
| 5 — Pages | `5. Pages` | `/app/` (Expo router) | Specific real screens with real data. Most "pages" live in `/app/` for Expo router, not `/components/`. |

## Decision rules

When AI is creating or classifying a component, it places the
component in the correct tier using these rules. **Always classify
before creating.**

- **Atom** — if it has no sub-components from this design system. It
  composes only React Native primitives (`View`, `Text`, `Pressable`,
  `Image`). Examples: Button, Text, Icon, Avatar, Badge.

- **Molecule** — if it composes 2+ atoms AND those atoms are tightly
  coupled (don't make sense apart, share state, are always rendered
  together). FormField = Label + Input + Error. Chip = Icon + Text +
  optional dismiss button.

- **Organism** — if it's a self-contained UI unit composed of
  molecules and/or atoms, often with its own internal state or data
  shape. OrganismA, OrganismD, ProgressCard, OrganismC.

- **Template** — if it defines layout structure (slots, regions)
  without baking in content. Used to keep page layouts consistent.
  Receives content via children/props. Templates rarely have logic.

- **Page** — if it's a specific real screen with real data fetching
  and routing. Lives in `/app/` for Expo router.

## Composition rules

What can compose what:

| Tier | Can compose |
|---|---|
| Atom | RN primitives only (`View`, `Text`, `Pressable`, `Image`, `ScrollView`) |
| Molecule | Atoms (and rarely other molecules — flag and reconsider) |
| Organism | Molecules + atoms |
| Template | Organisms + molecules + atoms |
| Page | Templates (preferred) + organisms + molecules + atoms |

Hard rule: a component must never compose its own tier or a higher
tier. An atom never contains another atom. An organism never
contains another organism. (Templates and pages are the exception —
they're outer-shell tiers, and templates can compose templates for
e.g. tab layouts.)

If you find yourself wanting to compose same-tier components, you're
either:
- Building something that's actually a tier higher (promote it), OR
- Creating duplication (collapse it)

## When the rules feel violated

Common edge cases and how to resolve them:

- **"My atom needs an icon."** Icon IS an atom. The compose-atoms-only
  rule applies to *your own design system atoms*, not external
  packages like `@expo/vector-icons`. Use the external icon directly,
  not the Icon atom — Icon is a wrapper. Or wrap it via Icon if you
  want consistent theming.

- **"My molecule renders three atoms but they're not always all
  visible."** Conditional rendering is fine. Tier is determined by
  potential composition, not always-rendered composition.

- **"My organism has internal state but no fetching."** Still an
  organism. Internal UI state ≠ data layer.

- **"This pattern shows up in 3 organisms."** That's an atom or
  molecule promotion candidate. Extract.

## Validators (enforced)

The skill's validators check atomic placement on every code
generation:

- Component at `/components/atoms/X.tsx` does not import from
  `/components/molecules/` or higher
- Component at `/components/molecules/X.tsx` does not import from
  `/components/organisms/` or higher
- Component at `/components/organisms/X.tsx` does not import from
  `/components/templates/` or higher
- Figma page name matches the tier number prefix

A violation blocks the generation and surfaces the misclassification.

## Same-tier composition (hard rule)

| Tier | Same-tier compose? |
|---|---|
| Atoms | **Forbidden.** Atoms compose only RN primitives + external icon libs. |
| Molecules | Allowed but flagged. Rare and worth reconsidering. |
| Organisms | **Forbidden.** Same-tier organism imports signal a tier-promotion candidate or duplication. |
| Templates | Allowed. Templates can compose templates (e.g., tab layouts). |

The `reorganize-components` workflow **hard-stops** on
forbidden-tier same-tier violations (atoms, organisms). It surfaces
fix suggestions — promote to a higher tier, inline the dependency,
or refactor — and refuses to proceed until resolved. This is the
correct behavior: shipping a broken atomic contract is worse than
slowing down the migration.

The same hard-stop applies to higher-tier imports (atom importing
molecule, molecule importing organism, etc.).

See `reorganize-components/references/atomic-placement-validator.md`
for the full rule set, violation report format, and fix-option
patterns.
