---
name: perf-spec
description: Performance workflow for the bookstore - gather Lighthouse evidence, write a spec in docs/specs/, wait for approval, implement, then measure with pnpm perf and log results (LCP, CLS, images, caching, JS size).
argument-hint: "<topic, e.g. CLS on home hero>"
disable-model-invocation: true
allowed-tools: Bash(pnpm perf *) Bash(git log *) Bash(git diff *)
---

# Performance spec -> fix -> measure

Topic: $ARGUMENTS (if empty, ask the user for the topic).

Work in four phases. Stop at the end of phase 1 and phase 3 and wait for the user.

## Phase 1: Evidence and spec (no code changes)

1. Read `docs/performance/baseline.md` and `docs/performance/results.md` (latest rows), and the
   newest matching reports in `lighthouse-reports/` (JSON; look at the relevant audits only).
2. Read the code involved and check facts in `node_modules` when a framework behaviour matters
   (cite file:line, as the existing specs do).
3. Write the spec to `docs/specs/<kebab-case-topic>.md` using [template.md](template.md).
   Follow the style of `docs/specs/image-cache-lifetime.md`: short bullets, real numbers,
   file:line references, an explicit Out of scope list, numbered acceptance criteria (AC1...).
4. Set `**Status:** Draft`. Show the user a 5-line summary: problem, root cause, approach,
   files to change, expected gain. Then STOP and wait for approval.

## Phase 2: Implement (after approval only)

1. Set `**Status:** Approved (<date>)` and record the chosen option under **Decision**.
2. Change only the files listed in the spec's Change section. If another file is needed,
   stop and ask, and update the spec first.
3. Run the `/check` skill (typecheck, lint, DB-free tests) and report the result.
4. Do not commit or push unless the user asks.

## Phase 3: Verify on a preview

1. Ask the user to push the branch and send the Vercel preview URL and the PR number.
   Claude never pushes or deploys.
2. Run the spec's How to verify steps (headers, Network checks) that can be done from here.
   List the steps that need the user's browser.

## Phase 4: Measure and record

Measure on the preview, never on localhost, for the pages the spec targets (default: Home,
Category, Product; take the paths from the URL list at the top of `results.md`):

```bash
pnpm perf -- <preview-url> --pr <number> --spec "<Spec title>" --page Home --notes "<short note>"
```

- Use `--dry-run` first if unsure; it only prints the rows.
- One run per page. The script does 3 Lighthouse runs, takes medians and appends rows to
  `docs/performance/results.md` itself. Do not edit those rows by hand.
- Then fill in the spec: mark each AC as met / not met with the measured numbers, and compare
  against the previous rows for the same page. Report run-to-run spread if it is large.
- Finish with a 3-line summary: what changed, the numbers before -> after, what is still open.
