# Spec: <Title>

**Status:** Draft
**Source:** <baseline.md section / results.md rows / lighthouse-reports files used as evidence>
**Decision:** <filled in on approval: chosen option and why>

## Problem and evidence

- <Failing audit or metric, page, value, estimated savings from Lighthouse>
- <Manual checks: headers, Network panel, DevTools findings, with exact URLs>

## Root cause (working hypothesis)

<What explains all the evidence. Say what is proven and what still needs checking.>

## Technical constraints

- <Framework or library behaviour that limits the options, with file:line in node_modules or src>

## Approach

<Options considered (1, 2, ...), trade-offs, the recommended one.>

## Change

1. <Verify-first step, if the hypothesis is unproven. Stop and report if it fails.>
2. `<file>`: <exact change>

## Out of scope

- <Things that look related but must not be touched in this spec>
- No new files, dependencies or schema changes unless listed above.

## Acceptance criteria

- AC1: <measurable result on a specific URL>
- AC2: ...
- AC (always): typecheck and lint pass (0 errors, no new warnings), and the DB-free tests pass.
- AC (always): no regression in CLS or other core metrics versus the latest rows in results.md.

## How to verify

1. **Code:** typecheck, lint and the DB-free tests (`/check`).
2. **Preview:** the user pushes the branch to get a Vercel preview URL. Claude does not deploy or push.
3. **Manual checks:** <headers / DevTools steps>
4. **Lighthouse:** `pnpm perf -- <preview url> --pr <N> --spec "<Title>"` per page (mobile, median of 3).

## Risks

- <What could go wrong, and what to do if the hypothesis is wrong. Don't widen this spec.>

## Rollback

- <Which commit to revert and why the revert is clean.>
