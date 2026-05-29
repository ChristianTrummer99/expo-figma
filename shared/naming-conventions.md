# Naming Conventions

Names are the bridge between Figma and code. Every name in this skill
follows these rules. Names are not negotiable per project — they're
part of the contract.

## Tokens (DTCG keys)

Format: `<tier>.<domain>.<role>.<weight?>`

- **Tier:** `primitive` | `semantic` | `component`
- **Domain:** `color` | `spacing` | `radius` | `font` | `shadow` |
  `motion` | `breakpoint`
- **Role:** what it's for. Use semantic words at the `semantic` and
  `component` tiers (`text.primary`, `surface.elevated`,
  `action.primary`). Use value-descriptive words at the `primitive`
  tier (`coral`, `neutral`, `1`, `8`).
- **Weight:** optional numeric for primitives (`500`, `100`, `16`).

Examples:

```
primitive.color.coral.500
primitive.color.neutral.0
primitive.spacing.16
primitive.radius.12

semantic.color.text.primary
semantic.color.surface.elevated
semantic.color.action.primary
semantic.spacing.m
semantic.spacing.inset.cozy
semantic.radius.large

component.button.background.primary
component.featureCard.shadow
```

Rules:

- All lowercase, dot-separated
- ASCII only — no emoji, no symbols
- No abbreviations except established ones (`xs`/`s`/`m`/`l`/`xl`)
- Plural domains stay singular (`color`, not `colors`)
- Components never consume primitives directly in code — only via
  semantic or component tokens through the theme

## Figma components

PascalCase, matches code component name **1:1, character-exact**.

- Code: `Button.tsx` → Figma: `Button`
- Code: `FormField.tsx` → Figma: `FormField`
- Code: `OrganismA.tsx` → Figma: `OrganismA`
- Code: `OrganismC.tsx` → Figma: `OrganismC`

No suffixes like `v2`, `new`, `(Copy)`, `Updated`. Variants live as
Figma variant properties on a single component-set, never as
duplicate components.

## Figma variant properties

Figma variant property names are Title Case (Figma convention). They
map directly to React props. The manifest records the mapping.

```
React prop                Figma variant property
─────────────────────     ──────────────────────
variant                    Variant
appearance                 Appearance
size                       Size
disabled (boolean)         Disabled (Boolean)
selected (boolean)         Selected (Boolean)
loading  (boolean)         Loading  (Boolean)
```

Variant string values are lowercase in code, lowercase in Figma:

- React: `variant="primary"` → Figma `Variant=primary`
- React: `variant="submit"` → Figma `Variant=submit`

Don't title-case Figma variant values. Lowercase only. That way the
manifest mapping is trivial.

## Code components

Located in `/components/<atomic-level>/<Component>.tsx`:

- `/components/atoms/Button.tsx`
- `/components/atoms/Avatar.tsx`
- `/components/molecules/FormField.tsx`
- `/components/molecules/Chip.tsx`
- `/components/organisms/OrganismA.tsx`
- `/components/templates/SettingsScreen.tsx`

Component name = file name = Figma name. Exported name matches.

## Manifests

`<Component>.component.yaml`, co-located with the `.tsx`:

- `/components/atoms/Button.component.yaml`
- `/components/organisms/OrganismA.component.yaml`

One manifest per shared component. Don't combine manifests.

## Auxiliary files

- Stories (when added): `<Component>.stories.tsx`
- Tests: `<Component>.test.tsx`
- Code Connect (if/when added): `<Component>.figma.tsx`

All co-located with the `.tsx`.

## Figma pages

Numbered, with the exact format `<number>. <Tier>`:

```
0. Foundations
1. Atoms
2. Molecules
3. Organisms
4. Templates
5. Pages
```

Numbering enforces sort order and prevents arbitrary renaming.
Adding sub-pages: keep within the tier number (`1.1 Atoms — Icons`).

## Figma file slug

Used in manifests as `figma.file`. Lowercase, kebab-case, descriptive:

- `example-ds` (the consuming repo's design system file)
- `example-marketing` (if a second file exists for marketing, etc.)

One slug per Figma file. Tracked in the consuming repo's
`/design-system/figma.config.yaml` (created by `setup`).
