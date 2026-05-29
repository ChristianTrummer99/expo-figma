# accessibility

**Validator scope:** generated component code (`/components/`,
`/app/`).

Checks that every pressable / interactive element has the right
accessibility props. Catches the most common a11y misses produced
by AI generation.

## What it checks

1. **Every `Pressable` / `TouchableOpacity` / `TouchableHighlight`
   has:**
   - `accessibilityRole` (any non-empty value: `button`, `link`,
     `tab`, `radio`, `checkbox`, `header`, `menuitem`, etc.)
   - `accessibilityLabel` OR a child `<Text>` providing the
     label (Sufficient — the text becomes the label)
2. **Every `TextInput` has:**
   - `accessibilityLabel` if no visible label element next to it
   - `accessibilityHint` for non-obvious fields (e.g., "Email
     for account recovery")
3. **Every image that conveys meaning has:**
   - `accessibilityLabel` describing the image content
   - `accessible={true}`
4. **Every decorative image has:**
   - `accessible={false}` OR
   - `accessibilityElementsHidden={true}` (iOS) AND
     `importantForAccessibility="no-hide-descendants"` (Android)
5. **Disabled state announced:**
   - `accessibilityState={{ disabled: true }}` when the
     interactive element is disabled
6. **Live regions for dynamic announcements:**
   - Error messages have `accessibilityLiveRegion="polite"` (or
     `assertive` for critical errors)
7. **Headings marked:**
   - Text that visually functions as a screen heading should have
     `accessibilityRole="header"`

## Pseudo-code

```
findings = []
files = glob('components/**/*.tsx, app/**/*.tsx')

for file in files:
  ast = parse(file)
  for jsxNode in walk(ast):
    componentName = jsxNode.name

    if componentName in PRESSABLE_NAMES:
      // Pressable, TouchableOpacity, TouchableHighlight, TouchableWithoutFeedback
      if !hasProp(jsxNode, 'accessibilityRole'):
        fail(f"{file}:{jsxNode.line}: pressable missing accessibilityRole")
      if !hasProp(jsxNode, 'accessibilityLabel') && !hasChildText(jsxNode):
        fail(f"{file}:{jsxNode.line}: pressable has no accessibility label")
      if hasProp(jsxNode, 'disabled') && !hasProp(jsxNode, 'accessibilityState'):
        flagged(f"{file}:{jsxNode.line}: disabled pressable should set accessibilityState")

    if componentName === 'TextInput':
      if !hasProp(jsxNode, 'accessibilityLabel') && !hasAdjacentLabel(jsxNode):
        fail(f"{file}:{jsxNode.line}: TextInput needs an accessibilityLabel or adjacent <Text> label")

    if componentName === 'Image':
      // Meaningful images need labels; decorative need to be hidden
      if !hasProp(jsxNode, 'accessibilityLabel') &&
         !(hasProp(jsxNode, 'accessible', false) ||
           hasProp(jsxNode, 'accessibilityElementsHidden', true)):
        flagged(f"{file}:{jsxNode.line}: Image needs either accessibilityLabel (if meaningful) or accessible=false (if decorative)")

  // Scan for error display patterns
  for textNode in walk(ast).filter(n => n.name === 'Text'):
    parent = textNode.parent
    if isErrorDisplay(textNode):  // heuristic: rendered conditionally based on `error` prop
      if !hasProp(textNode, 'accessibilityLiveRegion'):
        flagged(f"{file}:{textNode.line}: error text should have accessibilityLiveRegion='polite'")

return verdict(findings)
```

## What `isErrorDisplay` looks like

Heuristic:

- The text node is rendered conditionally (`{error && <Text>...</Text>}`)
- The condition references a prop or state named `error`, `errors`,
  `errorMessage`, `validationError`, or accessed via `fieldState.error`
- The text content is `{error}` or `{error.message}` or
  `{errors.X}` form

This catches most form error patterns.

## Allowed exceptions

- **Pressables inside an explicit `accessibilityElementsHidden`
  container** — if a parent wraps with `accessible={false}` and
  `accessibilityElementsHidden={true}`, child pressables don't
  need their own labels (parent acts as a single button).
- **Custom components ending in `Button`, `Pressable`, etc.** —
  if `<CustomButton />` is detected, validator looks up the
  manifest. If the manifest declares accessibility props are
  passed through internally, the validator considers this satisfied.
- **`forwardRef` chains** — the outer wrapper might pass labels
  via spread; trace to confirm.

## Common violations

| Code | Fix |
|---|---|
| `<Pressable onPress={fn}>` (no role/label) | Add `accessibilityRole="button"` + `accessibilityLabel="Save changes"` |
| `<TextInput value={x} onChangeText={setX} />` | Add `accessibilityLabel="Email address"` or wrap with a visible label |
| `<Image source={icon} />` (decorative) | Add `accessibilityElementsHidden={true} importantForAccessibility="no-hide-descendants"` |
| `<Pressable disabled={d} onPress={fn}>` | Add `accessibilityState={{ disabled: d }}` |
| `{error && <Text>{error}</Text>}` | Add `accessibilityLiveRegion="polite"` on the Text |

## When to run

- After `atomize-component` writes new code
- After `implement-screen` writes a screen
- Periodically via `audit`

## Implementation plan

This is a spec. Implementation will use the TypeScript compiler's
AST or `@babel/parser` to walk JSX. For now, the AI runs the
validator procedurally — reads each file, applies the checks.
