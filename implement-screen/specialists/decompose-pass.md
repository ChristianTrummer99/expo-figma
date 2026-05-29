# decompose-pass specialist

Sub-skill invoked by `implement-screen/workflow.md` Step 7 when
the router detects screens too complex for a single-pass main agent
generation (≥5 unique component types, ≥3 distinct organisms, or
many distinct sections).

Unlike the other specialists, decompose-pass produces NO JSX —
it produces a SECTIONING PLAN that other specialists and the main
agent then use.

## Shared files this specialist loads

When invoked, this specialist loads ONLY these `shared/` files
(plus its own `.md`):

- `shared/atomic-structure.md` — to identify natural sections
- `shared/naming-conventions.md` — to name chunks well

This specialist doesn't deal with tokens directly; it only needs
the structural rules.

## Why this is a specialist

Large screens with many distinct sections eat context fast. By
the time the agent gets to the last section, it has lost the
structural decisions it made for the first one (variable names,
spacing tokens chosen, prop names). Decomposing into chunks gives
each chunk fresh context and lets specialists focus narrowly.

## Inputs

```yaml
specialist: decompose-pass
scope:
  full_frame: { id: '123:000', tree: <full serialized frame tree> }
  resolution_table: <Step 4 output>
  routing_flags:
    - gradient-pass: pending  # would fire on a specific gradient
    - form-pass: pending      # would fire on the form section
context:
  styling: stylesheet+theme
  tokens_available: [...]
```

## Output

```yaml
output:
  chunks:
    - name: 'header'
      bounding_box: { x: 0, y: 0, width: 375, height: 240 }
      nodes: ['123:001', '123:002', '123:003']
      intent: 'screen-header with title, back button, action menu'
      specialists_routed: ['gradient-pass']
      depends_on: []

    - name: 'hero'
      bounding_box: { x: 0, y: 240, width: 375, height: 320 }
      nodes: ['123:010', '123:011', '123:012']
      intent: 'large featured content area with image + title + CTA'
      specialists_routed: []
      depends_on: []

    - name: 'list'
      bounding_box: { x: 0, y: 560, width: 375, height: 800 }
      nodes: ['123:020', '123:021', ...]
      intent: 'scrolling list of items'
      specialists_routed: []
      depends_on: []

    - name: 'footer-form'
      bounding_box: { x: 0, y: 1360, width: 375, height: 200 }
      nodes: ['123:030', '123:031', '123:032']
      intent: 'inline form for user input'
      specialists_routed: ['form-pass']
      depends_on: []

  integration_strategy: 'vertical-stack'  # how the chunks combine
  scroll_root: 'screen-level'             # where the ScrollView wraps
  warnings: []
  confidence: high
```

## Procedure

### 1. Identify natural section boundaries

Walk the frame tree looking for:

- **Auto-layout direction changes** — a horizontal section followed
  by a vertical one suggests a section boundary
- **Spacing gaps** — gaps of ≥24px (`Spacing.l`) between sibling
  frames suggest separation
- **Visual containers** — frames with backgrounds, borders, or
  shadows are usually sections
- **Headings** — text nodes with `TextStyles.titleL` or larger
  size often start sections
- **Form clusters** — input fields grouped together are one section
- **Repeated structures** — lists, grids, carousels are typically
  their own section

Common section vocabulary:

| Section name | What it usually contains |
|---|---|
| `header` | Title bar, back button, action icons |
| `hero` | Large featured content (image + title + CTA) |
| `tabs` | Tab bar |
| `list` | Scrolling list of items |
| `grid` | 2D grid of items |
| `form` | Input fields + submit button |
| `actions` | Bottom CTA bar or floating action button |
| `footer` | Secondary actions, legal text, copyright |
| `modal` | A sheet or modal overlay |

Name sections descriptively. The chunk name becomes a code
identifier (component name suffix or local variable) so picks like
`section1`, `block2` are bad.

### 2. Build the chunk graph

Each chunk has:

- A bounding box (relative to the parent frame)
- A list of Figma node IDs it contains
- An "intent" — a 1-line description of what it does
- Specialists to route to (if any apply to nodes in this chunk)
- Dependencies on other chunks (e.g., a "modal" chunk shown by
  the "main" chunk)

