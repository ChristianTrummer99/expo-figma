# atomize-component workflow

Interactive AI ↔ Figma ↔ code workflow for producing atomic components.
Two distinct input cases share one output pipeline:

- **Refactor an existing non-atomic component** (`--from <existing>.tsx`)
  into one or more extracted atoms. The source is read, candidate atoms
  identified, user approves the extraction plan, each atom built per
  the inner pipeline, and (in `full` mode) the source `.tsx` is
  refactored to import the new atoms.
- **Design a brand-new atom from scratch** (`--new <Name>`). No source
  to refactor — atom comes from a spec ("design a Tooltip atom") and
  flows through the inner pipeline once.

The defining characteristic: **interactive**. The workflow pauses to
ask about missing tokens, ambiguous classifications, composition
decisions, and (in `--from`) extraction choices. Never auto-creates
tokens, atoms, or refactors without explicit user approval.

## Modes — two orthogonal axes

The workflow has **two mode axes**: input source + output completeness.

### Input axis — where do atoms come from?

| Input mode | Selected when | Behavior |
|---|---|---|
| `--from <path>` | Caller passes an existing `.tsx` file path | Read source → identify candidate atoms inside → user picks which to extract → loop the inner pipeline once per extracted atom → (full mode only) refactor source to consume the new atoms |
| `--new <Name>` (default) | Caller passes a name or a "design X" spec | Run the inner pipeline once for that single atom; no source involved |

### Output axis — what gets written?

| Output mode | Produces | When to use |
|---|---|---|
| `full` (default) | Figma component(s) + `<Name>.tsx` file(s) + complete manifest(s); (`--from`) refactored source | Standalone atomization — the user is finishing the work in one session |
| `figma-only` | Figma component(s) + manifest **stub(s)** (`code.path: null`, `status: 'pending: implement-screen'`); **no code writes**, no source refactor | Batch atomization ahead of code generation — typical of SKILL.md Chain A, where `implement-screen` finalizes everything later |

### The four combinations

| Combo | Use case |
|---|---|
| `--new` + `full` | "Design a Tooltip atom" — standalone new-atom session |
| `--new` + `figma-only` | Mid-chain: a screen needs a Toast atom that doesn't exist anywhere; build it in Figma now, defer code to `implement-screen` |
| `--from` + `full` | "Atomize OrganismA.tsx" — refactor existing component into atoms in one session |
| `--from` + `figma-only` | Chain A: atomize an existing non-atomic component during a feature build; `implement-screen` later generates atom code + refactors the source |

In `figma-only`:
- Step 7 (code generation) is **skipped**
- Step 7.5 (source refactor — `--from` only) is **skipped**
- Step 8 (manifest write) writes a **stub**
- Step 9 validators skip code-side checks (tsc, ESLint, accessibility)

