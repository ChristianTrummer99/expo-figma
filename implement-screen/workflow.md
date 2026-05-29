# implement-screen workflow

The largest sub-workflow. Read a Figma frame, resolve every node to
existing components + tokens via manifests, generate working RN code
that uses the real library. Router → specialist architecture handles
complexity that exceeds a single-pass attempt.

This is the **Figma → code** half of the bidirectional pipeline. Its
inverse is `atomize-component` (atom/molecule/organism creation) and
`design-screen` (Figma composition). Both feed `implement-screen`
with the artifacts it needs.

## When to run

- User says: "implement this Figma screen", "build [Figma URL] in
  code", "code this design", "turn this frame into a working
  screen"
- After `push-system` has populated Figma with manifest-mapped
  components (so resolution actually works)

## Required preconditions

- `/design-system/tokens.json` exists
- `/design-system/figma.config.yaml` has a resolvable `file.key`
- Most components in `/components/` have manifests with
  `figma.node_id` populated (i.e., `push-system` has run)
- `figma:figma-use` skill available (for MCP reads)
- Repo's TypeScript compiler + ESLint are runnable
  (`tsc --noEmit`, `eslint`)

If preconditions fail, stop and direct user to fix. In particular,
manifests without `figma.node_id` mean push-system hasn't run and
the resolver will have to fall back to name-based matching, which
is unreliable.

### Peer-dependency probe

Read `<consuming-repo>/package.json`. Record which of these are
installed:

| Package | Used by |
|---|---|
| `expo-linear-gradient` | gradient-pass (LinearGradient) |
| `react-native-svg` | gradient-pass (radial/conic) |
| `react-native-reanimated` (v3+) | motion-pass |
| `react-native-gesture-handler` (v3+) | motion-pass (gestures) |
| `react-hook-form` | form-pass |
| `zod` and `@hookform/resolvers` | form-pass (schema validation) |

This map is passed to the router in Step 3. If a specialist would
fire but its dep is missing, the router pauses BEFORE invoking the
specialist and asks the user:

> motion-pass would fire on 3 nodes but `react-native-reanimated`
> isn't installed. Options:
>   (a) Install it now (`npx expo install react-native-reanimated`)
>   (b) Skip motion-pass — animations will be omitted from the
>       generated code
>   (c) Cancel this workflow

This prevents emitting unimportable code.

## What this workflow produces

When done, the consuming repo has:

1. A new screen file at `app/<screen-path>.tsx` (Expo router) or
   wherever the user directs
2. **Possibly** new shared components in `/components/<tier>/`
   (only with explicit user approval at the rule-of-three checkpoint)
3. **Possibly** new tokens added via the atomize-component flow
   (interactive — user approves each)
4. Updated `*.component.yaml` manifests for any touched components
5. Validators all green

## Loads (in this order)

1. `shared/design-system-contract.md`
2. `shared/token-format.md`
3. `shared/naming-conventions.md`
4. `shared/atomic-structure.md`
5. `shared/reuse-heuristic.md`
6. `implement-screen/references/figma-mcp-reading.md` (Step 2)
7. `implement-screen/references/complexity-routing.md` (Step 3)
8. `implement-screen/references/manifest-resolution.md` (Step 4)
9. `implement-screen/references/reuse-extraction.md` (Step 5)
10. `atomize-component/references/code-template-detection.md`
    (Step 7 — for matching repo conventions)
11. `atomize-component/references/code-generation-templates.md`
    (Step 7 — when new components are needed)
12. `implement-screen/specialists/*.md` (as routed by Step 3)

---

## Session state file

This workflow can recurse (Step 5 spawns `atomize-component` for missing
components) and can be interrupted (user cancellation, validator
failure, IDE crash). To survive interruptions, the workflow persists
its state at:

```
<consuming-repo>/.expo-figma/session.json
```

Schema:

