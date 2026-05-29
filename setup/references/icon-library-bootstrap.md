# Icon Library Bootstrap Reference

Recipe for building an icon library in the consuming repo's Figma file,
sourced from the codebase's actual icon set. Loaded by
`setup/workflow.md` and `atomize-component/workflow.md` Step 0 when no
icon library exists yet.

The pattern: take the icon set the app uses at runtime (Ionicons via
`@expo/vector-icons`, or similar), import the matching SVG sources
into Figma as named Components, and reference them via INSTANCE_SWAP
in any molecule/organism that needs an icon.

This prevents the "text glyph as a placeholder for a chevron" failure
mode: every Figma representation of a UI surface that uses an icon
references a real icon component, not a fallback character.

## When to run

- **During `setup`**: optional — can defer until icons are first needed
- **At first `atomize-component` or `design-screen` run**: mandatory precondition — fail
  with a "run icon bootstrap first" message if the icons frame is
  missing
- **On demand**: extend the library when a new icon is needed; the
  recipe is incremental

## Required inputs

1. **The icon source**: GitHub repo (or CDN) hosting raw SVG files
   for the icon set the codebase uses. For `@expo/vector-icons`:
   - Ionicons: `https://raw.githubusercontent.com/ionic-team/ionicons/main/src/svg/<name>.svg`
   - MaterialIcons: `https://raw.githubusercontent.com/google/material-design-icons/master/symbols/web/<name>/materialsymbolsoutlined/<name>_24px.svg`
   - Adapt URL pattern per the icon set's repo layout
2. **The icon list**: which icons to fetch. Start with a baseline of
   10–15 common ones the upcoming feature will use; extend later.
3. **Target rendering size**: pixel size icons render at in the app
   (typically 24×24 for Ionicons; check the dominant `<Ionicons
   size={N} />` usage in the codebase).

## Recipe

### Step 1 — Identify the icon set

Read the codebase:

```bash
grep -rh "from '@expo/vector-icons'" --include="*.tsx" --include="*.ts" components app | head
```

Look at which families are imported (`Ionicons`, `MaterialIcons`,
`MaterialCommunityIcons`, etc.). The dominant one is the icon set
to bootstrap.

For typical Expo + RN apps using @expo/vector-icons: Ionicons is often the dominant set (200+ uses common in mature codebases).

### Step 2 — Pick the baseline icon list

Start with 10–15 icons. A reasonable baseline for any productivity app:

```
chevron-back, chevron-forward, add, search-outline, grid-outline,
ellipsis-horizontal, sparkles, repeat, reorder-three-outline,
pencil-outline, close-outline
```

Per-feature additions get added as the feature needs them — the
library is incremental, not exhaustive.

### Step 3 — Fetch SVG sources

```bash
mkdir -p /tmp/icons
for icon in <names>; do
  curl -sL "https://raw.githubusercontent.com/ionic-team/ionicons/main/src/svg/${icon}.svg" \
    -o "/tmp/icons/${icon}.svg"
done
```

Verify each file downloaded successfully (200 response, non-empty).

### Step 4 — Build Figma components via `figma.createNodeFromSvg()`

In a single `use_figma` call, embed each SVG string and import:

```js
const ATOMS_PAGE_ID = '<consuming repo's Atoms page id>';
await figma.setCurrentPageAsync(await figma.getNodeByIdAsync(ATOMS_PAGE_ID));

// SVG strings embedded inline (one per icon to bootstrap)
const ICONS = {
  'chevron-back': '<svg xmlns="..." viewBox="0 0 512 512">...</svg>',
  // ... etc
};

// Container frame
const iconsFrame = figma.createFrame();
iconsFrame.name = 'Icons';
iconsFrame.layoutMode = 'NONE';
iconsFrame.x = <chosen position>;
iconsFrame.y = <chosen position>;

const SCALE = 24 / 512;   // Ionicons native viewBox is 512×512
const COLS = 6;
const CELL = 64;
const PAD = 16;

const createdIcons = {};
Object.entries(ICONS).forEach(([name, svg], i) => {
  // Import SVG → frame at native size (512×512 for Ionicons)
  const imported = figma.createNodeFromSvg(svg);
  imported.rescale(SCALE);   // → 24×24

  // Wrap in a named Component
  const c = figma.createComponent();
  c.name = `Icon/${name}`;
  c.resize(24, 24);
  c.fills = [];
  c.appendChild(imported);
  imported.x = 0;
  imported.y = 0;

  // Position in a grid inside the container
  const row = Math.floor(i / COLS);
  const col = i % COLS;
  c.x = PAD + col * CELL;
  c.y = PAD + row * CELL;
  iconsFrame.appendChild(c);

  createdIcons[name] = c.id;
});

// Resize container to fit
const rows = Math.ceil(Object.keys(ICONS).length / COLS);
iconsFrame.resize(COLS * CELL + PAD * 2, rows * CELL + PAD * 2);

return { createdIcons, iconsFrameId: iconsFrame.id };
```

