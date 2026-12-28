# just-id-frontend

The web app of copy.baby: paste text, get a 4-character link, open it on another device within 2 minutes, without login. Talks to `just-id-backend`.

## Commands

Node 20 (as in CI; Vite fails on Node 14) and pnpm.
- Install: `pnpm install --frozen-lockfile`
- Build: `pnpm build` (type check, then Vite; healthy: `built in Ns`; a warning about chunks over 500 kB is known)
- Type check: `pnpm exec tsc --noEmit -p tsconfig.json` (healthy: no output)
- Run: `pnpm dev` (port 5173, `/api` proxied to `API_PROXY_TARGET`, default `http://localhost:3000`; names in `.env.example`)
- Test, lint: none set up yet

## Conventions

- React 19, TypeScript strict (unused locals and parameters are errors), Vite 6, Tailwind 4, Ant Design 6
- Import from `src/` with the `@/` alias
- All API calls go through `src/lib/api.ts`; failures are `ApiRequestError` with `status` and `data`
- User content rendered as HTML goes through DOMPurify with the allow-list in `ContentView.tsx`
- `VITE_*` variables end up in the public bundle: never put a secret in one

## Architecture

- `src/pages/`: `HomePage` (create), `ViewPage` (`/:id`), `NotFoundPage`; home states in `src/pages/components/`
- `src/components/`: content and JSON views, Turnstile widget, Lexical editor and its plugins
- `src/hooks/`, `src/lib/`: countdown, status, API client, helpers
- Data flow: `HomePage` -> Turnstile token -> `createPaste` -> link; `ViewPage` -> `getPaste` -> `ContentView`

## Mistakes to avoid

- `expiresAt`, `expiresIn` and `useCountdown` are in seconds, not milliseconds
- `delta` is Lexical state with a `root`, not Quill Delta
- `ToolbarRef.tsx` and `stylesRef.css` at the repo root are outside `src/` and not part of the build; do not edit them for a UI change
- A changed request or response shape also needs `just-id-backend`

## Verify before you say done

1. Run the type check and build; show the output.
2. Check each acceptance criterion in `spec.md` (or `intent.md`) against the diff.
3. Report what you ran, what passed, what you did not check.

## Never without a human

- Merging, deploying to production, deleting data or branches, sending anything to the customer
- Pushing a `v*` tag or running the deploy workflow: both deploy to production on Vercel
- Reading or printing secrets (`.env`, keys, tokens); use their names only
- Putting real user content in prompts, tests or intents (data class B): use synthetic data

## AI-KIT

<!-- Read by the gdv-ai-kit skills. Team keys are shared with just-id-docs/CLAUDE.md; change them with /ship-init. -->
- mode: semi-auto
- hub: repo
- intent-home: ../just-id-docs/intent (https://github.com/luonglh90/just-id-docs.git)
- adapter: none
- data-class: B
- qc-signal: merge
- tracker-comments: off
- review-gate: ask
- qc-automate: on
- worklog: remind
- model-easy: sonnet/medium
- model-medium: sonnet/high
- model-hard: opus/high
- model-verify: sonnet/medium
- model-review: opus/high