```json
{
  "workflow": "implement-screen",
  "started_at": "<ISO>",
  "input": { "figma_file_key": "...", "figma_node_id": "..." },
  "output_target": "app/...",
  "state": "step-2-frame-read | step-4-resolution | step-5-extraction | step-7-generation | step-8-validation | complete | failed",
  "frame_tree_snapshot": "<path to cached frame.json>",
  "resolution_table_snapshot": "<path>",
  "extraction_decisions": [ /* user choices from Step 5 */ ],
  "specialist_outputs": { "gradient-pass-<nodeId>": {...}, ... },
  "files_written": [ /* for rollback */ ],
  "recursive_stack": [ /* atomize-component invocations in flight */ ]
}
```

The workflow writes to this file at every major state transition. On
re-invocation against the same Figma node, it offers to resume
(`step-7-generation in progress; resume? / restart? / discard`).

If a recursive `atomize-component` invocation cancels or fails, the
parent `implement-screen` reads its own session file to know what was
in flight; surfaces the partial state and asks the user what to do
(skip the missing component / inline / abort the parent).

## Step 0 — Preconditions + parse input

Verify preconditions. Then parse the user's input:

- **Figma URL** — extract file key + node ID from a URL like
  `https://www.figma.com/file/<key>/<name>?node-id=<id>`
- **Node ID alone** — combine with `figma.config.yaml.file.key`
- **Frame name** — search Figma for a frame matching the name
  (slower; surface ambiguity if multiple matches)
- **No input** — ask the user

Verify the node resolves via MCP before proceeding. If not (file
permissions, deleted node, etc.), surface clearly.

## Step 1 — Detect output target

Where does the generated code go? Three patterns:

