# setup workflow

Bootstrap (or verify) a consuming Expo + React Native repo for the
`expo-figma` pipeline. Idempotent: running on an already-set-up repo
is a no-op that reports the current state.

## When to run

- User says: "set up expo-figma", "initialize the Figma pipeline",
  "bootstrap this repo for expo-figma", "configure for design-to-code"
- First time using `expo-figma` in any repo
- After cloning a project that already uses `expo-figma`
- Before any other `expo-figma:*` sub-workflow when state checks fail

## What this workflow produces

When done, the consuming repo has:

1. `/design-system/tokens.json` — DTCG-format token source of truth
2. `/design-system/tokens.ts` — typed re-export (generated; do not
   hand-edit)
3. `/design-system/styles/` — relocated style factory functions
   (`create*Styles`)
4. `/design-system/figma.config.yaml` — Figma file slug + node-ID
   registry + setup state (e.g., persisted rename map)
5. `/components/{atoms,molecules,organisms,templates}/` — atomic
   folder structure; existing components reorganized into the right
   tier (with user approval per batch)
6. `<Component>.component.yaml` manifests next to each shared
   component
7. A new Figma file with the 5-tier atomic page structure
8. A `CLAUDE.md` reference section pointing at this skill
9. **All legacy token files deleted**; all imports rewritten to the
   new canonical paths

## Loads (in this order)

1. `shared/design-system-contract.md`
2. `shared/token-format.md`
3. `shared/naming-conventions.md`
4. `shared/atomic-structure.md`
5. `shared/reuse-heuristic.md`
6. `setup/references/token-migration.md` (Step 4)
7. `setup/references/manifest-generation.md` (Step 8)
8. `setup/references/figma-config-schema.md` (Step 10)

---

## Step 0 — Confirm scope

This skill targets **Expo + React Native** only. Verify by checking:

- `package.json` contains `expo` AND `react-native`
- AND `app.json` or `app.config.ts` exists at the repo root

If neither matches: **stop**. Tell the user this skill is for
Expo + React Native repos and exit cleanly. Do not modify anything.

Also verify required tools are available:

- The Figma plugin is installed (check: skills `figma:figma-use`,
  `figma:figma-create-new-file` are in the available-skills list)
- If missing, tell the user to run `/plugin install figma` and exit.

### Figma auth probe

**Before any Figma operation later in the workflow**, verify the
MCP server can actually read the file. The plugin being installed
is necessary but not sufficient — OAuth may not be set up.

1. Load `figma:figma-use`
2. Attempt a no-op read via `use_figma` (a tiny Plugin API script
   that returns `figma.currentUser?.name ?? null`)
3. If the call fails with an auth error: stop. Tell the user to
   complete the Figma plugin's auth flow (the figma plugin skill
   surfaces the auth path). Don't proceed to Step 1.
4. If the call succeeds: cache `currentUser` in the session and
   continue.

This catches the auth failure mode at Step 0 instead of Step 9 —
critical because by Step 9 the user has already invested time in
review + approval gates that would otherwise be wasted.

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

This map is passed to the router in any downstream workflow. If a
specialist would later need a missing dep, surface it early so the
user can install before proceeding.

## Step 1 — Probe repo state

Read the repo (no writes) and build a state report. Check:

| Item | Path | Record |
|---|---|---|
| Design system folder | `/design-system/` | exists? subdirs? |
| Canonical token JSON | `/design-system/tokens.json` | exists? DTCG valid? |
| Canonical typed re-export | `/design-system/tokens.ts` | exists? |
| Style factories | `/design-system/styles/` | exists? |
| Legacy token files | `constants/Theme.ts`, `design-system/tokens/*.ts`, `design-system/theme/*.ts`, `theme/*.ts`, `styles/tokens.*`, tailwind theme | list all found |
| Style factory call sites | grep `create\w+Styles\(` across `/components/`, `/lib/`, `/hooks/`, and `/app/` | count |
| Figma config | `/design-system/figma.config.yaml` | exists? file key set? |
| Atomic folders | `/components/{atoms,molecules,organisms,templates}/` | which exist? |
| Shared-component-shaped files | see "Component inventory scope" below | total count + by current folder |
| Manifests | `**/*.component.yaml` under `/components/`, `/lib/`, `/hooks/` | count |
| Direct primitive usage | grep `Spacing\.`, `BorderRadius\.`, etc. across `/components/`, `/lib/`, `/hooks/`, and `/app/` | count of files; sample 5 |
| CLAUDE.md | `<repo-root>/CLAUDE.md` | exists? contains `## Design System (expo-figma)`? |
| Figma file | `figma.config.yaml` → `file.key` | resolvable via Figma MCP? |
| Git status | `git status --porcelain` | clean? |
| Stale design-system docs | `/design-system/README.md`, `/design-system/docs/*.md` | exists? content reference deleted/legacy shapes? |

