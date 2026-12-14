---
name: new-integration
description: Add a third-party integration to the bookstore (shipping like Ukrposhta, payments like LiqPay, email, other external APIs) following the Nova Poshta / WayForPay module pattern in src/integrations/<provider>/. Use when the user asks to add, start or plan a new provider or external API.
argument-hint: "<provider, e.g. ukrposhta>"
---

# New third-party integration

Provider: $ARGUMENTS (if empty, ask which provider).

Use `src/integrations/nova-poshta/` as the reference implementation (read its `README.md` and
files before planning). For payments, also read `src/integrations/wayforpay/` and the routes in
`src/app/(app)/api/wayforpay/`.

## Step 1: Plan first, no code

Integrations always touch several files and usually checkout, so CLAUDE.md requires a plan and
the user's OK. Present:

1. **Provider facts:** API base URL, auth method, the endpoints needed, sandbox/test mode,
   rate limits. Link the official docs you used. Mark anything you could not confirm.
2. **Env variables:** names only (`<PROVIDER>_*`), what each one is, which are required.
3. **Files:** the module files below, plus every existing file to change (config, plugins,
   checkout components, tests).
4. **Data:** new fields on orders or other collections (via the override in
   `src/plugins/index.ts`), and their shape.
5. **Flow:** when the integration runs (browser lookup, at checkout, after the paid order).
6. **Failure behaviour:** what the customer sees and what is stored when the provider fails.
7. **Out of scope:** list it explicitly, as the Nova Poshta README does.
8. **Tests:** what the DB-free int spec will cover.

Then STOP and wait for approval.

## Step 2: Module structure

Create `src/integrations/<provider>/` with pure logic, separate from route handlers:

| File | Purpose |
| --- | --- |
| `config.ts` | `get<Provider>Config()` reads env vars; on missing ones throws a CONFIGURATION error that names the missing variables, never their values |
| `errors.ts` | `<Provider>Error` with a `code` union (`CONFIGURATION`, `INVALID_RESPONSE`, `REMOTE_API`, `VALIDATION`) and `getPublic<Provider>Error()` that returns only safe text to the browser |
| `types.ts` | Internal types (camelCase), separate from the provider's raw API shapes |
| `validation.ts` | Parse and validate every provider response and every client input. Never trust either |
| `client.ts` | HTTP transport only (request, timeout, raw response) |
| `service.ts` | Business logic built on the client |
| `endpoints.ts` | Payload endpoints for browser calls, so API keys stay server-side |
| `fulfillment.ts` | Only if it runs after a paid order (like waybill creation) |
| `index.ts` | Public exports |
| `README.md` | Configuration, flow, failure behaviour, out of scope |

Leave out files the integration doesn't need. Keep names and style consistent with Nova Poshta.

## Step 3: Wiring

- Payload endpoints: register them in `src/payload.config.ts` next to the Nova Poshta ones.
- Payment callbacks or redirects: Next route handlers in `src/app/(app)/api/<provider>/`, like
  WayForPay.
- Order fields: add them in the orders override in `src/plugins/index.ts`, then run
  `pnpm generate:types` (and `pnpm generate:importmap` if admin components changed).
- Env: add the new names to `.env.example` with empty values (safe defaults only, e.g.
  feature flags set to `false`). Never read, print or write `.env`.
- No new npm dependencies without asking. Prefer `fetch`.

## Rules by type

**Shipping:**
- Lookups go through Payload endpoints; the browser never sees the API key.
- Anything that creates shipments runs only after the paid order exists, behind an env flag
  that is `false` by default.
- A provider failure stores a `failed` status on the order and logs the error. It never rolls
  back or hides a paid order.

**Payments (e.g. LiqPay):**
- STOP and raise this with the user before planning: CLAUDE.md says orders are created only by
  `applyWayForPayResult`. A second payment provider needs that rule and the order-creation path
  redesigned together, and the user must approve the change to CLAUDE.md first.
- Amounts are rebuilt from DB prices via `getProductPrice` and stored as integer kopiykas.
  Never trust client-sent amounts.
- Verify the provider's signature before touching any payment or order. Finalization must be
  idempotent.
- Use the provider's sandbox / test keys only.

**Email:** use Payload's email adapter (`nodemailerAdapter()` is commented out in
`src/payload.config.ts`). Credentials come from env only.

## Step 4: Tests and finish

1. Add `tests/int/<provider>.int.spec.ts` (`.tsx` if it renders components) that runs without
   a DB: mock `fetch`, cover config errors, response validation, the public error text and the
   main service paths. Use `tests/int/novaPoshta.int.spec.tsx` as the model.
2. Update storefront tests if visible copy changed.
3. Add the new spec to the DB-free test command in CLAUDE.md and in the `check` skill (ask first).
4. Run `/check` and report honestly. Do not commit or push unless asked.
