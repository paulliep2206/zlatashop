---
name: check
description: Run the bookstore's done-checks (typecheck, lint, DB-free tests) and report the result honestly. Use before saying a task is done, before a commit or PR, or when the user asks to check or verify the work. Pass "full" to also run the DB-backed and e2e tests.
argument-hint: "[full]"
allowed-tools: Bash(pnpm exec tsc --noEmit) Bash(pnpm lint) Bash(pnpm exec eslint *) Bash(pnpm test:int *) Bash(git status *) Bash(git diff *) Bash(docker compose ps) Bash(pnpm test:e2e)
---

# Check the work before calling it done

## Current state

!`git status --short || true`
!`git diff --stat HEAD || true`

If the lines above show raw commands instead of their output, run `git status --short` and
`git diff --stat HEAD` yourself first.

## Steps

Run each command, read its real output, and keep going even if one fails.

1. Typecheck: `pnpm exec tsc --noEmit`
2. Lint: `pnpm lint`
   - Must have 0 errors.
   - About 100 warnings already exist and are tolerated. Run `pnpm exec eslint <changed files>`
     on the changed `.ts`/`.tsx` files from the state above. ESLint reports whole files, so
     compare each warning's line with `git diff -U0 HEAD -- <file>`. A warning on an added or
     changed line is new. In untracked (`??`) files every warning is new. New warnings are not
     allowed.
3. DB-free tests:
   `pnpm test:int tests/int/pricing.int.spec.ts tests/int/wayforpay.int.spec.ts tests/int/novaPoshta.int.spec.tsx`
4. Only if the argument is `full` (argument: $ARGUMENTS):
   - Check that the local Postgres is up (`docker compose ps`). If it is not, skip this step and
     say so. Do not start or change any database on your own.
   - `pnpm test:int tests/int/api.int.spec.ts`
   - `pnpm test:e2e`
5. If a Payload collection or field changed (files in `src/collections/`, `src/plugins/index.ts`,
   `src/globals/`, `src/blocks/*/config.ts`), check that `src/payload-types.ts` was regenerated
   with `pnpm generate:types`. If admin components changed, check `pnpm generate:importmap` too.
   Report it if it's missing; don't run it silently.

## Report

Reply with this table. If anything failed or is missing, add one line after it that lists
those items and asks whether to fix them. Add nothing else.

| Check | Result | Details |
| --- | --- | --- |
| Typecheck | PASS / FAIL | number of errors, first error with file:line |
| Lint | PASS / FAIL | errors, new warnings in changed files |
| DB-free tests | PASS / FAIL | passed / failed counts, failing test names |
| DB + e2e (full only) | PASS / FAIL / SKIPPED | reason if skipped |
| Generated files | OK / MISSING / N/A | |

Rules:
- Never report PASS without having seen the command's output in this run.
- Do not fix anything during the check.
- Never read or print `.env`.
