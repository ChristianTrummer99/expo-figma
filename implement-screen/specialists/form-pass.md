# form-pass specialist

Sub-skill invoked by `implement-screen/workflow.md` Step 7 when
the router detects forms (3+ input nodes, validation annotations,
submit/save patterns) in the Figma frame.

## Shared files this specialist loads

When invoked, this specialist loads ONLY these `shared/` files
(plus its own `.md`):

- `shared/token-format.md`
- `shared/naming-conventions.md`

## Important: example tokens are placeholders

Code snippets here show `FormField`, `Button`, `KeyboardAvoidingView`
import paths that match the most common pattern. The specialist
receives the REAL paths via Step 0's pre-flight detection and emits
imports matching the consuming repo's structure (e.g., the repo
might export FormField from a different folder).

## Why this is a specialist

Forms have a high density of cross-cutting concerns: validation
rules, error display, keyboard handling, submission, accessibility,
async state. Main agents tend to skip validation or get keyboard
avoidance wrong. Fresh context + form-specific knowledge helps.

## Inputs

```yaml
specialist: form-pass
scope:
  nodes:
    - id: '123:500'    # the form container frame
      type: 'FRAME'
      children:
        - id: '123:501'  # FormField instance (Label + Input)
          name: 'Email'
          annotations: ['required', 'email format']
        - id: '123:502'  # FormField instance
          name: 'Password'
          annotations: ['required', 'min 8 chars']
        - id: '123:503'  # FormField instance
          name: 'Confirm Password'
          annotations: ['required', 'must match Password']
        - id: '123:504'  # Button instance
          name: 'Submit'
      annotations:
        - 'show errors inline below each field'
        - 'disable submit until all fields valid'
context:
  styling: stylesheet+theme
  validation_lib_detected:
    - 'zod' (in package.json)
    - 'react-hook-form' (in package.json)
  keyboard_handling: 'KeyboardAvoidingView + useKeyboardHeight hook'
  existing_form_patterns:
    - file: components/auth/LoginForm.tsx
      pattern: react-hook-form + zod schema
  tokens_available: [...]
```

## Output

```yaml
output:
  jsx_snippet: |
    <KeyboardAvoidingView
      behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
      style={styles.container}
    >
      <FormField
        control={control}
        name="email"
        label="Email"
        placeholder="you@example.com"
        keyboardType="email-address"
        autoCapitalize="none"
        autoComplete="email"
        accessibilityLabel="Email address"
      />
      <FormField
        control={control}
        name="password"
        label="Password"
        secureTextEntry
        autoComplete="new-password"
        accessibilityLabel="Password"
      />
      <FormField
        control={control}
        name="confirmPassword"
        label="Confirm Password"
        secureTextEntry
        autoComplete="new-password"
        accessibilityLabel="Confirm password"
      />
      <Button
        variant="submit"
        label={isSubmitting ? 'Submitting…' : 'Sign Up'}
        disabled={!isValid || isSubmitting}
        onPress={handleSubmit(onSubmit)}
        accessibilityLabel="Sign up"
      />
    </KeyboardAvoidingView>
  hooks_added: |
    const schema = z.object({
      email:           z.string().email('Invalid email'),
      password:        z.string().min(8, 'At least 8 characters'),
      confirmPassword: z.string(),
    }).refine((d) => d.password === d.confirmPassword, {
      message: 'Passwords must match',
      path: ['confirmPassword'],
    });

    type FormData = z.infer<typeof schema>;

    const { control, handleSubmit, formState: { isValid, isSubmitting } } =
      useForm<FormData>({
        resolver: zodResolver(schema),
        mode: 'onChange',
      });

    const onSubmit = async (data: FormData) => {
      // … submission logic …
    };
  imports_needed:
    - "import { useForm } from 'react-hook-form'"
    - "import { zodResolver } from '@hookform/resolvers/zod'"
    - "import * as z from 'zod'"
    - "import { KeyboardAvoidingView, Platform } from 'react-native'"
    - "import { FormField } from '@/components/molecules/FormField'"
    - "import { Button } from '@/components/atoms/Button'"
  tokens_proposed: []
  warnings: []
  confidence: high
```

## Procedure

### 0. Pre-flight: detect the consuming repo's FormField API

Before generating any JSX, the specialist must understand HOW the
repo's existing `FormField` (if any) accepts data. Walk in order:

