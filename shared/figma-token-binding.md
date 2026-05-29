# Figma token-binding (hard rule)

Every node the skill creates in Figma must have its visual properties
bound to **defined design-system variables** — never raw values.
Raw values create silent drift: the Figma artifact looks right today
but doesn't track the source of truth, and a token rename or palette
change won't propagate.

This reference is **loaded before every `use_figma` call** that writes
nodes (component creation, screen composition, push-system component
push). The rule, the per-property bind recipes, and the post-write
audit gate live here so every Figma-write workflow enforces it the
same way.

## The hard rule

| Property class | What must be bound | Examples |
|---|---|---|
| Color | `fills`, `strokes`, `effects[].color` | every color reference → `semantic.color.*` variable |
| Spacing | `paddingTop/Right/Bottom/Left`, `itemSpacing`, `counterAxisSpacing` | every padding/gap → `semantic.spacing.*` variable |
| Size | `cornerRadius`, `topLeftRadius`, ...; `width` / `height` only when token-defined (e.g., `semantic.height.cta`) | every radius → `semantic.radius.*`; sizes that are part of the system → their semantic.size token |
| Typography | `fontName`, `fontSize`, `lineHeight`, `letterSpacing`, `textCase`, `textDecoration` — via a bound text style OR per-property variable binding | every text node → a registered text style OR per-property bindings |
| Effect | `effects[].radius`, `effects[].spread`, `effects[].offset` — via a registered effect style | every shadow → an effect style created by `push-system` |
| Opacity | `opacity` — when it's a system semantic (e.g., disabled state) | only bind if a token exists; otherwise property is not part of the system and must stay 1.0 |

If a node carries a property in the "must be bound" column and the
bind isn't made, **the workflow halts**. It does not silently inline
a raw value.

## What "bound" means concretely

A property is **bound** when `setBoundVariable` (or the equivalent
fluent API) has resolved a Figma variable ID and the property reads
from that variable, not a literal:

```js
// CORRECT — bound to a variable
node.setBoundVariable('paddingLeft', spacingMVarId);

// CORRECT — fill references a color variable via alias
node.fills = [{
  type: 'SOLID',
  color: { r: 0, g: 0, b: 0 },   // value ignored; alias controls it
  boundVariables: {
    color: { type: 'VARIABLE_ALIAS', id: surfaceBackgroundVarId },
  },
}];

// WRONG — raw value, no binding
node.paddingLeft = 16;
node.fills = [{ type: 'SOLID', color: { r: 1, g: 1, b: 1 } }];
```

A text style binding (preferred for typography) works the same way:

```js
// CORRECT — text style is registered + bound
text.textStyleId = headingMStyleId;

// WRONG — per-property fontSize without a registered style
text.fontSize = 24;
```

## When no token exists for the needed value

This is where most drift happens. The agent reaches for a value
(e.g., `cornerRadius: 14`), no token matches exactly, and the
default path is to set it raw. **That path is forbidden.**

Routing:

1. **Stop the Figma write** before the property is set.
2. **Check if the value is close to an existing token** (within ±2px
   or ±1 step). If yes, surface to the user:

   > "The composition wants `cornerRadius: 14`. The closest existing
   > tokens are `semantic.radius.m` (12) and `semantic.radius.l` (16).
   > Snap to which? Or add `semantic.radius.ml` (14) as a new token?"

3. **If no close match exists**, treat it as a token gap. Route to
   the parent workflow's token-gap step:
   - From `atomize-component`: Step 4 (Token gap resolution)
   - From `design-screen`: pause the workflow, invoke
     `atomize-component`'s Step 4 sub-flow for the missing token, then
     resume composition
   - From `push-system`: surface as drift; do not auto-create
4. **Get user approval** to either snap to existing OR add new.
5. **Only after the binding source exists** as a Figma variable,
   resume the Figma write with the binding.

Never inline raw values "temporarily" to be cleaned up later. The
cleanup never happens; the value becomes the spec.

## Per-property binding recipes (Plugin API)

### Color → fills / strokes

