# Composition Patterns Reference

How to compose Figma instances when the visual layout requires nesting
or content-overrides. Loaded by `design-screen/workflow.md`
and `design-screen/workflow.md` when stacking instances inside screen
frames.

This reference is **specifically about the legal ways to build
nested-instance compositions** in Figma's Plugin API. The illegal
patterns produce the "cannot appendChild into an instance" error
documented in `figma-plugin-pitfalls.md` Pitfall #3.

## The three legal patterns

### Pattern 1 — Sibling stacking (no nesting)

The simplest. Use when:
- The parent's auto-layout naturally produces the visual stacking
- No re-parenting after instantiation is needed
- The "slot" semantics don't need to be enforced in Figma (code can
  still encapsulate them on the React side)

```js
const outer = figma.createAutoLayout('VERTICAL');
outer.itemSpacing = Spacing.m;

const emptyStateInst = emptyStateComp.createInstance();
outer.appendChild(emptyStateInst);
emptyStateInst.layoutSizingHorizontal = 'FILL';

const ctaInst = actionButtonVariant.createInstance();
outer.appendChild(ctaInst);
ctaInst.layoutSizingHorizontal = 'FILL';
```

**Trade-off**: the Figma representation doesn't reflect that the CTA
is logically inside the empty state's API. Code-side wraps stay clean
(EmptyStateBlock accepts a `cta` prop), but Figma sees two siblings.
Acceptable when the visual is right and the design-time grouping isn't
load-bearing.

### Pattern 2 — INSTANCE_SWAP slot

The canonical pattern for "this component has a content slot that
designers can override per instance." Use when:
- Multiple instances of the source component need different content in
  the same slot (e.g., 5 EmptyStateBlocks across screens, each with a
  different CTA button)
- You control the source component's design (you're authoring it in
  this run)
- The slot's content is itself a component instance, not arbitrary
  layout

#### Designing the source component

```js
const c = figma.createComponent();
c.name = 'EmptyStateBlock';
c.layoutMode = 'VERTICAL';
// ... headline + body text ...

// Default slot content: a "default" ActionButton instance
const primaryAB = primaryVariant.createInstance();
c.appendChild(primaryAB);

// Expose the slot as an INSTANCE_SWAP property
const ctaKey = c.addComponentProperty('CTA', 'INSTANCE_SWAP', primaryAB.id);
primaryAB.componentPropertyReferences = { mainComponent: ctaKey };
```

#### Using the source component

```js
const inst = emptyStateComp.createInstance();

// Find the actual key (Figma suffixes — see figma-plugin-pitfalls.md #1)
const swapKey = Object.keys(inst.componentProperties)
  .find(k => k.startsWith('CTA#'));

// Swap the slot to a different variant
inst.setProperties({
  [swapKey]: secondaryActionButtonVariant.id,
});
```

The slot's content updates without re-parenting. No `appendChild` into
the instance subtree.

### Pattern 3 — Component-property text overrides

Use when:
- The "slot" is just text content (label, headline, body, value)
- No need to swap entire components, just override the string

```js
// Designing:
const c = figma.createComponent();
const textNode = figma.createText();
textNode.characters = 'Default Label';
c.appendChild(textNode);
const labelKey = c.addComponentProperty('Label', 'TEXT', 'Default Label');
textNode.componentPropertyReferences = { characters: labelKey };

// Using:
const inst = c.createInstance();
inst.setProperties({
  [labelKey]: 'New Label',     // text content overrides; structure stays
});
```

This is the cheapest legal override. Use for all text-only slot needs.

## Decision tree

For each "I need to put X inside Y instance" situation:

```
Is X a text string?
├── Yes → Pattern 3 (TEXT component-property)
└── No
    │
    Is X a component instance?
    ├── Yes
    │   │
    │   Does Y already have an INSTANCE_SWAP slot for this?
    │   ├── Yes → Pattern 2 (use existing slot)
    │   ├── No, I'm designing Y now → Pattern 2 (add the slot)
    │   └── No, Y already exists from a prior run → Pattern 1 (sibling)
    │
    └── No (X is a frame / vector / arbitrary layout)
        │
        Can the layout work with X as a sibling of Y?
        ├── Yes → Pattern 1
        └── No → halt; redesign Y to support the structural need
```