| User said… | Output path |
|---|---|
| "code this for the settings screen" | `app/settings.tsx` (or `app/(tabs)/settings.tsx` if there's a route group) |
| "implement this as the feature detail screen" | `app/feature-a/[id].tsx` (parametric route) |
| "build this screen" (ambiguous) | Ask: where should this go in `/app/`? |

Detect existing screens with similar names; warn before overwriting:

> A screen already exists at `app/settings.tsx`. Replace it, or
> write to a different path?

Persist the chosen output path in the session.

## Step 2 — Read the Figma frame

Load `implement-screen/references/figma-mcp-reading.md` for the
MCP read protocol. Brief:

Use the Figma MCP server (read mode) to fetch:

1. **Frame metadata** — name, dimensions, auto-layout properties
2. **Component instances** — every nested component-set instance,
   with variant property values
3. **Text nodes** — text content, fontFamily, fontSize, fontWeight,
   lineHeight, color (with variable references)
4. **Vector / image nodes** — frames, ellipses, rectangles, images
5. **Effects** — drop shadows, blurs, inner shadows
6. **Fills** — solid colors (with variable references), gradients
7. **Annotations** — any node descriptions (a11y notes, behavior)
8. **Layout** — auto-layout direction, padding, gap, alignment

Build an in-memory tree representation of the frame. **Do not
write any code yet** — Steps 3–6 plan, Steps 7+ generate.

## Step 3 — Analyze + classify complexity (the router)

Load `implement-screen/references/complexity-routing.md`. Walk the
in-memory tree and classify:

| Trigger | Specialist invoked |
|---|---|
| Multi-stop gradient (≥3 stops) OR angled gradient | `specialists/gradient-pass.md` |
| Animation/motion annotation OR Smart Animate transition | `specialists/motion-pass.md` |
| Form with 3+ inputs OR validation states | `specialists/form-pass.md` |
| Screen contains >5 unique component types | `specialists/decompose-pass.md` |
| Multi-stop radial gradient with custom positioning | `specialists/gradient-pass.md` (escalated) |

Multiple flags can fire simultaneously. The router builds a
specialist queue. If no specialists fire, the main agent generates
the screen end-to-end in Step 7.

Print the routing plan to the user:

```
Routing analysis:
  Total nodes: 142
  Unique component types: 8 → no decompose-pass needed
  Gradients detected: 1 (3-stop linear) → gradient-pass queued
  Motion annotations: 0 → no motion-pass
  Form fields: 5 with validation → form-pass queued
  Specialists active: 2 (gradient + form)

Proceeding to manifest resolution…
```

## Step 4 — Resolve Figma nodes to manifests

Load `implement-screen/references/manifest-resolution.md`. Brief:

For every component instance in the frame:

1. **Primary match: by node ID.** Walk every `*.component.yaml`;
   if `figma.node_id` matches the instance's `mainComponent.id`,
   it's a hit. Record the import path and prop mapping.

2. **Fallback: by name.** If no node-ID match, match by component
   name (e.g., Figma instance is `Button` → look for a
   `Button.component.yaml`). Surface as a low-confidence match.

3. **No match.** The Figma instance has no corresponding code
   component. Categorize:
   - Existing-but-unmapped: code exists, manifest missing → ask
     user whether to generate a manifest now (defer to
     `expo-figma:setup`)
   - Genuinely new: no equivalent in code → flag for the reuse
     extraction step (Step 5)

For text nodes:
- Match the font properties to a `TextStyles.*` token where
  possible
- If no exact match: surface the mismatch; offer to add a new
  text style token via the atomize-component token flow

For fills, strokes, padding, radius:
- Match Figma variables to `tokens.json` paths
- If the Figma node has a raw value (not a variable), surface it
  as a contract violation in the Figma file — log to `learnings/`

Build a **resolution table**:

```
Node ID          Type                Resolution
─────────────    ─────────────────   ───────────────────────────
123:456          ComponentInstance   Button (atoms/Button.tsx)
                                       props: variant=primary,
                                              disabled=false
123:457          ComponentInstance   OrganismA (organisms/...)
123:458          TextNode            TextStyles.titleM, color: text.primary
123:459          FillSpec            semantic.color.surface.background
123:460          ComponentInstance   ??? (no match — flag for reuse)
…
```

## Step 5 — Reuse extraction analysis

Load `implement-screen/references/reuse-extraction.md`. Walk the
resolution table to find patterns:

1. **3+ identical structures** — if the same composition of nodes
   appears 3+ times in this screen alone OR appears here + 2+ times
   in existing screens → reuse candidate
2. **Cross-component pattern detection** — scan
   `/components/**/*.tsx` for the same JSX shape; if found, this
   isn't a new pattern, it's existing-but-not-yet-componentized

For each candidate, propose to user (per `shared/reuse-heuristic.md`):

```
Detected reuse candidates in this screen:

  ⚠️  PartnerRow (Avatar + Text + StatusBadge)
        4 instances on THIS screen
        Also seen 2x in OrganismA.tsx
        TOTAL: 6 use sites → rule of three triggered
        Suggested: extract as molecule at components/molecules/PartnerRow.tsx
        Variants: {selected: boolean}
        Slots: {avatar, name, statusBadge}

  Extract? (yes / inline / cancel)
```

Three user paths:

- **Extract** — branches into a recursive `atomize-component`
  flow for this new molecule, then returns here with the molecule
  available
- **Inline** — record the inlining; the screen file will have the
  pattern repeated; log to learnings for future audit
- **Cancel the whole workflow** — exit cleanly

**Never auto-extract.** Always ask, even if the rule of three is
strongly satisfied.

## Step 6 — Plan the output

Build the generation plan:

```
Output plan:
  Target file: app/feature-a/[id].tsx
  Composing:
    - MoleculeB (organism, existing)
    - PartnerRow (molecule, will extract — user approved Step 5)
    - ReactionBar (molecule, existing)
    - ChatMessage (organism, existing, list)
  New tokens needed: 0
  New components proposed: 1 (PartnerRow)
  Specialist passes: gradient-pass for the header gradient

  Generation order:
    1. Run atomize-component for PartnerRow (recursive)
    2. Run gradient-pass for the header gradient
    3. Run form-pass for the message input form
    4. Main agent assembles the screen using these outputs

Proceed? (yes / select-passes / cancel)
```

User reviews and approves. They can deselect specialist passes
(risk: the main agent handles those parts, potentially worse).

## Step 7 — Generate

### Specialist invocation contract

A "specialist run" is mechanically: spawn a subagent via the Task
tool with these constraints:

- **Loaded context (the only files the subagent reads):**
  - The specialist's own `.md` (e.g.,
    `implement-screen/specialists/gradient-pass.md`)
  - `shared/token-format.md`, `shared/naming-conventions.md`
  - The session's `code-template-detection` output (passed inline,
    not as a file)