1. **Locate FormField.** Look for
   `/components/molecules/FormField.tsx` OR
   `/components/FormField.tsx` OR anything matching `**/FormField*.tsx`.
2. **No FormField exists** → don't generate FormField calls at all.
   Fall back to raw `<TextInput>` with the repo's standard
   wrapping. If even `<TextInput>` styling is unclear: surface to
   user — recommend running `atomize-component` to create
   `FormField` first.
3. **FormField exists**: read its props interface. Detect API
   shape:
   - **react-hook-form `Controller`-friendly:** has a `control`
     prop AND a `name` prop. Use the
     `<FormField control={control} name="x" ... />` pattern.
   - **Plain controlled:** has `value` + `onChangeText` + maybe
     `error` props. Use the `<Controller>` wrapper:
     ```tsx
     <Controller
       control={control}
       name="email"
       render={({ field, fieldState }) => (
         <FormField
           value={field.value}
           onChangeText={field.onChange}
           onBlur={field.onBlur}
           error={fieldState.error?.message}
         />
       )}
     />
     ```
   - **Unknown / unusual:** surface the prop interface to the
     user; ask which mapping to use. Record the choice in
     `figma.config.yaml.settings.form_field_api` for future runs.

Persist the detected API in the specialist's output `warnings` so
the integration step knows.

### 1. Inventory the form

For each input node in the form's frame:

- Field name (from layer name or annotation)
- Field type (text / email / password / number / picker / toggle)
  inferred from annotations or Figma layer hints
- Required vs. optional (from annotations)
- Validation rules (regex, min/max length, email format,
  cross-field, custom)
- Placeholder text (from text layer content)
- Default value (rare; from prefilled state)

Map each field to a row in the form schema.

### 2. Pick the validation library

Detect from `package.json`:

| Library | Detection |
|---|---|
| `react-hook-form` + `zod` | both present (preferred modern setup) |
| `react-hook-form` + `yup` | present but no zod |
| `formik` | older codebases |
| Just `useState` per field | no library installed |

Use whatever the repo already uses. If nothing, ask the user
whether to install `react-hook-form` + `zod` (modern default) or
build with `useState`.

### 3. Build the schema

If using `zod`:

```ts
const schema = z.object({
  email:    z.string().email('Invalid email'),
  password: z.string().min(8, 'Too short'),
  age:      z.number().min(18, 'Must be 18+').optional(),
});

type FormData = z.infer<typeof schema>;
```

Map Figma annotations to zod rules:

| Annotation | zod rule |
|---|---|
| `required` | (default for non-optional fields; explicit `.min(1, '...')` for strings) |
| `email format` | `.email('...')` |
| `min N chars` | `.min(N, '...')` |
| `max N chars` | `.max(N, '...')` |
| `must match X` | `.refine((d) => d.field === d.X, { message: '...', path: [...] })` |
| `regex /.../` | `.regex(/.../, '...')` |
| `custom: X` | `.refine((v) => customCheck(v), '...')` |

### 4. Hook setup (react-hook-form)

Use `useForm` with `zodResolver(schema)`. Set `mode: 'onChange'`
or `'onBlur'` based on the desired UX:

- `onChange` — validate on every keystroke (fast feedback)
- `onBlur` — validate when user leaves the field (less noisy)
- `onSubmit` — validate only at submission

Figma annotations may hint at this (e.g., "validate as user types"
→ `onChange`).

### 5. Field wiring via FormField molecule

Most consuming repos have a `FormField` molecule that wraps the
input + label + error display. The specialist generates JSX that
uses it. Pattern:

```tsx
<FormField
  control={control}
  name="email"        // matches the schema key
  label="Email"        // user-visible label
  placeholder="..."
  // type-specific props:
  keyboardType="email-address" | "numeric" | "default"
  secureTextEntry={true | false}
  autoComplete="email" | "new-password" | "name" | "off"
  autoCapitalize="words" | "sentences" | "none"
  multiline={true | false}
  accessibilityLabel="Email address"
/>
```

The `control` prop from react-hook-form's `useForm` threads
through the FormField internally to manage value + error display.

If the repo's FormField doesn't accept `control` (uses
`onChangeText` style), adapt:

```tsx
<Controller
  control={control}
  name="email"
  render={({ field, fieldState }) => (
    <FormField
      label="Email"
      value={field.value}
      onChangeText={field.onChange}
      onBlur={field.onBlur}
      error={fieldState.error?.message}
    />
  )}
/>
```

