# Token Migration Reference

Detailed procedures for migrating non-DTCG token sources into a
`tokens.json` file conforming to W3C DTCG format. Loaded by
`setup/workflow.md` Step 4.

**Default behavior: PRESERVE existing token names.** Semantic
"uplift" (e.g., `primary → action.primary`) is a separate optional
workflow (`expo-figma:semantic-uplift`).

## Source shapes this skill recognizes

### 1. Split-file TypeScript (e.g. the consuming repo's current shape)

```
design-system/
  tokens/
    primitives.ts   ← exports `Palette` constant
    spacing.ts      ← exports `Spacing` constant
    radius.ts       ← exports `BorderRadius` constant
    typography.ts   ← exports `Typography` + `TextStyles`
    shadows.ts      ← exports `Shadows`
    motion.ts       ← exports `Animation`, `Springs`, `PressedScale`
  theme/
    light.ts        ← exports `LightTheme` (semantic mapping)
    dark.ts         ← exports `DarkTheme` (semantic mapping)
```

Migration mapping:

- `tokens/primitives.ts` → `primitive.*` tier
- `tokens/spacing.ts` → `primitive.spacing.*`
- `tokens/radius.ts` → `primitive.radius.*`
- `tokens/typography.ts`:
  - `Typography.size.*` → `primitive.font.size.*`
  - `Typography.weight.*` → `primitive.font.weight.*`
  - `Typography.lineHeight.*` → `primitive.font.lineHeight.*`
  - `Typography.fontFamily` → `primitive.font.family` (single token,
    use object value for platform-keyed families)
  - `TextStyles.*` → `semantic.text.*` (compound text styles)
- `tokens/shadows.ts` → `primitive.shadow.*` with `$type: shadow`
- `tokens/motion.ts`:
  - `Animation.*` → `primitive.duration.*` (emit `"<n>ms"` strings)
  - `Springs.*` → see "Motion springs in DTCG" below
  - `PressedScale` → `primitive.motion.pressedScale`
- `theme/light.ts` (semantic) → `semantic.*` tier with names
  preserved 1:1. `LightTheme.primary` → `semantic.color.primary`,
  NOT `action.primary`. Use the user's existing keys.
- `theme/dark.ts` → ignored on initial migration (dark mode is
  deferred per planning doc); preserve the file for future
  Phase 7 work. The migration records the existence under
  `tokens.migration.dark_mode_pending: true`.

### 2. Single monolithic Theme.ts (e.g., the consuming repo's `constants/Theme.ts`)

A single file with most values as flat objects (`LightModeColors`,
etc.). Same migration logic, walking one tree. Use folder + variable
name (e.g. `LightModeColors` → semantic, since "Light" implies a
themed shape) to classify tier.

### 3. Tailwind config theme section

```js
module.exports = { theme: { colors: { coral: { 500: '#F45925' } } } }
```

Direct mapping. Tailwind theme keys become DTCG paths. All entries
default to primitives unless the user has a separate semantic layer.

### 4. JSON tokens (non-DTCG)

Parse the JSON, infer `$type` from value shape, write DTCG.

## DTCG `$type` inference

| Value shape | `$type` |
|---|---|
| `"#RRGGBB"`, `"#RRGGBBAA"`, `"rgba(...)"`, `"hsl(...)"` | `color` |
| Number that looks like spacing/size | `dimension` (emit `"<n>px"`) |
| String ending in `"px"`, `"rem"`, `"em"` | `dimension` |
| Number 100–900 in a "weight"/"fontWeight" context | `fontWeight` (emit as `"<n>"`) |
| String ending in `"ms"` or `"s"` (duration context) | `duration` |
| Object with `offsetX`/`offsetY`/`blur`/`spread`/`color` OR matching RN `shadow*` shape | `shadow` |
| String (font name) or object `{ ios, android }` | `fontFamily` |
| Number in font-size context | `fontSize` (emit `"<n>px"`) |
| Array of 4 numbers `[a, b, c, d]` in easing context | `cubicBezier` |
| Otherwise | omit `$type`; flag for user review |

## Motion springs in DTCG

DTCG does not have a native `spring` type. To encode a Reanimated
spring (e.g., `{ damping: 18, stiffness: 220, mass: 1 }`):

**Option A (recommended): use `$extensions` vendor key.**