### Step 5 — Update `figma.config.yaml`

Add one entry per icon under `components.entries`:

```yaml
components:
  entries:
    'Icon/chevron-back':    { figma_node_id: '<id>', atomic: atom, kind: Component, note: 'Ionicons chevron-back, 24×24' }
    'Icon/chevron-forward': { figma_node_id: '<id>', atomic: atom, kind: Component }
    # ... etc
```

These are atom-tier components — they go through normal manifest
discipline (sync workflows track them, audit surfaces drift, etc.).

## Naming convention

`Icon/<ionicons-name>` — slash separator, lowercase, hyphenated.

Why: when the code uses `<Ionicons name="chevron-back" />`, the
Figma component name `Icon/chevron-back` mirrors it 1:1. No translation
table needed between Figma and code.

## Tinting (don't do per-instance unless you have to)

Default: Ionicons SVGs render black (`#000`) by default — this matches
`Colors.text` in most light-mode designs. **Leave icons un-tinted** in
Figma; per-instance color comes at code time via Ionicons' `color`
prop, not Figma.

If you DO need per-instance Figma tinting (e.g., a feature with
colored icons inside tiles where the visual matters at design time):

- ONLY tint `strokes` for outline-style icons (Ionicons outline icons
  use `fill:none` + `stroke:#000`); do NOT blanket-set `fills` — it
  fills the container frame with the tint color and breaks the icon
- For solid icons (filled paths), tint `fills` but verify by inspecting
  the SVG source first

See `shared/figma-plugin-pitfalls.md` for the full
recipe + recovery if you've already broken an icon.

## Per-feature extension

When `atomize-component` or `design-screen` runs and needs an icon not in the library:

1. Halt and surface: "Need `Icon/<name>` — extending the library"
2. Run Steps 3–5 of this recipe for just the new icon(s)
3. Resume the feature build

Don't auto-extend silently — the user should know the library grew.

## Idempotency

Re-running the bootstrap on an existing library:

- Read existing components named `Icon/*` from the Figma file
- Skip any name already present (don't create duplicates)
- Only fetch + import the missing ones

A bootstrap with an empty diff is a no-op.

## Failure modes

| Situation | Response |
|---|---|
| `curl` fails for an icon name | The name may not exist in that icon set. Surface; ask user to verify the name or pick a substitute |
| Icon set has different scale (e.g., MaterialIcons 24×24 native) | Adjust `SCALE` constant accordingly (1.0 instead of 24/512) |
| `createNodeFromSvg` returns null or errors | The SVG file may be malformed. Inspect the file content; re-fetch |
| The icon doesn't visually match Ionicons after rescale | createNodeFromSvg sometimes converts strokes to filled paths. Compare against the source SVG; if the conversion is wrong, manually adjust strokes/fills before wrapping in the Component |
| Multiple icon sets used in the codebase (Ionicons + MaterialIcons) | Run bootstrap per set; separate them by name prefix (`Icon/io-*` vs `Icon/md-*`) or by container frame |

## What this recipe does NOT do

- Doesn't claim to mirror every Ionicon. Builds only the icons the
  consuming repo's features need.
- Doesn't add the icon set to the consuming repo's runtime dependencies
  — assumes `@expo/vector-icons` (or equivalent) is already installed.
- Doesn't generate Code Connect mappings — those come from the
  `wire-code-connect` workflow (Phase 7).
