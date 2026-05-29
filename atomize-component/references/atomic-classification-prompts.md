# Atomic Classification Prompts

Conversational prompts for when atomic tier is ambiguous from the
user's request. Loaded by `atomize-component/workflow.md` Step 0.

The rule: **never guess the tier**. If the user didn't say "atom"
/ "molecule" / "organism" explicitly, ask. But ask narrowly — not
"what tier is this?" but "is it composed of X or Y?"

## Decision tree

Walk this tree to pick a question:

1. **Is the name in a known atomic vocabulary?**
   - `Button`, `Text`, `Icon`, `Avatar`, `Badge`, `Input`,
     `Label`, `Divider`, `Spinner` → likely atom; ask: "I'd classify
     this as an atom (composed only of RN primitives). Sound right?"
   - `Field`, `Picker`, `Chip`, `Item`, `Tile`, `Pill`, `MenuItem`,
     `ListItem` → likely molecule; ask: "I'd classify this as a
     molecule (composes 2+ atoms). Sound right?"
   - `Card`, `Banner`, `Section`, `Widget`, `Header`, `Footer`,
     `Sidebar`, `Toolbar` → likely organism; ask: "I'd classify
     this as an organism (composes molecules + atoms, often with
     internal state). Sound right?"
   - `Screen`, `Template`, `Layout` → template; ask similarly
   - **None match** → use the composition question (below)

2. **If no vocabulary hit, use the composition question:**

   > To classify the tier, tell me what this component contains:
   >
   >   (a) Only RN primitives (View, Text, Pressable, Image) →
   >       this is an **atom**
   >   (b) 2+ of your existing atoms (Button, Avatar, Icon, etc.)
   >       working together → this is a **molecule**
   >   (c) Multiple molecules + atoms, possibly with its own state
   >       or data shape → this is an **organism**
   >   (d) Defines layout slots without baking in content → this
   >       is a **template**
   >
   > Pick a, b, c, or d.

3. **If the user picks but the answer disagrees with the name's
   vocabulary** (e.g., "I want a Button molecule"), surface the
   conflict:

   > Heads-up: Buttons are usually atoms (just View + Text +
   > Pressable). If your Button needs to compose other components,
   > should we name it differently (e.g., "ButtonGroup",
   > "ActionRow")? Or proceed with Button as a molecule?

   - User picks rename → restart Step 0 with new name
   - User confirms molecule → proceed; surface that this is unusual

## Specific name patterns + their default tier

If the request matches one of these patterns, classify automatically
WITHOUT asking — the convention is clear:

| Name ends with | Tier | Why |
|---|---|---|
| `Icon`, `Logo`, `Image` | atom | leaf-level visual |
| `Text`, `Label`, `Caption` | atom | typography wrapper |
| `Button`, `Link` | atom | indivisible interactive |
| `Avatar`, `Badge`, `Pill` | atom | small visual marker |
| `Divider`, `Spacer` | atom | layout primitive |
| `Spinner`, `Loader` | atom | feedback primitive |
| `Field` | molecule | label + input + (error) |
| `Chip` | molecule | icon + text + dismiss |
| `Item`, `Row` | molecule | structured row |
| `Card` | organism | self-contained unit |
| `Banner`, `Alert` | organism | informational unit |
| `Header`, `Footer`, `Toolbar` | organism | structural region |
| `Drawer`, `Sheet`, `Modal` | organism | overlay surface |
| `Screen`, `Page`, `View` (when capitalized as a component) | template or page | layout container |

For names that don't match any pattern, ALWAYS ask.

## Asking about data-driven vs. presentational

A subtler classification question: does the component own state, or
is it purely presentational?

If the user says "ProductCard takes a product object and renders it
with image, title, price, and a buy button" — that's data-coupled →
organism.

If the user says "Card takes children and renders them in a rounded
container with a shadow" — that's structural → atom or template
depending on layout complexity.

Use this follow-up when the description suggests data coupling:

> Will this component take a typed domain object as a prop (e.g.,
> `product: Product`, `user: User`, `event: ExampleData`)?
>   - Yes → likely organism (data-shape-coupled)
>   - No, just structural/content props → likely atom or molecule

## Refusing to classify

If the user gets frustrated or unclear, fall back to:

> Let me build a draft as your best guess and we'll iterate. I'll
> mark it as `atomic: unknown` in the manifest and you can decide
> after seeing the result. Want to try that?

This is a last resort — the validator will fail on `atomic: unknown`
but the user can resolve later via `expo-figma:audit`.

## Never auto-classify these

Even if the name pattern matches, ALWAYS ASK for these — they're
common sources of misclassification:

- `Notification` — could be a Toast atom, Banner organism, or
  full-screen template
- `Header` — page header (template-ish), section header (atom),
  card header (slot within a card)
- `Container` — could be atom (a styled View) or template (a layout)
- `Form` — usually template; sometimes organism. Ask.
- `List` / `Grid` — depends on whether it owns layout (template) or
  is just a styled ScrollView wrapper (atom)