Render the state as a table for the user.

### Component inventory scope

A "shared component" is any `.tsx` file that:

- Has a default OR named export of a PascalCase identifier
- Whose function/const body returns JSX (renders a tree)
- Is NOT inside `__tests__/` or named `*.test.tsx` / `*.stories.tsx`
- Is NOT a page-style file under `/app/` (those are Expo router
  screens, not shared components)

Scan these locations:

- `/components/**/*.tsx` (primary)
- `/lib/**/*.tsx` (commonly used for shared UI in some repos)
- `/hooks/**/*.tsx` (rare but possible)
- `/screens/**/*.tsx` (if the repo uses this convention instead of
  /app/)

Do NOT scan `/app/**/*.tsx` for shared components — those are
screens by convention in Expo router. Screens are out of scope for
manifest generation; only `implement-screen` touches them.

Why this broader scope: real consuming repos accumulate
component-shaped files in non-`/components/` locations (e.g., a
`VShape` widget under `/lib/vshape/`, or a custom hook that returns
JSX). Missing these means manifests under-count the system and
push-system / sync operate on an incomplete view.

If the broader scan finds shared-component-shaped files OUTSIDE
`/components/`, surface them in Step 2 as candidates for relocation
(as part of the reorg step) OR for keeping in place with a
manifest. Don't auto-decide.

## User-approval checkpoints are mandatory regardless of mode

This workflow has explicit user-approval checkpoints throughout
(token migration preview, reorg approval, cut-clean confirmation,
CLAUDE.md diff, etc.). These are **mandatory human gates** —
they are NOT to be skipped even under auto-mode.

The distinction: auto-mode means "make reasonable judgment calls on
agent-internal decisions" (which heuristic to apply, which order to
inspect files, etc.). It does NOT mean "skip user approvals." When
the workflow says "ask the user," ask the user — even in auto-mode.

A workflow that bypasses these checkpoints to "make progress" is
defeating the purpose of the gates. Surface decisions and wait for
explicit yes/no, even if it takes another turn.

## Step 2 — Plan transformations

Based on Step 1, build an ordered transformation plan. Show the user
which steps will run and which are no-ops. Example output:

```
expo-figma setup — proposed transformations

  [will-run]  Token migration: 6 legacy files → tokens.json (DTCG)
  [will-run]  Generate tokens.ts (typed re-export)
  [will-run]  Move 12 style factories from constants/Theme.ts
              → design-system/styles/
  [will-run]  Folder reorg: 50 components in flat /components/, 7
              sub-folders → /atoms, /molecules, /organisms,
              /templates (proposed mapping shown next)
  [will-run]  Promote 67 direct primitive consumptions to semantic
              aliases (Spacing.m → semantic.spacing.m, etc.)
  [will-run]  Cut clean: delete 13 legacy files, rewrite 234 imports
  [will-run]  Generate 50 component manifests
  [will-run]  Create Figma file "Example - Design System"
  [will-run]  Write figma.config.yaml
  [will-run]  Add expo-figma section to CLAUDE.md

  [no-op]     /design-system/ already exists
  [no-op]     Atomic folders /atoms /molecules /organisms /templates
              already exist (empty)

Proceed with all? (yes / select / no)
```

The user can select individual steps. Never proceed silently.

### Git checkpoint (recommended, not enforced)

Before any destructive step (folder reorg, cut clean), advise:

> Step 7 (cut clean) will delete 13 files and rewrite 234 imports.
> Strongly recommend committing the current state first:
>
>   git add -A && git commit -m "pre-expo-figma-setup checkpoint"
>
> Continue without committing? (yes / commit first)

Setup does not auto-commit. If the user declines, proceed but warn.

## Step 3 — Scaffold missing directories

For each missing directory in the plan:

- `/design-system/` → `mkdir -p`
- `/design-system/styles/` → `mkdir -p`
- `/components/{atoms,molecules,organisms,templates}/` → `mkdir -p`

