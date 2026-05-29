# Code Generation Templates

Reference templates for generating `.tsx` files in Step 7 of
`atomize-component/workflow.md`. The session context from Step 2
(detected via `code-template-detection.md`) picks which template
shape to use.

## Atom — StyleSheet + useTheme + named function export (a common Expo + RN pattern)

Most common starting point. Use when the session context shows:
- `styling: stylesheet+theme`
- `theme_hook: useTheme`
- `export_pattern: function-named`
- `props_type: interface`

```tsx
import React, { useMemo } from 'react';
import {
  StyleSheet,
  View,
  Text,
  Pressable,
  ViewStyle,
  TextStyle,
} from 'react-native';
import { useTheme } from '@/hooks/ThemeContext';
import { Spacing, BorderRadius, TextStyles } from '@/design-system';
import type { Theme } from '@/design-system';

interface <NAME>Props {
  // Variants (from manifest.variants)
  variant?: '<v1>' | '<v2>';
  size?: 'sm' | 'md' | 'lg';
  disabled?: boolean;
  // Slots (from manifest.slots)
  children?: React.ReactNode;
  // Standard props
  onPress?: () => void;
  accessibilityLabel?: string;
  style?: ViewStyle;
}

export function <NAME>({
  variant = '<v1>',
  size = 'md',
  disabled = false,
  children,
  onPress,
  accessibilityLabel,
  style,
}: <NAME>Props) {
  const Colors = useTheme();
  const styles = useMemo(() => buildStyles(Colors), [Colors]);

  return (
    <Pressable
      onPress={disabled ? undefined : onPress}
      disabled={disabled}
      accessibilityRole="button"
      accessibilityLabel={accessibilityLabel ?? '<default label>'}
      style={[styles.container, styles[`variant_${variant}`], style]}
    >
      <Text style={[styles.label, styles[`labelSize_${size}`]]}>
        {children}
      </Text>
    </Pressable>
  );
}

function buildStyles(Colors: Theme) {
  return StyleSheet.create({
    container: {
      paddingVertical: Spacing.s,
      paddingHorizontal: Spacing.m,
      borderRadius: BorderRadius.medium,
      // ... token-driven values only; no hex, no px literals
    },
    // variant_<v1>, variant_<v2>: backgrounds + borders per variant
    // labelSize_sm/md/lg: typography sizing per size variant
  });
}
```

Substitution rules:
- Replace `<NAME>` with the component name (PascalCase)
- Replace `<v1>`, `<v2>` with the actual variant string values
- Add prop interface entries for every variant + slot from the
  manifest
- Compose `buildStyles` with token references only — never write
  hex or px literals

## Atom — NativeWind variant (Tailwind classes)

Use when session context shows `styling: nativewind`.

```tsx
import React from 'react';
import { Pressable, Text, View } from 'react-native';

interface <NAME>Props {
  variant?: '<v1>' | '<v2>';
  size?: 'sm' | 'md' | 'lg';
  disabled?: boolean;
  children?: React.ReactNode;
  onPress?: () => void;
  accessibilityLabel?: string;
}

const containerVariants = {
  <v1>: 'bg-action-primary',
  <v2>: 'bg-surface-elevated border border-default',
};
const sizeVariants = {
  sm: 'px-3 py-1',
  md: 'px-4 py-2',
  lg: 'px-6 py-3',
};

export function <NAME>({
  variant = '<v1>',
  size = 'md',
  disabled = false,
  children,
  onPress,
  accessibilityLabel,
}: <NAME>Props) {
  return (
    <Pressable
      onPress={disabled ? undefined : onPress}
      disabled={disabled}
      accessibilityRole="button"
      accessibilityLabel={accessibilityLabel ?? '<default>'}
      className={[
        'rounded-md',
        containerVariants[variant],
        sizeVariants[size],
        disabled && 'opacity-50',
      ].filter(Boolean).join(' ')}
    >
      <Text className="text-text-on-accent font-medium">
        {children}
      </Text>
    </Pressable>
  );
}
```

Tailwind class names must come from the consuming repo's
`tailwind.config.js`, which is derived from `tokens.json`. The
generated code uses semantic token names (e.g. `bg-action-primary`),
never raw color classes (`bg-orange-500`).

## Molecule template (StyleSheet pattern)

```tsx
import React, { useMemo } from 'react';
import { View, ViewStyle } from 'react-native';
import { useTheme } from '@/hooks/ThemeContext';
import { Spacing } from '@/design-system';
import type { Theme } from '@/design-system';
// Import the atoms this molecule composes
import { <Atom1> } from '@/components/atoms/<Atom1>';
import { <Atom2> } from '@/components/atoms/<Atom2>';

interface <NAME>Props {
  // variants
  variant?: '<v1>' | '<v2>';
  // slots (instance-swap targets)
  leadingIcon?: React.ReactNode;
  // composition props (what the molecule receives + forwards)
  label: string;
  value: string;
  // standard
  onPress?: () => void;
  style?: ViewStyle;
}

export function <NAME>({
  variant = '<v1>',
  leadingIcon,
  label,
  value,
  onPress,
  style,
}: <NAME>Props) {
  const Colors = useTheme();
  const styles = useMemo(() => buildStyles(Colors), [Colors]);

  return (
    <View style={[styles.container, style]}>
      {leadingIcon}
      <View style={styles.body}>
        <<Atom1> variant="title">{label}</<Atom1>>
        <<Atom2>>{value}</<Atom2>>
      </View>
    </View>
  );
}

function buildStyles(Colors: Theme) {
  return StyleSheet.create({
    container: {
      flexDirection: 'row',
      alignItems: 'center',
      gap: Spacing.m,
      // ...
    },
    body: {
      flex: 1,
    },
  });
}
```