## Why this matters more than it looks

The temptation is to "just `appendChild` and move on." The Plugin API
enforces immutability of instance subtrees for a real reason: instance
re-syncing (when the source component changes) would have undefined
behavior if children had been smuggled in.

A workflow that produces a working visual via illegal `appendChild`
WILL break the moment the source component is edited and instances
re-sync. The legal patterns survive component evolution.

## Concrete example from the the feature

### Spec

The ScreenA's empty state shows:
- Headline + body text (EmptyStateBlock molecule)
- A "Create Your First Item" ActionButton below

### Wrong attempt (initial)

```js
const emptyStateInst = emptyStateComp.createInstance();
const ctaSlot = emptyStateInst.findOne(n => n.name === 'CTA');
const ctaInst = primaryVariant.createInstance();
ctaSlot.appendChild(ctaInst);   // ❌ "Cannot move node. New parent is an instance..."
```

### Right pattern (option A — sibling stacking, what was used)

```js
const myItemsSection = figma.createAutoLayout('VERTICAL');
myItemsSection.itemSpacing = Spacing.s;

const emptyStateInst = emptyStateComp.createInstance();
emptyStateInst.setProperties({
  [headlineKey]: 'No items yet',
  [bodyKey]: 'Create your first item to start cycling through sessions.',
});
myItemsSection.appendChild(emptyStateInst);
emptyStateInst.layoutSizingHorizontal = 'FILL';

const ctaInst = primaryVariant.createInstance();
ctaInst.setProperties({ [labelKey]: 'Create Your First Item' });
myItemsSection.appendChild(ctaInst);
ctaInst.layoutSizingHorizontal = 'FILL';
```

### Better pattern (option B — INSTANCE_SWAP slot, for future use)

If EmptyStateBlock had been designed with an INSTANCE_SWAP slot:

```js
// During atomize-component for EmptyStateBlock:
const c = figma.createComponent();
c.name = 'EmptyStateBlock';
// ... headline + body ...
const placeholderCta = primaryActionVariant.createInstance();
c.appendChild(placeholderCta);
const ctaKey = c.addComponentProperty('CTA', 'INSTANCE_SWAP', placeholderCta.id);
placeholderCta.componentPropertyReferences = { mainComponent: ctaKey };

// During design-screen for ScreenA:
const inst = emptyStateComp.createInstance();
inst.setProperties({
  [ctaKey]: customCtaVariant.id,    // swap to the right CTA
  [labelKey]: customCtaLabel,        // override its label
});
```

Cleaner, but only available if EmptyStateBlock was designed with the
slot from the start.

## Rule for the screen-composition step

**When designing a new molecule or organism that has a content slot
(CTA, icon, badge, illustration), DEFAULT TO PATTERN 2.** Add an
INSTANCE_SWAP component property for the slot.

It's marginally more work during atomize-component (one more property,
one more reference), but it permanently eliminates the "can't
appendChild" friction during every future use.

If you find yourself building a slot inline without INSTANCE_SWAP, ask:
"Will any future composition need to put a different instance here?"
Almost always yes → use the slot.

## Failure modes

| Situation | Response |
|---|---|
| Found INSTANCE_SWAP slot but the swap rejects a specific variant | The default value of the INSTANCE_SWAP property determines what TYPE of instance is allowed. The swap target must be the same type. Variants of the same ComponentSet ARE the same type — those work. Across-ComponentSet swaps may not. |
| Component already exists without a slot, and Pattern 1 (siblings) gives wrong visuals | Halt. Redesign the source component to add the slot. Re-push to Figma. |
| Multiple slots in one component | Add multiple INSTANCE_SWAP properties — each with its own key. They're independent. |
| INSTANCE_SWAP causes a circular reference (component A's slot defaults to component B, B's slot defaults to A) | Figma rejects. Set one of the defaults to a leaf component (no further slots). |
