---
name: expo-figma
description: "Bidirectional AI ↔ Figma ↔ Code workflow for Expo + React Native apps. Token-aware, manifest-backed, atomic-design organized. User-invocable workflows: setup (bootstrap), atomize-component (refactor an existing non-atomic component into atoms OR design a brand-new atom from scratch, with visual-language sourcing from the existing app), design-screen (compose a screen in Figma from existing atomic components), implement-screen (translate a Figma screen to RN code), sync (drift detection), audit (skill maintenance). Helper workflows the agent calls internally: push-system (push tokens + components to Figma), reorganize-components (bulk atomic-tier folder migration), normalize-imports (relative→absolute aliases), semantic-uplift (rename preserved-name tokens to true semantic names). TRIGGER when: user wants to design components or screens in Figma, push a code design system into Figma, implement a Figma screen as RN code, sync drift between Figma and code, set up the Figma↔code pipeline for an Expo repo, work on design system tokens with Figma involvement, atomize a non-atomic component, reorganize components into atomic-tier folders, normalize relative imports to absolute aliases, or build a new feature atomic-first while sourcing inspiration for atoms from the existing app (handled by chaining atomize-component → design-screen → implement-screen per SKILL.md Chain A). Also trigger on phrases like 'design this in Figma', 'push my design system to Figma', 'implement this screen from Figma', 'sync Figma with code', 'atomize this component', 'create a [Button/atom/molecule/organism] in Figma', 'check drift between Figma and code', 'reorganize components', 'normalize imports', 'build this feature atomic-first', 'find atoms in the existing app for this new feature'. DO NOT TRIGGER when: web-only design work with no React Native context, pure backend tasks, native iOS/Android (Swift/Kotlin) projects, or general programming tasks without Figma involvement."
---

# expo-figma — Bidirectional Figma ↔ Code for Expo + RN

A portable skill that gives any Expo + React Native repo a controlled,
AI-mediated workflow between Figma and code. Token-aware,
manifest-backed, atomic-design organized, validator-checked,
self-improving.

## The contract this skill enforces

Before running any sub-workflow, load the rules in `shared/` in this
order:

1. `shared/design-system-contract.md` — the headline rules
2. `shared/token-format.md` — DTCG token spec + read/write rules
3. `shared/naming-conventions.md` — naming for tokens, Figma components, code
4. `shared/atomic-structure.md` — 5-tier (atom → page) in Figma + code
5. `shared/reuse-heuristic.md` — rule of three + ask-before-create

These are loaded into context before any sub-workflow runs. They make
the output deterministic across calls and across consuming repos.

## Mental model

The skill creates and maintains a **link** between Figma and a React
Native codebase. Two flow directions:

- **AI → Figma**: design components and screens in Figma using the
  codebase's design system as the source of truth
- **Figma → Code**: implement Figma screens as RN code that consumes
  the linked design system

For both directions to work, the codebase has to be in a shape Figma
can mirror: atomic folder structure, semantic tokens, per-component
manifests linking each code component to its Figma counterpart.

**Atomization is incremental.** You don't atomize everything at once.
The infrastructure for atomization is bootstrapped one-time by
`setup`; individual components get atomized over time via
`atomize-component` as feature work touches them.

## User-invocable workflows

| Workflow | Purpose | When | Reads |
|---|---|---|---|
| `setup/workflow.md` | Create the linking infrastructure (folders, `tokens.json`, `figma.config.yaml`, Figma file). Pure infra — does not touch existing components. | Once per repo | `shared/`, `setup/references/*` |
| `atomize-component/workflow.md` | Atomize a component. Two modes: `--from <existing>.tsx` (refactor an existing non-atomic component into atoms) or `--new <name>` (design a brand-new atom from scratch). Produces Figma component(s), `.tsx` file(s), manifest(s), and refactored consumers if source had any. | Incremental, ongoing — whenever a non-atomic component needs to become atomic | `shared/`, `atomize-component/references/*` |
| `design-screen/workflow.md` | Compose a Figma screen from existing (atomized) components. Pauses to invoke `atomize-component` when needed atoms are missing. | When designing new screens | `shared/`, `design-screen/references/*` |
| `implement-screen/workflow.md` | Translate an approved Figma screen → RN code (`.tsx` + route). Router + specialists architecture. | When the Figma is approved and ready for code | `shared/`, `implement-screen/specialists/*` |
| `sync/workflow.md` | Detect Figma↔code drift via manifest state hashes. Surface report + apply resolutions per user approval. | Periodic maintenance | `shared/`, `sync/references/*` |
| `audit/workflow.md` | Promote `learnings/` into refined `shared/` rules; surface dead components; periodic skill maintenance. | Periodic (weekly/bi-weekly) | `shared/`, `audit/references/*` |

## Helper workflows (not user-invocable; called by the above)