- **Input payload (passed via the Task prompt, JSON-shaped):**
  - The specific Figma nodes in scope
  - The session's resolved token vocabulary (the actual names the
    consuming repo uses — `colors.<x>`, `tokens.<x>`, etc., NOT
    the default names)
  - Existing code patterns relevant to this specialist
  - The peer-dep probe result
- **Output (subagent returns a JSON object matching the unified
  schema below):**
  - No file writes by the subagent — it returns code as strings
  - The main agent integrates everything

This isolation is what gives the specialist fresh attention budget.
If the subagent tries to read other files, the main agent ignores
the read and treats the run as scope-violating (logs a learning).

### Unified specialist output schema

Every specialist returns:

```json
{
  "for_nodes": ["123:456", ...],
  "jsx_snippet": "string — JSX ready to splice into the screen",
  "hooks_block": "string — code to insert in the component body BEFORE return (useState, useSharedValue, useEffect, etc.). Empty string if none.",
  "imports_needed": [
    { "from": "expo-linear-gradient", "named": ["LinearGradient"], "default": null },
    ...
  ],
  "styles_addition": {
    "<unique-key>": { /* StyleSheet object */ }
  },
  "tokens_proposed": [
    { "path": "primitive.X.Y", "value": "...", "type": "color|dimension|..." }
  ],
  "warnings": ["string", ...],
  "confidence": "high|medium|low"
}
```

The `<unique-key>` in `styles_addition` MUST include the specialist
name + a discriminator (e.g., `gradient_<nodeId>` or
`motionContainer_<nodeId>`) to avoid collisions when multiple
gradients/motions are present.

### Integration step

After all specialists return:

1. **Reconcile token proposals:** if two specialists propose
   tokens with the same value but different names, surface to the
   user as ONE proposal (not two). If same name but different
   values, surface as a conflict.