Key rule: molecules MUST import their atoms via the
`@/components/atoms/` path. Mixing relative + absolute imports
breaks the atomic-placement validator.

## Organism template

```tsx
import React, { useMemo, useState } from 'react';
import { View, FlatList } from 'react-native';
import { useTheme } from '@/hooks/ThemeContext';
import { Spacing } from '@/design-system';
import type { Theme } from '@/design-system';
// May compose molecules + atoms
import { <Molecule> } from '@/components/molecules/<Molecule>';
import { <Atom> } from '@/components/atoms/<Atom>';

interface <NAME>Props {
  // Domain data is normal here
  data: <DomainType>;
  onAction?: (id: string) => void;
}

export function <NAME>({ data, onAction }: <NAME>Props) {
  const Colors = useTheme();
  const styles = useMemo(() => buildStyles(Colors), [Colors]);

  // Internal state is normal for organisms
  const [expanded, setExpanded] = useState(false);

  return (
    <View style={styles.container}>
      {/* compose */}
    </View>
  );
}

function buildStyles(Colors: Theme) {
  return StyleSheet.create({
    container: {
      // ...
    },
  });
}
```

Organisms typically:
- Receive typed domain data (not just strings/booleans)
- Own internal state (`useState`, `useMemo`)
- Compose molecules + atoms
- Often have a `Card` or `Section`-like wrapper

## Template template

```tsx
import React from 'react';
import { View, ViewStyle } from 'react-native';

interface <NAME>Props {
  header?: React.ReactNode;
  children: React.ReactNode;
  footer?: React.ReactNode;
  style?: ViewStyle;
}

export function <NAME>({ header, children, footer, style }: <NAME>Props) {
  return (
    <View style={[styles.container, style]}>
      {header && <View style={styles.header}>{header}</View>}
      <View style={styles.body}>{children}</View>
      {footer && <View style={styles.footer}>{footer}</View>}
    </View>
  );
}
```

Templates expose layout slots. They typically have NO variants
and NO domain data — they're pure structure.

## Accessibility expectations

Every generated component must include:

| Element | Required accessibility |
|---|---|
| Any `Pressable` / `TouchableOpacity` | `accessibilityRole` (button / link / radio / checkbox / etc.) + `accessibilityLabel` |
| Any input | `accessibilityLabel` + appropriate `accessibilityHint` for context |
| Any image with meaning | `accessible` + `accessibilityLabel` describing the image |
| Any image that's decorative | `accessibilityElementsHidden` + `importantForAccessibility="no-hide-descendants"` |
| Animated state changes | `accessibilityLiveRegion` if announcing changes |
| Disabled state | `accessibilityState={{ disabled: true }}` |

The validator `accessibility` (Phase 4) will check these on
generated code.

## Token usage expectations

Generated code must:

- Read colors via `useTheme()` (returns the `Theme` object); never
  hardcode hex
- Read spacing, radius, typography via the named imports from
  `@/design-system` (never raw px or numbers)
- For NativeWind: use semantic class names that map to DTCG tokens
  via `tailwind.config.js`
- Shadows: read from `Shadows` import or via `boxShadow`/effect
  style; never inline shadow object literals

The validator `no-hex-outside-design-system` (Phase 4) will block
hex literals in generated component code.

## Press feedback contract

Per `shared/design-system-contract.md` and the project's existing
patterns, pressables include:

- Haptic feedback on press
- A scale animation (typically 0.95 on press in, spring back on
  release)
- Disabled opacity (0.5)

If the session context indicates Reanimated is the animation
library, use:

```tsx
import { useSharedValue, useAnimatedStyle, withSpring } from 'react-native-reanimated';
import * as Haptics from 'expo-haptics';
import Animated from 'react-native-reanimated';
import { PressedScale, Springs } from '@/design-system';

// inside component:
const scale = useSharedValue(1);
const animatedStyle = useAnimatedStyle(() => ({
  transform: [{ scale: scale.value }],
}));
const handlePressIn = () => {
  scale.value = withSpring(PressedScale, Springs.pressScale);
  Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Light);
};
const handlePressOut = () => {
  scale.value = withSpring(1, Springs.pressScale);
};
```

Wrap the rendered container in `<Animated.View style={animatedStyle}>`.

For RN core Animated, mirror the same intent with `Animated.Value`
+ `Animated.spring`.

## What templates do NOT include

- Imperative animation chains (use declarative shared values)
- Inline styles (`style={{ ... }}` with literals)
- Direct color hex codes
- Hardcoded pixel padding/margin/borderRadius
- `console.log` or other debug code
- Unused imports
- TODO comments without an associated issue number

The generated code is meant to be production-ready, not a sketch.
