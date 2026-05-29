# design-screen workflow

Compose a full screen (or template) as a Figma frame using existing
atomic components from the design system. **Pure AI → Figma — no code
is written.** When the screen needs atoms or molecules that don't yet
exist, the workflow pauses to invoke `atomize-component` (typically in
`figma-only` mode), then resumes composition.

This workflow is the screen-level analogue of `atomize-component`. It
operates at the organism / template / page tier of the atomic
hierarchy, composing the smaller pieces those tiers already provide.

## Modes

This workflow has one output mode axis (no input mode — there's no
"refactor existing screen" case; that would be `implement-screen` run
in reverse, which is out of scope here):

| Mode | Produces | When to use |
|---|---|---|
| `figma-only` (default and only mode) | Figma frame on the right atomic page (`4. Templates` or `5. Pages`), plus a manifest if it's a reusable template | Always — design-screen never writes code |

Code generation for the screen happens later via `implement-screen`,
invoked separately by the user.

## When to run

- User says: "design the [screen A] screen", "lay out the
  [onboarding step 2] page in Figma", "create the [settings]
  template", "compose this screen in Figma"
- From inside SKILL.md Chain A, per screen in the feature plan
- After `setup` + at least some atoms exist in `/components/` and on
  the Figma file's Atoms page (typically after running
  `atomize-component` for the feature's required atoms)

## Required preconditions

- `/design-system/tokens.json` exists (DTCG)
- `/design-system/figma.config.yaml` has a resolvable `file.key`
- The Figma file has the 5-tier page structure (`1. Atoms` through
  `5. Pages`)
- An Icons frame exists on the Atoms page (else route the user back
  to `setup` to run `setup/references/icon-library-bootstrap.md`;
  do NOT bootstrap icons inline)
- `figma:figma-use`, `figma:figma-generate-design` skills available

If any precondition fails, stop and direct the user to the
appropriate workflow.

## Loads (in this order)

Always loaded:

1. `shared/design-system-contract.md`
2. `shared/token-format.md`
3. `shared/naming-conventions.md`
4. `shared/atomic-structure.md`
5. `shared/reuse-heuristic.md`
6. `shared/figma-plugin-pitfalls.md` (Step 5 — Figma writes)
7. `shared/figma-token-binding.md` (Step 5 — **MANDATORY** before any Figma write; no-raw-values hard rule + post-build audit gate)

Loaded as needed:

7. `design-screen/references/screen-shell-audit.md` (Step 1 — once
   per session)
8. `design-screen/references/wireframe-options.md` (Step 2 — per screen)
9. `design-screen/references/organism-decomposition.md` (Step 3 — when
   deciding cross-screen vs inline organisms)
10. `design-screen/references/composition-patterns.md` (Step 5 — Figma
    composition gotchas)
11. `design-screen/references/library-template-content.md` (Step 5 —
    when populating example content like "5 item cards in a list")
12. `atomize-component/workflow.md` (Step 4 — recursive invocation
    when atoms are missing)

---

## Step 0 — Parse the request

Extract from the user's request (or from the chain context):

| What | How |
|---|---|
| **Screen name** | The first capitalized noun phrase or named screen (e.g., `ScreenA`, `Onboarding Step 2`) |
| **Target Figma page** | Templates (`4. Templates`) if reusable layout; Pages (`5. Pages`) if specific instance. Default: Pages — most screens are instances, not reusable templates |
| **Source planning doc** | If a `prompts/<feature>-ui-plan.md` exists and names this screen, read its section for content rules, data model references, and the screen's role in the feature |
| **Existing Figma frame** | Check `figma.config.yaml.screens` for a prior node_id. If present, this is an iteration on an existing screen, not a new build — branch to the iteration sub-flow |

If the request is ambiguous ("design the settings page" — which one?),
ask before routing. Don't guess.

---

## Step 1 — Screen-shell pattern audit (once per session)

Most apps have **canonical structural patterns** for screens — a
specific header component, scroll container, empty-state convention,
section divider. Composing a screen without checking these patterns
leads to the agent reinventing inline `<View><Text/></View>` markup
that doesn't match the rest of the app.

