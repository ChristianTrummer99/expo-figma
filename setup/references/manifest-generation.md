# Manifest Generation Reference

How to generate a `<Component>.component.yaml` manifest from an
existing `.tsx` file. Loaded by `setup/workflow.md` Step 5.

## What we're producing

The full schema lives in `shared/design-system-contract.md`. Here's
the target shape for a generated manifest:

```yaml
name: Button                # required
atomic: atom                # required: atom | molecule | organism | template
figma:
  node_id: ''               # empty after setup; filled by push-system
  file: <slug from figma.config.yaml>
code:
  path: components/atoms/Button.tsx
  exports: [Button]
variants:                   # discovered from props
  - prop: variant
    figma_property: Variant
    values: [primary, option, back, submit, secondary]
  - prop: appearance
    figma_property: Appearance
    values: [filled, outline]
  - prop: disabled
    figma_property: Disabled
    values: [true, false]
slots:                      # discovered from children / render props
  - prop: children
    figma_layer: Label
tokens_used:                # discovered by scanning style usage
  - semantic.color.action.primary
  - semantic.spacing.m
last_synced: '2026-05-26'   # ISO date, today
state_hash:                 # empty after setup; filled by first sync
  figma: ''
  code: ''
```

## Per-file procedure

For each candidate `.tsx` file:

### 1. Filter

Skip files that are not React components:
- File name starts with `_`
- File path contains `__tests__/` or ends in `.test.tsx`, `.stories.tsx`
- No default export
- Default export isn't a function or class with a capitalized name

Skip files that aren't intended to be shared components:
- Anything in `/app/` (those are Expo router screens — not shared)
- Files inside a `screens/` directory if the repo uses that convention

### 2. Extract the component name

Read the default export. If it's `export default function Foo()`,
the name is `Foo`. If it's `const Foo = ...; export default Foo`,
the name is `Foo`. If named export only with a single capitalized
component, use that name.

Verify the name matches the file name (PascalCase). If they
differ, flag for user review.

### 3. Extract props

Find the props interface or type:
- `interface FooProps { ... }`
- `type FooProps = { ... }`
- Inline destructured signature `({ foo, bar }: { foo: ... })`

For each prop:

| Prop shape | Manifest entry |
|---|---|
| `variant?: 'primary' \| 'submit' \| 'back'` | variant — values: [primary, submit, back] |
| `disabled?: boolean` | boolean variant — values: [true, false] |
| `selected?: boolean` | boolean variant |
| `appearance?: 'filled' \| 'outline'` | enum variant |
| `label: string` | NOT a variant — it's content. Skip. |
| `onPress: () => void` | NOT a variant — it's a callback. Skip. |
| `children: ReactNode` | slot, figma_layer: 'Label' or 'Content' |
| `icon?: ReactNode` | slot, figma_layer: 'Icon' |
| `style?: ViewStyle` | NOT a variant — escape hatch. Skip but note. |

Variants are props that change the component's *appearance* or
*structural shape*. Callbacks, free-form content, and escape hatches
are not variants.

### 4. Classify atomic tier

If the file lives in `/components/atoms/`, `/molecules/`, `/organisms/`,
or `/templates/`: use that folder.

If the file lives in flat `/components/` or some other location,
classify by composition + naming + data shape, applying these
heuristics in order. Multiple hits raise confidence; surface
ambiguous cases.

**RN primitives this skill considers "primitive renderable":**

`View`, `Text`, `Pressable`, `TouchableOpacity`,
`TouchableWithoutFeedback`, `TouchableHighlight`, `Image`,
`ImageBackground`, `ScrollView`, `FlatList`, `SectionList`,
`VirtualizedList`, `TextInput`, `Switch`, `Modal`, `RefreshControl`,
`SafeAreaView`, `KeyboardAvoidingView`, plus any `Animated.*`
variant (`Animated.View`, `Animated.Text`, `Animated.ScrollView`),
plus Reanimated equivalents (`Animated.View` from
`react-native-reanimated`).

External library "icon" components (e.g., `Ionicons`,
`MaterialIcons` from `@expo/vector-icons`, SF Symbols from
`expo-symbols`) count as primitive renderables for classification
purposes — they're indivisible.

**Composition rules** (apply in order):

1. **All rendered children are primitive renderables (above list).**
   → **atom**
2. **Composes 2+ named components from `/components/`, and those are
   atoms.** → **molecule**
3. **Composes molecules and/or has internal state (`useState`,
   `useReducer`, derived `useMemo` from props).** → **organism**
4. **Renders `children` as a layout slot, defines structure without
   data shape.** → **template**

**Naming heuristics** (additive — they raise confidence, don't
override composition):

- Name ends with `Card`, `Row`, `Tile`, `Banner`, `Section`,
  `Widget`, `Panel` → organism candidate