`implement-screen` later reads `figma-only` manifest stubs, generates
the `.tsx`, runs the code-side validators, updates the manifest, and
(if the manifest's `atomized_from.source` is set) performs the source
refactor. Nothing in `figma-only` bakes a decision `implement-screen`
can't refine.

If invoked without explicit modes, default to `--new` + `full`.

## When to run

- "Atomize this component" / "refactor [OrganismA].tsx into atoms" /
  "extract atoms from [X]" → `--from`
- "Design a [Tooltip] atom" / "create a [Card] molecule" / "add a new
  [thing] to my design system" / "I need a [component] for [purpose]"
  → `--new`
- From inside SKILL.md Chain A, invoked per missing atom by
  `design-screen` or the chain coordinator → mode determined by chain
  context (typically `figma-only`)
- After `setup` is stable (the consuming repo has the contract + Figma
  library to design INTO)

## Required preconditions

- `/design-system/tokens.json` exists (DTCG)
- `/design-system/figma.config.yaml` has a resolvable `file.key`
- At least one of `/components/{atoms,molecules,organisms,templates}/`
  exists (atomic structure is set up)
- `figma:figma-use`, `figma:figma-generate-library` skills available

If preconditions fail, stop and direct the user to run `setup` +
`push-system` first.

## Loads (in this order)

Always loaded:

1. `shared/design-system-contract.md`
2. `shared/token-format.md`
3. `shared/naming-conventions.md`
4. `shared/atomic-structure.md`
5. `shared/reuse-heuristic.md`
6. `shared/figma-plugin-pitfalls.md` (Step 6 — Figma writes)
7. `shared/figma-token-binding.md` (Step 6 — **MANDATORY** before any Figma write; defines the no-raw-values hard rule + per-property bind recipes + post-build audit gate)

Loaded as needed:

7. `atomize-component/references/atomic-classification-prompts.md`
   (Step 0 — when classification is ambiguous)
8. `atomize-component/references/visual-language-search.md`
   (`--new` Step 3 — finding inspiration for the new atom in existing
   app patterns)
9. `atomize-component/references/variant-property-design.md`
   (Step 3 — when planning variants)
10. `atomize-component/references/code-template-detection.md`
    (Step 6 — when generating code)
11. `atomize-component/references/code-generation-templates.md`
    (Step 7 — the actual templates)
12. `reorganize-components/references/sibling-detection.md`
    (`--from` Step 0a — knowing which co-located files belong to the source)
13. `reorganize-components/references/import-rewrite.md`
    (`--from` Step 7.5 — updating import paths after extraction)
14. `setup/references/manifest-generation.md` (Step 8 — manifest schema)

---

## Step 0 — Detect input mode and parse the request

Look at the invocation:

- If a file path is passed (`--from components/feature-a/OrganismA.tsx`,
  or the user said "atomize this file: ..."): set `input_mode = --from`
  and capture the path.
- Otherwise: set `input_mode = --new`.

### Step 0 (--new path) — Parse and classify the spec

The user said something like: "design a Tooltip atom" or "I need a
ChipGroup molecule that handles multi-select."

Extract:

| What | How |
|---|---|
| **Component name** | The first capitalized noun phrase in the request (e.g., `Tooltip`, `ChipGroup`, `EmptyState`) |
| **Atomic tier** | If user said it explicitly ("atom", "molecule", "organism", "template"), use that. Otherwise classify per `shared/atomic-structure.md` and `references/atomic-classification-prompts.md` |
| **Purpose / behavior** | The free-form description after the name |
| **Variants / states** | Anything in the request like "with selected/disabled states", "with primary/secondary variants" |
| **Slots / content** | Anything like "with a leading icon", "with custom children" |

If the name is ambiguous (e.g., "design a Card" — atom or molecule
or organism?), use `references/atomic-classification-prompts.md` to
ask the user a short, specific question. **Never guess on tier.**

Jump to Step 1 (single-atom mode — one trip through the inner pipeline).

### Step 0 (--from path) — Capture source + run extraction pre-flight

The user is asking to refactor an existing non-atomic component into
atoms. The pre-flight reads the file, identifies candidate atoms, and
secures user approval BEFORE the inner pipeline runs.

Run Steps 0a → 0b → 0c, then loop the inner pipeline (Steps 1–9) per
extracted atom, then run Step 7.5 (source refactor — full mode only),
then Step 10 (final report).

## Step 0a (--from only) — Read source + parse structure

Read the source `.tsx`. Capture:

- The exported component(s) and their props
- The full JSX tree (children + nested children)
- The styling cluster (StyleSheet.create block, NativeWind classes,
  or whichever pattern the file uses — see Step 2's detection)
- The imports (so the refactor in Step 7.5 knows what's already pulled in)
- Any co-located helpers (hooks, util functions) that move with the
  component or stay with the parent (per
  `reorganize-components/references/sibling-detection.md`)

Write a short structural summary into the session context. Example:

```
Source: components/feature-a/OrganismA.tsx
Exports: OrganismA (default)
Props: { entity: ExampleType, onPress?: () => void }
JSX tree:
  - View (container, padding 16, radius 12, bg=card)
    - View (header row, gap 8, flexDirection row, items center)
      - View (icon container, 32×32, bg=accent, radius 16)
        - Ionicons "<icon-name>" (24px, color=white)
      - Text (feature count, fontSize 24, weight bold)
    - View (footer row, marginTop 12)
      - Text ("<status label>", fontSize 14, color=textSecondary)
      - View (chevron container, marginLeft auto)
        - Ionicons "chevron-forward" (20px, color=textTertiary)
Styling: StyleSheet.create with 7 named entries
```

The structural summary feeds Step 0b's candidate identification.

## Step 0b (--from only) — Identify atom candidates

Walk the JSX tree and propose atom candidates. Heuristics:

| Signal | Candidate type |
|---|---|
| Repeated JSX pattern across siblings (≥2 identical-shape children) | Likely a reusable atom or molecule (a row, item, chip, etc.) |
| Self-contained subtree with its own styling cluster + visual identity (card, badge, pill, icon container) | Likely an atom or small molecule |
| Pressable wrapping a visual unit (`TouchableOpacity` + content) | Likely a button-style atom |
| Decorative shape with no logic (icon container, divider, dot) | Likely an atom |
| Layout wrapper that exists only to group siblings (a generic `<View flexDirection="row">`) | NOT a candidate — too generic |
| Tightly-coupled-to-parent-state subtree (reads many props/hooks from parent) | NOT a candidate — extracting would create awkward prop-drilling. Surface as "leave inline." |

For each candidate, generate:
- **Proposed name** (e.g., `AtomC`, `AtomD`)
- **Atomic tier** (atom / molecule / organism — using
  `shared/atomic-structure.md` rules)
- **Props it would expose** (everything it currently reads from parent
  scope becomes a prop)
- **Tokens it consumes** (extracted from the styling cluster)
- **Confidence** (`high` — clear standalone unit; `medium` — debatable;
  `low` — possibly too coupled)
- **Atomized_from snippet** — the JSX block + style entries that would
  become this atom

Skip candidates that:
- Are already an imported atom from `components/{atoms,molecules,...}/`
  (already atomized — show as "skip: already an atom")
- Would extract to a single-prop wrapper with no visual identity ("just
  a `<View padding 8>`")

## Step 0c (--from only) — Propose extraction plan + get user approval

Surface all candidates to the user as a single approval form:

```
atomize-component --from components/feature-a/OrganismA.tsx

I see 3 atom candidates in this file:

1. AtomC (atom, high confidence)
   - 32×32 circular tile with an icon
   - Props: { iconName?: string, accentColor?: string }
   - Tokens: semantic.color.accent, semantic.radius.full
   - JSX: lines 18–24 + styles iconTile/iconImage

2. MoleculeB (molecule, medium confidence)
   - Row combining AtomC + a bold count label
   - Props: { count: number, accentColor?: string }
   - Composes: AtomC (atom #1)
   - JSX: lines 16–28

3. AtomE (atom, low confidence — debatable)
   - 20px chevron-forward on the right side of a row
   - Props: { color?: string }
   - Tokens: semantic.color.textTertiary
   - JSX: lines 33–36 + styles chevronContainer/chevron
   - ⚠️  This is a small standalone visual but the parent already has
       a "tap target" pattern using it. Extracting may add ceremony
       without much reuse benefit. Consider leaving inline.

For each: [extract / rename / leave inline / cancel].

Or: extract all / extract high-confidence only / cancel.

After approval I'll loop atomize-component once per extracted atom,
then (full mode) refactor OrganismA.tsx to consume the new atoms.
```

User responds with a per-candidate decision (or a bulk action).
Capture the approved extraction plan; it drives the rest of the run.

If the user picks zero candidates: exit cleanly. Nothing extracted.

If the user wants to add a candidate the agent didn't propose (a JSX
block the heuristics missed): they can name a line range or describe
the block; the agent generates a candidate proposal for that and asks
again.

**Block until the plan is explicitly approved.**

Once approved, loop Steps 1–9 once per extracted atom (in
dependency order: atoms first, then molecules that compose them, then
organisms). The "Component name", "tier", "props", and "tokens"
captured in Step 0b become the inputs to each inner-loop iteration —
the agent does NOT re-ask the user for these in Step 0 (they're already
agreed).

## Step 1 — Check for existing component

Look for collisions before designing:

1. Walk `/components/**/*.component.yaml`. If a manifest with
   `name: <RequestedName>` exists: this is an EDIT, not a CREATE.
   Surface to user:

   > Tooltip already exists at `components/atoms/Tooltip.tsx`.
   > Did you want to:
   >   (a) Add a new variant to the existing Tooltip
   >   (b) Replace it
   >   (c) Create a differently-named component
   >   (d) Cancel

   - (a) → branch to the variant-addition path (see "Adding a
     variant" below)
   - (b) → confirm destructive intent, then proceed as if new
   - (c) → ask for the new name, restart Step 0
   - (d) → exit

2. Walk the Figma file (via MCP) for a component with the same
   name on the atomic page that matches the tier. If found but no
   matching manifest: this is a Figma-ahead-of-code state —
   surface and ask whether to import (build a manifest from the
   Figma node) or replace (start fresh).

3. If neither exists, proceed to Step 2.

## Step 2 — Detect the consuming repo's code conventions

Load `references/code-template-detection.md` to identify the repo's
styling pattern. Sample 2–3 existing components in the target
atomic folder to detect:

- Styling library: `StyleSheet.create` + `useTheme()` /
  NativeWind / Tamagui / styled-components
- Animation library: `Animated` (RN core) / `react-native-reanimated`
- Gesture library: `react-native-gesture-handler` / RN core /
  neither
- TypeScript or plain JS
- Default export pattern: `export function X` vs
  `const X = ...; export default X`

Record these in a session context so Step 6 (code generation) uses
matching patterns.

## Step 3 — Plan the composition

For the new component, propose:

1. **Variant matrix** — what variant properties does it need?
   Load `references/variant-property-design.md` for the rules. Each
   variant must be:
   - A user-facing visual or interactive distinction (not a content
     swap — that's a slot/prop)
   - Discrete (string union or boolean), not free-form
   - Necessary now (don't pre-build variants without a use case)

2. **Slots** — what content can be injected?
   - `children` if free-form
   - Named slots (`icon`, `leadingIcon`, `header`) for typed slots
   - Each slot in the manifest will become a Figma `figma_layer`

3. **Tokens needed** — list every token the component will consume:
   - Background colors, text colors, border colors
   - Spacing (padding, margins)
   - Border radius
   - Typography (fontSize, fontWeight, lineHeight)
   - Shadows
   - Motion (duration, easing) if animated

   For each token, decide whether it should reference an existing
   token or whether a new token is needed.

4. **Composition** (for molecules and organisms):
   - List every atom or molecule this component embeds
   - For molecules: which atoms?
   - For organisms: which atoms + molecules?
   - Mark which are existing (have manifests) vs. missing (don't
     exist yet)

Show the plan to the user before proceeding:

```
Design plan: Tooltip (atom)

Variants:
  - direction: top | right | bottom | left

Slots:
  - children (the tooltip body content) → figma_layer: Content

Tokens needed:
  ✅ Existing: semantic.color.surface.background
                semantic.color.text.primary
                semantic.spacing.m
                semantic.radius.medium
  ⚠️  Missing: semantic.shadow.tooltip
                semantic.color.surface.tooltip-arrow

Composition: none (atom — composes only RN primitives)

Proceed? (yes / edit / cancel)
```

User can edit anything in the plan before approving.

## Step 4 — Token gap resolution

For each missing token from Step 3, run the **interactive
token-creation flow**:

### Per-token loop

1. **Propose the token:**
   - Suggest a name (per `shared/naming-conventions.md`)
   - Suggest a value with reasoning
   - Suggest a tier (semantic preferred for component-consumable
     tokens; component-tier only for one-off needs)
   - Identify a primitive it might reference

   Example:
   > Missing: `semantic.shadow.tooltip`
   >
   > Suggested:
   >   - Value: `{ offsetX: 0, offsetY: 2, blur: 8, color: '#000000' }`
   >     with opacity 0.15
   >   - Tier: `semantic`
   >   - Primitive ref: would create a new
   >     `primitive.shadow.tooltip` if no existing primitive matches
   >
   > Reasoning: tooltips need a subtle elevation; existing
   > `primitive.shadow.medium` is too heavy. Approve as proposed,
   > edit the value, or rename?

2. **User decides:**
   - **Approve** → write to `tokens.json`, regen `tokens.ts`, push
     to Figma as variable
   - **Edit** → user provides a different name/value, then approve
   - **Use existing** → pick an existing token instead; replan
     Step 3 with the substitution
   - **Skip** → component will hardcode the value (CONTRACT
     VIOLATION — surface as a warning and record in `learnings/`)

3. **Apply the change immediately:**
   - Append to `tokens.json` in the right tier
   - Regenerate `tokens.ts` (use the template in
     `setup/references/token-migration.md`)
   - Load `figma:figma-use` and call the Figma Plugin API to:
     - Create the new variable in the right collection
     - Set its value (or alias to a primitive)
   - Append to `figma.config.yaml.variables.collections[].tokens`
     mapping
   - For shadows: create an effect style in Figma instead (per
     `push-system/references/variable-collections.md`)

4. **Validate after each token creation:**
   - Run `manifest-consistency` (sanity check)
   - Run `figma-variable-coverage` (the new token resolves in Figma)

Don't batch-approve tokens. Each one gets its own conversation
turn. The user controls the system's vocabulary.

## Step 5 — Composition gap resolution (molecules + organisms)

For each missing atom/molecule in the composition plan:

1. **Surface the gap:**

   > To build the `CommentCard` molecule, I need:
   >   ✅ Avatar (atom — exists)
   >   ✅ Text (atom — exists)
   >   ⚠️  TimestampBadge (atom — doesn't exist)
   >   ⚠️  ReactionBar (molecule — doesn't exist)
   >
   > Options:
   >   (a) Build TimestampBadge + ReactionBar first (I'll call
   >       atomize-component recursively for each)
   >   (b) You build them manually; come back to CommentCard later
   >   (c) Inline their structure into CommentCard (lose the
   >       reusability)
   >
   > What's the plan?

2. **Per user choice:**

   - **(a)** Recursive: for each missing piece, start a nested
     atomize-component session. Build atoms first, then molecules,
     then return to the current organism. Each recursive call is a
     full atomize-component flow (steps 0–10).
   - **(b)** Pause: print the list, exit cleanly. User runs
     atomize-component for each missing piece separately, then
     re-runs the original request.
   - **(c)** Inline: skip the missing-piece sub-build. Add a note
     in the manifest's `notes:` field that the inlined structure
     should be extracted later (and the inlined component will
     fail the reuse heuristic if it's used in 3+ places).

3. **For recursive builds**, track depth:
   - Allow up to 2 levels of recursion (atom → molecule →
     organism). Beyond that, surface as too-deep and pause.
   - Recursive builds inherit the current session's code-convention
     context (no re-detection at each level).

## Step 6 — Create the Figma component

Load `figma:figma-use` (mandatory prerequisite for `use_figma`) and
`figma:figma-generate-library` (provides Phase 3 component-creation
patterns).

> **Scope note.** `figma-generate-library` is designed for whole-system
> builds (Phases 0–4, 20–100+ calls). When adding a single component
> to an *already-populated* library (foundations, pages, atoms exist),
> you do NOT need Phases 0–2 of that workflow. Skip straight to its
> Phase 3 (component creation) patterns. The mental model:
> `figma-generate-library` teaches *how* to build components in Figma;
> this workflow's Step 6 tells you *which* component to build.

### Step 6a — Resolve variable IDs

To bind variables on the new component, you need their Figma IDs
(not just the token paths from `tokens.json`).

**Preferred path:** read from `figma.config.yaml.variables.collections[].tokens`
(token-path → variable-ID map). If `push-system` populated this
correctly, just look up each token path.

**Fallback path:** if `push-system` didn't cache per-variable IDs (only
collection counts), query Figma directly:

```js
const all = await figma.variables.getLocalVariablesAsync();
const found = all.find(v =>
  v.variableCollectionId === collectionId && v.name === 'semantic/color/primary'
);
return { id: found?.id };
```

Variable names follow `tokens.json` paths with `.` → `/`
(e.g., `semantic.color.primary` → `semantic/color/primary`). See the
`push-system` reference for the canonical name conversion.

> **TODO for push-system:** populate
> `figma.config.yaml.variables.collections[].tokens` with a
> token-path → variable-ID map per collection. Without it, every
> atomize-component invocation re-queries Figma.

### Step 6b — Load underlying fonts

If the new component uses any text styles created by `push-system`
(e.g., `text/titleS`, `text/bodyM`), the fonts those styles reference
must be loaded before any text mutation — **even when binding to the
style rather than setting font directly**. Skipping this throws
`Cannot write to node with unloaded font "<family> <style>"`.

```js
await figma.loadFontAsync({ family: 'Spline Sans', style: 'Bold' });
await figma.loadFontAsync({ family: 'Spline Sans', style: 'Medium' });
```

Discover available fonts/styles via
`await figma.listAvailableFontsAsync()` if unsure of the exact strings.

### Step 6c — Build the component

Now follow `figma-generate-library`'s Phase 3 patterns (component
creation): `createAutoLayout`, variable binding, text-style binding,
effect-style application, `combineAsVariants`, grid layout.

Pass into your script (read from session context + the resolved IDs):
- File key + target page ID (from `figma.config.yaml.pages.ids`)
- Component name (from Step 0)
- Variants (from Step 3)
- Slots (from Step 3)
- Variable IDs (from Step 6a)
- Style IDs (from `figma.config.yaml.styles.text` and `styles.shadows`)
- Atomic tier
- Behavior + accessibility notes (from Step 0's purpose/behavior)

Capture the returned `componentSetId` and the IDs of every sub-node
that maps to a slot or variant property — code generation in Step 7
needs them to know which node represents the slot.

### Variant axes that aren't user-facing props

Some components have a Figma variant axis that is **data-driven** in
code, not consumer-set. Example: `OrganismB` with a
`SourceType=library|ai|custom` Figma variant whose value is read from
`item.source_type` in code (the consumer doesn't pick the badge
color; the data does).

When this is the case:

1. **In Figma**: still create the variant axis so designers can see
   all visual states.
2. **In code**: the variant axis becomes a `switch` (or lookup table)
   inside the component, keyed off the relevant data field. It is NOT
   a TypeScript prop on the component.
3. **In the manifest**: record the variant entry with a `data_driven: true`
   flag and a `prop` field that references the data path
   (e.g., `item.source_type`), not a prop name:

   ```yaml
   variants:
     - prop: item.source_type   # data path
       figma_property: SourceType
       values: [library, ai, custom]
       data_driven: true
   ```

Validators and `sync` workflows should treat `data_driven: true`
variants as derived state, not as a prop the call site needs to set.

### Visual preview — STOP THE TURN

### Step 6d — Token-binding audit (MANDATORY)

**Before the user sees the screenshot or approves**, run the
post-build audit from `shared/figma-token-binding.md` on the newly
created component subtree.

The audit walks every node and flags any property in the "must be
bound" set (color fills/strokes, padding, gap, radius, font, effect)
that has a raw value instead of a Figma variable binding.

If the audit returns a non-empty violations list:

1. **Halt.** Do not proceed to the screenshot/approval gate.
2. Surface each violation to the user with proposed resolution
   (snap to existing token / add new token via Step 4 token-gap flow).
3. Re-bind the property after user approval.
4. Re-run the audit. Loop until clean.

The screenshot the user reviews must come from a component with zero
binding violations. Otherwise the user reviews a Figma artifact that
will silently drift the moment a token changes.

### Step 6e — Screenshot + approval

After creation, fetch the rendered component thumbnail (via
`await componentSet.screenshot({ scale: 2 })`) and show it to the user.

**Then stop the turn.** Use `AskUserQuestion` with an explicit
approve/iterate/abort choice — don't keep streaming into Step 7 in the
same turn. The user needs an explicit checkpoint where they can
inspect the screenshot and direct.

```
Approve and proceed to code generation?
  (a) Yes — generate the code
  (b) Adjust the Figma first
  (c) Abort
```

If the user wants changes, iterate (`figma:figma-use` adjustments)
before moving to Step 7.

## Step 7 — Generate the code component

**If running in `figma-only` mode**, skip this step entirely.
Jump to Step 8 (manifest stub variant).

Load `atomize-component/references/code-generation-templates.md` to
pick the right template for the atomic tier + styling library
combination detected in Step 2.

Write the `.tsx` file at `/components/<tier>/<Name>.tsx`. The
generated code MUST:

- Match the consuming repo's styling pattern (StyleSheet +
  useTheme, NativeWind, etc.)
- Use semantic tokens, never hex literals
- Include `accessibilityRole` + `accessibilityLabel` on every
  pressable
- Match variants from Step 3 as TypeScript prop types
- Match slots from Step 3 as `children`/named props
- Reference the actual token paths from `tokens.json` (e.g.
  `colors.action.primary` not `colors.primary`)

Show the generated code to the user before writing:

> Generated `components/atoms/Tooltip.tsx`:
>
> ```tsx
> import { ... } from 'react-native';
> // ... full source ...
> ```
>
> Write it? (yes / edit / cancel)

On approval, write the file. Run `tsc --noEmit` to verify. If it
fails, surface the error and let the user resolve before
proceeding.

## Step 7.5 (--from + full only) — Refactor source

Skip this step if `input_mode != --from`. Skip if `output_mode = figma-only`
(the refactor runs later when `implement-screen` finalizes the manifest stubs).

Once every extracted atom has Figma + code written, refactor the
original source to consume them instead of inlining their JSX.

### 7.5a — Plan the rewrite per source

The source captured in Step 0a may have produced multiple extracted
atoms. They share one source file. Update the file once, in a single
edit, covering all extractions:

1. **Add imports** — one per extracted atom, using the absolute
   `@/components/<tier>/<Name>` path.
2. **Replace each JSX block** that was identified in Step 0b's
   `atomized_from snippet` with a call site of the new atom. Pass
   props derived from the JSX block's existing variables/state.
3. **Remove the styling entries** from the StyleSheet block that
   ONLY served the extracted JSX (entries shared with non-extracted
   JSX stay).
4. **Remove imports** that are now unused (e.g., `Ionicons` if it
   only appeared inside an extracted icon-tile atom).
5. **Preserve** the source's external contract — exported props,
   default exports, and any side effects (effects, refs) stay
   identical. The refactor is a pure internal restructuring.

Show the user the proposed rewrite as a diff before writing:

```
Refactor: components/feature-a/OrganismA.tsx
─────────────────────────────────────────────

  + import { AtomC } from '@/components/atoms/AtomC';
  + import { MoleculeB } from '@/components/molecules/MoleculeB';

  Replace lines 16–28 (inline header) with:
  + <MoleculeB count={feature.count} accentColor={feature.accentColor} />

  Remove styles: iconTile, iconImage, headerRow (moved to extracted atoms)
  Keep styles: container, footerRow, countText (still used by remaining JSX)

  Remove imports: Ionicons (no longer used after AtomC extraction)

Apply? (yes / edit / cancel)
```

### 7.5b — Write the rewrite + verify

On approval, apply the rewrite with `Edit` (preserve indentation;
do not reformat surrounding code).

Run `tsc --noEmit` immediately after. Block if it fails — the
refactor must leave the source compiling. Common failures:

- An extracted atom needs a prop the source didn't predict (extraction
  plan missed a coupling). Fix the atom's props, regenerate code, retry.
- A removed import was actually used elsewhere in the file. Restore it.
- The new atom's prop signature doesn't match what the source passes
  (variant or slot name mismatch). Sync names.

If three retries fail, surface the conflict and ask the user. Don't
silently leave a broken source file.

### 7.5c — Update consumer manifests

If the source itself had a `<Component>.component.yaml` manifest (i.e.,
it was already tracked as a shared component, just non-atomic), update
it to reflect the new internal composition:

- Add the extracted atoms to `composition` / `composes`
- Update `tokens_used` (some tokens may have moved to the extracted atoms)
- Recompute `state_hash.code`
- Append a `workflow_history` entry: `{ date, step: 'atomize-component/refactor', extracted: [<atom names>] }`

If the source has no manifest (it was just a non-atomic `.tsx`): don't
fabricate one. The refactor stands on its own.

## Step 8 — Write the manifest

### Step 8 (full mode) — Complete manifest

Generate `<Component>.component.yaml` per the schema in
`shared/design-system-contract.md`. Fill in:

- `name` — from Step 0
- `atomic` — from Step 0
- `figma.node_id` — from Step 6
- `figma.file` — from `figma.config.yaml.file.slug`
- `code.path` — from Step 7
- `code.exports` — the component name(s) exported
- `variants` — from Step 3
- `slots` — from Step 3
- `tokens_used` — every token referenced in the generated code
- `last_synced` — current ISO timestamp
- `state_hash.figma` — computed per `push-system/references/component-creation.md`
- `state_hash.code` — SHA-256 of the .tsx file

When `input_mode = --from`, also record:

```yaml
atomized_from:
  source: components/feature-a/OrganismA.tsx
  extracted_at: '<ISO>'
  jsx_block: 'lines 16–28'    # from Step 0b
  sibling_atoms:               # the other atoms extracted in the same source pass
    - AtomC
    - AtomE
workflow_history:
  - { date: '<ISO>', step: 'atomize-component', mode: 'full', input: '--from' }
```

The `sibling_atoms` list lets `audit` (and any future migration tool)
understand that these atoms were extracted together — useful when
deciding whether to keep them as a unit or refactor further.

### Step 8 (figma-only mode) — Manifest stub

Generate the same file, but with the code-side fields left as
handoff markers for `implement-screen`:

- `name`, `atomic`, `figma.node_id`, `figma.file` — as in full mode
- `variants`, `slots`, `tokens_used` — as in full mode (these are
  Figma-derivable)
- `code.path: null`
- `code.status: 'pending: implement-screen'`
- `code.exports: []`
- `state_hash.figma` — computed
- `state_hash.code: null`
- `last_synced` — current ISO timestamp

Also add `workflow_history` entry recording the figma-only origin:

```yaml
workflow_history:
  - { date: '<ISO>', step: 'atomize-component', mode: 'figma-only', code_deferred: true }
```

When `input_mode = --from`, also record `atomized_from` (same shape as
the full-mode variant above) PLUS a `refactor_pending` marker so
`implement-screen` knows the source needs rewriting after code gen:

```yaml
atomized_from:
  source: components/feature-a/OrganismA.tsx
  extracted_at: '<ISO>'
  jsx_block: 'lines 16–28'
  sibling_atoms: [AtomC, AtomE]
  refactor_pending: true
```

`implement-screen` reads this stub, generates the `.tsx`, fills in
`code.path` / `code.exports` / `state_hash.code`, removes the
`pending` status, runs Step 7.5 (source refactor) if `refactor_pending`,
and appends its own `workflow_history` entry.

Also append to `figma.config.yaml.components.entries`:

```yaml
components:
  entries:
    Tooltip:
      atomic: atom
      manifest_path: components/atoms/Tooltip.component.yaml
      figma_node_id: '<id from Step 6>'
      last_synced: <ISO>
```

## Step 9 — Validate

Run validators from `scripts/validators/`:

- `manifest-consistency` — manifest parses, paths resolve,
  tokens_used exist
- `figma-variable-coverage` — new tokens (from Step 4) are
  registered in `figma.config.yaml`; the new Figma variable resolves
- `atomic-placement` — the new file's imports respect the atomic
  ordering (full mode only — no code in figma-only)
- `tsc --noEmit` — type-correct (full mode only)
- ESLint — clean (full mode only)

**In figma-only mode**, run only the first two validators
(`manifest-consistency`, `figma-variable-coverage`). The code-side
validators run later when `implement-screen` finalizes the manifest.

On failure: print findings; do NOT auto-rollback (the user invested
in the design session). Offer:
- Fix the issue manually
- Roll back this design (delete the code, Figma component,
  manifest, and any added tokens)
- Mark as known issue (warning persists; user fixes later)

## Step 10 — Final report

### --new path (single atom)

```
atomize-component --new Tooltip complete (atom)

Created:
  ✅ components/atoms/Tooltip.tsx (78 lines)
  ✅ components/atoms/Tooltip.component.yaml
  ✅ Figma component "Tooltip" on page "1. Atoms"
       4 variants (direction: top/right/bottom/left)
       1 slot (children → Content layer)
  ✅ Added 2 new tokens:
       semantic.shadow.tooltip
       semantic.color.surface.tooltip-arrow
  ✅ Updated figma.config.yaml
       variables.collections.Color.tokens: +1
       variables.collections.Shadow.tokens: +1
       components.entries: +1

Validators:
  ✅ manifest-consistency
  ✅ figma-variable-coverage
  ✅ atomic-placement
  ✅ tsc --noEmit
  ✅ eslint

Next steps:
  - Use it: `import { Tooltip } from '@/components/atoms/Tooltip'`
  - Add to a screen via expo-figma:design-screen
  - Adjust visual in Figma; run expo-figma:sync to pull changes
    back to code
```

### --from path (batch extraction)

```
atomize-component --from components/feature-a/OrganismA.tsx complete

Extracted atoms (2 of 3 candidates; you skipped AtomE):
  ✅ AtomC (atom)
       components/atoms/AtomC.tsx (42 lines)
       components/atoms/AtomC.component.yaml
       Figma component on page "1. Atoms"
  ✅ MoleculeB (molecule, composes AtomC)
       components/molecules/MoleculeB.tsx (56 lines)
       components/molecules/MoleculeB.component.yaml
       Figma component on page "2. Molecules"

Source refactored:
  ✅ components/feature-a/OrganismA.tsx
       -47 lines inlined JSX, +2 atom call sites, +2 imports
       Styles cleaned: iconTile, iconImage, headerRow removed
       External contract unchanged (props, exports, behavior)
       tsc --noEmit: passing

Tokens added: 0
figma.config.yaml: components.entries +2

Validators:
  ✅ manifest-consistency
  ✅ figma-variable-coverage
  ✅ atomic-placement
  ✅ tsc --noEmit
  ✅ eslint

Next steps:
  - OrganismA is now atomic-composed; consider revisiting other
    feature-a/* files to atomize their shared patterns
  - Run expo-figma:sync to confirm Figma + code are aligned
```

### --new + figma-only or --from + figma-only

Report focuses on Figma artifacts + manifest stubs, lists pending
`implement-screen` work:

```
atomize-component (figma-only) complete

Figma:
  ✅ <N> components built on the right atomic pages

Manifest stubs (code pending implement-screen):
  ✅ components/atoms/<Name>.component.yaml — code.path: null
  ...

Source refactor pending (--from only):
  ⏳ components/feature-a/OrganismA.tsx — refactor_pending: true
     (will run when implement-screen finalizes the atom code)

Next steps:
  - Run expo-figma:implement-screen to finalize code generation +
    source refactor when ready
  - Iterate further in Figma if needed (re-run atomize-component
    --new for additional atoms)
```

## Branch: "Adding a variant to an existing component"

When Step 1 detects the request is for an existing component:

1. Read the existing manifest.
2. Ask user: which variant property? Which new values?
3. Token + composition gap check (likely small, since most of
   the component exists).
4. Update the Figma component-set with new variant values (via
   `figma:figma-use`).
5. Update the code's TypeScript prop union to include the new
   value.
6. Update the manifest's `variants[].values` array.
7. Recompute state hashes.
8. Validate + report.

This is a much shorter flow — typically Steps 0, 1, 4, 6, 8, 9, 10
only.

## Branch: "Component is one-off, suggest inlining"

If during Step 3 the user mentions the component is only for one
screen and won't be reused:

> You said this is for the onboarding flow specifically. Per the
> rule of three, that's one use site — below the threshold for a
> shared component. Inline it into the screen instead?

User can:
- **Inline** → exit `atomize-component`; tell the user to add the
  structure directly to their screen file
- **Build anyway** → proceed, but note in the manifest that it's
  a candidate for inlining at audit time

## Idempotency

A second invocation of atomize-component for the same name routes
to the existing-component branch (Step 1). The workflow itself
isn't transactional — partial completions (token created but code
not written) persist. Re-running picks up where it left off:

- Tokens written in Step 4 stay in `tokens.json`
- Figma components from Step 6 stay in the file
- If the user cancels mid-flow, the partial state is documented;
  next invocation surfaces it and asks whether to resume

## Failure modes

| If… | Then… |
|---|---|
| Preconditions fail | Stop at Step 0. Direct user to `setup` + `push-system`. |
| Atomic classification ambiguous | Use the prompts in `references/atomic-classification-prompts.md`. Never guess. |
| Component name collides | Branch to existing-component flow (Step 1). |
| Token creation in Step 4 fails (e.g., Figma write error) | Roll back the token. Tell user; continue without it (component will fail validators). |
| Recursive atomize-component depth > 2 | Stop. Tell user to split into multiple sessions. |
| `figma-generate-library` fails on the component | Capture the partial state; ask user to retry with adjustments. |
| Generated code fails `tsc --noEmit` | Surface the error; user fixes manually OR re-asks the workflow to regenerate. |
| User cancels at any approval gate | Roll back THAT step's writes only. Earlier completed steps persist (token additions, etc.). |
| `--from`: source file doesn't exist or doesn't parse as TSX | Stop at Step 0a. Surface the error; ask user to verify the path. |
| `--from`: Step 0b finds zero candidates | Surface honestly: "Nothing extractable in this file. It may already be atomic, or its JSX may be too tightly coupled to its parent state. Exit." |
| `--from`: user picks zero candidates at Step 0c | Exit cleanly. Nothing written. |
| `--from`: Step 7.5 refactor breaks `tsc` | Retry up to 3x with prop/import fixes; if still failing, surface the conflict and ask user. Do NOT leave a broken source file. |
| `--from`: source has its own manifest with conflicting `composition` info | Surface the conflict; ask user whether to merge or overwrite Step 7.5c's update. |

## What this workflow does NOT do

- Does not design SCREENS or templates — that's `design-screen`
- Does not modify pages of components in bulk — that's
  `design-screen`
- Does not handle Figma → code direction — that's
  `implement-screen` or `sync`
- Does not delete or deprecate existing components — that's a
  manual operation surfaced by `audit`
- Does not skip the token-creation interactive flow, even if the
  user asks. Token sprawl is the failure mode this prevents.

## Why this workflow exists

Without it, AI design happens in conversation but never lands as
real artifacts. With it:
- Figma stays in sync with code from creation
- New components automatically inherit the contract (tokens,
  variants, manifests, accessibility)
- Token additions go through the same gated process every time,
  preventing both ad-hoc invention and call-site hex literals
- Atomic structure is enforced from the moment of creation, not
  retrofitted later

This is the "AI → Figma" half of the bidirectional pipeline. Its
inverse is `implement-screen` (Phase 4).
