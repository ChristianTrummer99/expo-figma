# Resolution Actions

What to actually DO for each drift classification when the user
approves. Loaded by `sync/workflow.md` Step 6.

This is the action mapping — drift type → command(s) to execute.

## TOKEN-VALUE (Figma → Code)

The Figma variable changed; pull to `tokens.json`.

1. Find the token in `tokens.json` matching the path
2. Update its `$value`
   - If the new value is a hex/dimension → write directly
   - If the new value resolves to an existing primitive → write
     as a `{ref}` alias
3. Regenerate `tokens.ts` (use the resolver template from
   `setup/references/token-migration.md`)
4. Run `typescript-passes` validator on the touched code paths
   (look up files that import this token; check tsc on them)
5. Update the manifest entry in
   `figma.config.yaml.variables.collections[].tokens` if the
   resolved hex changed

Snapshot before write: copy `tokens.json` to
`.expo-figma/snapshots/<timestamp>-tokens.json` so rollback is
possible.

## TOKEN-CODE (Code → Figma)

A token was added or value-changed in `tokens.json`; push to Figma.

1. Look up the Figma collection that should hold this token
   (per the domain → collection mapping in
   `push-system/references/variable-collections.md`)
2. Load `figma:figma-use`
3. Call `use_figma` with a Plugin API script:
   - If the variable exists with same name → update its value
   - If not → create the variable, set its value, return ID
4. Update `figma.config.yaml.variables.collections[].tokens` with
   the new entry
5. If the token is a shadow → create/update the Figma effect
   style (per `push-system/references/variable-collections.md`)

## TOKEN-RENAMED-FIGMA

A variable's name in Figma changed. Delegate to
`expo-figma:semantic-uplift` with the rename mapped:

1. Save current sync session state
2. Invoke `semantic-uplift` with a forced rename:
   `<old-path>: <new-path>`
3. semantic-uplift handles the cross-surface rename
4. When it returns, sync resumes and refreshes the manifest

## COMPONENT-VISUAL (Figma → Code) — variable rebinding

The Figma component's fill (or stroke, etc.) was rebound to a
different variable. The code needs to use the same token now.

1. Find the code file that consumes the old token reference
2. Use a targeted replace:
   - `colors.action.primary` → `colors.action.accent` (per the
     resolved token names in the session)
3. Run `tsc --noEmit` and ESLint on touched files
4. Don't touch other parts of the component file — the change is
   surgical

If the file has multiple references to the old token and only
SOME should switch: surface to user. The default sync assumes
all-or-nothing per component.

## COMPONENT-VISUAL (Figma → Code) — raw value drift

The Figma component now uses a raw color/dimension instead of a
variable binding. This is a contract violation.

