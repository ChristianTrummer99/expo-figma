# gradient-pass specialist

Sub-skill invoked by `implement-screen/workflow.md` Step 7 when the
router detects complex gradients in the Figma frame.

## Shared files this specialist loads

When invoked, this specialist loads ONLY these `shared/` files
(plus its own `.md`):

- `shared/token-format.md` — to know how tokens are shaped
- `shared/naming-conventions.md` — to name new tokens it proposes

It does NOT load `design-system-contract.md`, `atomic-structure.md`,
or `reuse-heuristic.md`. The main agent enforces those.

## Important: example tokens are placeholders

Every code snippet in this file uses `Colors.X`, `BorderRadius.X`,
etc. as PLACEHOLDERS for whatever names the consuming repo's
tokens.json + tokens.ts actually expose. The specialist receives
the REAL token names in its input payload (`session_context.tokens`)
and emits those names, not the placeholders shown here.

For example, if the repo's theme hook returns `theme.color.action.primary`
instead of `Colors.primary`, the specialist's output uses
`theme.color.action.primary`. The example snippets in this file
are pedagogical, not literal.

## Why this is a specialist

LLMs frequently misread gradient angles, miscalculate stop offsets,
and embed raw hex values instead of token references. By giving
this problem a fresh subagent context, the gradient gets accurate
attention without competing with screen-layout decisions.

## Inputs (from the router)

```yaml
specialist: gradient-pass
scope:
  nodes:
    - id: '123:456'   # the node with the gradient fill
      figma_data:
        type: 'GRADIENT_LINEAR'
        gradientStops:
          - position: 0
            color: { r: 0.96, g: 0.35, b: 0.15, a: 1 }
            boundVariable: 'primitive/color/coral/500'
          - position: 0.5
            color: { r: 0.96, g: 0.50, b: 0.30, a: 1 }
            boundVariable: 'primitive/color/coral/300'
          - position: 1
            color: { r: 1.00, g: 0.70, b: 0.50, a: 1 }
            boundVariable: 'primitive/color/coral/200'
        gradientTransform: [[0.7071, 0.7071, 0], [-0.7071, 0.7071, 1]]
        # gradientTransform encodes the angle + offset

context:
  styling: stylesheet+theme
  animation: reanimated
  gradient_library: 'expo-linear-gradient'  # detected in existing code
  tokens_available: [primitive.color.coral.500, ...]
  existing_patterns:
    - file: components/organisms/OrganismA.tsx
      line: 145
      snippet: '<LinearGradient colors={[Colors.gradientStart, Colors.gradientEnd]} start={...} end={...}>'
```

## What this specialist produces

```yaml
output:
  jsx_snippet: |
    <LinearGradient
      colors={[
        Colors.primary,        // semantic.color.action.primary (refs primitive.color.coral.500)
        Colors.primaryLight,   // semantic.color.action.primary.light
        Colors.surfaceWarm,    // semantic.color.surface.warm
      ]}
      locations={[0, 0.5, 1]}
      start={{ x: 0, y: 0 }}
      end={{ x: 1, y: 1 }}
      style={styles.headerGradient}
    >
      {children}
    </LinearGradient>
  imports_needed:
    - "import { LinearGradient } from 'expo-linear-gradient'"
  tokens_proposed: []   # or new tokens if the gradient uses colors that don't exist
  styles_addition: |
    headerGradient: { borderRadius: BorderRadius.large, ... }
  warnings:
    - 'gradient transform encoded 45° angle; verified via decomposition of matrix'
  confidence: high
```

## Procedure

### 1. Read the Figma fill data

For each gradient stop:
- Get the `color` (Figma format: `{r, g, b, a}` floats 0–1)
- Get the `boundVariable` if present (the Figma variable the color
  is bound to)
- Get the `position` (0 to 1)

If the boundVariable exists, resolve it to a token path via the
cached variable lookup. If absent, the gradient uses a raw color —
log a violation and find the nearest token.

### 2. Decode the gradient transform

`gradientTransform` is a 2×3 matrix encoding the gradient's angle
+ position. For linear gradients:

