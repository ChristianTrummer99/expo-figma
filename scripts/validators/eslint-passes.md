# eslint-passes

**Validator scope:** the consuming repo.

Thin wrapper around `eslint`. Fails if there are NEW lint errors
introduced by a workflow's writes.

## What it checks

1. Run `eslint <touched-files>` (or full repo, per repo config)
2. Compare against the baseline (the set of errors that existed
   before the workflow ran)
3. Surface only the delta — new errors

## Pseudo-code

```
// Baseline: at workflow start
baselineErrors = runEslintJSON(cwd=repoRoot, files=allFiles)
  // Returns: { file: [{ line, ruleId, message, severity }] }

// Current: after writes
currentErrors = runEslintJSON(cwd=repoRoot, files=allFiles)

newErrors = diff(currentErrors, baselineErrors)

if newErrors.size > 0:
  return fail(newErrors.map(e => ({
    target: f"{e.file}:{e.line}",
    message: f"{e.ruleId}: {e.message}",
  })))

return pass(checked: ['eslint baseline + current'])
```

## Why baseline diff (same as typescript-passes)

Pre-existing lint warnings in the repo are common. The validator
focuses on NEW issues introduced by the workflow's writes.

## Repo-specific lint config

The validator uses the repo's `.eslintrc.js` (or `eslint.config.js`)
verbatim. Rules:

- Don't pass custom rules; respect what the repo has set up
- If `eslint` isn't installed: skip with a warning
  ("ESLint not configured — skipping lint validation")
- If a workflow writes to a file with `eslint-disable` directives,
  honor them (the validator only fails on errors that actually
  triggered)

## Common patterns + fixes

| Rule | Typical cause |
|---|---|
| `react-native/no-inline-styles` | Generation templates emit `style={{...}}` inline; should be in `StyleSheet.create` |
| `react-hooks/rules-of-hooks` | Generated hook calls inside conditionals/loops |
| `react-hooks/exhaustive-deps` | Generated `useEffect` missing dependencies |
| `@typescript-eslint/no-unused-vars` | Generation emitted unused imports |
| `import/order` | New imports not sorted per repo's import order config |
| `react/jsx-uses-react` | Missing React import (if repo has `jsx-uses-react` enabled) |

Most of these can be auto-fixed by `eslint --fix` in a follow-up
pass. The validator surfaces the issues; the workflow can
optionally apply `--fix` if the repo's config allows it.

## Auto-fix path (optional)

If the workflow's session config allows auto-fixing
(`figma.config.yaml.settings.auto_fix_lint: true`), after writes:

```bash
eslint --fix <touched-files>
```

Then re-run the validator. Only fail if errors remain after
the fix attempt.

Default: auto-fix is OFF (user controls eslint runs). Setting it
to ON is a per-repo opt-in.

## Output

```
ValidatorVerdict:
  status: 'pass' | 'fail' | 'needs_review'
  if fail:
    failed: [...]
  if needs_review:
    flagged: [...]  # warnings, not errors
```

ESLint distinguishes errors from warnings; the validator maps:
- `severity: 2` (error) → `fail`
- `severity: 1` (warning) → `needs_review`

## Implementation

```bash
# JSON output for parsing
eslint --format json <files> > /tmp/eslint-output.json

# (parse, diff against baseline, emit verdict)
```

Future: a proper TypeScript wrapper at
`scripts/validators/eslint-passes.ts`. For now, procedural.

## When to run

- After ANY workflow that writes `.tsx`/`.ts` files
- Before declaring workflow success
- Optionally as part of `audit` for periodic repo health checks