```json
{
  "primitive": {
    "motion": {
      "spring": {
        "pressScale": {
          "$type": "object",
          "$value": { "damping": 18, "stiffness": 220, "mass": 1 },
          "$extensions": {
            "expo-figma.kind": "reanimated.spring"
          }
        }
      }
    }
  }
}
```

This is DTCG-conformant — `$extensions` is the standard escape hatch
for vendor-specific types. The `tokens.ts` generator reads
`$extensions["expo-figma.kind"]` and emits the right shape.

**Do not** invent a `$type: "spring"` — it isn't in the DTCG spec
and Tokens Studio / Style Dictionary will reject it.

If neither $extensions nor a decomposition works for a particular
value, surface to the user.

## Naming rules during migration

Per `shared/naming-conventions.md`, token paths are
lowercase-dotted ASCII with primitive weights numeric where natural.

### Mapping nested non-numeric keys

The source may have nested keys that aren't valid weight tokens:

- `Palette.blue.iosLight` — `iosLight` is a string identifier,
  not a weight
- `Palette.note.bgLight` — `bgLight` is a compound name
- `Palette.green.darkAccent` — `darkAccent` is a role within green

Rule: **never emit a non-numeric value as the weight position**.
Instead, restructure:

| Source | Target |
|---|---|
| `Palette.blue.iosLight` | `primitive.color.blue.ios.light` (nest the platform/variant down) |
| `Palette.blue.iosDark`  | `primitive.color.blue.ios.dark` |
| `Palette.green.darkAccent` | `primitive.color.green.darkAccent` (kebab-style; the leaf node IS allowed to be a multi-word role for primitives) |
| `Palette.note.bgLight`  | `primitive.color.note.bg.light` (decompose; nest by role then mode) |
| `Palette.note.textDark` | `primitive.color.note.text.dark` |

Show the user the renames before writing. They can override.

### Numeric-leading segments

DTCG and JSON both allow numeric keys as object properties. The
skill emits them as strings in JSON:

```json
"primitive": {
  "color": {
    "coral": {
      "500": { "$value": "#F45925", "$type": "color" }
    }
  }
}
```

The `tokens.ts` generator handles them via bracket access.

For consumers like CSS variables that disallow numeric-leading
identifiers, the Style Dictionary transform layer prefixes (`--color-coral-500` is fine; the bare `500` would not be).

## Lifting primitives from a flat source

When the source has only semantic-tier entries (typical of a
monolithic `Theme.ts`), the migration creates a `primitive` tier
by detecting duplicate raw values and lifting them.

Procedure:

1. Walk every leaf value. Build a frequency map:
   `value → list of paths where it appears`.
2. Values appearing ≥2 times become primitive candidates.
3. Single-use values (orphans): suggest promotion to primitive under
   a vendor namespace `primitive.color.misc.<n>` to keep semantic
   tier clean. User can rename.
4. Propose primitive names from value shape (e.g., `#F45925` → ask
   user to name; suggest `coral` or `brand` if it appears in many
   "primary" contexts).
5. Replace inline values with `{primitive.color.<name>}` references.

**Persist the lifted-primitive map** in `figma.config.yaml`:

```yaml
tokens:
  migration:
    primitives_lifted:
      - hex: '#F45925'
        name: primitive.color.coral.500
        promoted_from:
          - LightTheme.primary
          - LightTheme.primaryAccent
          - LightTheme.featureSecondary
      - hex: '#39E079'
        name: primitive.color.green.500
        promoted_from:
          - LightTheme.featureProgressActive
```

Re-runs read this to avoid re-asking. If the user manually changes
a primitive name later, they update the map.

## Three-tier output shape

`tokens.json` always has at least two tiers (component tier is
optional, sparingly used):

```json
{
  "primitive": {
    "color":   { ... },
    "spacing": { ... },
    "radius":  { ... },
    "font":    { "size": {...}, "weight": {...}, "lineHeight": {...}, "family": {...} },
    "shadow":  { ... },
    "duration":{ ... },
    "motion":  { "spring": {...}, "pressedScale": {...} }
  },
  "semantic": {
    "color":   { ... },  // references primitives, preserves existing names
    "spacing": { ... },  // semantic aliases added by setup Step 6
    "radius":  { ... },
    "text":    { ... }   // compound text styles
  }
}
```

Empty domains can be omitted but the tier scaffolding stays.

## React Native specifics

- `dimension` values: store as `"<n>px"` (DTCG-compliant). The
  `tokens.ts` generator emits numeric `<n>` for RN `StyleSheet.create`.