Run `design-screen/references/screen-shell-audit.md`. The audit
catalogs the consuming app's conventions across 6 categories:

1. Stack-pushed screen header
2. Modal / sheet header
3. Tab-content shell
4. Scroll container
5. Empty state
6. Section divider

Output is a `screen_shell_catalog` written to
`figma.config.yaml.tokens.migration.screen_shell_catalog`. Once
written, subsequent design-screen invocations within the same session
(or future sessions) read it instead of re-auditing — the audit is
idempotent and cheap to re-validate but not re-build.

**Skip if** a recent (< 30 days) catalog exists in
`figma.config.yaml`. Re-validate by spot-checking 1–2 entries against
current app state; if they still hold, proceed.

User approves the catalog at the end of the audit (per the reference's
reconciliation gate). The approved catalog drives every screen's
composition in this session.

---

## Step 2 — Generate wireframe options

Before any Figma writes, generate **2–3 text/ASCII wireframe variants**
per the picked screen. The user picks one (or a mix) before any visual
work begins.

Run `design-screen/references/wireframe-options.md`. The reference
covers:

- The "2–3 meaningfully different takes" rule (NOT 3 versions of the
  same idea)
- Variation axes (hero, section order, container choice, density,
  empty-state strategy, surface count)
- The per-variant format (title, ASCII frame, emphasis bullet,
  hierarchy bullet, when-this-works bullet, weakness bullet)
- A comparison table at the end

**Skip wireframes only for:**
- Trivial screens (one section + one CTA): no meaningful variants
- Screens whose layout is mandated by app convention (e.g., a settings
  sub-page that must follow the settings convention)

In either skip case, note in the session telemetry that this screen
was "trivial — no wireframe options" or "convention-mandated — no
wireframe options."

The user picks a variant (or a mix the agent synthesizes into a
single agreed wireframe). **Block until the wireframe is agreed.**
The atom shopping list in Step 3 depends on the layout choice.

---

## Step 3 — Atom shopping list + organism decomposition

Walk the picked wireframe. List every atom, molecule, and organism it
needs. For each:

1. **Search `/components/{atoms,molecules,organisms,templates}/`**
   for an existing component matching the role.
2. **Search the Figma file's Atoms / Molecules / Organisms pages** for
   a matching component (a Figma component may exist for a piece that
   has a manifest stub but no `.tsx` yet — in the typical Chain A
   `figma-only` flow).
3. **Mark each piece** as one of:
   - `exists` — both code and Figma component present, manifest
     consistent
   - `figma-only` — Figma component exists, manifest stub awaiting
     `implement-screen`; usable in composition
   - `code-only` — code exists, no Figma component yet; either
     atomize-component is needed OR this is an inline-only organism
   - `missing` — neither exists; must build

For each `missing` and `code-only` piece, decide tier per
`shared/atomic-structure.md`.

### Cross-screen vs inline organism classification

For organism-tier pieces, run
`design-screen/references/organism-decomposition.md` to decide:

- **Cross-screen organism** (used in ≥2 screens within the feature, or
  has genuine reuse potential) → build as a standalone Figma component
  on the Organisms page. Invoke `atomize-component` for it.
- **One-screen organism** (used exactly once, no plausible reuse) →
  no standalone Figma component; compose its constituent
  atoms/molecules inline inside this screen's frame in Step 5.

This decision is **load-bearing for Step 4 vs Step 5**. Make it
explicit per organism; record in the session context. Don't decide
ad-hoc later.

### Surface the plan to the user

Show the user a consolidated plan:

```
Screen: ScreenA
Wireframe: Variant A (settings-style list)

Atoms / molecules / organisms needed:
  exists (5):       LargeTitleHeader, RefreshableScrollView,
                    SectionHeader, ActionTile, OrganismB
  figma-only (1):   MoleculeC — code pending implement-screen
  missing (2):
    - ActionLink (atom) → will invoke atomize-component --new
    - OrganismE (organism, ONE-SCREEN classification) →
      compose inline in Step 5, no standalone artifact

  No cross-screen organisms missing — proceeding.

Approve plan? [yes / amend / abort]
```

User approves. Block on approval before Step 4.