```js
const colorVarId = figma.variables.getLocalVariables()
  .find(v => v.name === 'semantic/color/surface/background').id;

node.fills = [figma.variables.setBoundVariableForPaint(
  { type: 'SOLID', color: { r: 0, g: 0, b: 0 } },
  'color',
  colorVarId,
)];
```

### Spacing → padding / itemSpacing

```js
const spacingMVarId = figma.variables.getLocalVariables()
  .find(v => v.name === 'semantic/spacing/m').id;

node.setBoundVariable('paddingLeft',  spacingMVarId);
node.setBoundVariable('paddingRight', spacingMVarId);
node.setBoundVariable('paddingTop',   spacingMVarId);
node.setBoundVariable('paddingBottom', spacingMVarId);
node.setBoundVariable('itemSpacing',  spacingSVarId);
```

### Radius → cornerRadius

```js
const radiusLVarId = figma.variables.getLocalVariables()
  .find(v => v.name === 'semantic/radius/l').id;

node.setBoundVariable('topLeftRadius', radiusLVarId);
node.setBoundVariable('topRightRadius', radiusLVarId);
node.setBoundVariable('bottomLeftRadius', radiusLVarId);
node.setBoundVariable('bottomRightRadius', radiusLVarId);
// (cornerRadius itself is a shorthand; bind the four corners individually
// for full Variable Alias coverage)
```

### Typography → text style (preferred)

```js
// Registered text styles, created by push-system from semantic.typography.*
const styles = await figma.getLocalTextStylesAsync();
const headingMStyle = styles.find(s => s.name === 'semantic/typography/heading-m');
textNode.textStyleId = headingMStyle.id;
```

If a per-property binding is required (rare — only when a node mixes
two typography tokens in one string):

```js
const fontSizeMVarId = figma.variables.getLocalVariables()
  .find(v => v.name === 'semantic/typography/size/m').id;
textNode.setBoundVariable('fontSize', fontSizeMVarId);
```

### Effect → shadow style

```js
// Shadows are effect styles, not variables (DTCG $type: shadow
// doesn't map to a Figma variable type)
const effectStyles = await figma.getLocalEffectStylesAsync();
const shadowSm = effectStyles.find(s => s.name === 'semantic/shadow/sm');
node.effectStyleId = shadowSm.id;
```

## Mandatory post-build audit

After every Figma write batch (component creation, screen frame
build, push-system component push), run this audit on the
newly-created or modified nodes:

```js
function auditNode(node) {
  const violations = [];

  // Color properties
  if (node.fills && Array.isArray(node.fills)) {
    node.fills.forEach((paint, i) => {
      if (paint.type === 'SOLID' && !paint.boundVariables?.color) {
        violations.push({ node: node.id, property: `fills[${i}]`, value: paint.color });
      }
    });
  }
  if (node.strokes && Array.isArray(node.strokes)) {
    node.strokes.forEach((paint, i) => {
      if (paint.type === 'SOLID' && !paint.boundVariables?.color) {
        violations.push({ node: node.id, property: `strokes[${i}]`, value: paint.color });
      }
    });
  }

  // Spacing properties (auto-layout only)
  if (node.layoutMode && node.layoutMode !== 'NONE') {
    const spacingProps = [
      'paddingTop', 'paddingRight', 'paddingBottom', 'paddingLeft',
      'itemSpacing', 'counterAxisSpacing',
    ];
    spacingProps.forEach(prop => {
      if (node[prop] != null && node[prop] !== 0) {
        const bound = node.boundVariables?.[prop];
        if (!bound) {
          violations.push({ node: node.id, property: prop, value: node[prop] });
        }
      }
    });
  }

  // Radius properties
  const radiusProps = [
    'topLeftRadius', 'topRightRadius', 'bottomLeftRadius', 'bottomRightRadius',
  ];
  radiusProps.forEach(prop => {
    if (node[prop] != null && node[prop] !== 0) {
      const bound = node.boundVariables?.[prop];
      if (!bound) {
        violations.push({ node: node.id, property: prop, value: node[prop] });
      }
    }
  });

  // Typography (text nodes only)
  if (node.type === 'TEXT') {
    if (!node.textStyleId || node.textStyleId === '') {
      // If no text style, every text property must be variable-bound
      const textProps = ['fontSize', 'lineHeight', 'letterSpacing'];
      textProps.forEach(prop => {
        if (!node.boundVariables?.[prop]) {
          violations.push({
            node: node.id,
            property: prop,
            value: node[prop],
            hint: 'use textStyleId pointing at a registered text style',
          });
        }
      });
    }
  }

  // Effects (shadows must be style-bound, not inline)
  if (node.effects && node.effects.length > 0) {
    if (!node.effectStyleId || node.effectStyleId === '') {
      violations.push({
        node: node.id,
        property: 'effects',
        hint: 'use effectStyleId pointing at a registered shadow style',
      });
    }
  }

  // Recurse into children
  if (node.children) {
    node.children.forEach(child => violations.push(...auditNode(child)));
  }

  return violations;
}

// Run on the just-created subtree
const violations = auditNode(newlyCreatedNode);
return violations;
```

