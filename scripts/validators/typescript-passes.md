# typescript-passes

**Validator scope:** the consuming repo.

Thin wrapper around `tsc --noEmit`. Fails if there are NEW type
errors introduced by a workflow's writes.

## What it checks

1. Run `tsc --noEmit` from the repo root
2. Capture the output (typically a list of errors with file:line
   coordinates)
3. Compare against the **baseline** (the set of errors that
   existed before the workflow ran)
4. Surface only the DELTA — new errors introduced by this run

## Pseudo-code

```
// Baseline: captured at workflow start
baselineErrors = parseDirectorOutput(run('tsc --noEmit', cwd=repoRoot))
  // Returns a Set of { file, line, message }

// Current: re-run after writes
currentErrors = parseDirectorOutput(run('tsc --noEmit', cwd=repoRoot))

newErrors = currentErrors.difference(baselineErrors)
fixedErrors = baselineErrors.difference(currentErrors)

if newErrors.size > 0:
  return fail(newErrors.map(e => ({
    target: f"{e.file}:{e.line}",
    message: e.message,
  })))

if fixedErrors.size > 0:
  // bonus: the workflow incidentally fixed pre-existing errors
  flagged("workflow fixed N pre-existing type errors")

return pass(checked: ['tsc --noEmit baseline + current'])
```

## Why a baseline diff (not absolute pass/fail)

Many real-world repos have pre-existing type errors (legacy
files, untyped third-party deps, etc.). A strict "tsc passes
entirely" gate would block on issues unrelated to the workflow's
output.

By diffing against the baseline, the validator catches NEW errors
introduced by the workflow's writes while ignoring legacy noise.

## Baseline capture timing

Captured at:
- The START of `setup` workflow (becomes the "pre-skill" baseline)
- The START of each subsequent workflow run

Cached in `figma.config.yaml.runtime.last_tsc_baseline` (the
serialized error set). Updated after each successful run.

## Behavior on workflow failure

If a workflow fails this validator, it gets retried once with
the new errors in context (per the workflow's standard retry
logic). If the second run still fails, the workflow:

1. Surfaces the errors with file:line + message
2. Asks the user whether to:
   - Roll back the workflow's writes
   - Fix manually and re-run
   - Mark as known issue (validator stays red until fixed)

## Common error patterns + suggested fixes

| Error | Likely cause |
|---|---|
| `Cannot find module '@/components/atoms/X'` | `atomize-component` wrote a file but didn't update imports OR the path alias is misconfigured |
| `Type 'X' is not assignable to type 'Y'` in generated code | Templates emitted props that don't match the prop type interface |
| `Property 'X' does not exist on type 'Theme'` | Manifest referenced a token path that doesn't actually exist in `tokens.json`/`tokens.ts` |
| `Object literal may only specify known properties` | Generated code used a prop that doesn't exist on the imported component |

Each of these patterns is a learning candidate — when audit
promotes them, the generation templates get refined.

## Output

```
ValidatorVerdict:
  status: 'pass' or 'fail'
  if fail:
    failed: [
      { target: 'app/feature-a/[id].tsx:67', message: "Property 'foo' does not exist on type 'Bar'" },
      ...
    ]
  if pass:
    checked: ['tsc --noEmit (baseline + current)']
```

## Implementation

Pure shell command. No TypeScript needed to write this validator:

```bash
# Capture errors as JSON
tsc --noEmit --pretty false 2>&1 | grep -E '^[^ ]+\(\d+,\d+\)' > /tmp/tsc-output

# Parse line by line
while IFS= read -r line; do
  # Extract file:line and message
  ...
done < /tmp/tsc-output
```

The skill calls this via Bash. Implementation lives in
`scripts/validators/typescript-passes.ts` once we build it (Phase
4+); for now, runs procedurally.

## When to run

- After ANY workflow that writes code (`setup`, `atomize-component`,
  `implement-screen`, `semantic-uplift`)
- After `sync` applies code changes
- Always at the end of a workflow before declaring success
