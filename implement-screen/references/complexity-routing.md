# Complexity Routing

Rules for when the router (`implement-screen/workflow.md` Step 3)
spawns a specialist vs. handles a node in the main agent.

## The cost-benefit

Spawning a specialist costs:
- One additional subagent context (~5–10k tokens + setup time)
- Coordination overhead during integration (Step 7)

Spawning a specialist is worth it when:
- The problem is dense enough to consume significant context in
  the main agent
- The failure mode is known to be common (gradients drift, motion
  is fragile)
- Fresh context will produce notably better output

**Don't route everything.** Simple screens with 1–2 button atoms,
some text, and a layout don't need any specialist. Only route when
the trigger conditions are met.

## Routing rules

Walk the in-memory frame tree from Step 2. For each rule, count
matches. Route to a specialist if the count exceeds the threshold.

### 1. gradient-pass

Triggered by ANY of:
- A `GRADIENT_LINEAR` or `GRADIENT_RADIAL` fill with ≥3 stops
- An angled linear gradient where the `transform` is non-default
- An overlay gradient (gradient stacked over another fill)
- A radial gradient with custom center position (not centered)
- A conic gradient (rare; surface as "may not render correctly in
  RN — recommend rasterizing")

Don't route for:
- A simple 2-stop vertical linear gradient (standard `LinearGradient`
  with two colors)
- A solid fill that happens to be inside a clipped frame
  (no gradient at all)

### 2. motion-pass

Triggered by ANY of:
- Figma `prototype` interactions with Smart Animate
- Annotations on nodes mentioning "animation", "transition",
  "spring", "fade", "slide"
- A node with `reaction` properties (Figma prototype actions)
- Component instances of known animated atoms (e.g., if the
  Skeleton or Spinner atom has motion built in, instances are NOT
  triggers — that motion is internal)

Don't route for:
- The `press` feedback baked into pressables (handled by the
  shared press-feedback contract)
- Static screens with no Figma motion specs

### 3. form-pass

Triggered by:
- ≥3 input nodes in the frame (Field, TextInput-shaped instances,
  Picker, etc.)
- Annotations mentioning "validation", "required", "submit", "error"
- A node with a `Submit` / `Save` / `Continue` button at the bottom
  with text inputs above

Don't route for:
- Single-input flows (login email entry, code entry)
- Read-only forms (showing data, not collecting it)
- Search bars (single input, no validation)

### 4. decompose-pass

Triggered by:
- ≥5 unique component-set instances (not counts; types)
- ≥3 distinct organisms in one screen
- Frame size suggesting many distinct sections (header + hero +
  list + footer + actions)

Don't route for:
- Lists of identical items (one repeated organism — the main agent
  handles that fine)
- Wizard / multi-step flows where each step is its own screen

## Multiple specialists firing — two-phase queue

The router builds a queue in TWO phases when decompose-pass is
triggered:

**Phase 1: decompose-pass alone** (if its trigger fires)

- Runs first, with the full frame tree as input
- Returns the chunk plan: `[{ name, nodes[], specialists_to_route_here[], ... }]`

**Phase 2: per-chunk specialists**

After decompose returns, the router REBUILDS the rest of the queue:

- Walks each chunk
- For each remaining specialist (gradient, motion, form): re-check
  triggers against the chunk's nodes only
- Queue a specialist call per chunk where its trigger still fires

This means: a gradient that was detected at the top-level becomes a
chunk-scoped invocation (`gradient-pass on chunk='header'`), and
specialists never run on the full frame after decompose has split it.

**If decompose-pass does NOT fire:**

The router queues specialists in any order (gradient, motion, form
have no inter-dependencies). They all receive the full frame as
scope.

| Specialist | Depends on | Phase |
|---|---|---|
| `decompose-pass` | none | 1 (sole occupant of phase 1) |
| `form-pass` | decompose's chunk plan IF decompose fired | 2 |
| `motion-pass` | decompose's chunk plan IF decompose fired | 2 |
| `gradient-pass` | decompose's chunk plan IF decompose fired | 2 |

## What counts as a "unique component type" (for decompose threshold)

Decompose-pass fires at "≥5 unique component types." A unique type
is one distinct `mainComponent.id` (the source component-set of an
INSTANCE), not the number of instances.

A screen with 12 `Button` instances + 1 `Card` + 1 `Avatar` = 3
unique types. A screen with 1 `Button` + 1 `Card` + 1 `Input` +
1 `Avatar` + 1 `Toast` + 1 `Badge` = 6 unique types → decompose
fires.

Text nodes, View frames, and image nodes (NOT component instances)
don't count toward the threshold. They're primitives.

## Specialist invocation pattern

For each specialist in the queue, the router prepares:

```
Specialist input:
  Specialist: gradient-pass
  Scope: nodes [123:456, 123:457] (the header background and overlay)
  Frame context:
    - Detected styling: stylesheet+theme
    - Detected animation: reanimated
    - LinearGradient lib: 'expo-linear-gradient'
  Tokens available (subset):
    - semantic.color.action.primary
    - primitive.color.coral.500
    - primitive.color.coral.300
    …
  Existing patterns in codebase:
    - components/organisms/OrganismA.tsx uses LinearGradient at line 145
```

The specialist returns:

```
Specialist output:
  JSX snippet: (string ready for integration)
  Imports needed: ['expo-linear-gradient']
  Tokens proposed: none (or list of new ones)
  Warnings: ['gradient angle was 92° in Figma but rounded to 90° for clean output']
  Confidence: high | medium | low
```

The main agent integrates the snippet in Step 7.

## Specialist memory across the queue

Each specialist runs in fresh context BUT they all read the same
`shared/` rules, so they share the design system vocabulary.

Specialists DO NOT see each other's outputs directly. The main
agent reconciles. Example: if `gradient-pass` proposes a new
`semantic.shadow.tooltip` and `form-pass` also proposes
`semantic.shadow.tooltip`, the main agent dedupes — one token
proposal, asked to the user once.

## When the router gets it wrong

Two failure modes:

1. **Over-routing** — router invokes a specialist for a trivial
   case. The specialist costs more than it saves.
2. **Under-routing** — router misses a hard case; main agent
   struggles and produces poor output.

Both are addressable via learnings:

- If a specialist runs but produces a trivial 5-line output and
  the main agent could've handled it: log a "raise threshold"
  learning. After enough hits, audit raises the threshold.
- If the main agent fails on a pattern that should've been routed:
  log a "lower threshold" learning. After enough hits, audit lowers.

The router improves over time.

## Decompose-pass invocation specifics

When `decompose-pass` is triggered, the main flow becomes:

```
1. Router queues decompose-pass FIRST
2. decompose-pass runs:
     - Receives the full frame tree
     - Returns: a list of chunks with bounding boxes + intents
       e.g., [{ name: 'header', nodes: [...] },
              { name: 'list', nodes: [...] },
              { name: 'footer', nodes: [...] }]
3. Router re-runs the other specialists per-chunk:
     - form-pass might fire only on the 'footer' chunk if it has a form
     - gradient-pass might fire only on the 'header' chunk
4. Each chunk gets generated independently:
     - The chunk's specialist outputs feed into a sub-generation
       pass for that chunk
     - The result is a JSX subtree
5. Main agent integrates: stitches chunks into the final screen
```

This is the most complex routing pattern. It's worth it for screens
with many distinct sections, where doing them all together would
mean the agent forgets the layout choices it made for chunk #1 by
the time it gets to chunk #5.
