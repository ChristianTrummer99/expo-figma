# Token Format (DTCG)

The skill uses the **W3C Design Tokens Community Group** format
(`tokens.json`) as the single source of truth for all token values.
DTCG reached its first stable version in October 2025.

## File location

In the consuming repo:

- **Source of truth:** `/design-system/tokens.json` (hand-edited or
  AI-edited, version-controlled)
- **Typed code re-export:** `/design-system/tokens.ts` (generated,
  do not hand-edit)
- **Other generated artifacts:** Style Dictionary outputs (NativeWind
  config, Tailwind config, iOS / Android emit, etc.) — added later
  if the consuming repo needs them

## Three-tier rule

Tokens MUST be organized into three tiers:

1. **`primitive`** — raw values (hex, px). Named by what they ARE.
   Example: `primitive.color.coral.500 = #F45925`.
2. **`semantic`** — intent-named. Reference primitives. Example:
   `semantic.color.text.primary = {primitive.color.neutral.1000}`.
3. **`component`** (optional, sparse) — per-component overrides.
   Reference semantics. Example:
   `component.button.background.primary = {semantic.color.action.primary}`.

Code components consume semantic tokens via the theme. They never
reach into primitives directly. Component-tier tokens are for one-off
needs that don't generalize.

## Structure

DTCG uses nested JSON with `$value` and `$type` markers, plus
reference syntax `{path.to.token}`:

```json
{
  "primitive": {
    "color": {
      "coral": {
        "500": { "$value": "#F45925", "$type": "color" }
      },
      "neutral": {
        "0":    { "$value": "#FFFFFF", "$type": "color" },
        "1000": { "$value": "#000000", "$type": "color" }
      }
    },
    "spacing": {
      "4":  { "$value": "4px",  "$type": "dimension" },
      "8":  { "$value": "8px",  "$type": "dimension" },
      "16": { "$value": "16px", "$type": "dimension" }
    }
  },
  "semantic": {
    "color": {
      "text": {
        "primary": {
          "$value": "{primitive.color.neutral.1000}",
          "$type": "color"
        }
      },
      "action": {
        "primary": {
          "$value": "{primitive.color.coral.500}",
          "$type": "color"
        }
      }
    },
    "spacing": {
      "m":  { "$value": "{primitive.spacing.16}", "$type": "dimension" },
      "s":  { "$value": "{primitive.spacing.8}",  "$type": "dimension" },
      "xs": { "$value": "{primitive.spacing.4}",  "$type": "dimension" }
    }
  }
}
```

## Supported `$type` values

- `color` — hex string or `rgba()`
- `dimension` — `"4px"`, `"24px"` (skill strips `px` when emitting RN
  numeric values)
- `fontFamily` — string or platform-keyed object (see RN multi-platform
  notes below)
- `fontWeight` — `"400"` | `"500"` | `"600"` | `"700"`
- `fontSize` — `"16px"`
- `lineHeight` — number or `"24px"`
- `letterSpacing` — number or string with px/em unit
- `typography` — composite: `{ fontFamily, fontSize, fontWeight, lineHeight, letterSpacing }`. Each subfield may itself be a `{ref}` to a primitive.
- `shadow` — object: `{ offsetX, offsetY, blur, spread, color }`
- `cubicBezier` — `[0.4, 0.0, 0.2, 1]`
- `duration` — `"150ms"`

## Vendor extensions via `$extensions["expo-figma.kind"]`

DTCG's built-in `$type` values don't cover everything real
consuming repos accumulate: motion springs, mixed-type component
overrides, color arrays for gradient stops, scalar config values.
For these, use `$extensions` (the DTCG-standard escape hatch) with
a vendor key:

```json
{
  "$type": "object",
  "$value": <the raw value>,
  "$extensions": {
    "expo-figma.kind": "<kind-marker>"
  }
}
```

Supported `kind` markers and what they tell `tokens.ts` to do:

