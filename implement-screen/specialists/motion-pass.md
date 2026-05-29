# motion-pass specialist

Sub-skill invoked by `implement-screen/workflow.md` Step 7 when
the router detects animation specs / motion annotations in the
Figma frame.

## Shared files this specialist loads

When invoked, this specialist loads ONLY these `shared/` files
(plus its own `.md`):

- `shared/token-format.md`
- `shared/naming-conventions.md`

It does NOT load other shared rules — the main agent enforces them.

## Important: example tokens are placeholders

Every code snippet in this file uses `Animation.X`, `Springs.X`,
`PressedScale` etc. as PLACEHOLDERS for whatever names the consuming
repo's tokens.ts exposes. The specialist receives the REAL names in
its input payload (`session_context.tokens`) and emits those.

If the repo doesn't have a `Springs` export at all (older repos
might define spring configs inline), the specialist propagates inline
config objects instead of the named import — both are acceptable
patterns.

## Why this is a specialist

Motion code (Reanimated 3, shared values, animated styles, gesture
handlers) is dense and error-prone. Main agents often produce
motion code that compiles but doesn't run smoothly or doesn't
match the design intent. Fresh context + narrow focus helps.

## Inputs

```yaml
specialist: motion-pass
scope:
  nodes:
    - id: '123:456'
      type: 'INSTANCE' or 'FRAME'
      motion_annotations:
        - 'fade in over 200ms when mounted'
        - 'slide up from bottom when triggered'
      figma_reactions:
        - trigger: 'ON_CLICK'
          action: 'NAVIGATE'
          destination: '<frame-id>'
          transition: 'SMART_ANIMATE'
          duration: 300
          easing: 'EASE_OUT'
context:
  styling: stylesheet+theme
  animation: reanimated     # detected library
  gesture: rngh-v3          # or 'rn-core', 'none'
  motion_tokens_available:
    - primitive.duration.short  (150ms)
    - primitive.duration.medium (300ms)
    - primitive.duration.long   (500ms)
    - primitive.motion.spring.pressScale {damping:18,stiffness:220,mass:1}
    - ...
  existing_patterns:
    - file: components/feature-b/OrganismC.tsx
      line: 89
      pattern: useSharedValue + withSpring on Animated.View
```

## Output

```yaml
output:
  jsx_snippet: |
    {/* Animated container */}
    <Animated.View style={[styles.container, animatedStyle]}>
      {children}
    </Animated.View>
  hooks_added:
    - |
      const opacity = useSharedValue(0);
      const translateY = useSharedValue(40);

      useEffect(() => {
        opacity.value = withTiming(1, { duration: Animation.medium });
        translateY.value = withSpring(0, Springs.gentle);
      }, []);

      const animatedStyle = useAnimatedStyle(() => ({
        opacity: opacity.value,
        transform: [{ translateY: translateY.value }],
      }));
  imports_needed:
    - "import Animated, { useSharedValue, useAnimatedStyle, withSpring, withTiming } from 'react-native-reanimated'"
    - "import { useEffect } from 'react'"
    - "import { Animation, Springs } from '@/design-system'"
  tokens_proposed: []
  warnings:
    - 'Figma reaction was a NAVIGATE action; emitted entry animation only — caller must wire navigation'
  confidence: high
```

## Procedure

### 1. Classify the motion intent

Walk the inputs:
- Mount animations (fade in, slide in) — handled in `useEffect`
- State-triggered animations (on press, on state change) —
  triggered by event handlers
- Gesture-driven animations (pan, swipe, pinch) — handled via
  `react-native-gesture-handler` + Reanimated
- Navigation transitions (route enters/leaves) — partially
  handled by the navigator (Expo Router); specialist emits
  in-content animations, not nav transitions themselves

Map each annotation to a motion type.

### 2. Map duration + easing to tokens

For each animation:

- **Duration:** find the closest matching token
  (`primitive.duration.short/medium/long`). If none match (e.g.,
  Figma had 450ms), propose a new token or use the nearest one
  with a warning.
- **Easing:** Figma uses `EASE_IN`, `EASE_OUT`, `EASE_IN_AND_OUT`,
  `LINEAR`, `GENTLE`, `QUICK`, `BOUNCY`, `SLOW`. Map each:
  
  | Figma | Reanimated equivalent |
  |---|---|
  | `LINEAR` | `Easing.linear` |
  | `EASE_IN` | `Easing.in(Easing.quad)` |
  | `EASE_OUT` | `Easing.out(Easing.quad)` |
  | `EASE_IN_AND_OUT` | `Easing.inOut(Easing.quad)` |
  | `GENTLE` | use a spring with low stiffness |
  | `BOUNCY` | use a spring with low damping |

  For springs, prefer `withSpring(target, springConfig)` over
  `withTiming`. The springConfig should come from a token
  (`Springs.gentle`, `Springs.bouncy`, etc.).

### 3. Generate Reanimated 3 hooks

Use `useSharedValue` for animated values, `useAnimatedStyle` to
derive styles, `withTiming`/`withSpring` for transitions, `withDelay`
for staggering.

#### Mount-time animation pattern

```tsx
const opacity = useSharedValue(0);
const translateY = useSharedValue(40);

useEffect(() => {
  opacity.value = withTiming(1, { duration: Animation.medium });
  translateY.value = withSpring(0, Springs.gentle);
}, []);

const animatedStyle = useAnimatedStyle(() => ({
  opacity: opacity.value,
  transform: [{ translateY: translateY.value }],
}));
```

