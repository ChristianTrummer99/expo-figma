# Figma Plugin API Pitfalls Reference

Recipes for the three most common Plugin API errors that surface
during `atomize-component` / `design-screen` runs. Loaded BEFORE every
`use_figma` call during `atomize-component` or `design-screen` runs.

These are not the same as the gotchas in `figma-use/references/gotchas.md`
(which lives in the upstream Figma plugin). These are the recurring
errors observed during real expo-figma skill runs, captured for the
agent that's orchestrating, not the agent inside `use_figma`.

## Pitfall #1 — Component-property names get suffixed

### Symptom

```
Error: in setProperties: Could not find a component property with name: 'IsLast'
```

You called `set.addComponentProperty('IsLast', 'BOOLEAN', false)`, but
when you later call `inst.setProperties({ IsLast: true })`, Figma
rejects it.

### Cause

Figma silently suffixes every component property with a unique
identifier (e.g., `'IsLast' → 'IsLast#48:2'`). The property is stored
under the suffixed name, not the name you passed.

### Recipe — WRONG

```js
const set = figma.combineAsVariants(variants, page);
set.addComponentProperty('IsLast', 'BOOLEAN', false);
// ... later ...
inst.setProperties({ IsLast: true });   // ❌ throws
```

### Recipe — CORRECT (capture the return value)

```js
const set = figma.combineAsVariants(variants, page);
const isLastKey = set.addComponentProperty('IsLast', 'BOOLEAN', false);
// `isLastKey` is the actual storage key, e.g. 'IsLast#48:2'
// ... later ...
inst.setProperties({ [isLastKey]: true });   // ✅
```

### Recovery (if you didn't capture upfront)

```js
const node = await figma.getNodeByIdAsync(componentSetId);
const defs = node.componentPropertyDefinitions;
// → { 'IsLast#48:2': { type: 'BOOLEAN', defaultValue: false }, ... }
const isLastKey = Object.keys(defs).find(k => k.startsWith('IsLast#'));
inst.setProperties({ [isLastKey]: true });
```

### When to use which

- **Always capture the return value** when you're writing a script
  that both creates the property AND uses it. One-shot scripts almost
  always have both halves.
- **Use the recovery pattern** in scripts that only USE existing
  components (e.g., `design-screen` placing instances of atoms built
  in a previous run).

## Pitfall #2 — `resize()` after sizing-mode set resets axes to FIXED

### Symptom

You built an auto-layout container with `primaryAxisSizingMode = 'AUTO'`,
expecting it to hug content. After adding children, the container
stays at its initial size (often 1 or 100 pixels). Screenshots show
an empty rectangle even though children are present.

### Cause

`node.resize(w, h)` resets BOTH sizing modes to `FIXED`. If you set
`primaryAxisSizingMode = 'AUTO'` BEFORE calling `resize()`, the resize
silently reverts it.

### Recipe — WRONG

```js
const frame = figma.createFrame();
frame.layoutMode = 'VERTICAL';
frame.primaryAxisSizingMode = 'AUTO';
frame.counterAxisSizingMode = 'FIXED';
frame.resize(390, 1);                    // ← THIS RESETS BOTH TO FIXED
// frame is now FIXED at 390×1; children overflow invisibly
```

### Recipe — CORRECT (set modes AFTER resize)

```js
const frame = figma.createFrame();
frame.layoutMode = 'VERTICAL';
frame.resize(390, 1);                    // resize first while default-FIXED
frame.primaryAxisSizingMode = 'AUTO';    // then set hug-mode on primary
frame.counterAxisSizingMode = 'FIXED';
// frame width stays 390, height grows with children
```

### Alternative — avoid `resize()` entirely on auto-layout containers

If the container is going to be a child of another auto-layout, prefer
sizing via the parent's flow:

```js
const frame = figma.createAutoLayout('VERTICAL');
parent.appendChild(frame);
frame.layoutSizingHorizontal = 'FILL';   // parent governs width
frame.layoutSizingVertical = 'HUG';      // height hugs content
// no resize() call needed
```

### Recovery (if you already created the broken state)

```js
const node = await figma.getNodeByIdAsync(brokenFrameId);
node.primaryAxisSizingMode = 'AUTO';     // re-apply
node.counterAxisSizingMode = 'FIXED';
// node will re-compute size on next render
```

## Pitfall #3 — Cannot `appendChild` into an instance's subtree

### Symptom

```
Error: in appendChild: Cannot move node. New parent is an instance or is inside of an instance
```

You found a child node inside a component instance (e.g., an
empty-state's CTA slot frame) and tried to append a new child into it.

### Cause

Instances and their subtrees are immutable in structural shape — you
can't add/remove children, only override existing properties (text,
fills, visibility). Structural composition must happen via instance-
swap component properties.

### Recipe — WRONG

```js
const emptyStateInst = emptyStateComp.createInstance();
const ctaSlot = emptyStateInst.findOne(n => n.name === 'CTA');
const ctaButton = primaryVariant.createInstance();
ctaSlot.appendChild(ctaButton);    // ❌ throws
```

### Recipe — CORRECT, Option A (sibling stacking)

If the parent's auto-layout flow visually puts the new instance below
the existing one, place them as siblings of the same outer container:

```js
const outer = figma.createAutoLayout('VERTICAL');
outer.itemSpacing = Spacing.s;

const emptyStateInst = emptyStateComp.createInstance();
outer.appendChild(emptyStateInst);
emptyStateInst.layoutSizingHorizontal = 'FILL';

const ctaButton = primaryVariant.createInstance();
outer.appendChild(ctaButton);
ctaButton.layoutSizingHorizontal = 'FILL';
```

Visually identical to nesting; structurally legal.

### Recipe — CORRECT, Option B (INSTANCE_SWAP slot)

If you control the source component, design it with an INSTANCE_SWAP
property for the slot:

```js
// When DESIGNING the EmptyStateBlock component:
const c = figma.createComponent();
c.name = 'EmptyStateBlock';
// ... headline + body ...

// CTA slot is an instance with a default
const defaultCta = primaryVariantOfActionButton.createInstance();
c.appendChild(defaultCta);
const ctaProp = c.addComponentProperty('CTA', 'INSTANCE_SWAP', defaultCta.id);
defaultCta.componentPropertyReferences = { mainComponent: ctaProp };

// LATER when USING EmptyStateBlock:
const inst = emptyStateComp.createInstance();
const swapKey = Object.keys(inst.componentProperties).find(k => k.startsWith('CTA#'));
inst.setProperties({ [swapKey]: otherActionButtonVariant.id });
```

Option B is the canonical pattern for "this component has a content
slot that varies per usage." Use when designing the source.

### When to use which

- **Option A** when the source component (EmptyStateBlock) was already
  designed without an INSTANCE_SWAP slot and re-designing it is more
  work than the workaround is worth.
- **Option B** when designing a new source component, OR when you find
  yourself repeatedly working around Option A for the same component.

## Generic precondition

For ALL three pitfalls: **read this file before every `use_figma` call
that creates new component properties, resizes auto-layout containers,
or assembles components via instance-swap slots.**

The single most common cause of friction in observed runs is that the
agent forgot the pitfall existed. Loading this reference at every Step
5 / Step 6 entry refreshes the recipe in context.

## Adding new pitfalls

When any workflow hits a new Plugin API
error not in this reference:

1. Capture the WRONG code, the actual error message, and the CORRECT
   recipe.
2. Add it to this file under a new `## Pitfall #N` section.
3. Update the `audit` workflow's frequency counter so recurrence
   triggers earlier promotion to `figma-use/references/gotchas.md`
   upstream.