For each newly-created atomic folder, drop a small `README.md`:

```markdown
# atoms/

Indivisible primitives composed only of React Native primitives.
See `~/.claude/skills/expo-figma/shared/atomic-structure.md`.

Examples: Button, Text, Icon, Avatar, Badge, Input.
```

(With appropriate examples for molecules, organisms, templates.)

Idempotent: existing directories and READMEs are left alone.

## Step 4 — Migrate tokens to DTCG

Load `setup/references/token-migration.md` and follow the procedure.

Brief:

1. Identify source token files (in the consuming repo's case:
   `constants/Theme.ts` + `design-system/tokens/*.ts` +
   `design-system/theme/light.ts`).
2. Parse each. Build the in-memory representation.
3. Classify primitive vs. semantic.
4. **Preserve existing names** by default (`LightTheme.primary` →
   `semantic.color.primary`, NOT `action.primary`). For semantic
   uplift (e.g. `action.primary`), the user invokes the optional
   `expo-figma:semantic-uplift` workflow later.
5. Show proposed `tokens.json` to user; iterate until approved.
6. Write `tokens.json`.
7. Generate `tokens.ts` (typed re-export). Use the template in
   `token-migration.md` if Style Dictionary is not installed.
8. Persist any decisions made (lifted-primitive map, type
   inferences) under `figma.config.yaml` → `tokens.migration`
   for idempotent re-runs.

**Do not delete legacy files here.** Cut clean happens in Step 7
after manifests, factories, and imports are confirmed.

## Step 5 — Propose folder reorganization

Examine current `/components/` layout. For every `.tsx` file (excluding
tests/stories), classify its atomic tier per `shared/atomic-structure.md`
and `setup/references/manifest-generation.md` Step 4.

Build a proposed move map:

```
Proposed component reorganization (50 files):

  Atoms (12):
    components/Button.tsx                  → components/atoms/Button.tsx
    components/AvatarWithFallback.tsx      → components/atoms/AvatarWithFallback.tsx
    components/ui/IconSymbol.tsx           → components/atoms/IconSymbol.tsx
    ...

  Molecules (15):
    components/FormField.tsx               → components/molecules/FormField.tsx
    components/feature-b/SetItem.tsx         → components/molecules/SetItem.tsx
    ...

  Organisms (20):
    components/feature-a/OrganismA.tsx      → components/organisms/OrganismA.tsx
    components/feature-b/OrganismC.tsx → components/organisms/OrganismC.tsx
    ...

  Templates (3):
    components/LargeTitleHeader.tsx        → components/templates/LargeTitleHeader.tsx
    ...

  Unclassified (auto-classifier was unsure — needs your decision):
    components/AnatomyFront.tsx            → ???
    components/AnatomyBack.tsx             → ???
```

User approves per-tier (yes/edit/skip-this-tier) or per-file.
Unclassified files block until the user picks a tier.

Apply approved moves:
- Use `git mv` if the repo is a git repo (preserves history)
- Otherwise `mv`
- After all moves, run a targeted grep+replace on imports:
  - Find: `from '@/components/<old-path>'` (and relative variants)
  - Replace: `from '@/components/<new-tier>/<Name>'`
- Run `tsc --noEmit` after rewrites; if it fails, surface the
  broken imports and ask the user to resolve.

### Deferral as a first-class option

The user can defer Step 5 (decline the reorg) without aborting the
whole workflow. If deferred:

1. Record the proposed mapping in
   `figma.config.yaml.tokens.migration.atomic_reorg`:

   ```yaml
   tokens:
     migration:
       atomic_reorg:
         status: pending      # pending | partial | applied
         proposed_at: <ISO>
         broader_scope_scanned: true  # if scan included /lib /hooks
         mapping:
           - from: components/Button.tsx
             to:   components/atoms/Button.tsx
             tier: atom
             confidence: high
           - from: lib/vshape/VShape.tsx
             to:   components/organisms/VShape.tsx
             tier: organism
             confidence: medium
             reason: 'composes domain logic + sub-components'
           # ...
         unclassified: []     # files agent couldn't tier
   ```

