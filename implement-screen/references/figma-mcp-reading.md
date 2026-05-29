# Figma MCP Reading Protocol

How the workflow reads Figma frames via the MCP server in Step 2
of `implement-screen/workflow.md`.

## The MCP read endpoint

The Figma MCP server (installed via the `figma` plugin) exposes
read operations on the file referenced by `figma.config.yaml.file.key`.
The relevant tools:

- `figma:figma-use` — runs Plugin API JS in the file context
  (CAN read; required for any structured read with custom logic)
- Direct MCP queries for frame metadata, variables, components,
  effects

Loading `figma:figma-use` is REQUIRED before calling the underlying
`use_figma` MCP tool. The skill's mandatory prerequisite chain:

1. Load `figma:figma-use`
2. Call `use_figma` with the file key + a Plugin API script

## The frame read script

When implementing a screen, the workflow runs a single Plugin API
script that fetches everything needed about the frame. Template:

```js
// Input: fileKey (the Figma file containing the frame), nodeId
//        (the frame to implement).
// Output: a structured representation of the frame.

const node = await figma.getNodeByIdAsync(INPUT_NODE_ID);
// Note: getNodeByIdAsync is required as of the 2024 Figma Plugin
// API; the sync version (getNodeById) is deprecated.
if (!node) return { error: 'node not found' };
if (!('children' in node)) return { error: 'node is not a container' };

function serializeNode(n, depth = 0) {
  const base = {
    id: n.id,
    name: n.name,
    type: n.type,
    visible: n.visible,
    locked: n.locked,
    depth,
  };

  if ('layoutMode' in n) base.layoutMode = n.layoutMode;
  if ('primaryAxisSizingMode' in n) base.primaryAxisSizingMode = n.primaryAxisSizingMode;
  if ('counterAxisSizingMode' in n) base.counterAxisSizingMode = n.counterAxisSizingMode;
  if ('primaryAxisAlignItems' in n) base.primaryAxisAlignItems = n.primaryAxisAlignItems;
  if ('counterAxisAlignItems' in n) base.counterAxisAlignItems = n.counterAxisAlignItems;
  if ('paddingTop' in n) base.padding = {
    top: n.paddingTop, right: n.paddingRight,
    bottom: n.paddingBottom, left: n.paddingLeft,
  };
  if ('itemSpacing' in n) base.itemSpacing = n.itemSpacing;
  if ('cornerRadius' in n) base.cornerRadius = n.cornerRadius;

  if ('fills' in n && Array.isArray(n.fills)) {
    base.fills = n.fills.map(f => serializeFill(f));
  }
  if ('strokes' in n && Array.isArray(n.strokes)) {
    base.strokes = n.strokes.map(s => serializeFill(s));
  }
  if ('effects' in n) base.effects = n.effects.map(e => serializeEffect(e));

  if (n.type === 'TEXT') {
    base.characters = n.characters;
    base.fontName = n.fontName;
    base.fontSize = n.fontSize;
    base.fontWeight = n.fontWeight;
    base.lineHeight = n.lineHeight;
    base.textAlignHorizontal = n.textAlignHorizontal;
    base.textAlignVertical = n.textAlignVertical;
  }

  if (n.type === 'INSTANCE') {
    base.mainComponent = n.mainComponent ? {
      id: n.mainComponent.id,
      name: n.mainComponent.name,
    } : null;
    base.componentProperties = n.componentProperties;
  }

  if ('boundVariables' in n) {
    base.boundVariables = n.boundVariables;
  }

  if (n.description) base.description = n.description;

  if ('children' in n) {
    base.children = n.children.map(c => serializeNode(c, depth + 1));
  }

  return base;
}

function serializeFill(f) {
  if (f.type === 'SOLID') return {
    type: 'SOLID',
    color: f.color,
    opacity: f.opacity,
    boundVariable: f.boundVariables?.color,
  };
  if (f.type.startsWith('GRADIENT_')) return {
    type: f.type,
    gradientStops: f.gradientStops,
    gradientTransform: f.gradientTransform,
  };
  if (f.type === 'IMAGE') return {
    type: 'IMAGE',
    imageHash: f.imageHash,
    scaleMode: f.scaleMode,
  };
  return f;
}

function serializeEffect(e) {
  return {
    type: e.type,
    color: e.color,
    offset: e.offset,
    radius: e.radius,
    spread: e.spread,
    visible: e.visible,
    blendMode: e.blendMode,
  };
}

return serializeNode(node);
```