2. **Reconcile import paths:** dedupe.
3. **Compose the final file:**
   - Imports at top (RN, then external, then `@/design-system`,
     then `@/components/*`, then specialist-supplied imports)
   - Schema / types
   - Component function declaration
   - All `hooks_block` content (from all specialists, in queue
     order)
   - Return JSX assembled from chunk subtrees (per
     decompose's `integration_strategy`) or main agent's layout
   - `StyleSheet.create` containing the merged `styles_addition`
     entries + main-agent style additions
4. **Route any new token proposals** through `atomize-component`'s
   interactive token-creation flow BEFORE writing the screen file.

Specialists DO NOT receive each other's outputs. The main agent
reconciles. Specialists also DO NOT modify the Figma file — only
the implement-screen main agent can do that (and even then, only
via atomize-component recursion when a new component is approved).

Specialists receive:
- The subset of Figma nodes they handle
- The resolution table entries relevant to their scope
- The detected code conventions from
  `atomize-component/references/code-template-detection.md`

Specialists return:
- JSX snippets ready for integration
- Any new imports needed
- Any tokens proposed (which get routed back through the design-
  component token flow)
- Any concerns / warnings

The main agent then **integrates**:
- Combines specialist outputs into a single screen file
- Reconciles duplicate proposals (e.g., two specialists propose
  similar new components — collapse to one)
- Resolves import order
- Applies the screen-level layout (auto-layout from Figma →
  flex/gap structure)
- Adds standard screen scaffolding (SafeAreaView, headers, etc.)
  if the screen path is in `/app/`

Print the generated code to the user before writing:

> Generated `app/feature-a/[id].tsx` (348 lines):
>
> ```tsx
> // … full source …
> ```
>
> Write it? (yes / edit-section / cancel)

If "edit-section", let the user point at a section ("the header
gradient looks wrong"); re-run the relevant specialist with the
correction in context.

On approval, write the file.

## Step 7b — Idempotent re-run on the same Figma node

If the workflow was previously invoked on the same `figma_node_id`
AND the previous run completed (state: `complete`):

- The output file may already exist
- Some reuse extractions may have already happened
- Manifests for any extracted components exist

Re-run behavior:

1. Read the session file from a prior run if present
2. Re-fetch the Figma frame (may have changed)
3. Re-resolve nodes — extracted components from the prior run now
   match by manifest, so they don't appear as new reuse candidates
4. Diff the prior generation against the new resolution:
   - Same components used → no proposal changes
   - New nodes appeared → new reuse candidates surface
   - Tokens changed → re-propose if affected
5. Show the user the diff before regenerating:

   > Re-running implement-screen on feature-a/[id].
   > Last run: 2 days ago.
   > Changes since: 3 new nodes added in Figma; 1 token renamed.
   > Regenerate the whole file, or apply only the diff?

Default behavior: ask. Never silently overwrite a file that was
edited by hand since the last run (detect via state_hash on the
screen file — record it in the session file).

## Step 8 — Validate

Run validators from `scripts/validators/`:

- `manifest-consistency` (sanity check)
- `figma-variable-coverage` (any new tokens are registered)
- `atomic-placement` (the new screen's imports respect tier
  ordering — screens can import from any tier)
- `no-hex-outside-design-system` (no hex literals leaked)
- `accessibility` (every pressable has role + label)
- `typescript-passes` (`tsc --noEmit`)
- `eslint-passes` (`eslint`)

### Rollback semantics

If validators fail AND retry-once also fails AND the user picks
"roll back":

1. Read `files_written` from the session file
2. For each entry:
   - If created by this run → delete
   - If modified by this run → restore from the session's pre-run
     snapshot (the workflow takes snapshots before writing for
     exactly this reason)
3. For any extracted components (recursive atomize-component
   completions during Step 5):
   - These created Figma nodes + code files + manifests + tokens.json
     entries
   - Rollback walks the atomize-component's session record to
     reverse: delete code, delete manifest, delete Figma node (via
     use_figma), revert tokens.json
4. Update `figma.config.yaml.components.entries` to remove any
   rolled-back components
5. Mark session state as `rolled-back`; don't re-run automatically

If the user picks "leave the failure state" instead: leave files as
written, log the failure in `learnings/`, mark session as `failed-
unresolved`. User fixes manually and re-runs the validators via
`audit`.

**On failure of any validator:**

1. Capture the failure as a structured learning:

   ```yaml
   ---
   trigger: 'when generating screen code with complex gradients'
   failure: 'gradient angle was 90° but should be 135°; specialist misread Figma rotation property'
   rule: 'gradient-pass must check transform.rotation before deriving angle'
   seen: 1
   first_seen: <date>
   ---
   ## Context
   …
   ```

   Save to `learnings/<date>-<slug>.md`.

2. **Retry once.** Load the learning into the context. Re-run the
   relevant specialist (or main agent for non-specialist failures).
   If retry succeeds, the learning's `seen` count tracks.

3. **If retry fails too:** surface the failure to the user with
   specific guidance ("the gradient on line 124 doesn't match; can
   you adjust manually or describe what should change?"). Don't
   keep retrying.

## Step 9 — Update manifests for touched components

If Step 5 extracted any new shared components: their manifests
already exist (created by the recursive atomize-component flow).

If Step 7 changed a touched component (rare — implement-screen
shouldn't modify shared components — see "What this does NOT do"
below): update the touched component's manifest with new
`state_hash.code`.

Template promotion is NOT part of this workflow — that's the domain
of `design-screen` (Phase 3.5). If the workflow generated a layout
that the user later wants to reuse, they invoke `design-screen` to
extract it.

## Step 10 — Final report

```
implement-screen complete: feature-a/[id].tsx

Created:
  ✅ app/feature-a/[id].tsx (348 lines)
  ✅ components/molecules/PartnerRow.tsx (extracted)
  ✅ components/molecules/PartnerRow.component.yaml
  ✅ 1 new Figma component pushed (PartnerRow)

Reused (no changes):
  - components/organisms/MoleculeB.tsx (3 instances)
  - components/molecules/ReactionBar.tsx
  - components/organisms/ChatMessage.tsx

Tokens used:
  - 24 existing tokens
  - 0 new (no missing tokens detected)

Specialist passes:
  ✅ gradient-pass (header background, 3-stop linear)
  ✅ form-pass (message input, 1 field with submit)

Validators:
  ✅ manifest-consistency
  ✅ figma-variable-coverage
  ✅ atomic-placement
  ✅ no-hex-outside-design-system
  ✅ accessibility
  ✅ tsc --noEmit
  ✅ eslint

Next steps:
  - Test the screen on a device
  - Adjust visual in Figma if needed; run expo-figma:sync
  - Use expo-figma:design-screen to update the Figma version
    if you make code-side changes
```

## Failure modes

| If… | Then… |
|---|---|
| Preconditions fail | Stop at Step 0. Direct to setup + push-system. |
| Figma node doesn't resolve | Stop at Step 2. Tell user (file moved? permissions?). |
| Manifest resolution has many fallback matches | Surface as low-confidence; ask user to confirm or defer until push-system runs |
| Reuse extraction proposes 5+ new components in one screen | Pause. Ask user whether to defer extractions (this screen will inline) — too many new components in one run = scope creep |
| Specialist fails | Capture learning, retry once with learning in context. If still fails: ask user to override or skip that specialist |
| Validators all green but the screen visually doesn't match Figma | The user sees this; can ask for a fix-up pass. This workflow doesn't render-compare. |
| User cancels mid-flow | Roll back the screen file write IF it happened. Specialist outputs persist in session memory for resume. |
| Cycle: specialist proposes a new token that another specialist already proposed under a different name | Integration step reconciles: ask user which name wins, then propagate |

## What this workflow does NOT do

- Does NOT modify existing shared components. If a Figma frame
  shows a shared component (e.g., `Button`) styled differently
  than the code Button, that's drift → surface as a `sync` concern,
  not a `implement-screen` action.
- Does NOT pixel-match. Visual fidelity comes from designers
  iterating in Figma + the manifest-resolved components rendering
  according to their props. This workflow doesn't take a Figma
  screenshot and try to recreate it.
- Does NOT skip the manifest-resolver. If you have no manifests
  (i.e., push-system hasn't run), this workflow will pause and
  direct you to run setup + push-system first.
- Does NOT silently extract reuse candidates. Always asks.
- Does NOT auto-create tokens. Routes through atomize-component's
  interactive flow for any missing tokens.

## Why router → specialist

A single agent generating a full screen in one go runs out of
attention budget on the hard bits (gradients, motion, forms). By
the time it's writing the gradient code, it's full of layout
decisions and rushes through. Specialists fix this:

- **Fresh context.** The specialist sees ONLY its problem and its
  conventions reference. No noise.
- **Focused attention.** The specialist's prompt is purpose-built
  for the failure modes it handles.
- **Reusable expertise.** Each specialist is a sub-skill that
  improves over time via the learnings mechanism.
- **Self-improving.** When a specialist fails enough times in the
  same way, `audit` promotes the learning into the specialist's
  body, so the next invocation is better.

The cost is orchestration overhead (more tokens, more latency).
Worth it for screens with hard parts. For simple screens, the
router invokes zero specialists and the main agent handles
everything.

## Why this is the largest workflow

`implement-screen` is the workflow that the bidirectional pipeline
exists for. It's the conversion that historically required a
designer + a developer + handoff. The workflow's complexity
reflects all the steps a human pair would do:

- Read Figma → understand the design intent
- Map design components to code components
- Decide what to extract vs. inline
- Generate the layout code
- Generate the interaction code
- Validate against the design system contract
- Iterate when something's off

Doing this in one prompt-and-response is unreliable. Doing it as a
structured workflow with checkpoints + specialists + learnings is
the bet of this whole skill.
