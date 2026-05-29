# Reuse Heuristic

When AI is generating or composing UI, it needs to decide: "is this a
one-off layout, or a new shared component?" Premature abstraction is
worse than duplication for screens; under-abstraction is worse for
shared components. The rule:

## Rule of three

A pattern becomes a shared component **when 3+ use sites need it**.

- 1 occurrence = inline. Don't abstract a sample.
- 2 occurrences = inline. Could be coincidence. Wait for a third.
- 3+ occurrences = candidate for extraction. Propose.

Why three: two coincidences could be unrelated patterns that *look*
similar. The third occurrence is evidence the pattern is real and
recurring.

## Always ask before creating

**Even when the rule of three is met, AI never silently creates a new
shared component.** It must:

1. Propose the component:
   - Name (PascalCase)
   - Atomic tier (atom / molecule / organism)
   - Variants and props (with TypeScript types)
   - Slots / children
   - Tokens used
2. Show where it would live (`/components/<tier>/<Name>.tsx`)
3. Show the call sites it would replace (paths + line numbers)
4. Wait for user approval before writing any code

Until the user approves, inline the pattern at all 3+ sites instead.

## What counts as a "use site"

Count occurrences by **structural pattern**, not visual similarity.

Counts as a use site:
- Identical or near-identical composition of atoms/molecules
- Same interaction shape (pressable / focusable / both)
- Same accessibility semantics (`accessibilityRole`)
- Variation lives in *content* (text, icon, callback) and *state*
  (selected, disabled, loading) — that's prop territory

Does NOT count as a use site:
- Two pressables that happen to use the same primary color (that's
  token reuse, not a structural pattern)
- Two cards that both have rounded corners (that's the radius token
  doing its job)
- Two layouts that are both `flexDirection: 'row'` (that's a layout
  idiom, not a component)

## When NOT to extract, even at 3+ occurrences

Even with three occurrences, don't extract when:

- The pattern is layout glue (`flexDirection: 'row', gap: Spacing.m`)
  used everywhere. That's a layout idiom + Spacing token, not a
  component.
- The pattern is a single-element wrapper around a primitive
  (just a Pressable with one prop set). Use the primitive directly.
- The pattern is a one-off screen layout. Screens live in `/app/`,
  not `/components/`.
- The pattern is partial — three occurrences that share 50% of their
  structure but vary the other 50%. Wait for the pattern to
  stabilize before extracting.

## When AI implements a screen and sees ≥3 candidates

Pause and surface them as a list before writing the screen:

> I'm seeing these patterns 3+ times in this Figma frame:
>
>   1. **PartnerRow** (Avatar + Text + StatusBadge) — 4 instances on this
>      screen, would also fit existing patterns in `OrganismA`.
>      Suggested tier: molecule. Suggested path:
>      `components/molecules/PartnerRow.tsx`.
>
>   2. **GoalBar** (Text label + ProgressBar + numeric value) — 3
>      instances, no existing equivalent in the codebase. Suggested
>      tier: molecule. Suggested path:
>      `components/molecules/GoalBar.tsx`.
>
> For each: do you want me to extract as a shared component, or
> inline at all 3+ sites?

Default to inlining if the user defers or says "I'll decide later."
Extracting can be done later in a focused refactor pass; un-extracting
is harder.

**Never auto-extract.**

## Promoting an inlined pattern later

When an inlined pattern eventually accumulates more use sites and the
user wants to extract, that's a refactor pass — not part of the
implement-screen workflow. The `sync` or a dedicated future workflow
handles promotion.

## Demoting an over-abstracted component

The inverse problem: a component was created prematurely and only has
1–2 use sites. The `audit` workflow surfaces these:

> `<Component>` has only 1 use site. Suggest inlining and removing
> the shared component.

Default behavior: surface, don't auto-delete. User decides.
