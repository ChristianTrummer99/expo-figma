# Name-Collision Reference

Detect and resolve duplicate component filenames before moving any
file. Loaded by `reorganize-components/workflow.md` Phase 0.3.

The new atomic layout is flat per tier — there's only one
`/components/organisms/Header.tsx`. If the repo currently has
`auth/Header.tsx`, `feature-b/Header.tsx`, and `features/Header.tsx`, all
three would collide at the destination. Must rename before moving.

## Detection procedure

1. For each `shared-component` from discovery (Phase 0.1), compute the
   proposed destination path: `/components/<tier>/<filename>.tsx`.
2. Group by proposed destination.
3. **Any group with > 1 file = collision.**
4. Surface all collisions to user as one batch.

## Rename strategy

For each collision group, propose names per the following rules
(applied in order — first that yields uniqueness wins):

### Rule A — Feature-prefixed name

Prefix the existing feature subdir (PascalCase) to the filename:

```
auth/Header.tsx       → AuthHeader.tsx
feature-b/Header.tsx    → MoleculeF.tsx
features/Header.tsx    → MoleculeB.tsx
```

This is the most descriptive option. The new names are also better
search targets repo-wide than the bare "Header".

Rationale: the feature context that the subdir provided is now baked
into the filename. The atomic-tier folder loses the "what's it for"
signal that the feature subdir gave; the rename restores it.

### Rule B — Tier-prefixed name (only if Rule A doesn't disambiguate)

If two files in the same feature dir collide (rare — implies the dir
already had a duplicate, which is itself broken), prefix the tier:

```
auth/forms/Header.tsx     → AuthFormHeader.tsx
auth/landing/Header.tsx   → AuthLandingHeader.tsx
```

### Rule C — Numbered suffix (last resort)

If both A and B fail to disambiguate, append a numeric suffix and
**halt for user override** — the situation suggests the components
should probably be deduplicated, not differentiated.

## User-approval format

Render to user:

```
Name collisions to resolve (3 groups, 7 files):

Header (3 files):
  components/auth/Header.tsx     → components/organisms/AuthHeader.tsx
  components/feature-b/Header.tsx  → components/organisms/MoleculeF.tsx
  components/feature-a/Header.tsx  → components/organisms/MoleculeB.tsx

Card (2 files):
  components/feature-b/Card.tsx    → components/organisms/OrganismG.tsx
  components/feature-a/Card.tsx    → components/organisms/OrganismA.tsx
                                                       ⚠ already exists in target dir

Form (2 files):
  components/auth/Form.tsx       → components/organisms/AuthForm.tsx
  components/onboarding/Form.tsx → components/organisms/OnboardingForm.tsx

Approve renames? [yes / edit per-group / abort]
```

Highlight any case where the proposed rename **still collides** with
an existing file (e.g., `OrganismA.tsx` already exists at the
destination because it was the dominant name pre-reorg). In that
case, propose alternative names and halt for user input.

## Applying renames

Renames happen as part of Phase 0 (before any tier moves). The
sequence per renamed component:

1. **Rename the `.tsx` and all siblings** (use the unit from
   `sibling-detection.md`):
   ```
   git mv components/auth/Header.tsx       components/auth/AuthHeader.tsx
   git mv components/auth/Header.test.tsx  components/auth/AuthHeader.test.tsx
   ```
2. **Rename the exported component name inside the file** to match
   (per `shared/naming-conventions.md` — file name = component name).
3. **Rewrite all importers** to the new name (use
   `import-rewrite.md`'s import-name-aware rewrite — both the path
   AND the imported binding change).
4. **Update test descriptions** (`describe('Header', ...)` →
   `describe('AuthHeader', ...)`).
5. **tsc + lint check.**
6. **Commit.**
   ```
   git commit -m "expo-figma reorg: rename Header → AuthHeader (pre-collision)"
   ```

Renames happen one at a time and get their own commits — they're as
disruptive as a regular component move.

## Idempotency

Re-running the reorg skill on a repo that already has renames applied
must be safe. Track applied renames in
`figma.config.yaml.tokens.migration.atomic_reorg.renames_applied`:

```yaml
renames_applied:
  - from: 'auth/Header'        # path relative to /components/, no .tsx
    to:   'auth/AuthHeader'    # still in old location at this point
    component_name_before: 'Header'
    component_name_after: 'AuthHeader'
    applied_at: '<ISO>'
```

On re-run, skip groups whose renames are already in the record.

## Edge cases

### Component name doesn't match filename pre-rename

If `auth/Header.tsx` exports a component named `AuthHeader` (already
correctly named, just wrong filename), the rename simplifies to a
file rename only — no component-name change, no import-binding
rewrite. Just path rewrites.

### Default-export with no component name

`export default function (props) { return <View/> }` — anonymous.
The component is referenced by the importer's binding, which can be
anything. Rename only affects the path. Recommend adding a named
function during the rename for clarity.

### Rename creates a NEW collision

If proposed `AuthHeader.tsx` already exists somewhere else in the
repo (e.g., previously extracted), that's a halt-and-resolve
situation. Surface clearly.

### Re-export through index.ts

If a sibling `index.ts` re-exports `{ Header as AuthHeader }` already,
the rename should respect the existing rename and just adjust paths.
Detect via grep and surface in the proposal.

## Failure modes

| Situation | Response |
|---|---|
| User declines renames | Halt at user gate. Cannot proceed without resolution. |
| Proposed rename still collides | Surface alternatives; require user choice |
| `git mv` fails | Surface error; do not silently continue with partial rename |
| Multiple files have the SAME pre-rename component name AND identical implementations | Surface as deduplication candidate, not just rename |
