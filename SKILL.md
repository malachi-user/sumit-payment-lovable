---
name: sumit-payment-lovable
description: Use when adding Sumit (סומיט / OfficeGuy) credit-card billing, recurring subscriptions (הוראת קבע), or invoicing/receipts to a Lovable project — whether from Lovable's own editor/AI or from an external tool (Claude Code, Codex, local IDE, GitHub). Covers both one-time Redirect Mode (/billing/payments/beginredirect/) and true monthly recurring billing via browser-to-vault tokenization (/creditguy/vault/tokenizesingleusejson/) + /billing/recurring/charge/ + /billing/recurring/cancel/, server-to-server verification via /billing/payments/get/ (fixing the /getpaymentinfo/ 302 trap), checkPaymentIntegrity (exact amount match + replay protection + partial unique index), trg_guard_profile_subscription RLS guard, and Sumit accounting/invoicing documents (/accounting/documents/*). Maps both TanStack Start server functions/routes and Supabase Edge Functions. Triggers on "sumit", "סומיט", "סאמיט", "סליקה", "הוראת קבע", "beginredirect", "recurring/charge", "tokenizesingleusejson", "subscription_plans", "payment_records".
---

# Sumit Billing, Recurring Subscriptions & Invoicing on Lovable

Build a complete, production-hardened payment and subscription system on a Lovable project with Sumit (סומיט): admin-managed plans, one-time checkout (Redirect Mode or token charge), **true recurring monthly subscriptions (הוראת קבע)** via direct browser-to-vault card tokenization, server-to-server payment verification with replay protection, and automated invoicing/receipts.

## Pick your context first

- **Working inside Lovable's own editor / AI:** follow the implementation order below and use the placement table to map each server action to your project's runtime.
- **Working from an external tool (Claude Code, Codex, local IDE, GitHub):** load `lovable-project-structure` first — it defines the file layout, Supabase clients, migrations, secrets, and the GitHub ↔ Lovable deploy lifecycle (`deploy_project` via Lovable MCP is required for Edge Functions and frontend production deploys).

## Architecture: One-Time vs. Recurring Subscriptions (Critical Rule)

