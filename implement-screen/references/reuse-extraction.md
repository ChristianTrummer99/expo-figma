# Reuse Extraction

How to identify and propose new shared components from patterns
in the screen being implemented. Loaded by
`implement-screen/workflow.md` Step 5.

## What we're looking for

Patterns of 3+ identical structures in the current screen, OR
patterns appearing in this screen + ≥2 existing screens. Per the
rule of three from `shared/reuse-heuristic.md`.

## Pattern detection algorithm

```
candidates = []

// 1. Walk the resolution table from Step 4
// Each unresolved instance has an inlined structure
unresolvedStructures = resolutionTable.filter(r => !r.resolved)

// 2. Group by structural similarity
// Two structures are "similar" if they have the same:
//   - Auto-layout direction
//   - Set of child node types (Text, Image, Pressable, etc.)
//   - Set of child node roles (from layer names)
//   - Same accessibility shape (same accessibilityRole)
groups = groupByStructure(unresolvedStructures)

// 3. For each group, count occurrences
for group in groups:
  inScreenCount = group.length
  crossScreenCount = countSimilarInOtherScreens(group.pattern)
  totalCount = inScreenCount + crossScreenCount

  if totalCount >= 3:
    candidates.push({
      pattern: group.pattern,
      proposedName: suggestName(group.pattern),
      proposedTier: inferTier(group.pattern),
      proposedVariants: inferVariants(group),
      proposedSlots: inferSlots(group),
      proposedTokens: collectTokens(group),
      useSites: [...inScreen, ...crossScreen],
      inScreenCount,
      crossScreenCount,
      totalCount,
    })

return candidates
```

## Naming suggestions

Generate name candidates from the pattern:

1. **Layer names in Figma.** If the structure has layers named
   `Avatar`, `Name`, `StatusBadge`, propose `PartnerRow` (combines
   the dominant verbs / nouns).
2. **Component context.** If the pattern is inside a `OrganismA`,
   suggest a `<Entity>`-prefixed name (`EntityRowMolecule`).
3. **Layer roles.** If the dominant role is "row" (horizontal
   layout), propose `<Role>Row`. If "tile" (square cards), `<Role>Tile`.

Always surface 2–3 name candidates to the user; they pick.

## Tier inference

Apply the same rules as `atomize-component/references/atomic-classification-prompts.md`:

- Pattern composes only RN primitives + atoms → molecule candidate
- Pattern composes molecules → organism candidate
- Pattern is data-driven (uses a domain object as input) →
  organism candidate

If ambiguous: surface to user with a brief question.

## Cross-screen detection

To know if a pattern appears in OTHER screens, scan the repo:

```
scan /components/ + /app/ for files containing a JSX subtree
matching the candidate's structural fingerprint.
```

Use AST-level matching, not text matching:

1. Parse each `.tsx` file in `/app/` and `/components/`
2. Walk JSX trees
3. For each JSX subtree of ≥3 nodes, compute a structural
   fingerprint (no content, just structure)
4. Compare to candidate fingerprints

### Structural fingerprint definition

A subtree's fingerprint is a canonical serialization of its
structure with content stripped:

```
fingerprint(node) =
  if node is JSX:
    serialize as: <TagName props=[sortedPropNamesOnly] children=[childFingerprints joined]>
  if node is Text content:
    "_TEXT_"
  if node is JS expression (e.g. {variable}):
    "_EXPR_"

# example:
# <View>
#   <Avatar source={x} />
#   <Text>{label}</Text>
#   <Badge variant={status} />
# </View>
# →
# <View children=[
#   <Avatar props=[source] children=[]>,
#   <Text props=[] children=[_EXPR_]>,
#   <Badge props=[variant] children=[]>
# ]>
```

Two subtrees match if their fingerprints are equal.

This catches:
- Same JSX shape with different content (the goal)
- Same JSX shape with different prop values (also the goal)

This does NOT catch:
- Same visual result via different JSX (acceptable — the structural
  view IS the abstraction we want to enforce)
- Semantically equivalent but structurally different patterns
  (rare; if it matters, audit catches them via learnings later)

### Performance

For a repo with ~100 components × average 50 JSX nodes per file:

- ~5000 JSX nodes total
- ~2000 subtrees of ≥3 nodes
- 2000 × 2000 pairwise comparisons = 4M; expensive

Optimization: bucket subtrees by their root tag name + child count
first. Most buckets have <100 entries, reducing real comparisons
to ~100k. Acceptable for an offline workflow (~5 seconds per
implement-screen run).