| Kind | Used for | Resolver behavior |
|---|---|---|
| `reanimated.spring` | `{ damping, stiffness, mass }` | Emit as-is (the consuming code passes the object straight to `withSpring`) |
| `gradient-stops` | Color arrays for gradients | Resolve each element if it's a ref; emit as array |
| `scalar` | Numeric config values (e.g., `PressedScale = 0.95`) | Emit the number as-is |
| `mixed-object` | Component-tier overrides mixing dimensions / colors / scalars | Recurse: dimensions → numbers, colors → hex strings, scalars → as-is |
| `pose-overlay` | Color maps for visualization overlays | Resolve each value; emit as map |

The resolver reads `$extensions["expo-figma.kind"]` and applies
the right transform per kind. For unknown kinds, emit `$value`
unchanged with a console warning.

This is DTCG-conformant — `$extensions` is the standard escape
hatch for vendor-specific types. Tokens Studio, Style Dictionary,
and Figma variables import/export all preserve `$extensions`
verbatim.

**Do not** invent custom top-level `$type` values (e.g.,
`$type: "spring"`). They aren't in the DTCG spec and downstream
tooling will reject them. Use `$type: "object"` (or the closest
matching type) + `$extensions["expo-figma.kind"]` instead.

## React Native specifics

DTCG is web-leaning by default. For RN consumption:

- `dimension` values: skill emits numeric (`16`) for RN
  `StyleSheet.create`, not `"16px"`. Style Dictionary handles the
  conversion via a custom transform.
- `fontFamily`: in code, resolved via `getFontFamily(weight)` since
  RN uses platform-specific family names. In `tokens.json` store as
  `{ ios: 'SplineSans-Bold', android: 'SplineSans_700Bold' }` under
  `$value` (DTCG allows object values for complex types).
- `shadow`: RN maps to `shadowColor`, `shadowOffset`, `shadowOpacity`,
  `shadowRadius` (iOS) + `elevation` (Android). Skill handles the
  split.

## How the skill reads tokens

- **`push-system`** reads `tokens.json` → creates matching Figma
  variables (one mode = light to start, dark added in Phase 7).
- **`sync`** reads `tokens.json` + Figma variables → diffs.
- **Validators** read `tokens.json` to enforce "no hex outside
  design-system" rules.
- **`implement-screen`** reads `tokens.json` to know what tokens exist
  before generating code.

## How the skill writes tokens

When a sub-workflow (typically `atomize-component`) needs a new token:

1. **Propose.** AI proposes name, value, tier, type, with reasoning.
   - "I need a `semantic.color.surface.frosted` for the new modal
     overlay. Suggesting `rgba(255, 255, 255, 0.7)`. It would
     reference `primitive.color.neutral.0` at 70% opacity, but DTCG
     doesn't compose opacity directly so I'd encode the rgba
     directly under semantic. OK?"
2. **Ask.** Wait for user approval. Never auto-create.
3. **Write to `tokens.json`.** Add the new token under the right tier.
4. **Regenerate `tokens.ts`.** Run Style Dictionary (or equivalent)
   to refresh the typed re-export.
5. **Push to Figma.** Create the matching Figma variable in the
   correct collection (handled by the active sub-workflow if Figma
   write is required).
6. **Update validators if needed.** If the new token is a structural
   addition (new domain), ensure validators handle it.

Never write tokens silently. Never skip the approval gate.

## Why DTCG (not a custom format)

- Stable W3C standard (Oct 2025)
- Native support across Style Dictionary v4, Tokens Studio, Figma
  variables import/export, NativeWind config generators
- Portable: drop the same `tokens.json` into a different project,
  different platform, different tooling — it just works
- Future-proof: when Code Connect, MCP servers, and other tools
  improve, they target DTCG

## Migrating an existing token file to DTCG

If the consuming repo already has tokens in a non-DTCG format (a
TypeScript object, a Sass map, a custom JSON), the `setup` workflow
converts it. The converter:

- Walks the existing structure
- Infers `$type` from the value shape (hex → color, number/px →
  dimension, etc.)
- Lifts duplicate raw values into a `primitive` tier
- Promotes intent-named entries to `semantic`
- Asks for confirmation before writing
