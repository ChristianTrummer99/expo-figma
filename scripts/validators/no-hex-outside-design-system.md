# no-hex-outside-design-system

**Validator scope:** all `.tsx` and `.ts` files in the consuming repo
EXCEPT `/design-system/` and `/scripts/`.

Detects hex color literals (`#RRGGBB`, `#RRGGBBAA`) that bypass
the design token system. Per the contract: every color reference
in code must come from a token via `useTheme()` or `Colors.*`
imports, never as a hex literal.

## What it checks

1. **Pattern search**: grep for `#[0-9a-fA-F]{6}\b` and
   `#[0-9a-fA-F]{8}\b` across all `.tsx`/`.ts` files outside the
   allowed directories.
2. **String literal context**: ignore matches inside comments and
   URLs (e.g., `https://example.com/page#abcdef` is fine).
3. **Allowed exceptions**:
   - `/design-system/` — tokens.json/tokens.ts can hold raw values
   - `/scripts/` — utility scripts
   - Migration shims with TODO comments — flagged but not failed
   - Generated files marked with `// GENERATED` header

## Pseudo-code

```
ALLOWED_DIRS = ['/design-system/', '/scripts/', '__generated__/']

findings = []
files = glob('**/*.{ts,tsx}')

for file in files:
  if file is in any ALLOWED_DIRS: continue
  if first line starts with '// GENERATED': continue

  contents = read(file)
  for each line, lineNumber in contents:
    if line begins with '//' or '/*': continue  // comment, skip
    matches = line.match(/(['"`])(#[0-9a-fA-F]{6,8})\1/g)
    for match in matches:
      if match is inside a URL (preceded by 'http' or 'href='): continue
      findings.push({
        target: f"{file}:{lineNumber}",
        message: f"hex literal '{match}' — should use a token from @/design-system",
      })

return verdict(findings)
```

## Common violations + fixes

| Pattern | Fix |
|---|---|
| `backgroundColor: '#F45925'` | `backgroundColor: Colors.primary` (via useTheme) |
| `shadowColor: '#000000'` | `shadowColor: Colors.shadowDefault` |
| Hardcoded rgba | Use a token if available; propose a new one via atomize-component if not |

## Edge cases

- **String concatenation:** `${Colors.primary}80` (a hex alpha
  appended to a token reference) is acceptable — the prefix is a
  token. The validator should detect that the hex starts after a
  template literal interpolation, not as a literal.
- **Animation interpolation:** colors as interpolated values
  inside Animated APIs may use hex temporarily. Mark these as
  `needs_review` instead of `fail`.
- **SVG paths:** SVG `d` attributes contain hex-like strings
  that aren't colors. Heuristic: hex inside a `d="..."` attribute
  on an `<Path>` is ignored.

## Implementation

For Phase 4, runs procedurally:

```bash
grep -nr "['\"\`]#[0-9a-fA-F]\{6,8\}" \
  --include='*.tsx' --include='*.ts' \
  --exclude-dir=node_modules \
  --exclude-dir=design-system \
  --exclude-dir=scripts \
  . \
  | grep -v '//.*#' \
  | grep -v 'http.*#'
```

Future: convert to a TypeScript Linting rule (eslint plugin) that
runs in CI.

## When to run

- After `atomize-component` writes new code
- After `implement-screen` writes a screen
- After `semantic-uplift` rewrites call sites
- Periodically via `audit`