2. Atomic folders (`/components/{atoms,molecules,organisms,templates}/`)
   are still created in Step 3 as scaffolding, BUT they get an
   explicit directive README:

   ```markdown
   # atoms/  (EMPTY — reorg pending)

   The atomic-reorg step was deferred when expo-figma:setup ran.
   The proposed file mapping lives in
   `/design-system/figma.config.yaml` under
   `tokens.migration.atomic_reorg.mapping`.

   To complete the reorg later:
     1. Review the mapping in the YAML
     2. Run expo-figma:setup --resume-reorg (or invoke setup again
        with reorg approval)
     3. Manifests for these files will generate once they're in
        place

   Until then, expo-figma:push-system and :implement-screen will
   operate with partial coverage.
   ```

3. Step 8 (manifests) is conditional: it gates on
   `atomic_reorg.status === 'applied'`. If pending, skip manifest
   generation entirely; report this in Step 12.

4. On a subsequent `setup` invocation, Step 5 reads the existing
   `atomic_reorg.mapping`, re-checks it against the current repo
   state (some files may have moved or been deleted), and offers
   to apply / re-plan / continue deferring.

This means deferred reorg is NOT half-finished work — it's a
documented state with a clear resume path.

## Step 6 — Promote direct primitive consumption to semantic

`shared/design-system-contract.md` says components consume semantic
tokens only. Existing repos commonly violate this (e.g., `Spacing.m`
references a primitive).