Return the violations list to the caller. **If non-empty, halt the
workflow.** Surface each violation as:

```
Token-binding violation
─────────────────────────
Node:     <node-id> ("<node name>")
Property: paddingLeft
Value:    16 (raw)
Resolution required: bind to an existing semantic.spacing.* variable,
                     or add a new token via the token-gap flow.
```

Loop the user through resolution per violation. Do NOT proceed with
later workflow steps (manifest write, validators, etc.) while
violations remain.

## Loading + invocation contract

Every workflow that calls `use_figma` to write nodes MUST:

1. **Load this reference** at workflow start (already-loaded files
   list: shared/figma-token-binding.md).
2. **Resolve all required variable IDs upfront** before any `use_figma`
   call (see "Per-property binding recipes" above; pull from
   `figma.config.yaml.variables.collections[].tokens` map).
3. **Pass the variable IDs into the use_figma script** so every
   property gets bound at creation time, not patched after.
4. **Run the post-build audit** on the returned node tree as the
   final step of every Figma-write batch.
5. **Halt on any violation.** No "fix later" path.

This contract applies to:
- `atomize-component/workflow.md` Step 6 (Create the Figma component)
- `design-screen/workflow.md` Step 5 (Compose the screen Figma frame)
- `push-system/workflow.md` Steps 3–4 (Push variables + components)

## Failure modes

| Situation | Response |
|---|---|
| Required variable ID not yet resolvable (token doesn't exist as a variable) | Halt. Route to the appropriate token-creation flow (atomize-component Step 4, or surface to user). Do NOT continue with raw value. |
| Token exists in `tokens.json` but `push-system` hasn't pushed it to Figma yet | Halt. Surface: "Token X exists in code but not in Figma. Run push-system first OR push this single variable inline before continuing." |
| Audit finds raw values on a node the workflow didn't create (pre-existing drift) | Surface as a separate drift report; don't block the current workflow on pre-existing state, but record the drift for `sync` to handle. |
| Effect style required but `push-system` hasn't created shadow styles yet | Halt. Route to push-system's shadow-style creation step. |
| Width/height value doesn't have a token but the design needs that exact pixel size | Surface to user: "This dimension is not part of the system. Either add as `semantic.size.*` token OR confirm this is a one-off pixel value that won't propagate." Don't auto-decide. |

## Why this exists

Without this enforcement:
- Figma artifacts use the right tokens for *some* properties (the
  obvious ones: text color, primary background) and raw values for
  others (paddings, radii, secondary surfaces, etc.)
- A token rename or palette change only updates the bound properties;
  the raw-value properties silently drift
- Visual review can't catch the drift because the Figma artifact
  looks correct at creation time
- `sync` can detect raw values exist but can't auto-fix them — the
  agent has to manually re-bind dozens of properties per node

The enforcement prevents the entire failure mode at write time, which
is orders of magnitude cheaper than detecting + fixing it later.