---

## Step 4 — Build missing atoms/molecules/cross-screen organisms

For each missing piece in dependency order (atoms first, then molecules,
then cross-screen organisms):

1. Pause this workflow.
2. Invoke `atomize-component`. Mode selection:
   - From inside Chain A: `mode: figma-only` (the chain finalizes code
     later via `implement-screen`)
   - Standalone design-screen invocation that the user wants finished
     in this session: `mode: full`
   - Input mode is typically `--new` (designing a brand-new atom). If
     the agent identified an existing non-atomic source for the piece
     during Step 3 (a pattern that lives inline somewhere in the app
     and should be extracted instead of designed fresh), use `--from`.
3. atomize-component runs through its own steps (Figma component
   built, manifest written/stubbed, validators run).
4. When it returns, the new piece is now in the `exists` or
   `figma-only` state. Update the in-memory shopping list.

Repeat per piece. **Do NOT proceed to Step 5 until every cross-screen
piece in the plan is built.** One-screen organisms stay deferred;
they compose inline in Step 5.

### Recursion guards

- Max recursion depth: 2 (this design-screen invokes atomize-component
  which invokes atomize-component for an internal piece). If a third
  level surfaces, stop and ask the user to split the work.
- If `atomize-component` cancels mid-flow for one piece, the user
  decides: skip that piece (leave a placeholder in the wireframe and
  proceed) or abort the whole design-screen run.

---

## Step 5 — Compose the screen Figma frame

All required pieces exist. Build the screen.

### 5a — Create the screen frame

Create a new frame on the target page (Templates or Pages from Step 0).
Size to the expected mobile viewport (typically 390×844 for iOS
modern; check existing screens in the Figma file for the canonical
viewport size used in this consuming repo).

Apply the canonical screen shell from the catalog (Step 1):

- Add a `StackHeader` instance (or whichever the catalog says is
  canonical) anchored to the top
- Wrap content in the canonical scroll container's Figma
  representation
- Use the canonical section divider where wireframe shows section
  breaks

### 5b — Instance the existing components

For each `exists` and `figma-only` piece in the plan: place an
**instance** of the Figma component (not a copy of its visual). Use
component properties (variant axes, INSTANCE_SWAP, TEXT properties)
to configure the instance per the wireframe's needs.

**Never duplicate a component's visual structure inline.** If a
OrganismB exists as a Figma component, every item card on this
screen is an instance of it — not a copy.

### 5c — Compose one-screen organisms inline

For each `missing` piece classified as `one-screen organism` in
Step 3: compose its constituent atoms + molecules **directly inside
the screen frame**, without wrapping them in a separate Figma
component. The organism exists only at the screen-frame level; its
atoms remain reusable.

### 5d — Apply composition patterns

Run `design-screen/references/composition-patterns.md` for:

- INSTANCE_SWAP vs sibling-stacking when nesting content inside a
  component's slot (e.g., an `ActionButton` inside an
  `EmptyStateBlock`'s CTA slot)
- The hard rule: NEVER `appendChild` into an instance subtree (the
  Figma Plugin API rejects this)
- Sizing-mode order pitfalls (set AUTO modes AFTER `resize`, or use
  `layoutSizingHorizontal: 'FILL'` on children)
- Component property suffix gotcha (`'IsLast'` → `'IsLast#48:2'` —
  capture return values from `addComponentProperty`)

### 5e — Populate library-template content

If the screen renders library content (e.g., "5 distinct items"
or "3 sample sessions"), apply
`design-screen/references/library-template-content.md` to pick the
right content-override strategy:

- Per-instance text overrides for individual differences
- Component variant for state distinctions
- Detached instances ONLY if every example needs unique visual
  composition (rare)

### 5f — Bind tokens (hard rule, enforced)

Every fill, stroke, padding, gap, radius, font size, effect on every
node — including spacers, layout wrappers, and inline-composed
organism children — references a Figma variable bound at creation
time. **No raw values.**

The how is in `shared/figma-token-binding.md`. The rule lives there;
this step enforces it. Specifically:

- Pull required variable IDs upfront from
  `figma.config.yaml.variables.collections[].tokens` before any
  `use_figma` call
