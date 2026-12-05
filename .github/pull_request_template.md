<!--
Every PR in this repo needs ALL sections below filled in, Claude-authored or not.
A reviewer should be able to test the change from this description alone, without reading the diff.
Delete these comment lines when done.
-->

## Summary
<!-- 2–3 sentences: what this PR does and why. Link the issue/session/spec if there is one. -->

## What changed
<!-- Group by area. Exact file paths, one line each on what changed in that file. -->
**Area (e.g. UI / API / engine)**
- `path/to/file.ts` — what changed and why

**Database / config** (migrations, env vars, feature flags — or "none")
-

## Walkthrough of the new feature
<!--
Step by step, as the user experiences it: where to go, what to click or type, what appears.
For non-UI changes (engine, API, refactor), walk the code path / data flow instead:
entry point → what happens → where the result shows up.
-->
1.
2.
3.

## How to test it manually
**Setup**
- `cd cfos-office && npm install` → `.env.local` pointed at **staging** Supabase (never production) → `npm run seed:test-user` if the flow needs a user → `npm run dev` → open http://localhost:3000.
- Branch: `<branch-name>`
- Test data / account needed:

**Steps** (each with what you should see)
1. Do … → **Expected:** …
2. Do … → **Expected:** …
3. Do … → **Expected:** …

**Edge / failure case** (at least one)
1. Do … → **Expected:** …

**Regression check:** the nearby existing behaviour to re-check, and what it should still do.

## Automated checks
<!-- Commands run and result. Default: from `cfos-office/`: `npm run typecheck` · `npm run lint` · `npm run knip` · `npm test` (same as CI) -->
- [ ]

## Risks & rollback
<!-- What could break, what's flagged off, how to revert. Migrations: confirm staging/local only. -->
-