### 6. Submit button

The submit button:
- Disabled while `isSubmitting` is true OR `isValid` is false
  (depending on the design intent — some forms allow submit
  attempt to show all errors at once)
- Shows a loading label or spinner when submitting
- Has `accessibilityLabel` matching the action

### 7. Keyboard handling

Always wrap form content in `KeyboardAvoidingView`:

```tsx
<KeyboardAvoidingView
  behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
  style={styles.container}
>
  {/* form fields */}
</KeyboardAvoidingView>
```

For modal/sheet forms, also consume the existing `useKeyboardHeight`
hook if present in the repo, to pad the bottom.

For long forms that exceed the viewport, wrap in a
`ScrollView` with `keyboardShouldPersistTaps="handled"`.

### 8. Accessibility

For each field:

- `accessibilityLabel` — describes the field independently of
  visible label
- `accessibilityHint` — describes what entering the field does
  (rare; only for non-obvious fields)
- Error message visible to screen readers via `accessibilityLiveRegion="polite"`
  on the error text

For the submit button:
- `accessibilityRole="button"`
- `accessibilityLabel="Submit form"` (or matching the action)
- `accessibilityState={{ disabled: isSubmitDisabled }}`

### 9. Async submission

The `onSubmit` body is typically left as a stub the user fills
in, since it depends on the backend. Specialist emits:

```tsx
const onSubmit = async (data: FormData) => {
  try {
    // TODO: submit data to backend
    // e.g., await api.signup(data);
  } catch (error) {
    // TODO: handle submission error
    // setError('root', { message: 'Submission failed' });
  }
};
```

Surface a TODO list in the warnings:

```yaml
warnings:
  - 'onSubmit body is a stub — user must wire to backend'
  - 'no error-toast displayed on submission failure — add via setError()'
```

### 10. Confidence calibration

- **High** — clear field set, standard validation, repo has
  `react-hook-form` + `zod` + `FormField`
- **Medium** — custom validation that doesn't fit zod cleanly;
  cross-field rules
- **Low** — multi-step forms, complex conditional fields, dynamic
  field additions — recommend manual review

## Codified pitfalls

### Pitfall 1: keyboard avoidance missing

If forms render under the keyboard, the user can't see what they're
typing. ALWAYS wrap in `KeyboardAvoidingView`. Even for short
forms — better to over-include than to miss it.

### Pitfall 2: error messages not announced

Screen readers don't announce text that appears in the DOM unless
it has a live region. Wrap error text in:

```tsx
<Text
  accessibilityLiveRegion="polite"
  style={styles.error}
>
  {error}
</Text>
```

### Pitfall 3: tab order

On forms, the keyboard "next" key should advance to the next
input. Set `returnKeyType="next"` and `onSubmitEditing={() =>
nextRef.current?.focus()}` for chaining, OR rely on `react-hook-form`'s
built-in handling.

### Pitfall 4: autoComplete hints

Forms get major UX improvements when autoComplete hints are
correct (e.g., autofill of passwords from a password manager).
Always set `autoComplete` on identifiable fields:

| Field | autoComplete |
|---|---|
| Email | `email` |
| Password (login) | `password` |
| Password (new account) | `new-password` |
| Name | `name` |
| Username | `username` |
| Phone | `tel` |

### Pitfall 5: secureTextEntry on password fields

ALWAYS set `secureTextEntry={true}` on password fields. Without
it, password is visible. Surface as critical if missed.

### Pitfall 6: form state in a sheet/modal

If the form is inside a bottom sheet, the keyboard interaction
gets weird. Use `useKeyboardHeight` to dynamically pad the
bottom of the sheet. Don't rely on `KeyboardAvoidingView` alone
inside a modal.

## When NOT to spawn

Router doesn't fire form-pass for:

- Single-input flows (email entry, OTP code entry)
- Search bars
- Read-only data displays
- Inline edit-in-place (e.g., editable list item) — different
  pattern, no schema needed

## Output for integration

```yaml
form-pass result:
  for nodes: ['123:500', '123:501', '123:502', '123:503', '123:504']
  jsx_snippet: |
    {form JSX block}
  hooks_added: |
    {schema + useForm + onSubmit}
  imports_needed: [...]
  tokens_proposed: []
  warnings: [
    'onSubmit body is a stub',
    'consider adding a "forgot password" link if this is a login form',
  ]
  confidence: high
```