These are real, callable workflows with detailed procedures — they're
just not part of the user-facing routing. The agent invokes them when
a user-invocable workflow needs their work done.

| Helper | What it does | Called by |
|---|---|---|
| `push-system/workflow.md` | Push tokens to Figma as variables + components to Figma as component-sets. Heavy Figma write path. | `setup` (initial token push); `atomize-component` (per-component push for each new atom) |
| `reorganize-components/workflow.md` | Bulk-move existing components into atomic-tier folders with import rewrites and auto-commit-per-unit. The "do it all at once" version of `atomize-component`. | User-triggered when they want bulk atomization (rare). Most repos atomize incrementally via `atomize-component`. |
| `normalize-imports/workflow.md` | Convert relative imports → `@/` aliases repo-wide. Idempotent. | `setup` (during scaffold); `reorganize-components` (pre-flight before any moves); occasionally standalone for hygiene |
| `semantic-uplift/workflow.md` | Rename preserved-name semantic tokens (e.g., `primary`) to true semantic names (e.g., `action.primary`). Disruptive; user-confirmed; rewrites tokens.json + code + Figma. | Optional, opt-in. User-triggered after `setup` when ready for cleaner naming. |

These helpers stay as full workflow files because their procedures are
non-trivial (Plugin API recipes, edge cases, idempotency rules,
failure modes). Inlining them into the user-invocable workflows would
bloat those workflows and lose detail.

## Routing (user intent → workflow)

When the skill activates, classify the user's intent and route:

1. **"Set up" / "initialize" / "bootstrap"** → `setup/workflow.md`
2. **"Atomize this component" / "design a [thing]" / "create a [Toast] atom" / "refactor this into atoms"** → `atomize-component/workflow.md`
3. **"Design the [screen]" / "lay out [page] in Figma"** → `design-screen/workflow.md`
4. **"Implement [Figma frame]" / "code this screen" / "build this from Figma"** → `implement-screen/workflow.md`
5. **"Sync" / "check drift" / "what's changed"** → `sync/workflow.md`
6. **"Audit learnings" / "promote rules" / "review skill notes"** → `audit/workflow.md`

If a user explicitly asks for a helper by name ("push my design
system to Figma", "rename tokens to semantic names", "do the bulk
atomic reorg", "normalize imports"), route to that helper. Otherwise,
helpers are reached through user-invocable workflows that call them.

If ambiguous, ask the user before routing. Never guess.

## Typical chains (multi-workflow tasks)

Some user goals span multiple sub-workflows. The agent picks the
chain — there is no bespoke orchestrator workflow for these. The
agent is expected to:

1. Recognize the goal pattern below
2. Sequence the sub-workflows
3. Use each sub-workflow's references for its specific concerns
4. Surface the chain to the user up-front, and gate between each
   sub-workflow with the user's approval (don't auto-advance)

### Chain A — Build a new feature atomic-first in a non-atomic codebase

**Trigger:** "Build the [feature] feature atomic-first" / "start [feature],
let's source the atoms from the existing app" / a planning doc exists at
`prompts/<feature>-ui-plan.md`.

**Sequence:**

1. **Read the planning doc** — extract screen list, build order, atom
   shopping list (just `Read` the markdown; no special workflow needed).
2. **Walk `/components/{atoms,molecules,organisms,templates}/`** to find
   which atoms already exist; mark the rest as missing.
3. **For each missing atom**, run `atomize-component`. Two sub-cases:
   - The atom exists inline inside an existing non-atomic component (a
     `<View><TouchableOpacity><Text/></TouchableOpacity></View>` block
     inside some screen or organism): invoke
     `atomize-component --from <existing>.tsx` to extract it.
   - The atom is genuinely new (no existing source): invoke
     `atomize-component --new <Name>`. Use
     `atomize-component/references/visual-language-search.md` to find
     inspiration in the existing app's visual patterns.

   Either way, invoke with `mode: figma-only` since the chain finishes
   in Figma before any code lands.
4. **For each screen** (in build order from the planning doc), run
   `design-screen`. Use `design-screen/references/wireframe-options.md`
   to generate 2–3 wireframe variants per screen and let the user pick;
   `design-screen/references/screen-shell-audit.md` once at the start
   to catalog the app's header/scroll/empty conventions;
   `design-screen/references/organism-decomposition.md` to decide
   cross-screen vs inline organisms.
5. **When the Figma is approved**, run `implement-screen` for each
   screen to generate the `.tsx` + route files. `implement-screen`
   reads the manifest stubs (with `code.path: null`) left by step 3's
   figma-only `atomize-component` runs and finalizes them.

**Key rule:** every step before step 5 is **Figma-only**. No `.tsx`
or route files get written until the user explicitly moves to step 5.

### Chain B — First-time pipeline bootstrap

**Trigger:** "Set up expo-figma in this repo" / new clone.

