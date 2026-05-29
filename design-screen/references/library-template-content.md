# Library-Template Content Reference

The trade-off when Figma needs to display multiple instances of the
same component with distinct content (e.g., 5 OrganismBs each
showing a different library item). Loaded by
`design-screen/workflow.md`.

## The friction

When a screen design needs N instances of one component each showing
distinct visible content (text labels, descriptions, counts), the
default `componentSet.createInstance()` produces N identical
placeholder-content copies. The Figma representation diverges from
runtime — designers see "5 cards labeled 'Default Item'" while the
code renders 5 different library items.

This isn't *broken* — runtime is the source of truth — but the visual
mismatch confuses designers reviewing the layout and undermines the
"Figma reflects what users will see" promise.

## Three patterns

### Pattern A — Pre-create variants (one per content)

For each library item, add a variant to the component-set with
content baked into that variant's default values:

```js
const set = figma.combineAsVariants([
  buildOrganismBVariant({ name: 'Library/PPL',         label: 'Push / Pull / Legs', desc: '3-day split...' }),
  buildOrganismBVariant({ name: 'Library/UpperLower',  label: 'Upper / Lower',      desc: '2-day...' }),
  buildOrganismBVariant({ name: 'Library/FullBody',    label: 'Full Body',          desc: '3 sessions...' }),
  // ... 5 variants total ...
], page);
```

**Trade-off**: most accurate Figma representation — designers see the
real content. But: bloats the variant matrix permanently (5 extra
variants live in the component-set forever, even after the library
data evolves). And: requires re-pushing the component when library
content changes.

**Use when**: the library content is stable and finite (≤8 entries),
the visual matters for design reviews, and the content rarely changes.

### Pattern B — TEXT component-property overrides per instance

Design the component with a TEXT component-property for each visible
content field. Override per instance during design-screen:

```js
// One-time during atomize-component:
const labelKey = card.addComponentProperty('Label', 'TEXT', 'Item name');
labelText.componentPropertyReferences = { characters: labelKey };
const descKey = card.addComponentProperty('Description', 'TEXT', 'Short description');
descText.componentPropertyReferences = { characters: descKey };

// Per instance during design-screen:
for (const tpl of LIBRARY_ITEMS) {
  const inst = libraryVariant.createInstance();
  inst.setProperties({
    [labelKey]: tpl.name,
    [descKey]: tpl.description,
  });
  list.appendChild(inst);
}
```

**Trade-off**: clean — no variant bloat, no re-push when content
changes (only the design-screen call updates). But: requires the
component to have exposed every relevant text field as a property
during atomize-component. Adds 2-5 properties per component, slightly
inflating the property panel.

**Use when**: the component is going to be reused with distinct
content across many screens. Also the default choice when the
component already has text properties for unrelated reasons.

### Pattern C — Accept default placeholder content

Don't override. Place N identical instances; let the placeholder
content stand. Document the divergence:

```js
for (let i = 0; i < 5; i++) {
  const inst = libraryVariant.createInstance();
  list.appendChild(inst);
}
// All 5 show "Item name" / "Short description"
```

**Trade-off**: cheapest, accepts the designer-vs-runtime mismatch.
Designers reviewing the layout need to mentally substitute real
content. Acceptable for layout-rhythm validation; problematic for
content-density review.

**Use when**: the visual rhythm and spacing is what matters; the
specific text is uninteresting; the runtime data is highly variable
or seeded after design-time anyway.

## Decision matrix

| Situation | Recommendation |
|---|---|
| ≤8 stable library entries, content rarely changes, design reviews care about specifics | **Pattern A** |
| Reusable component with many possible content overrides across screens | **Pattern B** |
| Component already exposes text properties for other reasons | **Pattern B** (extend) |
| Visual rhythm is the only thing being validated; content is runtime-supplied | **Pattern C** |
| Content list is dynamic (DB-seeded, user-generated) | **Pattern C** + per-template Figma frames for design reviews of specific cases |

## What was done for the consuming repo's items library

5 library items (Item A … Item E — distinct entries with stable,
rarely-changing content).

Used **Pattern C** — accepted the placeholder content mismatch. Why:

- OrganismB didn't have Label/Description as TEXT properties when
  built (source_type was the only data-driven variant axis)
- Pattern A would have added 5 variants × N existing variants = matrix
  bloat
- The Figma layout's primary purpose was visual rhythm validation
  (do 5 cards stack nicely? what's the vertical density?), not
  per-card content review

Captured as friction F6 in the first-real-run learnings; flagged for
revisit when OrganismB gets touched again (then add TEXT properties
and switch to Pattern B).

## Promotion rule

If 3+ different screen designs across the codebase need the same
component with distinct content, **graduate to Pattern B** in the next
touch of the source component. The cumulative review confusion from
Pattern C across many screens exceeds the cost of adding text
properties to the component.

## How `sync` should treat the divergence

When `sync` runs and the code-side data + Figma-side placeholder
diverge, it should:

- For Pattern A: validate that the variants in Figma match the entries
  in the code's library constants. Flag drift.
- For Pattern B: validate the property values on each instance match
  the runtime data passed at the call site. (Hard to check
  automatically — Figma instance overrides don't have a way to
  reference runtime data.)
- For Pattern C: no validation. The mismatch is intentional.

## Failure modes

| Situation | Response |
|---|---|
| Pattern A bloated the variant matrix > 30 cells | Switch to Pattern B; remove the content-specific variants. |
| Pattern B's TEXT properties don't accept multi-line content properly | Use Figma's `<br>` or `\n` sequences in the override value. Long descriptions may still wrap inconsistently between Figma and RN. |
| Pattern C's placeholder content is wrong/embarrassing during design reviews | Choose better placeholder content — e.g., a representative example like "Sample A / Sample B / Sample C" instead of "Item name". Halfway between C and A. |