- Pass IDs into the `use_figma` script so every property gets bound
  at creation
- If a needed token doesn't exist:
  - For atoms / molecules: this should have been caught during
    `atomize-component`'s Step 4 (token gap). If it surfaces here, gap
    analysis missed it — pause, run `atomize-component` Step 4 for the
    missing token, then resume composition.
  - For screen-level tokens (paddings, section gaps, viewport widths):
    if no close-match token exists, **halt and ask the user**. Never
    auto-create, never inline a "temporary" raw value.

### 5g — Token-binding audit (MANDATORY)

After 5f completes, run the post-build audit from
`shared/figma-token-binding.md` on the new screen subtree.

The audit walks every node — the screen frame, the shell components,
every instance, every inline-composed sibling, every spacer — and
returns a list of any property carrying a raw value instead of a
variable binding.

If the audit returns violations:

1. **Halt.** Do NOT proceed to Step 5h's screenshot or Step 6's
   validation.
2. Surface each violation to the user with proposed resolution.
3. Re-bind the property (or add the missing token through the
   appropriate gap flow), then re-run the audit.
4. Loop until clean.

The screenshot in Step 5h must come from a screen with zero
binding violations.

### 5h — Screenshot for visual validation

When composition is complete and the audit passes, fetch the rendered
frame thumbnail via
`figma.getNodeByIdAsync(frameId).then(n => n.screenshot({ scale: 2 }))`
and surface to the user.

---

## Step 6 — Validate

Run validators from `scripts/validators/`:

- `figma-variable-coverage` — every fill/stroke/spacing on the new
  frame references a Figma variable (not a raw value)
- `manifest-consistency` (if the screen is being saved as a template
  with a manifest) — manifest parses, paths resolve

Visual validation:

- Compare the screenshot against the picked wireframe from Step 2
- Compare against the planning doc's spec for this screen (if any)
- Spot-check token usage: does the screen match the app's visual
  language, or does it look like it was assembled from disconnected
  pieces?

On failure: print findings; do NOT auto-rollback. Offer:
- Fix the issue (re-compose problem areas)
- Mark as known issue (the screen ships with a noted defect)
- Roll back this screen entirely

---

## Step 7 — Per-screen completion gate

**STOP.** After Step 6 completes, do NOT automatically proceed —
present the completed screenshot and ask the user where to go next:

```
Figma for [screen name] is complete. Options:

- Iterate on this screen — tweak layout, try a different variant,
  adjust a token, etc.
- Move to the next screen — [name next screen from feature build order,
  if known]
- End this design-screen session — feature Figma is at a stopping
  point; remaining screens deferred to a later run.
- Hand off to implement-screen — the Figma is approved; generate
  code via the separate implement-screen workflow.

What's next?
```

Routing per common signals:

| User says | Route to |
|---|---|
| "looks good, next screen" / "move on" | Start a new design-screen run for the next screen (loop back to Step 0 with the new screen name) |
| "tweak X" / "the spacing is off" / "try variant Y" | Stay in Step 5 — re-compose. If the change is layout-level, may need a new wireframe (loop back to Step 2 for this screen) |
| "I want to add an atom we didn't plan" | Loop back to Step 4 for just the new atom, then resume Step 5 |
| "looks good, generate the code" / "now implement" | **End design-screen.** Surface: "Figma is approved. Code generation is `implement-screen` — a separate workflow. Want me to invoke it?" Do NOT generate code inside design-screen. |
| Silent "looks good" / "ok" | Treat as iteration-pending — ask explicitly what's next; don't infer |

### Save screen metadata

If the screen will be referenced from `implement-screen` later, write
to `figma.config.yaml.screens`:

```yaml
screens:
  - name: 'ScreenA'
    figma_node_id: '<frame node id>'
    figma_page: '5. Pages'
    feature: items
    composed_at: '<ISO>'
    one_screen_organisms:
      - OrganismE
    wireframe_picked: 'A (settings-style list)'
    status: 'figma-approved'  # later updated to 'implemented' by implement-screen
```

This becomes implement-screen's input pointer when the user is ready
for code.