- `fontFamily`: store as object `{ ios: 'SplineSans-Bold', android:
  'SplineSans_700Bold' }`. `tokens.ts` emits via `Platform.select`.
- `shadow`: store the iOS-shape object. `tokens.ts` splits into
  RN's `shadowColor`/`shadowOffset`/`shadowOpacity`/`shadowRadius`
  + `elevation`.

## Worked example: the example migration

**Input** (`design-system/tokens/primitives.ts` excerpt):

```ts
export const Palette: PaletteShape = {
  coral: { 500: '#F45925' },
  blue: {
    iosLight: '#007AFF',
    iosDark: '#0A84FF',
    500: '#248DFF',
  },
  green: {
    100: '#39E0791A',
    500: '#39E079',
    darkAccent: '#7CFFB8',
  },
};
```

**Output** (`design-system/tokens.json` excerpt):

```json
{
  "primitive": {
    "color": {
      "coral": {
        "500": { "$value": "#F45925", "$type": "color" }
      },
      "blue": {
        "500": { "$value": "#248DFF", "$type": "color" },
        "ios": {
          "light": { "$value": "#007AFF", "$type": "color" },
          "dark":  { "$value": "#0A84FF", "$type": "color" }
        }
      },
      "green": {
        "100":        { "$value": "#39E0791A", "$type": "color" },
        "500":        { "$value": "#39E079",   "$type": "color" },
        "darkAccent": { "$value": "#7CFFB8",   "$type": "color" }
      }
    }
  }
}
```

Note: `blue.iosLight` was restructured to `blue.ios.light` to
satisfy the naming rule. `green.darkAccent` was kept as-is (a
multi-word leaf is acceptable for primitives).

**Input** (`design-system/theme/light.ts` excerpt):

```ts
export const LightTheme = {
  primary: Palette.coral[500],
  text: Palette.neutral[1000],
  background: Palette.neutral[50],
  featureSecondary: Palette.coral[500],
  featureProgressActive: Palette.green[500],
  buttonSelected: Palette.blue.iosLight,
};
```

**Output** (`tokens.json` excerpt; **names preserved**):

```json
{
  "semantic": {
    "color": {
      "primary":                { "$value": "{primitive.color.coral.500}",   "$type": "color" },
      "text":                   { "$value": "{primitive.color.neutral.1000}","$type": "color" },
      "background":             { "$value": "{primitive.color.neutral.50}",  "$type": "color" },
      "featureSecondary":           { "$value": "{primitive.color.coral.500}",   "$type": "color" },
      "featureProgressActive": { "$value": "{primitive.color.green.500}",   "$type": "color" },
      "buttonSelected":         { "$value": "{primitive.color.blue.ios.light}", "$type": "color" }
    }
  }
}
```

Existing call sites (`Colors.primary`, `Colors.featureSecondary`, etc.)
work unchanged — their underlying values resolve through the same
chain.

## `tokens.ts` typed re-export (complete template)

After writing `tokens.json`, generate `tokens.ts` with:

- Resolves DTCG `{ref}` aliases at module load
- Emits the same shape AS BEFORE so existing code keeps working
- Preserves all the historical export names: `LightTheme`,
  `DarkTheme`, `Spacing`, `BorderRadius`, `Typography`, `TextStyles`,
  `Shadows`, `Animation`, `Springs`, `PressedScale`, `Palette`,
  `Theme` (the type)
- Handles RN dimension stripping and shadow splitting