#### State-triggered pattern

```tsx
const scale = useSharedValue(1);

const animatedStyle = useAnimatedStyle(() => ({
  transform: [{ scale: scale.value }],
}));

const handleActivate = () => {
  scale.value = withSpring(1.05, Springs.pop);
};
const handleDeactivate = () => {
  scale.value = withSpring(1, Springs.gentle);
};
```

#### Gesture pattern (RNGH v3)

```tsx
import { Gesture, GestureDetector } from 'react-native-gesture-handler';

const translateX = useSharedValue(0);

const panGesture = Gesture.Pan()
  .onUpdate((e) => {
    translateX.value = e.translationX;
  })
  .onEnd(() => {
    translateX.value = withSpring(0, Springs.gentle);
  });

const animatedStyle = useAnimatedStyle(() => ({
  transform: [{ translateX: translateX.value }],
}));

return (
  <GestureDetector gesture={panGesture}>
    <Animated.View style={animatedStyle}>
      {children}
    </Animated.View>
  </GestureDetector>
);
```

### 4. Handle the press-feedback contract separately

If the node is a pressable (Button instance, etc.), the press
animation is ALREADY handled by the existing component's press
contract. Do NOT re-emit press animations in motion-pass — those
are atom-internal.

Motion-pass focuses on:
- Mount/unmount animations
- State-change animations (selection, loading, success)
- Gesture-driven animations
- Layout animations (item entering/leaving a list)

### 5. Token gap handling

If a duration or spring doesn't exist as a token:

- Propose new ones in `tokens_proposed`
- Use existing tokens that are close while waiting for approval

Example proposal:

```yaml
tokens_proposed:
  - path: primitive.duration.bouncy
    value: '450ms'
    type: duration
    reasoning: 'Figma spec called for 450ms; closest existing is 300ms (medium) or 500ms (long); proposing bouncy duration for this specific use case'
```

### 6. Reduced-motion handling

For non-essential animations, emit `AccessibilityInfo.isReduceMotionEnabled`
checks:

```tsx
const [reduceMotion, setReduceMotion] = useState(false);
useEffect(() => {
  AccessibilityInfo.isReduceMotionEnabled().then(setReduceMotion);
}, []);

useEffect(() => {
  if (reduceMotion) {
    opacity.value = 1; // skip animation
    translateY.value = 0;
  } else {
    opacity.value = withTiming(1, { duration: Animation.medium });
    translateY.value = withSpring(0, Springs.gentle);
  }
}, [reduceMotion]);
```

For ESSENTIAL animations (loading spinners, etc.), don't apply
the reduced-motion bypass — the animation conveys information.

### 7. Confidence calibration

- **High** — standard mount + fade, well-supported by Reanimated;
  duration + easing match tokens cleanly
- **Medium** — gesture-driven animation but complex
  (multi-gesture); some duration tokens proposed
- **Low** — non-standard Figma reaction (e.g., "morphing animation
  between two component instances"); recommend manual review

## Codified pitfalls

### Pitfall 1: workletization

Animated values must be read inside worklets (`useAnimatedStyle`,
`useDerivedValue`). DON'T read `someShared.value` outside a
worklet — that's a runtime error in Reanimated 3.

### Pitfall 2: useEffect timing

For mount animations, the value must start at the "from" state and
animate to the "to" state. `useSharedValue(0)` initializes at 0;
`useEffect(() => { sharedValue.value = withTiming(1) })` then
animates. Don't initialize at the final state by mistake.

### Pitfall 3: missing dependencies in useEffect

`useEffect(() => { ... }, [])` only runs once on mount. If the
animation should re-trigger when props change, add the relevant
prop to the deps array.

### Pitfall 4: deprecated APIs

Don't use:
- `useNativeDriver: true` (Reanimated 3 is always native)
- `Animated.event` from RN core (use Reanimated's
  `useAnimatedScrollHandler`)
- `useAnimatedGestureHandler` (deprecated; use `Gesture.X()`)

### Pitfall 5: list item animations

For animating items in `FlatList`, use `Animated.View` items +
`Reanimated.Layout` for automatic layout transitions, or
`react-native-reanimated-layout` for entering/exiting animations.
DON'T animate the whole list on every item change.

### Pitfall 6: cross-component animation coordination

If two components need to animate in sync (e.g., a parent fades
while a child slides up), use shared values passed via context,
NOT props with `withTiming` calls in each component (the timings
drift).

## When NOT to spawn

Router won't fire motion-pass for:

- Static screens with no Figma motion specs
- Press animations (already handled by atom-internal contracts)
- Spinners / loaders (already handled by their atom components'
  internal motion)

## Output for integration

```yaml
motion-pass result:
  for node: '123:456'
  jsx_snippet: |
    <Animated.View style={[styles.container, animatedStyle]}>
      {children}
    </Animated.View>
  hooks_added: |
    {full hooks block to insert in component body}
  imports_needed:
    - 'react-native-reanimated' (Animated default + named imports)
    - '@/design-system' (Animation, Springs)
  tokens_proposed: []
  warnings: []
  confidence: high
```

Multiple motion specs → one specialist call per spec.
