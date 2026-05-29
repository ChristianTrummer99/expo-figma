# scripts/validators/

Runtime validators that sub-workflows invoke after producing
output. Each validator is a TypeScript module that exports a
`run(input)` function returning `pass | fail | needs_review`.

## Interface

```ts
type ValidatorVerdict =
  | { status: 'pass';         checked: string[] }
  | { status: 'fail';         failed:  { target: string; message: string }[] }
  | { status: 'needs_review'; flagged: { target: string; message: string }[] };

interface Validator {
  name: string;
  /** Where it runs */
  scope: 'code' | 'figma' | 'manifest' | 'config';
  /** What input it expects (consuming-repo root path, Figma file key, etc.) */
  inputType: string;
  run(input: any): Promise<ValidatorVerdict>;
}
```

## How sub-workflows use validators

After producing output, a workflow calls every applicable validator.
On `fail`:

1. Record a structured learning in `learnings/<date>-<slug>.md`
2. Retry the generation once with the learning loaded into context
   (only for code-generation workflows; not for `push-system`)
3. If still failing, surface to the user with the failure details

On `needs_review`: surface to the user, but don't block.

## Built so far (Phase 2)

| Validator | Spec | Status |
|---|---|---|
| `manifest-consistency` | manifest-consistency.md | Spec written; implementation pending |
| `figma-variable-coverage` | figma-variable-coverage.md | Spec written; implementation pending |
| `atomic-placement` | atomic-placement.md | Spec written; implementation pending |

## To be built (Phase 4+)

| Validator | When |
|---|---|
| `no-hex-outside-design-system` | Phase 4 (`implement-screen`) |
| `no-px-outside-design-system` | Phase 4 |
| `naming-convention` | Phase 4 |
| `accessibility` | Phase 4 |
| `typescript-passes` | Phase 4 (wraps `tsc --noEmit`) |
| `eslint-passes` | Phase 4 (wraps `eslint`) |

## Implementation strategy

For Phase 2, validators ship as **specifications** — markdown files
in this directory describing what each validator checks, with
pseudo-code. The AI executes them by reading the spec and running
the equivalent commands (grep, file reads, MCP calls).

When velocity slows, we'll convert each spec into a real `.ts`
file (or executable script). The spec stays as the design doc; the
script becomes the canonical runtime artifact.

Why specs first:
- Faster to iterate during early phases (no compile/test loop)
- Easier to inspect what a validator checks (just read the .md)
- Avoids premature "validator framework" lock-in
- AI can run the spec procedurally; a real script is an optimization

## Running validators ad-hoc

Eventually invokable via:

```
expo-figma:audit --validate <validator-name> [path]
```

For now, sub-workflows invoke them inline.
