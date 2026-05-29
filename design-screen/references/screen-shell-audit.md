# Screen-Shell Pattern Audit Reference

A **once-per-feature** audit (not once-per-atom) that catalogs the
existing app's conventions for screen-level structural patterns. Loaded
by `design-screen/workflow.md`.

Per-atom visual-language search (Step 3) answers "where in the app does
a `<thing>` atom live?" This audit answers a different question:

> **"What are this app's established conventions for how screens are
> *composed*?"**

If the agent skips this audit, it ends up reinventing screen-level
infrastructure poorly — building custom inline headers when
`LargeTitleHeader` already exists, building a plain `ScrollView` when
`RefreshableScrollView` is the convention, etc. This is the most
common failure observed in actual screen-composition runs.

## When to run

Once per feature-build chain (per SKILL.md Chain A), before any
per-atom visual-language search.

If the same feature is built across multiple sessions, re-running the
audit is cheap and idempotent — the catalog is regenerated and any
drift in the app's conventions surfaces.

## What to audit

Six categories. For each: find 2–3 representative existing screens,
extract the pattern, name the canonical implementation.

### Category 1 — Stack-pushed screen header

What component does the app use for screens reached via `router.push`
or stack navigation? Look at:
- The first 3–5 `app/*.tsx` files (not `app/(tabs)/*`) — these are
  stack-pushed routes
- The imports at the top — anything named `*Header*` or `*NavBar*`
- The JSX root — is there a floating overlay component?

Catalog:
- Component name + import path
- Props the screen passes (back button, right action, etc.)
- Animation behavior (does it react to scroll?)

### Category 2 — Modal / sheet header

Bottom sheets and modals use a different header pattern. Look at:
- Components that use `useBottomSheet` or `Modal`
- The top of their visible content

Catalog the same way as Category 1. Common in this codebase:
`StandardSheetHandle` for sheet tops, or no header at all + handle pill.

### Category 3 — Tab-content shell

Tab screens (`app/(tabs)/*.tsx`) have their own conventions: typically
a `LargeTitleHeader` floating overlay + scrollable body.

Catalog:
- Container component (often plain `<View>` with `flex: 1`)
- Header component (likely same as Category 1, just used differently)
- Scroll container (see Category 4)

### Category 4 — Scroll container

Almost every screen has a scroll surface. Catalog the dominant choice:
- `RefreshableScrollView` (likely the convention if pull-to-refresh is
  app-wide)
- Plain `ScrollView` from `react-native`
- `FlatList` for large/virtualized lists
- `SectionList` for grouped lists

Check 5+ screens to confirm the dominant pattern. If multiple, note
which is used for which screen type.

### Category 5 — Empty state

How does the app handle "no data" states? Variants observed:
- Single text line (smallest)
- Text + illustration centered
- Text + illustration + CTA (largest)
- Empty rendering nothing at all

Catalog: which style for which context. The same app may use different
empty-state weights for different sections — that's fine, capture all
observed variants.

### Category 6 — Section divider

How are sections separated in long-scroll screens?
- Section header molecule (e.g., bold title above the section)
- Uppercase subheader (settings.tsx pattern)
- Inline text + horizontal rule
- Whitespace only

For each variant, name the canonical implementation.

## Algorithm

```
1. Enumerate representative screen files:
   - 3 random stack screens from app/*.tsx
   - 3 tab screens from app/(tabs)/*.tsx
   - 2 modal/sheet usages (search for `useBottomSheet` or `Modal`)

2. For each category (1-6 above):
   a. Read each representative file
   b. Look for the category's pattern
   c. Catalog the dominant implementation + any variants

3. Build the screen-shell catalog (see Output section below)

4. Surface to user (see User-Reconciliation section below)
```

## Output format

The audit produces an in-memory `screen_shell_catalog` object:

```yaml
screen_shell_catalog:
  audited_at: '<ISO>'
  audited_screens: [app/settings.tsx, app/(tabs)/me.tsx, ...]

  stack_header:
    canonical: components/organisms/LargeTitleHeader.tsx
    usage: 'pass title + scrollY + leftButton (renderBackButton)'
    used_in: [settings.tsx, me.tsx, screen-b-preferences.tsx, screen-c-library.tsx, ...]
    figma_representation: 'StackHeader molecule (69:7) — static visible state'

  modal_header:
    canonical: components/atoms/StandardSheetHandle.tsx
    usage: 'place at top of sheet content'
    used_in: [...]

  tab_shell:
    canonical: '<View flex:1> + LargeTitleHeader + RefreshableScrollView'
    used_in: [(tabs)/index.tsx, (tabs)/me.tsx, (tabs)/session-tab.tsx]

  scroll_container:
    canonical: components/organisms/RefreshableScrollView.tsx
    usage: 'wraps every scrollable content area; handles pull-to-refresh'
    used_in: '90%+ of scrollable screens'
    variants:
      - { use_case: 'large virtualized lists', component: FlatList }

  empty_state:
    canonical_for_inline_section: '<Text style={emptyText}>No items yet</Text>'
    canonical_for_full_screen: 'EmptyStateBlock molecule (48:11)'
    used_in:
      - { kind: inline-text,  example: 'components/organisms/RecentItemsSection.tsx' }
      - { kind: block-with-cta, example: 'app/items.tsx (when 0 items)' }

  section_divider:
    canonical: components/molecules/SectionHeader.tsx (48:8)
    usage: 'large bold title above grouped content'
    used_in: [session-tab.tsx (sectionTitle inline), settings.tsx (sectionHeaderText for caps), ...]
    variants:
      - { use_case: 'caps subheader for settings', pattern: 'Typography.size.xs + semibold + textSecondary + uppercase' }
```

## User-reconciliation gate

After the audit, surface to the user:

```
Screen-shell pattern audit
──────────────────────────

Stack header:        LargeTitleHeader.tsx (used in 7 screens)
                     Figma: StackHeader molecule (69:7)
Modal/sheet:         StandardSheetHandle + custom sheet content
Tab shell:           View > LargeTitleHeader > RefreshableScrollView
Scroll container:    RefreshableScrollView (90%+ of screens)
Empty state:         text-only inline (this app) OR EmptyStateBlock
Section divider:     SectionHeader molecule (large bold title)

For the upcoming <feature> work:
  - Stack screens: use LargeTitleHeader pattern
  - Empty states: prefer inline text unless the section needs a CTA
  - Sections: use SectionHeader molecule

Confirm? [yes / amend / abort]
```

User approves OR amends. The amended catalog is what design-screen
references for every new screen in the feature.

## What this prevents

Concrete failure modes the audit eliminates:

| Failure | Without audit | With audit |
|---|---|---|
| Custom inline header reinvents LargeTitleHeader | High likelihood — agent writes a `<View><TouchableOpacity><Text/></TouchableOpacity></View>` because that's the path of least resistance | Halt — pattern exists; the agent uses it |
| Plain `ScrollView` ignores app-wide pull-to-refresh | High | Agent imports `RefreshableScrollView` automatically |
| Empty state always uses heavy EmptyStateBlock + CTA, even for inline section | High | Agent matches the inline-text convention to the inline-section context |
| Section header reinvented per screen | Medium | Agent uses `SectionHeader` molecule + matches the canonical pattern |

## Idempotency + drift

If the audit ran in a prior session, the catalog is stored in
`figma.config.yaml.tokens.migration.screen_shell_catalog`. Subsequent
runs:

1. Read the stored catalog
2. Spot-check 1–2 entries against current app state
3. If any entry's `used_in` files no longer reference the canonical
   component, surface as drift — the app may have moved on to a new
   pattern.

## Failure modes

| Situation | Response |
|---|---|
| No clear canonical for a category (multiple patterns with equal usage) | Surface to user during reconciliation; user picks the one to standardize on for new screens |
| App has zero scrollable screens (rare; mostly form-based) | Skip that category |
| Audit finds a deprecated component still being used in 1-2 places | Note the drift; don't auto-promote the deprecated component to canonical |
| User wants the new feature to use a DIFFERENT pattern than the audit found | Allowed — record the deviation in `figma.config.yaml.tokens.migration.atomize_runs.<feature>.shell_deviations` |