```ts
// design-system/tokens.ts — GENERATED by expo-figma:setup.
// Do not edit by hand. Re-run setup or sync to regenerate.

import { Platform } from 'react-native';
import tokensJson from './tokens.json';

// ─── Resolver ───────────────────────────────────────────────────────

const REF_RE = /^\{([^}]+)\}$/;

function resolveRef(value: any, root: any): any {
  if (typeof value !== 'string') return value;
  const m = value.match(REF_RE);
  if (!m) return value;
  const path = m[1].split('.');
  let node: any = root;
  for (const seg of path) node = node?.[seg];
  if (node == null) throw new Error(`Unresolved token ref: ${value}`);
  return resolveRef(node.$value ?? node, root);
}

// Walk the tree, resolving every $value and stripping DTCG wrappers
function buildTree(node: any, root: any): any {
  if (node == null || typeof node !== 'object') return node;
  if ('$value' in node) return transformLeaf(node, root);
  const out: any = {};
  for (const [k, v] of Object.entries(node)) out[k] = buildTree(v, root);
  return out;
}

// Per-$type transforms for RN
function transformLeaf(leaf: any, root: any): any {
  const v = resolveRef(leaf.$value, root);
  switch (leaf.$type) {
    case 'dimension':
      // "16px" → 16
      return typeof v === 'string' ? parseFloat(v) : v;
    case 'duration':
      // "150ms" → 150
      return typeof v === 'string' ? parseFloat(v) : v;
    case 'fontFamily':
      // object → Platform.select; string → as is
      return typeof v === 'object' && v !== null ? Platform.select(v) : v;
    case 'shadow':
      // Split into RN shadow fields
      return rnShadow(v);
    case 'typography':
      // DTCG typography composite: { fontFamily, fontSize, fontWeight,
      // lineHeight, letterSpacing }. Each subfield may itself be a ref
      // that needs resolving. Emit as an RN-friendly TextStyle.
      return rnTypography(v, root);
    default:
      return v;
  }
}

function rnTypography(v: any, root: any) {
  const resolved: any = {};
  if (v.fontFamily != null) {
    const f = resolveRef(v.fontFamily, root);
    resolved.fontFamily = typeof f === 'object' && f !== null ? Platform.select(f) : f;
  }
  if (v.fontSize != null) {
    const s = resolveRef(v.fontSize, root);
    resolved.fontSize = typeof s === 'string' ? parseFloat(s) : s;
  }
  if (v.fontWeight != null) {
    resolved.fontWeight = String(resolveRef(v.fontWeight, root));
  }
  if (v.lineHeight != null) {
    const lh = resolveRef(v.lineHeight, root);
    resolved.lineHeight = typeof lh === 'string' ? parseFloat(lh) : lh;
  }
  if (v.letterSpacing != null) {
    const ls = resolveRef(v.letterSpacing, root);
    resolved.letterSpacing = typeof ls === 'string' ? parseFloat(ls) : ls;
  }
  return resolved;
}

function rnShadow(s: any) {
  return {
    shadowColor: s.color,
    shadowOffset: { width: s.offsetX ?? 0, height: s.offsetY ?? 0 },
    shadowOpacity: s.opacity ?? 1,
    shadowRadius: s.blur ?? 0,
    elevation: s.elevation ?? Math.round((s.blur ?? 0) / 2),
  };
}

// ─── Public exports ─────────────────────────────────────────────────

const resolved = buildTree(tokensJson, tokensJson);

export const Palette = resolved.primitive?.color ?? {};

export const Spacing = resolved.semantic?.spacing ?? resolved.primitive?.spacing ?? {};
export const BorderRadius = resolved.semantic?.radius ?? resolved.primitive?.radius ?? {};

export const Typography = {
  fontFamily: resolved.primitive?.font?.family,
  size: resolved.primitive?.font?.size ?? {},
  weight: resolved.primitive?.font?.weight ?? {},
  lineHeight: resolved.primitive?.font?.lineHeight ?? {},
};

export const TextStyles = resolved.semantic?.text ?? {};

export const Shadows = resolved.primitive?.shadow ?? {};

export const Animation = resolved.primitive?.duration ?? {};
export const Springs = resolved.primitive?.motion?.spring ?? {};
export const PressedScale = resolved.primitive?.motion?.pressedScale ?? 0.95;

// LightTheme: merge semantic.color with component.* overrides so the
// historical exported shape (nested objects like categoryColors,
// activeSessionCard, shinyRectangle) is preserved at the call sites.
// See "Component-tier merge into LightTheme" below for the rationale.
export const LightTheme = {
  ...(resolved.semantic?.color ?? {}),
  ...(resolved.component ?? {}),
};

// DarkTheme is generated only when dark mode is wired (Phase 7).
// Until then, fall back to LightTheme so the type stays satisfied.
export const DarkTheme = LightTheme;

export type Theme = typeof LightTheme;
```

This is the **complete** template. If the consuming repo has Style
Dictionary installed (detect: `node_modules/style-dictionary`), use
its build instead — it produces better-typed output. The setup
workflow writes a `design-system/style-dictionary.config.cjs` and
runs `style-dictionary build`.

## Component-tier merge into LightTheme

When the consuming repo's historical theme object included nested
sub-objects (`categoryColors`, `activeSessionCard`,
`shinyRectangle`, `poseOverlay`, etc.), the migration places those
under the `component.*` tier in `tokens.json`. But existing call
sites expect them inside `LightTheme` directly:

