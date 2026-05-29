# Variant Property Design

Rules for deciding what variants a new component should have.
Loaded by `atomize-component/workflow.md` Step 3.

## What counts as a variant

A variant is a **discrete user-facing variation** that the consumer
opts into by passing a prop. It's NOT:

- A content swap (use a slot/children prop instead)
- A continuous value (color, size in px — use tokens, not variants)
- An implementation detail (state ≠ variant; internal state belongs
  in the component, not exposed as a prop)

## What counts as a slot

A slot is a place where the consumer injects content. Slots become
`figma_layer` entries in the manifest and instance-swap properties
in Figma.

| Use a slot when… | Use a variant when… |
|---|---|
| The content varies per usage (label text, icon glyph) | The visual treatment varies (filled vs. outlined) |
| The consumer passes children (`<Card>...</Card>`) | The consumer picks from a fixed set (`variant="primary"`) |
| The slot can hold any component | The change is discrete with named values |

## Variant rules of thumb

### 1. Discreteness

Variants are string unions or booleans, not free-form. If you
catch yourself proposing `variant: string`, stop — what you want
is a slot or a prop, not a variant.

✅ `variant: 'primary' | 'secondary' | 'tertiary'`
✅ `size: 'sm' | 'md' | 'lg'`
✅ `disabled: boolean`
❌ `variant: string` (too open)
❌ `label: string` (that's a slot/prop, not a variant)

### 2. The "necessary now" test

Only add a variant when you have a concrete current use case for
it. Don't pre-build `size: 'xs' | 'sm' | 'md' | 'lg' | 'xl'` if
your screens currently use one size — start with the size you need
and add others when the third call site appears (rule of three).

### 3. Cartesian explosion is real

Every variant multiplies the matrix:
- 3 variants × 3 sizes = 9 Figma variant instances
- 3 × 3 × 2 (disabled) = 18
- 3 × 3 × 2 × 2 (selected) = 36

At ~20 instances per component-set, the file slows. Cap practical
variant matrices at ~12 cells when possible. If you need more,
question whether some "variants" are actually different components.

### 4. State variants are the most common

The big four:

| Variant | Type | When |
|---|---|---|
| `disabled` | boolean | Component is non-interactive |
| `selected` | boolean | Component is currently chosen (chips, tabs) |
| `loading` | boolean | In-flight async state |
| `error` | boolean | Validation failure state |

Add only the ones the component actually exposes. A purely
presentational Avatar probably has none of these.

### 5. Hover/press/focus are NOT variants

They're interaction STATES, handled by the component internally.
Figma can display them as separate frames (for designer reference)
but they don't become consumer-facing props.

Some components do expose `pressed` or `focused` for advanced
override (rare). Default to no.

### 6. Naming

- Variant property names: camelCase in code, PascalCase in Figma
  (per `shared/naming-conventions.md`)
- Variant value names: lowercase strings, no quotes-as-values, no
  `true`/`false` as strings (let boolean variants stay boolean)

Examples:

| Code prop | Figma property | Values |
|---|---|---|
| `variant: 'primary' \| 'submit' \| 'back'` | `Variant` | `primary`, `submit`, `back` |
| `disabled: boolean` | `Disabled` | `true`, `false` |
| `size: 'sm' \| 'md' \| 'lg'` | `Size` | `sm`, `md`, `lg` |
| `appearance: 'filled' \| 'outline'` | `Appearance` | `filled`, `outline` |

## Variant catalog by component type

Common starting variant sets — propose these in Step 3 and iterate
with the user:

### Button (atom)

```
variant: primary | secondary | tertiary | destructive
size:    sm | md | lg
disabled: boolean
loading:  boolean
```

### Chip (molecule)

```
variant:  filled | outline
selected: boolean
disabled: boolean
```

### Card (organism)

Cards usually have no variants — they're layout containers. If
variants emerge, they're typically:

```
emphasis: default | elevated | flat
```

### Input (atom)

```
size:     sm | md | lg
disabled: boolean
error:    boolean
```

### Toast / Alert (organism)

```
severity: info | success | warning | error
```

### Avatar (atom)

```
size:     xs | sm | md | lg | xl
shape:    circle | square    (rare; default circle)
```

## What NOT to make variants

Common mistakes:

- `darkMode: boolean` — handled by theme switching, not variants
- `withIcon: boolean` — use a slot instead (the consumer either
  passes an icon or doesn't)
- `text: string` — content, use the children/label prop
- `color: string` — should be a token; if the consumer picks from
  semantic colors, use a `variant` enum instead

## Working with the user

When proposing variants in Step 3, walk through the matrix and
ask:

> Proposed variants for Button:
>   - variant: primary | secondary | destructive (3 values)
>   - size: sm | md | lg (3 values)
>   - disabled: boolean (2 values)
>   - loading: boolean (2 values)
>
> That's 3×3×2×2 = 36 Figma variant frames. Is that the matrix
> you want, or should I scale back?

If 36 is too many, propose collapsing:

> Could trim to:
>   - variant: primary | secondary | destructive (keep)
>   - size: md only (defer sm/lg to v2)
>   - disabled, loading: keep
>
> That's 3×2×2 = 12 frames. Good for v1?

Always let the user decide. Start minimal, expand under demand.