For each detected violation (from Step 1's grep):

1. **Add a semantic alias** to `tokens.json` that references the
   primitive. Example:

   ```json
   "semantic": {
     "spacing": {
       "m": { "$value": "{primitive.spacing.16}", "$type": "dimension" }
     }
   }
   ```

2. **Show the full alias proposal** to the user. They approve the
   set of aliases (yes/edit/skip).

3. **Rewrite call sites** to import from the new semantic location.
   This is mostly a no-op at the call-site level because `Spacing.m`
   still refers to the same value — but the import path changes from
   `import { Spacing } from '@/constants/Theme'` to
   `import { Spacing } from '@/design-system/tokens'`.

4. **Run `tsc --noEmit`** after rewrites. Block on failure.

If the user declines this step, the contract violation remains
documented in `figma.config.yaml.tokens.migration.unresolved_violations`
so future audits can surface it.

## Step 7 — Cut clean

Delete legacy token sources and any other files made redundant by
the migration. **Only run after Steps 4–6 are approved and complete.**

Files to delete (verify each exists in this repo before deleting):

- `design-system/tokens/primitives.ts`
- `design-system/tokens/spacing.ts`
- `design-system/tokens/radius.ts`
- `design-system/tokens/typography.ts`
- `design-system/tokens/shadows.ts`
- `design-system/tokens/motion.ts`
- `design-system/tokens/index.ts`
- `design-system/theme/light.ts`
- `design-system/theme/dark.ts`
- `design-system/theme/index.ts`
- `design-system/index.ts` (replaced by tokens.ts; see below)
- `constants/Theme.ts` — but: see "Style factories" sub-step before
  deleting

### Sub-step: relocate style factories

`constants/Theme.ts` exports `create*Styles(colors)` functions that
compose tokens into ViewStyle/TextStyle objects. These are not tokens;
they're style composers. Before deleting `constants/Theme.ts`:

1. Detect each `export const create*Styles = (...)` factory.
2. Move each to `/design-system/styles/<name>.ts` (one file per
   factory). Each file imports needed tokens from
   `@/design-system/tokens`.
3. Rewrite imports at call sites:
   - Find: `from '@/constants/Theme'` matching factory names
   - Replace: `from '@/design-system/styles/<name>'`
4. After all factories are relocated, delete `constants/Theme.ts`.
5. Rewrite any remaining `from '@/constants/Theme'` imports to
   `from '@/design-system/tokens'`.

### Import-rewrite regex coverage

The naive find-and-replace `from '@/constants/Theme'` →
`from '@/design-system/tokens'` MISSES real-world patterns. The
rewriter MUST handle ALL of these:

| Pattern | Example | Notes |
|---|---|---|
| Single-quoted absolute | `from '@/constants/Theme'` | the obvious case |
| Double-quoted absolute | `from "@/constants/Theme"` | both quote styles |
| Backtick (rare) | `from \`@/constants/Theme\`` | rare but exists |
| Relative path one level | `from '../constants/Theme'` | from files one folder down |
| Relative path two levels | `from '../../constants/Theme'` | deeper |
| Multi-level relative | `from '../../../constants/Theme'` | repos with deep nesting |
| Type-only import | `import type { ThemeColors } from '@/constants/Theme'` | DOM-level different syntax |
| Side-effect import | `import '@/constants/Theme'` | also exists |
| Multi-statement: named + type | `import { Spacing, type ThemeColors } from '@/constants/Theme'` | mixed |
| With subpath | `from '@/constants/Theme/index'` | exists in some repos |

Use a regex like:

```
/(from\s+|import\s+)(['"`])(.*?)(\2)/g
```

…then check whether the captured path (group 3) ends in
`/constants/Theme` (with or without `/index` or `.ts`/`.tsx`
extension), and resolves to the file being migrated. Replace ONLY
the path portion; leave quote style intact.

Always test the rewrite by running `tsc --noEmit` AFTER all
substitutions. If any failures involve unresolved imports under
`@/constants/Theme`, `@/design-system/tokens/*`, or
`@/design-system/theme/*`: surface them and ask the user to resolve
before proceeding. Do not delete files if any imports still resolve
to them.

### Final import-rewrite verification

Run `tsc --noEmit` once more. If any failures involve unresolved
imports under `@/constants/Theme`, `@/design-system/tokens/*`,
`@/design-system/theme/*`: surface them and ask the user to resolve
before proceeding. Do not delete files if any imports still resolve
to them.

### Stale design-system doc cleanup

After cut-clean, scan `/design-system/README.md` and
`/design-system/docs/*.md` (if they exist):

1. Walk each file's content
2. Look for references to deleted/legacy shapes:
   - File paths that no longer exist (`design-system/tokens/primitives.ts`,
     `design-system/theme/light.ts`, etc.)
   - Export names that were removed (e.g., references to old
     `LightModeColors` shape that's now flattened in tokens.json)
   - Out-of-date directory structure descriptions
3. For each stale doc, ask the user:

   > Found stale doc: `/design-system/docs/components.md`
   > It still references the deleted file structure under
   > `/design-system/tokens/*.ts`.
   >
   >   (a) Delete it (the new tokens.json + figma.config.yaml are
   >       the source of truth now)
   >   (b) Rewrite it to match the new structure (I propose the
   >       rewrite; you approve)
   >   (c) Leave it (mark as deprecated with a header note)

4. Apply the user's choice.

Default behavior: surface, ask, never silently leave OR silently
delete. Stale docs are misleading; silently leaving them is worse
than deleting them with confirmation.

### Update `hooks/ThemeContext.tsx` (if it exists)

Many Expo+RN repos have a theme context that imports old token
shapes. If detected:

- Rewrite import to `from '@/design-system/tokens'`
- Verify the exported `LightTheme` / `DarkTheme` shape is preserved
  in the new `tokens.ts`
- Run `tsc --noEmit`; resolve any breakages

## Step 8 — Generate component manifests

Load `setup/references/manifest-generation.md` and follow it.

For each `.tsx` file under `/components/{atoms,molecules,organisms,
templates}/` (post-reorg from Step 5):

1. Skip if a manifest already exists.
2. Skip non-components (tests, stories, internal helpers).
3. Generate a best-effort manifest by parsing the file.
4. Show the manifest to the user; keep/edit/skip per file (or batch
   approve by tier).
5. Write approved manifests.

For repos with 50+ components, offer "approve all atoms" /
"approve all molecules" shortcuts. Unclassified components block
until the user picks a tier (atomic is required per the schema).

## Step 9 — Create Figma file

Critical: the Figma plugin requires running its prerequisite skills
before the underlying MCP tools.

1. **Load `figma:figma-create-new-file`** (its mandatory prerequisite).
2. **Resolve the planKey.** The `create_new_file` MCP tool requires
   a `planKey` parameter:
   - Call the Figma plugin's `whoami` flow to list the user's plans.
   - If the user has exactly one plan: use it automatically.
   - If multiple plans: present the list to the user and ask which
     plan should own the new file. Save the choice in
     `figma.config.yaml.file.plan_key` for future reference.
3. **Call `create_new_file`** with:
   - `editorType: "design"` (Design file — NOT `"figjam"`, NOT
     `"slides"`, NOT `"figma"` which is invalid)
   - `fileName`: derived from `package.json` `name`, prettified +
     suffixed: `"Example - Design System"`
   - `planKey`: from step 2
4. **Capture** the returned `fileKey` and file URL.

### Set up the 5-tier page structure

1. **Load `figma:figma-use`** (its mandatory prerequisite).
2. **Call `use_figma`** with the new file's `fileKey` and the
   following Plugin API script (verbatim, this is the literal
   payload):

   ```js
   const desired = [
     '0. Foundations',
     '1. Atoms',
     '2. Molecules',
     '3. Organisms',
     '4. Templates',
     '5. Pages',
   ];

   // Rename the default page to the first desired name
   const first = figma.root.children[0];
   first.name = desired[0];

   // Create the remaining pages in order
   for (let i = 1; i < desired.length; i++) {
     const page = figma.createPage();
     page.name = desired[i];
   }

   // Return the page IDs for the caller to record
   return figma.root.children.map(p => ({ id: p.id, name: p.name }));
   ```

3. **Record the returned page ID list** for Step 10.

### Adopting an existing file (alternative path)

If the user opts to adopt an existing Figma file:
- Skip the `create_new_file` step
- Ask the user for the file URL or key
- Verify reachability via the Figma MCP server
- Inspect existing pages: if the 5-tier structure isn't present,
  ask the user whether to add/rename pages (use the same Plugin API
  script as above, but skip pages that already exist)

## Step 10 — Write figma.config.yaml

Create `/design-system/figma.config.yaml`. Load
`setup/references/figma-config-schema.md` for the full schema.
Initial content (post-Step 9):

```yaml
file:
  key:  <figma-file-key>
  url:  <figma-file-url>
  slug: <repo-name>-ds
  name: <repo display name> - Design System
  plan_key: <selected plan key>
  created: <ISO date>
  created_by: expo-figma:setup

pages:
  foundations: '0. Foundations'
  atoms:       '1. Atoms'
  molecules:   '2. Molecules'
  organisms:   '3. Organisms'
  templates:   '4. Templates'
  pages:       '5. Pages'
  # Map of page name → Figma page ID (returned from Step 9):
  ids:
    foundations: '<id>'
    atoms:       '<id>'
    molecules:   '<id>'
    organisms:   '<id>'
    templates:   '<id>'
    pages:       '<id>'

variables:
  collections: []  # populated by push-system

components:
  registered: 0  # populated by push-system

tokens:
  migration:
    # Records of decisions made during this setup run, so re-runs are
    # idempotent. See token-migration.md for schema.
    primitives_lifted: []
    type_inferences: {}
    semantic_aliases_added: []
    unresolved_violations: []

settings:
  promotion_threshold: 2
  reuse_threshold: 3
  ask_before_token_create: true
  ask_before_component_create: true
```

## Step 11 — Update CLAUDE.md

1. If no `CLAUDE.md` at repo root: create one with just the
   skill reference section.
2. If `CLAUDE.md` already contains the literal heading
   `## Design System (expo-figma)`: skip.
3. Otherwise: prepare the section to add (verbatim):

```markdown
## Design System (expo-figma)

For any work involving design tokens, Figma, component creation or
modification, screen implementation from Figma, or design-system
drift detection — invoke the `expo-figma:*` skill. Full rules in
`~/.claude/skills/expo-figma/shared/`.

Sub-workflows:
- `expo-figma:atomize-component` — interactive AI → Figma for atoms/molecules
- `expo-figma:design-screen` — composer for full screens
- `expo-figma:implement-screen` — Figma → code with manifest resolution
- `expo-figma:sync` — drift detection between Figma and code
- `expo-figma:semantic-uplift` — optional rename pass to true semantic names
- `expo-figma:audit` — periodic skill maintenance
```

4. **Determine the insertion point:**
   - If a `# Memory` section exists, insert immediately before it.
   - Otherwise, append to the end of the file with a blank-line
     separator.

5. **Show the diff** to the user before writing. They approve.
   Never silently modify the file.

## Step 12 — Final report

Print a structured summary distinguishing what was done from what
was deferred or skipped:

```
expo-figma setup complete.

Created:
  ✅ /design-system/tokens.json (147 tokens migrated)
  ✅ /design-system/tokens.ts (typed re-export)
  ✅ /design-system/styles/ (12 factory files)
  ✅ /design-system/figma.config.yaml
  ✅ Atomic folders /atoms /molecules /organisms /templates
  ✅ 50 components reorganized (12 atoms, 15 molecules, 20 organisms,
       3 templates)
  ✅ 67 primitive consumptions promoted to semantic aliases
  ✅ 234 imports rewritten
  ✅ 50 component manifests
  ✅ Figma file: "Example - Design System"
       https://figma.com/file/<key>
  ✅ CLAUDE.md updated

Deleted (cut clean):
  - constants/Theme.ts
  - design-system/tokens/primitives.ts
  - design-system/tokens/spacing.ts
  - design-system/tokens/radius.ts
  - design-system/tokens/typography.ts
  - design-system/tokens/shadows.ts
  - design-system/tokens/motion.ts
  - design-system/tokens/index.ts
  - design-system/theme/light.ts
  - design-system/theme/dark.ts
  - design-system/theme/index.ts
  - design-system/index.ts

Unclassified (you decided):
  - components/AnatomyFront.tsx → atom
  - components/AnatomyBack.tsx → atom

Deferred (you skipped):
  - 3 components couldn't be auto-classified and you skipped them:
      components/.../X.tsx
      components/.../Y.tsx
      components/.../Z.tsx
    Their manifests have `atomic: unknown`. Resolve via
    `expo-figma:audit` later.

Validators (Phase 2+):
  - Not yet available. Will run after push-system is built.

Next steps:
  1. Run expo-figma:push-system to populate Figma with tokens +
     components.
  2. (Optional) Run expo-figma:semantic-uplift to rename to true
     semantic token names (action.primary, text.primary, etc.).
```

## Idempotency rules

Re-running setup on a configured repo must be safe and useful:

- **Step 1** always runs (state probe).
- **Step 3** (scaffold dirs) is a no-op when dirs exist.
- **Step 4** (token migration) reads
  `figma.config.yaml.tokens.migration` to skip already-applied
  decisions. New source-file changes since `last_migration_at`
  are surfaced as a diff against existing `tokens.json`.
- **Step 5** (reorg) skips files already in the correct atomic
  folder per their current manifest. New files in flat layout are
  surfaced for tier selection.
- **Step 6** (primitive promotion) skips violations that were
  already promoted (tracked in
  `figma.config.yaml.tokens.migration.semantic_aliases_added`).
- **Step 7** (cut clean) skips files that don't exist (already
  deleted). If files have been re-created (e.g., the user manually
  rewrote `constants/Theme.ts`), surface and ask before deleting
  again.
- **Step 8** (manifests) skips components that already have a
  manifest. Detects manifest drift (code changed since
  `last_synced`) and surfaces for refresh.
- **Step 9** (Figma file) skips if `figma.config.yaml.file.key`
  resolves via MCP. To force re-creation, the user must explicitly
  say "create a new Figma file" (and confirm the destructive intent).
- **Step 10** (figma.config.yaml) updates only changed fields.
- **Step 11** (CLAUDE.md) is a no-op when the literal heading
  marker exists.

## Failure modes

| If… | Then… |
|---|---|
| Repo isn't Expo + RN | Stop at Step 0. Don't modify. |
| `figma` plugin not installed | Stop at Step 0. Tell user how to install. |
| Token source file can't be parsed | Print the parse error, show the offending file, ask user to migrate manually or paste a sample `tokens.json`. |
| Atomic classification ambiguous for a component | Mark `atomic: unknown`, block until user resolves. Never auto-pick a tier. |
| Import rewrite leaves `tsc --noEmit` broken | Surface the failing import. Don't delete legacy files until imports resolve. |
| `figma-create-new-file` returns multiple plans | Ask user to pick. Persist choice. |
| `figma-create-new-file` fails (network, auth, plan limit) | Stop. Print error. Don't write `figma.config.yaml`. |
| `use_figma` script fails (page already exists, etc.) | Skip just that page. Continue. Report at the end. |
| User declines any sub-step | Skip just that sub-step; do the rest. Note skip in final report. |
| Git working tree dirty when destructive step planned | Warn; suggest commit; proceed only if user explicitly agrees. |

## Validators run after setup

Run from `validators/` (Phase 2+):

- `manifest-consistency` — every manifest parses; every `figma.node_id`
  field is present (even if empty); every `code.path` resolves
- `atomic-placement` — components in atomic folders match their
  declared atomic tier (folder = manifest)
- `naming-convention` — component names match file names match
  manifest names

For Phase 1, these don't exist yet — print a note and skip.