```ts
// existing call site
Colors.categoryColors.categoryA        // expects nested object
Colors.activeSessionCard.shadow        // expects nested object
```

To preserve these call sites without a bulk rename, `tokens.ts`
spreads `component.*` INTO the `LightTheme` export:

```ts
export const LightTheme = {
  ...(resolved.semantic?.color ?? {}),
  ...(resolved.component ?? {}),
};
```

This means a `component.categoryColors.categoryA` token appears at
both `Colors.categoryColors.categoryA` (the historical name) AND
the canonical `component.categoryColors.categoryA` path in
manifests. Both work; both stay in sync because they resolve from
the same `tokens.json` source.

When to use this merge:
- The historical theme had nested object entries that consumers
  destructure or property-access (>2 use sites)
- A bulk rename to `Colors.component.X` would touch many files

When to skip the merge:
- The repo never had nested theme objects (clean migration from
  flat tokens)
- The user explicitly opts for "no backward-compat" (uncommon)

## Backward-compat aliases for historical export names

Real consuming repos often have many imports of historical names
(e.g., `LightModeColors`, `DarkModeColors`, `ThemeColors`) from
the legacy theme file. Cut-clean of `constants/Theme.ts` would
break those imports across dozens of files.

**Default behavior**: if Step 1 found ≥3 imports of a historical
name across the consuming repo, `tokens.ts` exports an alias:

```ts
// tokens.ts additions when ≥3 historical imports detected:
export const LightModeColors = LightTheme;
export const DarkModeColors = DarkTheme;
export type ThemeColors = Theme;
```

This costs nothing (zero runtime overhead — they're just
re-exports) and avoids a 50-file rename. Document the aliases in
`figma.config.yaml.tokens.migration.backward_compat_aliases`:

```yaml
tokens:
  migration:
    backward_compat_aliases:
      - export: LightModeColors
        canonical: LightTheme
        historical_use_sites: 47
      - export: DarkModeColors
        canonical: DarkTheme
        historical_use_sites: 22
      - export: ThemeColors
        canonical: Theme
        historical_use_sites: 38
```

In a future cleanup pass (separate workflow), these can be
migrated to canonical names via a project-wide rename and the
aliases removed.

If <3 use sites: just rewrite the imports inline. No alias.

## Dead-factory detection

When relocating `create*Styles` factories from `constants/Theme.ts`
to `/design-system/styles/`, check each factory's call sites first:

```ts
// Pseudo-procedure
for (const factory of factoriesIn('constants/Theme.ts')) {
  const callSites = grepRepo(`${factory.name}\\(`);
  if (callSites.length === 0) {
    // Dead factory — skip relocation, let it fall out in cut-clean
    record('dead_factories', factory.name);
    continue;
  }
  relocateTo(`design-system/styles/${factory.shortName}.ts`);
  rewriteImports(callSites);
}
```

Dead factories accumulate over time (created for a screen that
was later removed; refactored out but never deleted). Skip them
without ceremony. Record in
`figma.config.yaml.tokens.migration.dead_factories`:

```yaml
tokens:
  migration:
    dead_factories:
      - createSheetStyles    # 0 call sites at migration time
```

Surface in the final report so the user knows they got deleted.

## User approval checkpoints during migration

Migration stops and asks at these points:

1. **Source identified** — confirm "I see X token files. Migrate?"
2. **Type inference review** — show any `$type` decisions the
   inferrer was uncertain about; user approves or corrects.
3. **Primitive lifting** — show the list of values that would
   become primitives; user names them.
4. **Restructure renames** — show the list of `iosLight → ios.light`
   style renames; user approves or edits.
5. **Final `tokens.json` preview** — show the full output; user
   approves writing.
6. **Backward-compat decision is moot in cut-clean mode**: the
   legacy files will be deleted in Step 7. No shim retention to
   ask about.

Never skip checkpoints. Persist user decisions in
`figma.config.yaml.tokens.migration` so re-runs are idempotent.

## Idempotent re-runs

On re-run:

1. Read `figma.config.yaml.tokens.migration`. If present:
   - Skip primitive lifting (already done)
   - Apply the recorded type inferences without asking
   - Reuse the rename map
2. Hash each source file. If unchanged since last run, skip parsing.
3. If sources changed: diff against existing `tokens.json` and
   surface as a delta for user review.
4. If the user changes any decision (e.g., a primitive name) during
   the re-run, update `tokens.migration` accordingly.