### Caching

Within a session, cache the fingerprint of every file by its
content hash. Re-runs against the same repo state skip re-parsing.

Approximate matching is OK — the goal is "does this pattern
recur?", not exact identity.

## Surfacing candidates to the user

Present each candidate as a structured decision:

```
─────────────────────────────────────────────────────────
Reuse candidate #1
─────────────────────────────────────────────────────────

  Pattern: row containing Avatar + name Text + StatusBadge
  Structure:
    <Pressable accessibilityRole="button">
      <Avatar />
      <View>
        <Text>{name}</Text>
        <StatusBadge state={...} />
      </View>
    </Pressable>

  Use sites:
    in this screen (app/feature-a/[id].tsx):
      - Lines 67, 82, 97, 112 (4 instances)
    in components/organisms/OrganismA.tsx:
      - Lines 124, 156 (2 instances)
    TOTAL: 6 use sites

  Suggested:
    Name: PartnerRow (also offered: MemberRow, ParticipantTile)
    Tier: molecule
    Path: components/molecules/PartnerRow.tsx
    Variants: { selected: boolean }
    Slots: { children, leadingIcon }
    Tokens: existing — no new tokens needed

Choice:
  (a) Extract — I'll run atomize-component for PartnerRow, then come back here
  (b) Inline (4 in this screen; 2 in OrganismA stay too — drift risk)
  (c) Pick different name (a, b above with edits)
  (d) Defer (note for audit later; inline for now)
  (e) Cancel the whole workflow

─────────────────────────────────────────────────────────
```

## What happens per choice

### (a) Extract

Recursive flow:
1. Save current `implement-screen` session state
2. Invoke `atomize-component` workflow for the candidate
3. atomize-component runs through its steps (classify, plan,
   token gaps, create Figma component, generate code, write
   manifest)
4. When atomize-component completes, return to `implement-screen`
5. Update the resolution table: the pattern now resolves to the
   newly-extracted component
6. Continue to Step 6 (plan output)

If the user wanted to extract multiple candidates: do them one at
a time, sequentially. After each extraction completes, refresh the
resolution table.

### (b) Inline

Record the inlining decision. The screen will contain repeated
JSX for the pattern. Log to `learnings/`:

```yaml
---
trigger: 'reuse pattern detected with 4+ use sites but user opted to inline'
note: 'PartnerRow pattern inlined in app/feature-a/[id].tsx; consider extraction in next audit'
seen: 1
---
```

If the same pattern surfaces in 3 future implement-screen runs
with the user choosing inline each time, `audit` flags it as a
persistent unresolved-extraction candidate.

### (c) Pick different name

Use the user's name; otherwise proceed with (a).

### (d) Defer

Log to `learnings/` as a deferred-extraction note. Inline this
screen for now. Audit picks it up later.

### (e) Cancel

Exit the whole implement-screen workflow. No code written.

## Limits

- **Maximum new components per screen: 3.** If reuse extraction
  suggests more than 3 new components in one screen, the user is
  going to be exhausted by the recursive sessions. Surface a
  warning: "5+ extractions are proposed — consider doing 2 now,
  defer the rest to a focused refactor pass." User can override.

- **No same-tier extraction loops.** If the user just extracted
  a molecule and a new candidate would compose that molecule into
  another molecule of the same type → flag the loop. Reuse
  extraction shouldn't create circular dependencies.

## Cross-component pattern checking

If the candidate's structural fingerprint matches an existing
component, this isn't a NEW component — it's the existing one in
disguise. Surface:

> Detected pattern that matches `components/molecules/MemberRow.tsx`.
> Did you mean to use MemberRow instead of inlining? (most likely
> the Figma instance was created from the same source but Figma
> didn't preserve the component link.)

Options:
- Yes — replace inline structure with MemberRow imports (and ask
  push-system to re-establish the Figma↔code link)
- No — proceed with extraction (the user thinks the pattern needs
  a distinct identity)

## Final report inclusions

In the workflow's Step 10 final report, include reuse-extraction
results:

```
Reuse extraction:
  Candidates surfaced: 3
  Extracted: 1 (PartnerRow → components/molecules/PartnerRow.tsx)
  Inlined: 1 (TagPill — 3 instances; user chose inline)
  Deferred: 1 (TimestampBadge — 4 instances; flagged for audit)
```

Audit eventually surfaces inlined/deferred candidates as future
extraction targets.
