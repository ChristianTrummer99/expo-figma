# Code Template Detection

How to figure out the styling/animation/gesture conventions used in
the consuming repo, so generated code matches existing patterns.
Loaded by `atomize-component/workflow.md` Step 2 and
`implement-screen/workflow.md` (when generating new component code).

## Why this exists

If the repo uses `StyleSheet.create` + `useTheme()`, generating a
NativeWind component looks alien — adds a dependency the repo
doesn't have, breaks the pattern, frustrates the user. The skill
must DETECT the existing convention and match it. Never impose a
different styling library.

## Detection procedure

Sample 2–3 existing components from the target atomic folder (or
any atom/molecule if the target folder is empty). For each:

### 1. Styling library

Inspect the imports + JSX:

| Signal | Inferred library |
|---|---|
| `import { StyleSheet } from 'react-native'` + `useTheme()` call | StyleSheet + theme context |
| `className="..."` in JSX + `tailwind.config.js` exists | NativeWind |
| `import { ... } from 'tamagui'` | Tamagui |
| `styled.View\`...\`` | styled-components |
| `useStyles({ ... })` (custom hook) | dripsy / unistyles / restyle |
| Mixed (`StyleSheet` + `className`) | NativeWind on top of StyleSheet; treat as NativeWind |

If multiple signals appear in different components, sample 3 more
and pick the majority. If still mixed, ask the user:

> Your repo mixes `StyleSheet.create` and `className` (NativeWind).
> Which convention should new components follow?

### 2. Theme access

For StyleSheet-based repos, check how colors are read:

- `useTheme()` returning a theme object → call it `Colors`
- `useColorScheme()` + manual mapping → flag as "custom theming"
- `import { LightTheme } from '@/design-system'` → no hook, direct import

For NativeWind, theme tokens come from `tailwind.config.js` or
DTCG-generated config. The detection records the path.

### 3. Animation library

Scan for animation imports:

| Import | Library |
|---|---|
| `import Animated, { ... } from 'react-native-reanimated'` | Reanimated 3+ |
| `Animated.timing`, `Animated.spring` from `'react-native'` | RN core Animated |
| `import { motion } from 'framer-motion'` | (web-style; rare in RN) |
| Neither | Static — no animation by default |

### 4. Gesture library

| Import | Library |
|---|---|
| `import { Gesture, GestureDetector } from 'react-native-gesture-handler'` | RNGH (Reanimated v3 style) |
| `Pressable` + `onPress` only | RN core |
| `useAnimatedGestureHandler` (deprecated) | RNGH v1 — flag for upgrade |
| `Pressable` + custom hooks | depends |

### 5. TypeScript or JS

Trivial: file extension `.tsx` (or `.jsx`).

### 6. Default export pattern

Pick the dominant pattern from samples:

| Pattern | Style |
|---|---|
| `export function X() { ... }` | Direct named function export |
| `const X = () => { ... }; export default X` | const + default |
| `export const X = () => { ... }` | named arrow const |
| `export default function X() { ... }` | Anonymous default function |

Match the existing pattern in the generated code.

### 7. Forward refs

Some repos use `React.forwardRef` for pressable atoms. Check if
multiple atoms use it; if so, default new atoms to forwardRef too.

### 8. Prop-types or TypeScript interfaces

| Pattern | Use this |
|---|---|
| `interface XProps { ... }` | TypeScript interface |
| `type XProps = { ... }` | TypeScript type alias |
| `XProps = PropTypes.shape({...})` | (legacy; rare) |

Match. Don't introduce types if the repo doesn't use them.

## Output: session context

Persist the detected conventions in a session-local object:

```yaml
session:
  styling: stylesheet+theme    # or 'nativewind', 'tamagui', ...
  theme_hook: useTheme         # or null for NativeWind/Tamagui
  theme_import: '@/hooks/ThemeContext'
  animation: reanimated        # or 'rn-core', 'none'
  gesture: rngh-v3             # or 'rn-core', 'none'
  language: typescript
  export_pattern: function-named  # 'const-default' | 'function-default' | 'arrow-named'
  forward_ref_atoms: true      # if dominant in samples
  props_type: interface        # 'interface' | 'type'
```

This context flows into Step 6 (code generation) so the templates
in `code-generation-templates.md` pick the right shape.

## When the repo is brand new (no atoms exist yet)

If `/components/atoms/` is empty, the skill has no precedent to
copy. Ask the user:

> Your `/components/atoms/` is empty — no precedent to match. Which
> conventions should I use for new components?
>   - Styling: StyleSheet + useTheme (Recommended) / NativeWind / Tamagui
>   - Animation: Reanimated 3 (Recommended) / RN core / none
>   - Default export: `export function X` (Recommended) / `const X = ...`
>   - Forward refs: yes / no (Recommended for now)

Persist the user's choices in `figma.config.yaml.settings.code_conventions`
for future invocations:

```yaml
settings:
  code_conventions:
    styling: stylesheet+theme
    animation: reanimated
    export_pattern: function-named
    forward_ref_atoms: false
```

Subsequent runs read this and skip the detection.

## Re-detection

If detection produces conflicting results (e.g., 50/50 mix), use
`figma.config.yaml.settings.code_conventions` as the tiebreaker. If
none set, ask the user.

The user can always override per-component if they want a
one-off — but the workflow will warn that doing so breaks
convention parity.
