# Review rules

Read by `/ship-review`. The tech lead owns this file; keep it under one page.

## Passes

1. **Spec and plan:** each acceptance criterion in `spec.md` (or `intent.md`) is met by the diff; the diff follows `plan.md` (files, order); every departure from the plan is written in the plan.
2. **Bugs:** wrong conditions, unhandled empty or error cases, off-by-one, wrong units, races.
3. **Security:** secrets or tokens in code or logs, injection, missing auth or permission checks, unsafe input, personal data in logs.
4. **Tests and scope:** tests check the criterion, not the implementation; no test was weakened to pass; nothing changed outside the change.
5. **Project checks:** the list below.

## Important vs nit

- **Important:** would change a decision or break something. A criterion not met, a bug a user can hit, a security hole, a test changed only to pass, a change outside scope.
- An Important bug names the input or situation that triggers it; cannot name one → it is a nit.
- **Nit:** wording, naming, style, small simplification, anything a linter catches.
- Unsure: it is a nit. Every finding has `file:line` and one sentence on why it matters. No location, no finding.
- At most 5 nits; the rest are counted in one line.

## Project checks

- User content rendered as HTML is sanitized with DOMPurify; the allow-list is not widened without a reason in the plan (Important)
- No secret in a `VITE_*` variable or in the bundle (Important)
- Expired (410), not found (404) and rate-limited (429) responses each show a clear message (Important)
- Time values from the API are treated as seconds (Important)
- API calls go through `src/lib/api.ts` (nit)
- A changed request shape has its matching change in `just-id-backend` (Important)

## Skip

- `pnpm-lock.yaml`, `dist/`, `tsconfig.tsbuildinfo`, `build_output.txt`
- `docs/sample/`, `ToolbarRef.tsx`, `stylesRef.css`