`/billing/payments/beginredirect/` (Sumit's hosted payment page) **cannot open a recurring standing order (הוראת קבע)**. It has no `Payments` or recurrence field (only `MaximumPayments` for credit-card installments). Passing `Payments: 12` or `is_recurring: true` to `beginredirect` is silently ignored by Sumit and charges the customer **once** for a single month.

Therefore, route plans by `plan.is_recurring`:

| Plan type | Checkout UX | Sumit endpoints | What gets stored |
|---|---|---|---|
| **One-time plan** (`is_recurring = false`) | Hosted Redirect Mode **or** embedded card form | `POST /billing/payments/beginredirect/` (or `POST /billing/payments/charge/` with `SingleUseToken`) | `payment_records.amount = plan.price`, `provider_reference = PaymentID`, `profiles.subscription_end_date = now + duration_months` |
| **Recurring plan / הוראת קבע** (`is_recurring = true`) | **Embedded card form (`SumitCardForm`)** — card goes straight from browser to Sumit Vault | 1. Browser → `POST /creditguy/vault/tokenizesingleusejson/` (`APIPublicKey`) → `SingleUseToken`<br>2. Server → `POST /billing/recurring/charge/` (`APIKey`, `Duration_Months: 1`, `Recurrence: duration_months`) | `payment_records.amount = monthlyPrice` (what was charged now), `recurring_item_id = RecurringCustomerItemIDs[0]`, `profiles.sumit_customer_id = CustomerID`, `profiles.recurring_item_id`, `profiles.subscription_end_date = now + duration_months` |
| **Cancel recurring** (`cancel-recurring`) | "ביטול הוראת הקבע" button in personal area (`MyAccount`) | Server → `POST /billing/recurring/cancel/` (`Customer.ID`, `RecurringCustomerItemID`) | `profiles.recurring_item_id = null`, `subscription_cancelled_at = now()`; **`subscription_end_date` is preserved** so access runs until the end of the paid period |

> **Hard guard:** `create-payment` (`beginredirect`) and `process-token-payment` (`/billing/payments/charge/`) **must reject** any plan where `is_recurring === true` with a clear error directing the flow to `create-recurring-subscription`.

## Server-code placement: TanStack Start vs. Supabase Edge Functions

Lovable projects use one of two server architectures. Check the repo before scaffolding:

| Action | Modern Lovable (TanStack Start on Cloudflare Workers) | Classic Lovable (Supabase Edge Functions `supabase/functions/`) |
|---|---|---|
| `sumit-config` (return `companyId` + `publicKey`) | **Server function** `createServerFn` (`src/lib/sumit-config.functions.ts`) | `supabase/functions/sumit-config/index.ts` |
| `create-payment` (one-time Redirect Mode) | **Server function** + `requireSupabaseAuth` | `supabase/functions/sumit-payment/index.ts` (`action: "create-payment"`) |
| `create-recurring-subscription` (הוראת קבע) | **Server function** + `requireSupabaseAuth` | `supabase/functions/sumit-payment/index.ts` (`action: "create-recurring-subscription"`) |
| `cancel-recurring` (cancel standing order) | **Server function** + `requireSupabaseAuth` | `supabase/functions/sumit-payment/index.ts` (`action: "cancel-recurring"`) |
| `finalize-by-record` (PaymentSuccess verification) | **Server function** + `requireSupabaseAuth` using `supabaseAdmin` | `supabase/functions/sumit-payment/index.ts` (`action: "finalize-by-record"`) |
| `get-payment-details` (display card mask / auth #) | **Server function** + ownership check | `supabase/functions/sumit-payment/index.ts` (`action: "get-payment-details"`) |
| IPN webhook (Sumit server callback) | **Public server route** `src/routes/api/public/sumit-webhook.ts` using `supabaseAdmin` | `supabase/functions/sumit-payment/index.ts` (auto-detected when body has `PaymentId`/`DocumentId`/`valid`) |

## Implementation order

1. **Migration & RLS Guards** — `subscription_plans`, `payment_records` (including `recurring_item_id` and the partial unique index `payment_records_completed_provider_ref_uniq`), `profiles` columns (`subscription_status`, `subscription_end_date`, `sumit_customer_id`, `recurring_item_id`, `subscription_cancelled_at`), `user_roles` + `has_role()`, and the **`trg_guard_profile_subscription` trigger**. See [database-schema.md](references/database-schema.md).
2. **Secrets** — configure `SUMIT_COMPANY_ID`, `SUMIT_API_KEY` (server-only secret key), and `SUMIT_PUBLIC_KEY` (vault tokenization & public lookup key) in Lovable Cloud Secrets. Never hardcode or expose `SUMIT_API_KEY`.
3. **Server endpoints & verification** — implement the handlers with `verifyPaymentWithSumit` (`/billing/payments/get/`) and `checkPaymentIntegrity` (exact amount match + replay protection). See [server-endpoints.md](references/server-endpoints.md).
4. **Frontend** — `SumitCardForm.tsx` (embedded vault tokenization form), `Subscribe`, `PaymentSuccess`, `MyAccount` (standing-order status & cancellation), `SubscriptionPlansManager`, and `useAuth`. See [frontend.md](references/frontend.md).
5. **Sumit API & Invoicing Reference** — exact payload shapes for billing, recurring standing orders, verification, and accounting documents (`Receipt`, `PriceQuotation`, `Invoice`, `CreditReceipt`, `getpdf`). See [sumit-api.md](references/sumit-api.md).

## Critical security & production gotchas (do not skip)

1. **Never trust client price or browser redirect params (`PAYMENT_BYPASS` prevention):**
   - Always load `plan.price`, `plan.duration_months`, and `plan.is_recurring` from `subscription_plans` on the server using `planId`.
   - Browser query params on `RedirectURL` (`Code=000`, `OG-PaymentID`) are user-controlled and **never proof of payment**. Both `finalize-by-record` and the IPN webhook **must** verify the transaction server-to-server via `verifyPaymentWithSumit` + `checkPaymentIntegrity` before calling `activateSubscription`.
2. **Use `/billing/payments/get/` (with `redirect: "manual"`) to verify payments — NOT `/billing/payments/getpaymentinfo/`:**
   - `/billing/payments/getpaymentinfo/` responds with a `302` redirect to a HTML help article, causing `fetch()` to fail with `"Maximum number of redirects"` and leaving valid payments unverified.
   - `POST https://api.sumit.co.il/billing/payments/get/` with `{ Credentials: { CompanyID, APIKey }, PaymentID: paymentId, ID: paymentId }` and `redirect: "manual"` returns `Data.Payment` with `ValidPayment: true` / `Status`.
   - Never allow a display helper (`getPaymentDetailsFromSumit` / `/creditguy/gateway/gettransaction`) to return a hardcoded `verified: true` fallback that overrides `verifyPaymentWithSumit`.
3. **Amount match & replay protection (`checkPaymentIntegrity`):**
   - Compare `Math.abs(providerAmount - record.amount) <= 0.02`. Never accept `expected / months` on a one-time charge (that lets a 1-month payment unlock a 12-month plan).
   - Check that no other `completed` row in `payment_records` has the same `provider_reference`, and enforce this at the database level with a partial unique index (`WHERE status = 'completed' AND provider_reference IS NOT NULL`). Catch Postgres error `23505` in `activateSubscription` as a replay rejection.
4. **Guard `profiles` subscription columns with a `BEFORE UPDATE` trigger:**
   - Standard RLS allows users to update their own profile row (`auth.uid() = id`). Without a trigger, any logged-in user can run `supabase.from('profiles').update({ subscription_status: 'active' })` from browser DevTools.
   - Always install `trg_guard_profile_subscription` (see [database-schema.md](references/database-schema.md)) so only `auth.uid() IS NULL` (service role) or `has_role(auth.uid(), 'admin')` can modify subscription columns.
   - If you also add a trigger that checks for a verified payment before activating `profiles`, make sure it allows `auth.uid() IS NULL` (service role) and active `manual_user_access` rows — otherwise `auth.admin.createUser` will crash with `Database error creating new user`.
5. **Webhook failure branch hardening:**
   - When an unauthenticated webhook reports a failed payment, only flip `payment_records.status` to `'failed'` if the record is currently in `status IN ('pending', 'processing')`. Otherwise an anonymous caller can invalidate an already-completed subscription.
6. **Edge Function error responses & deployment:**
   - When using Supabase Edge Functions, return HTTP `200` with `{ success: false, error: message }` on business errors so `supabase.functions.invoke()` passes the real Hebrew error message to the UI instead of a generic non-2xx wrapper.
   - Pushing to GitHub does **not** deploy Edge Functions in Lovable — call `deploy_project` via the Lovable MCP (after confirming the commit appears in `list_edits`) or trigger deployment in the Lovable editor.
7. **`zod@4` vs `@hookform/resolvers@3` silent form death:**
   - If the project uses `zod@4.x` with `@hookform/resolvers@3.x`, `zodResolver` **throws** the issues array on invalid input instead of returning `{ errors }`, causing `handleSubmit` on `/subscribe` or `/auth` to silently do nothing when a checkbox or password fails validation. Use a small custom `zodFormResolver` wrapper that calls `schema.safeParseAsync(values)` and maps `result.error.issues` to React Hook Form field errors.
