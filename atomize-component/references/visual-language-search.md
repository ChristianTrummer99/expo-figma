# Visual-Language Search Reference

The algorithm for sourcing a missing atom's visual identity from the
existing app's bespoke components. Loaded by `atomize-component/workflow.md`
Step 3, once per missing atom.

The core question this answers: **"This new atom doesn't exist yet —
what should it look like?"**

The wrong answer is "what looks good according to my training data."
The right answer is "what already exists in this specific app, so the
new atom integrates rather than feels alien."

## Inputs

Per missing atom:

- **Target role**: button-like, input-like, row-like, card-like,
  badge-like, illustration-like, etc.
- **Approximate dimensions / behavior**: full-width pill / inline /
  fixed-size / etc.
- **Why we know it doesn't exist already**: gap analysis from Step 2.

## Algorithm

### 1. Identify the entry points

Read the app's tab / route config:

- Expo Router: `app/(tabs)/_layout.tsx` (lists Tabs.Screen entries)
- React Navigation: the root navigator file

Extract the list of entry-point screens. For typical apps,
typically 3 tabs.

If the consuming repo has a different shape (single-screen app, web,
etc.), use the dominant entry routes.

### 2. BFS the import graph

For each entry-point file:

1. Read its `import` statements.
2. For each imported component that resolves to a file in
   `/components/` (atoms / molecules / organisms / templates / pages):
   add to the visit queue.
3. Also follow imports to `/app/` routes that the entry point pushes
   onto the stack (`router.push('/route')` calls).
4. Limit depth to 3 hops. Deeper rarely yields new visual patterns and
   produces noisy catalogs.

The output is a list of all `.tsx` files reachable from the tab
entry points within 3 hops.

### 3. Per file, look for the target role

Heuristics for finding a visual match per target role:

| Target atom role | What to look for |
|---|---|
| **Button-like (pill CTA)** | `<TouchableOpacity>` or `<Pressable>` with `borderRadius` ≥ 50, full-width style, `padding` ≥ 12, label `<Text>` child. Often inside style factory calls like `createXButtonStyles`. |
| **Button-like (rectangular)** | Same but `borderRadius` ≤ 16. Often the existing `Button` atom or its callers. |
| **Input-like** | `<TextInput>` with a styled container, typically with padding + border. Look for autocomplete: `<NicknameInput>`, `<SearchBar>`, etc. |
| **Row-like (menu / list item)** | `flexDirection: 'row'`, `justifyContent: 'space-between'`, often with icon + label + chevron. Settings screens are dense with these. |
| **Card-like** | `borderRadius` ≥ 8, `backgroundColor` ≠ background, often a `shadowColor` or shadow effect. Many existing `*Card.tsx` files. |
| **Badge-like** | Small inline View with rounded radius + small text. Often inline-defined inside cards. |
| **Empty-state-like** | View with `alignItems: 'center'`, contains a single styled `<Text>` or `<Image>` + `<Text>`. Often labeled `emptyText` or `noResults`. |
| **Icon-tile-like** | Small (28-48px) fixed-size View with `borderRadius`, `alignItems: 'center'`, contains one `<Ionicons>` or `<MaterialIcons>`. |
| **Header-like** | View at the top of a screen with `paddingTop` ≥ Spacing.m, contains a Large Title `<Text>`. |

For each `.tsx` file found in the BFS, scan for matching patterns. If
the file is large (>200 lines), grep for the specific heuristic
pattern before reading the full file.

### 4. Catalog each match

For each match:

```yaml
match:
  file: components/molecules/X.tsx
  pattern: "pill CTA (createXButtonStyles factory call)"
  tokens_used:
    - Spacing.m
    - BorderRadius.circle    # OR magic number 100
    - Typography.size.l
    - colors.primary
  magic_numbers:
    - { name: borderRadius, value: 100, lift_to: BorderRadius.circle }
    - { name: minHeight,    value: 60,  lift_to: 'new semantic.height.cta' }
  caller_count: 45            # how many places import this pattern
  pressed_state: 'opacity 0.5 via activeOpacity prop'
  notes: 'has a marginHorizontal: Spacing.m baked in; designers will override'
```

### 5. Rank and surface

Per atom, present the user with the ranked catalog:

```
ActionButton (atom) — visual-language search results
─────────────────────────────────────────────────────

Candidates ranked by caller count:

★ #1 createFullWidthActionButtonStyles (factory)
    45 callers — auth flow, onboarding, sheets, etc.
    Tokens: Spacing.m, Typography.size.l, neutrals
    Magic numbers found:
      - borderRadius: 100  → lift to BorderRadius.circle
      - minHeight: 60      → lift to semantic.height.cta (new)
    Pressed: activeOpacity={0.7}

  #2 Button.tsx atom variant=submit
    8 callers
    Tokens: Spacing.m, BorderRadius.large (12)
    Different shape (rect not pill); not a match.

Recommendation: use #1 as canonical. Build ActionButton.
Token lifts staged: semantic.radius.circle (already exists),
semantic.height.cta = 60 (new).

Proceed? [yes / edit / pick different / search wider]
```

User picks. Proceed.

## "No source exists" case

Genuinely possible. The ScreenA empty-state pattern in the example had
no canonical existing reference — the closest match
(`RecentItemsSection.tsx` emptyText) was text-only and didn't
test the slot model the spec required.

If the search returns nothing meaningful, present:

```
EmptyStateBlock — no canonical pattern found in existing app.

Closest reference: RecentItemsSection.tsx — text-only empty state,
no headline/body/CTA structure.

Recommendation: build fresh using token-compliant primitives. The
atom's manifest will record `sourced_from: { pattern: 'no canonical
exists; built fresh', closest_reference: 'components/organisms/RecentItemsSection.tsx' }`.

Proceed? [yes / search wider / abort]
```

Build fresh in this case. Mark the manifest accordingly. Don't pretend
a source exists when it doesn't.

## "Multiple disagreeing sources" case

When the search returns 2+ patterns that each have substantial
caller counts AND visually disagree:

```
Card-like atom — visual-language search returned 3 disagreeing patterns:

  OrganismA pattern: radius 40px, no border, heavy shadow
    Used in: 6 places (feature surface)
  
  ProgressCard pattern: radius BorderRadius.xxl (24), 1px border, no shadow
    Used in: 4 places (me tab)
  
  session DisplayCard factory: radius BorderRadius.xxl, no border, optional shadow
    Used in: 8 places (session tab quick actions)

These don't reconcile. Pick canonical OR build all 3 as separate atoms
(OrganismAWrapper, ProgressCardWrapper, DisplayCardWrapper):

  [pick #1] [pick #2] [pick #3] [build all 3] [abort and ask user]
```

Default: ask the user. Don't pick silently — that's how the wrong
canonical gets locked in.

## Heuristics for "good source" vs "skip this match"

- **Good source**: high caller count, consistent tokens across callers,
  recent commits to the pattern, in a feature area adjacent to the new
  feature's surface.
- **Skip**: pattern only used in 1 place, hardcoded values not
  matching any token, in deprecated code paths, in
  feature-internal-only files (e.g., AnatomyFront — the SVG isn't a
  "card source").

## Output of this reference

For every missing atom, this reference's output is a `source_catalog`
entry that `atomize-component` ingests. Concretely:

```yaml
# Pass to atomize-component as input:
target_atom: ActionButton
sourced_from:
  file: design-system/styles/fullWidthActionButton.ts
  type: style-factory
  caller_count: 45
  tokens:
    padding: semantic.spacing.m
    radius: semantic.radius.circle  # was magic 100
    height: semantic.height.cta     # was magic 60 (LIFTED THIS RUN)
    font_size: primitive.font.size.l
    font_family: primitive.font.family.brand.bold
  pressed_state: 'activeOpacity 0.8'
  appearance_variants_observed:
    - primary  (coral bg / white text — 28 callers)
    - secondary (white bg / dark text — 11 callers)
    - dark     (black bg / white text — Apple-style — 2 callers)
    - outline  (transparent + border — 4 callers)
token_lifts:
  - { name: 'semantic.height.cta', value: 60, reason: 'magic-number 45 callers' }
```

This catalog flows into atomize-component's variant-property-design and
code-generation steps, ensuring the new atom inherits the visual
identity of the source rather than being invented.

## Failure modes

| Situation | Response |
|---|---|
| BFS hits a circular import | Cycle-detect; visit each file at most once. |
| File too large to scan thoroughly | Grep for the heuristic pattern first; only read the matched block(s). |
| Pattern observed but uses inline styles instead of token references | Still a match — catalog the inline values + flag them as "should be tokenized" follow-ups. |
| Pattern lives outside `/components/` (e.g., in `/app/(tabs)/`) | Still valid. Tab files often contain inline patterns that should be extracted. The new atom IS the extraction. |
| User wants to skip the search and build from scratch | Allowed. Manifest records `sourced_from: null, search_skipped: true`. |