1. Log to `learnings/` ("Figma manual edit broke variable
   binding")
2. Find the nearest matching token (per
   `implement-screen/references/manifest-resolution.md` "Nearest
   token algorithm")
3. Surface to user:

   > Figma changed Button fill to raw #FF5733 (no variable
   > binding). Nearest existing token: semantic.color.action.accent
   > (#FF5839; ΔE = 1.8). Options:
   >   (a) Re-bind in Figma to action.accent + update code
   >   (b) Add a new token for #FF5733 and bind both sides
   >   (c) Skip — leave the contract violation

## COMPONENT-STRUCTURAL (Figma → Code) — new variant value

The Figma component-set has a new variant value (e.g., `Variant`
gained `'ghost'`).

1. Save current sync session state
2. Invoke `atomize-component`'s "Adding a variant" branch with
   inputs:
   - Existing manifest
   - The new variant value
3. atomize-component prompts for the implementation details, adds
   the new value to the TypeScript prop union, generates the
   styling for the new variant
4. When it returns, sync refreshes the manifest

## COMPONENT-STRUCTURAL (Figma → Code) — new slot

Similar to new variant. Delegate to atomize-component.

## COMPONENT-STRUCTURAL (Figma → Code) — removed variant / slot

This is a public API removal — surface to user first:

> Figma component Button no longer has variant 'tertiary'. Code
> currently uses this variant at 4 sites:
>   - app/onboarding.tsx:42
>   - app/profile.tsx:67
>   - components/molecules/CTA.tsx:18
>   - ...
>
> Options:
>   (a) Remove from code too — update the 4 call sites and the
>       prop type
>   (b) Re-add to Figma — don't remove from code; surface this as
>       a sync push next time
>   (c) Skip — accept the divergence

## COMPONENT-CODE (Code → Figma) — new prop

Code added a new prop; Figma component-set should gain a matching
property.

1. Save current sync session state
2. Invoke `push-system` with `--scope <component-name>`
3. push-system updates the Figma component-set (new variant
   property OR new instance-swap slot, depending on prop type)
4. When it returns, sync refreshes the manifest

## COMPONENT-CODE (Code → Figma) — removed prop

Code removed a prop. Figma still has the variant property.

1. Surface to user — removing a Figma variant property is
   destructive
2. If user approves, call use_figma to remove the property
3. Delete any orphan variants
4. Refresh the manifest

## COMPONENT-METADATA

Update the manifest's `accessibility` / `behavior` notes from the
Figma description. Code unchanged.

1. Parse the Figma component's description (markdown)
2. Extract the relevant sections
3. Update the manifest

## CONFLICT — user provides resolution

The user picked one of: keep Figma / keep code / new value.

1. **Keep Figma:** treat as the equivalent FIGMA-ONLY drift; pull.
2. **Keep code:** treat as the equivalent CODE-ONLY drift; push.
3. **New value:** the user provides a target value. Apply on
   BOTH sides:
   - Write to `tokens.json` (or code file) with the new value
   - Push to Figma with the new value
   - Update manifest state_hash

## FIGMA-NODE-MISSING

A manifest points to a non-existent Figma node.

User picks:

1. **Recreate in Figma:** invoke `push-system` targeted at the
   component. Updates the manifest's `figma.node_id`.
2. **Orphan:** clear the manifest's `figma.node_id`; keep code.
   Component continues to exist in code but isn't tracked
   bidirectionally.
3. **Remove:** delete the manifest + the code file. Confirms
   destructively.

## NEVER-PUSHED

A component has `figma.node_id: ''`. Either it's pending push or
it's been ignored.

User picks:

1. **Push:** invoke push-system targeted; create the Figma
   component.
2. **Defer:** leave as is.
3. **Mark intentionally code-only:** set
   `manifest.figma.code_only: true`; sync will skip this component
   in future runs.

## TOKEN-ORPHAN-FIGMA

A Figma variable has no matching token in `tokens.json`.

User picks:

1. **Import:** add the variable to `tokens.json` and the
   collection registry. Now tracked.
2. **Delete:** remove from Figma (destructive).
3. **Ignore:** leave it; mark in the registry as
   "unmanaged" so future syncs don't surface it.

## Rollback per action type

Every action takes a snapshot BEFORE writing. The snapshot path
is `.expo-figma/snapshots/<timestamp>-<action-id>.<ext>`.

Rollback semantics:

| Action type | What rollback restores |
|---|---|
| tokens.json edit | The pre-edit tokens.json content; regenerate tokens.ts |
| Figma variable update | The pre-update Figma value (re-set via use_figma) |
| Figma variable creation | Delete the created variable + the registry entry |
| Code file edit | The pre-edit file content |
| Manifest edit | The pre-edit manifest content |
| atomize-component recursion | Delegate to atomize-component's own rollback (it has its own snapshot mechanism per Phase 3) |
| push-system invocation | Delegate to push-system's rollback |

Rollback runs in reverse application order (last applied first).

## Cross-action dependencies

Some actions implicitly depend on others:

- **Token-side actions run FIRST in a sync batch.** Because token
  values affect how components resolve, applying token changes
  first means component-side checks see the new values.
- **Manifest updates run LAST.** State hashes are recomputed
  after all other actions complete and validate.
- **Validators run AFTER each batch of related actions**, not
  after every single action — to amortize the `tsc --noEmit`
  cost.

## Idempotency notes

Applying an action that's already in the desired state is a
no-op. The action's pre-check (read current state, compare to
target) catches this and skips. Repeated sync invocations don't
duplicate work.