For most screens, chunks are siblings stacked vertically. For
overlay screens (sheets, modals), there's a nesting relationship.

### 3. Specialist re-routing

If gradient-pass / form-pass / motion-pass were flagged at the
top level, decompose them onto chunks:

- A gradient is in the `header` chunk → gradient-pass goes ONLY
  to `header`
- A form is in the `footer-form` chunk → form-pass goes ONLY to
  `footer-form`

This way, each specialist's input is small and focused.

### 4. Pick the integration strategy

How do the chunks combine in the final screen?

| Strategy | When |
|---|---|
| `vertical-stack` | Chunks stack top-to-bottom (most screens) |
| `tabbed` | Chunks are tab content; only one visible at a time |
| `modal-over-base` | A modal/sheet chunk overlays a base chunk |
| `master-detail` | Two chunks side-by-side (tablets/web only) |
| `wizard-steps` | Chunks are steps shown sequentially via state |

### 5. Pick the scroll root

Where does scrolling happen?

- `screen-level` — one outer `ScrollView` wraps all chunks (most
  common)
- `chunk-level` — chunks have their own `FlatList`s; outer screen
  is fixed
- `none` — content fits on one viewport (rare; e.g. splash screens)

For RN performance:
- Prefer `FlatList`/`SectionList` over `ScrollView` for long lists
- One `ScrollView` containing a `FlatList` is an anti-pattern
  (warn and recommend converting)

### 6. Confidence calibration

- **High** — clear visual boundaries, ≤6 chunks, no complex
  overlays
- **Medium** — 7–10 chunks, some boundaries are subjective
- **Low** — overlapping sections, ambiguous nesting, complex
  modal flows — surface for user review

## What decompose-pass does NOT do

- Does NOT generate JSX. Other passes + main agent do that.
- Does NOT decide WHICH components from the manifest to use
  (resolution happens in Step 4 before decomposition).
- Does NOT extract new shared components (that's reuse-extraction
  in Step 5).
- Does NOT modify the Figma frame.

## Codified pitfalls

### Pitfall 1: over-decomposition

Splitting a simple screen into 8 chunks is worse than not
decomposing at all. Threshold: don't decompose into more chunks
than there are distinct organisms + 2 (for header + footer).
A screen with 4 organisms → at most 6 chunks.

### Pitfall 2: missing the scroll root

If decompose puts a `FlatList` inside a `ScrollView`, the
generated code will warn at runtime. Always pick a single scroll
root unless the design intentionally has nested scrolling
(rare; usually a design bug).

### Pitfall 3: chunk name collisions

Two chunks both named `list` (e.g., a recent-items list and a
favorites list) → integration breaks. Disambiguate (`recentList`,
`favoritesList`).

### Pitfall 4: hidden cross-chunk deps

A chunk might depend on state from another chunk (e.g., the
footer button is disabled until the form has valid input). The
decomposition plan must record these deps so integration can
hoist state to the screen level.

### Pitfall 5: pass coordination

If gradient-pass runs on `header` and motion-pass runs on `header`
(rare but possible — a header with an animated gradient), the
two specialists produce conflicting JSX for the same node. The
main agent has to reconcile. Decompose-pass should flag this:

> ⚠️ Multiple specialists routed to chunk 'header':
>    - gradient-pass (3-stop gradient)
>    - motion-pass (animated reveal on scroll)
>    Integration may require coordination.

## When NOT to spawn

Router doesn't fire decompose-pass for:

- Screens with ≤5 unique component types
- Screens with one dominant organism + minimal chrome
- Lists of identical items (one repeated organism)
- Wizard steps (each step is its own screen)

## Output handoff

The main agent receives the decomposition plan and:

1. Runs each chunk's specialists with chunk-scoped inputs
2. Each chunk produces its own JSX subtree
3. Main agent stitches subtrees per `integration_strategy`
4. Common imports are deduplicated
5. Cross-chunk state is hoisted to the screen level
6. The final screen file emerges as a single coherent component

Without decompose-pass, all this would happen in one giant context
window — and the agent would forget the early choices by the end.
With it, each chunk gets its own fresh attention budget.