- Name ends with `Field`, `Picker`, `Chip`, `Badge`, `Item` →
  molecule candidate
- Name ends with `Icon`, `Avatar`, `Button`, `Label`, `Text` →
  atom candidate
- Name ends with `Screen`, `Template`, `Layout` → template candidate

**Data shape heuristics:**

- Prop typed with a domain object (e.g., `feature: OrganismAData`,
  `session: ExamplePlan`) → organism candidate (data-driven by a
  domain shape suggests the component is a self-contained unit)
- Prop is purely structural (`label: string`, `onPress: () => void`,
  `disabled: boolean`) → atom or molecule
- `children: ReactNode` is the primary prop → template candidate

**Sub-directory hints:**

- File lives under a feature sub-directory like `features/`,
  `session/`, `profile/`, `auth/` → likely organism (these are
  domain-coupled)
- File lives under `ui/`, `common/`, `forms/` → likely atom or
  molecule (general-purpose primitives)

**Resolution:**

- If composition + naming + data shape + sub-dir all agree: classify
  with high confidence, write the manifest.
- If they conflict: surface to the user as a multi-option choice
  ("composition says molecule, naming says organism — which?").
- If unable to determine: set `atomic: unknown` and block the
  manifest until the user picks.

### 5. Detect tokens used

Scan the file for token references. Patterns to find:

- `Spacing.<x>` → `semantic.spacing.<x>` (or `primitive.spacing.<x>`
  depending on which tier the source token was in)
- `BorderRadius.<x>` → `semantic.radius.<x>`
- `Typography.size.<x>` → `primitive.font.size.<x>`
- `Typography.weight.<x>` → `primitive.font.weight.<x>`
- `TextStyles.<x>` → `semantic.text.<x>`
- `Shadows.<x>` → `primitive.shadow.<x>`
- `colors.<x>` (from `useTheme()`) → `semantic.color.<x>`

Resolve each to the canonical DTCG path used in `tokens.json`. List
unique tokens only — don't duplicate.

If you can't resolve a token (e.g., hardcoded hex still in code),
flag it. The component is contract-violating and should be
migrated, but the manifest still gets written.

### 6. Detect slots

Slots are places where content can be injected:

- `children` prop rendered inside the component → slot
  `{ prop: children, figma_layer: 'Content' }`
- `icon` prop rendered conditionally → slot
  `{ prop: icon, figma_layer: 'Icon' }`
- `header` / `footer` / `leadingIcon` / `trailingIcon` etc. — slots
- A render-prop pattern `renderItem={...}` → slot

### 7. Generate the manifest

Build the YAML structure. Set:
- `figma.node_id`: empty string (push-system fills it)
- `figma.file`: slug from `figma.config.yaml` (or default to
  `<repo>-ds`)
- `last_synced`: today
- `state_hash`: empty `{ figma: '', code: '' }`

### 8. Show to user, get approval per file

Output format for the user:

```
[Generated manifest] components/atoms/Button.component.yaml

  name: Button
  atomic: atom
  variants:
    - variant: [primary, option, back, submit, secondary]
    - appearance: [filled, outline]
    - disabled: [true, false]
    - selected: [true, false]
  slots:
    - children → Label
  tokens_used:
    - semantic.color.action.primary
    - semantic.color.text.onAccent
    - semantic.spacing.m
    - semantic.radius.large

  Detected from: components/Button.tsx

[keep / edit / skip]
```

Wait for user response per file. Don't auto-write.

For repos with 50+ components, offer "approve all atoms" or
"approve all with atomic=<x>" shortcuts.

## Edge cases

### Component with no props

Rare but valid. Generate a manifest with:
- `variants: []`
- `slots: []`
- Atomic tier classified by composition only

### Class component

Same procedure, just parse the class instead of the function.
React.Component children get the props from the constructor / static.

### Forwarded refs

`forwardRef<RefType, Props>(...)` — extract from the second generic
parameter.

### Higher-order wrapper (memo, observer, etc.)

`memo(Foo)`, `observer(Foo)` — unwrap to find the actual component.
Don't generate a manifest for the wrapper export name; use the
wrapped name.

### Multiple components in one file

`export { Card, CardHeader, CardBody }` — generate one manifest per
exported component if they're independently usable. If they're a
compound component pattern, generate ONE manifest with `code.exports`
listing all of them.

### File doesn't match name conventions

Skip and flag. Example: `button.tsx` (lowercase), `MyButton.tsx`
(non-canonical name). Don't auto-rename — surface to user.

## Counter-procedure: what NOT to generate manifests for

- Hooks (`use*.ts`)
- Utility modules (`utils/*.ts`)
- Context providers (no visible rendering, just provider/consumer)
- Type-only files (`*.types.ts`)
- Component files marked with `@internal` JSDoc tag
- Anything in `/app/` (those are screens, not components)

When in doubt, ask the user. Better to ask than to over-generate.