**Sequence:** `setup` (which internally invokes `normalize-imports`
and `push-system` for the initial token push). Then incrementally,
as feature work touches components, `atomize-component` over time.

Most repos do NOT need a big-bang `reorganize-components` run — they
atomize incrementally. Reach for `reorganize-components` only when
the user explicitly wants to bulk-migrate everything at once.

### Chain C — One-off Figma → code translation

**Trigger:** "Implement this Figma URL".

**Sequence:** Just `implement-screen`. No chain.

### Why no orchestrator workflows

Orchestrators that only sequence other workflows (without adding
genuinely new logic) are bloat. The agent already has the capability
to chain sub-workflows; the value of an orchestrator would be in the
*decisions and references* it adds, not the sequencing itself. When a
chain has shared decisions (e.g., "where do I source visual inspiration
for new atoms?"), the answer lives as a reference next to the relevant
sub-workflow, not in a wrapper.

## Self-improvement loop

This skill improves itself over time:

- Sub-workflows run validators (`scripts/validators/`) after generating output
- Validator failures get recorded in `learnings/<date>-<slug>.md`
- `audit/workflow.md` periodically promotes recurring learnings into
  `shared/` or spawns new specialist passes under
  `implement-screen/specialists/`
- Eval suites in `evals/<sub-skill>/` guard against regressions

## Where things live

| Thing | Location |
|---|---|
| This skill | `~/.claude/skills/expo-figma/` |
| Token source of truth (DTCG) | `<consuming-repo>/design-system/tokens.json` |
| Typed token re-export | `<consuming-repo>/design-system/tokens.ts` |
| Per-component manifests | `<consuming-repo>/components/<tier>/<Name>.component.yaml` |
| Validators | `~/.claude/skills/expo-figma/scripts/validators/` |
| Eval suites | `~/.claude/skills/expo-figma/evals/<sub-skill>/` |
| Accumulated learnings | `~/.claude/skills/expo-figma/learnings/` |

## Required tools

- `figma:figma-use` and `figma:figma-create-new-file` (Figma MCP plugin)
- `figma:figma-generate-library`, `figma:figma-generate-design` (used by
  `push-system` and `design-screen` workflows as primitives)
- Standard file I/O (Read, Write, Edit)
- Bash for typecheck/lint verification after generation

## Required Figma plan

Pro is sufficient for the v1 workflow. Code Connect (Org/Enterprise)
is an optional Phase 7 upgrade — see Phase 7 in the consuming repo's
planning doc.

## Status

- [x] Phase 0 — scaffold + `shared/` rules
- [x] Phase 1 — `setup` workflow
- [x] Phase 2 — `push-system` workflow + initial validators + semantic-uplift workflow
- [x] Phase 3 — `design-component` workflow + code-template-detection + atomic-classification-prompts + variant-property-design + code-generation-templates + design-component evals
- [x] Phase 4 — `implement-screen` workflow + 4 specialists + manifest-resolution + reuse-extraction + complexity-routing + figma-mcp-reading + 4 new validators + implement-screen evals
- [x] Phase 5 — `sync` workflow + hash-computation + drift-classification + resolution-actions + sync evals
- [x] Phase 6 — `audit` workflow + learning-promotion + component-usage-analysis + system-health-metrics + audit evals
- [x] Phase 6.5 — `normalize-imports` + `reorganize-components` workflows (relative→absolute path normalization; atomic-tier reorg with auto-commit-per-unit + atomic-placement validator)
- [x] Phase 6.7 — `atomize-feature` workflow + 5 references (feature-spec-ingestion, visual-language-search, organism-decomposition, composition-patterns, figma-plugin-pitfalls, library-template-content); manifest schema extended with `atomic_intent`, `atomized_from`, `sourced_from`, `variant_specs`, `workflow_history`, `decomposition_note`
- [x] Phase 6.8 — skill consolidation. (a) Renamed `design-component/` → `atomize-component/`. (b) Demoted `push-system`, `reorganize-components`, `normalize-imports`, `semantic-uplift` from user-invocable workflows to **helpers** (still callable; just not in user-routing). (c) Deleted `atomize-feature/` — its orchestration logic became `SKILL.md` Chain A guidance; its references moved into `design-screen/references/`, `atomize-component/references/`, and `shared/`. (d) Added `--from <existing>.tsx` mode to `atomize-component/workflow.md` (new Steps 0a/0b/0c read source, identify atom candidates, get user approval; new Step 7.5 refactors source to consume extracted atoms; Step 8 manifest gains `atomized_from` with source path). Inner loop unchanged. (e) Built out `design-screen/workflow.md` from placeholder to full 8-step workflow with screen-shell audit → wireframes → atom shopping list → recursive `atomize-component` → frame composition → validate → per-screen completion gate.
- [ ] Phase 7 (conditional) — `wire-code-connect`

The consuming repo may keep its own planning doc with full sequencing
detail. See the repo's `prompts/` or `docs/` for that.