The script returns a tree of nodes with everything the workflow
needs. The main agent walks this tree.

## What we read from the MCP server (no JS needed)

Some things come via direct MCP calls:

- **Variables in the file** — read once at workflow start; cached
- **Component sets** — to support resolving manifest mappings
- **File-level styles** (effect styles, text styles) — for color
  + typography resolution

## What we DON'T read

- **Page-level metadata** (we only care about the requested frame
  + its tree)
- **Comments / mentions / version history** (irrelevant to the
  generation task)
- **Image fills' actual bitmap data** (we only need image hashes
  + scaleMode; the consuming repo handles image asset linking
  separately)

## Reading bound variables

Every styled property in Figma can be bound to a variable. The
`boundVariables` field on each node tells us which properties are
bound:

```json
{
  "fills": [{ "type": "VARIABLE_ALIAS", "id": "<variableId>" }],
  "cornerRadius": { "type": "VARIABLE_ALIAS", "id": "<variableId>" },
  "paddingTop": { "type": "VARIABLE_ALIAS", "id": "<variableId>" }
}
```

The workflow resolves each `<variableId>` to a variable name
(e.g., `semantic/color/text/primary`) via a lookup in the cached
variables map, then converts to a code token path
(`semantic.color.text.primary`).

## Reading component instances

Component instances are the most important nodes — they map to
existing code components. For each `INSTANCE` node:

- `mainComponent.id` = the source component-set ID. Look it up in
  `*.component.yaml` manifests for resolution.
- `componentProperties` = the variant property values + slot
  overrides. Translate per `manifest-resolution.md`.
- Slot overrides appear as nested instance/text nodes inside the
  instance; resolve recursively.

## Caching

The workflow caches:
- The serialized frame tree (single read per workflow run)
- The variable lookup map (single read)
- The component-set lookup map (single read; size depends on file)

No incremental reads — the workflow is one big batch read followed
by all-in-memory processing.

## Failure modes

| Read fails | Behavior |
|---|---|
| File key invalid / permissions denied | Stop at Step 2. Tell user. |
| Node ID doesn't exist | Stop at Step 2. Tell user. |
| Frame is empty (no children) | Stop. Ask user to confirm this is the right node. |
| Frame is enormous (>500 nodes) | Warn before proceeding. Suggest decompose-pass will fire. |
| Plugin API script errors | Surface the error; ask user to retry (sometimes Figma transient errors). |
| Some bound variables don't resolve (deleted) | Continue but log violations; the variable will read as raw value. |

## Limits + best practices

- Don't run the Plugin API script multiple times per workflow.
  One big read.
- Don't traverse beyond the requested frame (its parent, the
  whole page, etc.). The user gave us a specific node; respect
  the scope.

## Node count caps

The serialize script enforces two limits to avoid blowing MCP
transport budgets:

1. **Depth cap: 8.** Children of nodes deeper than depth 8 are
   truncated. The truncated node carries a `_truncated_children_count`
   field. Practically: a screen's deepest meaningful node is rarely
   below depth 6 (Screen → ScrollView → Section → Card → Row →
   Item → Text). Depth 8+ is usually decorative nesting.

2. **Repeating-sibling cap: 5 + count.** When a parent has 6+
   children that all share the same `mainComponent.id` (a list of
   identical items), serialize the first 5 in full and replace the
   remainder with a `_repeating_children_count` marker. The main
   agent treats this as "render a list of N" and uses FlatList.

3. **Hard cap: 2000 total nodes.** If the serialized tree would
   exceed 2000 nodes after the above truncations, the script
   returns:

   ```json
   { "error": "frame too large", "node_count": <N>, "suggestion": "decompose the frame in Figma or select a sub-frame" }
   ```

   The workflow stops at Step 2 and asks the user to select a
   smaller sub-frame.

Implementation: the serialize function tracks a running counter as
it walks the tree. Once the counter hits 2000, it stops returning
deeper children for any remaining branches.