### Critical: never generate code inside this workflow

Even if the user explicitly says "now generate the code" at this gate,
**do not generate code as part of design-screen.** Surface the handoff
verbatim:

```
Figma for [screen] is approved. Code generation is `implement-screen`
— a separate, user-triggered workflow. Want me to invoke it next?
```

This preserves the scope boundary. The boundary is rhetorical only if
the workflow respects it under pressure.

---

## Idempotency

Re-running design-screen on the same screen:

- Step 0 detects the existing `figma.config.yaml.screens` entry and
  branches to iteration mode (loops to Step 5 by default; user can
  jump to any earlier step if they want a more fundamental redo).
- Step 1 (audit) re-validates the catalog; if entries drift, surfaces
  the drift but doesn't force a re-audit unless the catalog is empty.
- Step 2 (wireframes): if a prior pick is cached, surfaces it and asks
  whether to re-explore or proceed.
- Step 3 (shopping list): re-walks; new pieces that have been built
  since the prior run now show as `exists`.
- Step 4: skips pieces already built.
- Step 5: rebuild the frame in place (replace contents; preserve the
  frame's node_id so `figma.config.yaml.screens` references stay
  stable).

---

## Failure modes

| If… | Then… |
|---|---|
| Preconditions fail | Stop at Step 0. Direct user to `setup` (or `atomize-component` if no atoms exist yet). |
| Icons frame missing | Halt. Route user to `setup/references/icon-library-bootstrap.md`. Do NOT bootstrap icons inline. |
| Step 1 audit finds conflicting canonical patterns | Surface to user during reconciliation; user picks the one to standardize on for new screens. |
| Step 2 user picks "try again" twice | Stop and ask if a meaningfully different variant is even possible; some screens genuinely have only one good shape. |
| Step 3 plan reveals dozens of missing atoms | Surface the count; ask user whether to proceed (long Step 4) or break the screen into smaller pieces. |
| Step 4 atomize-component cancels | User decides per piece: skip with placeholder OR abort the screen run. |
| Step 5 hits a Plugin API gotcha not in `shared/figma-plugin-pitfalls.md` | Capture the friction as a learning entry; promote into the pitfalls reference at the next audit. |
| Step 6 visual validation fails (screen doesn't match wireframe) | Surface the deltas; ask user to confirm intentional drift or roll back the offending pieces. |
| User asks for code generation at Step 7 | Surface the handoff to `implement-screen`; do NOT proceed to code. |

---

## What this workflow does NOT do

- **Does NOT generate code** — no `.tsx`, no route files, no
  consuming-repo writes. Code generation is `implement-screen`'s job.
- **Does NOT design individual atoms** — delegates to
  `atomize-component`. When an atom is missing, pause and invoke;
  don't try to compose atoms inline ad-hoc.
- **Does NOT auto-bootstrap icons** — if the icon library is missing,
  routes back to setup.
- **Does NOT refactor existing screens** — that's neither this workflow
  nor any current workflow. If a user wants to migrate an existing
  screen to use atomic components, the path is: invoke
  `atomize-component --from` on the screen's source (extracting any
  inline atoms), then optionally re-run `implement-screen` on the
  approved Figma.
- **Does NOT decide whether a screen needs to exist** — that's a
  product decision. Operates on the planning doc / user request.

---

## Why this workflow exists

Without it:
- Screen composition either happens inline in user prose (no Figma
  artifact) or via ad-hoc Figma writes that don't follow the
  canonical screen shell or atomic patterns
- The "use existing atoms vs inline ad-hoc markup" tension defaults
  to ad-hoc — no checkpoint catches it
- Wireframe exploration gets skipped — the agent ships the first
  layout it thinks of
- The Figma/code boundary leaks — agent generates code from inside
  what should be a Figma-only workflow

With it:
- Every screen goes through wireframe exploration before any visual
  work
- The canonical screen shell catalog gets applied consistently across
  screens
- Missing atoms route to `atomize-component` (proper) instead of
  inline composition (ad-hoc)
- Cross-screen vs inline organism decisions are explicit
- The Figma/code boundary holds — code generation only happens via
  `implement-screen`, invoked separately by the user