- Matrix `[[a, b, _], [c, d, _]]` encodes a 2D affine transform
- The gradient direction is `(a, c)` (or its rotation by 90°
  depending on Figma's convention)
- Decompose to extract the angle: `Math.atan2(c, a) * 180 / Math.PI`
- For an identity matrix → vertical top-to-bottom gradient

For `expo-linear-gradient`, the `start` and `end` props are 0–1
coordinates. Standard conversions:

| Figma angle | start / end (LinearGradient props) |
|---|---|
| 0° (top → bottom) | start={{x:0,y:0}}, end={{x:0,y:1}} |
| 90° (left → right) | start={{x:0,y:0}}, end={{x:1,y:0}} |
| 180° (bottom → top) | start={{x:0,y:1}}, end={{x:0,y:0}} |
| 270° (right → left) | start={{x:1,y:0}}, end={{x:0,y:0}} |
| 45° (top-left → bottom-right) | start={{x:0,y:0}}, end={{x:1,y:1}} |
| 135° (top-right → bottom-left) | start={{x:1,y:0}}, end={{x:0,y:1}} |

For arbitrary angles, compute `start` and `end` as points on the
gradient line such that the line passes through the center of the
node at the right angle.

### 3. Map stops to React Native props

`expo-linear-gradient` API:

```tsx
<LinearGradient
  colors={[color1, color2, color3]}
  locations={[0, 0.5, 1]}
  start={{ x: 0, y: 0 }}
  end={{ x: 1, y: 1 }}
/>
```

For each stop:
- `colors[i]` = the resolved token (via `useTheme`) or new token
- `locations[i]` = the stop's `position` (0–1)

Important: `locations` must be the SAME length as `colors` AND
strictly increasing. Figma sometimes has stops out of order;
sort by position before emitting.

### 4. Handle radial gradients

For `GRADIENT_RADIAL`:

- `expo-linear-gradient` does NOT support radial gradients
  natively. If the consuming repo uses a different library
  (`react-native-svg` for example), generate the SVG-based code:

  ```tsx
  import { Svg, RadialGradient, Stop, Rect } from 'react-native-svg';

  <Svg width="100%" height="100%">
    <Defs>
      <RadialGradient id="grad" cx="50%" cy="50%" r="50%">
        <Stop offset="0" stopColor={Colors.X} />
        <Stop offset="0.5" stopColor={Colors.Y} />
        <Stop offset="1" stopColor={Colors.Z} />
      </RadialGradient>
    </Defs>
    <Rect width="100%" height="100%" fill="url(#grad)" />
  </Svg>
  ```

- If the repo doesn't use `react-native-svg`: surface a warning,
  suggest installing it OR rasterizing the gradient as a static
  image asset

### 5. Handle conic gradients

`GRADIENT_ANGULAR` (conic) has very limited RN support. Surface a
warning:

> Conic gradient at node 123:456 has limited React Native support.
> Options:
>   (a) Implement via custom SVG (complex; emit a placeholder
>       comment)
>   (b) Export as a static image asset from Figma; import via
>       require('@/assets/conic-grad.png')
>   (c) Approximate as a linear gradient (visual fidelity loss)

Default: (b) — recommend exporting from Figma. Specialist emits a
placeholder comment in the JSX:

```tsx
{/* TODO: conic gradient at figma:123:456 — export as image asset */}
```

### 6. Token gap handling

If the gradient uses colors that don't bind to existing tokens:

1. Identify which gradient stops have raw colors
2. Propose new tokens (e.g., `primitive.color.coral.150` for an
   in-between shade)
3. Return them in `tokens_proposed`
4. The main agent routes these through the interactive token-
   creation flow (`atomize-component` Step 4)
5. Pause until tokens are approved
6. Re-resolve and re-emit

### 7. Confidence calibration

Mark the specialist's output with a confidence level:

- **High** — all stops bound to variables, transform decodes
  cleanly, simple shape
- **Medium** — some stops have raw colors that were promoted; user
  approved new tokens
- **Low** — transform was non-standard; conic or unusual radial;
  some manual verification recommended

The main agent surfaces low-confidence outputs more prominently in
the user-approval gate.

## Codified pitfalls

These are the failure modes captured from past learnings (when
audit promotes them):

### Pitfall 1: angle rounding

If the Figma angle is 47°, don't snap to 45°. Use the exact angle.
But: if it's 89.5° or 90.1°, snap to 90° (within a 1° tolerance)
for cleaner output and avoiding floating-point noise in the file.

### Pitfall 2: locations array length

`locations.length` MUST equal `colors.length`. Common error: forget
to emit `locations` for a 2-stop gradient. `expo-linear-gradient`
infers evenly-spaced locations when omitted, but emitting them
explicitly is more reliable and easier to audit.

### Pitfall 3: opacity in gradient stops

If a stop has `color.a < 1`, the alpha must be encoded into the
RGBA color string. Either:
- Use `rgba(r, g, b, a)` string (`expo-linear-gradient` accepts it)
- OR concat the alpha as hex `'#XXXXXXAA'` if the color came from
  a hex-string token

If the alpha comes from a different token (`semantic.opacity.subtle`),
warn — RN gradients don't compose opacity from a separate token.

### Pitfall 4: Reanimated gradients

If the gradient animates (e.g., the stop positions change over
time), don't use `expo-linear-gradient` — use
`react-native-skia` or animated SVG. Specialist should detect
animation annotations and surface this as a coordination need
with `motion-pass`.

### Pitfall 5: gradient inside a flex layout

A `LinearGradient` is a `View` substitute. If the parent layout
uses `flex`, ensure the gradient has its own `style` with the
needed flex properties (`flex: 1`, etc.).

## When NOT to spawn this specialist

The router (per `references/complexity-routing.md`) won't fire
gradient-pass for:

- Solid fills (no gradient at all)
- 2-stop vertical linear gradients (the main agent handles fine)
- Gradients that already exist verbatim in the codebase
  (`implement-screen` finds an existing pattern and reuses it)

## Output format for integration

The main agent (`implement-screen/workflow.md` Step 7) receives:

```yaml
gradient-pass result:
  for node: '123:456'
  jsx_snippet: |
    {jsx with proper formatting and indentation}
  imports_needed: ['expo-linear-gradient']
  styles_addition:
    headerGradient: ViewStyle
  tokens_proposed: []  # or list of {path, value, type}
  warnings: ['angle = 45° (Figma was 44.8°, snapped to 45°)']
  confidence: high
```

Multiple gradients in a screen → one specialist call per gradient,
each returns its own output. Main agent integrates all.
