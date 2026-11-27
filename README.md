# sumit-payment-lovable

Production-hardened **SUMIT (סומיט / OfficeGuy)** credit-card billing, recurring subscriptions (**הוראת קבע**), and invoicing/receipts skill for **Lovable** projects — compatible with [Claude Code](https://claude.com/claude-code) and Codex.

`SKILL.md` sits at the repository root, so installing is a single `git clone`.

## What this skill covers

- **True monthly recurring subscriptions (הוראת קבע):** direct browser-to-vault single-use card tokenization (`/creditguy/vault/tokenizesingleusejson/` with `SUMIT_PUBLIC_KEY`) + `/billing/recurring/charge/` (`Duration_Months: 1`, `Recurrence: N`) + self-service cancellation via `/billing/recurring/cancel/` while preserving access until the end of the paid period.
- **One-time checkout (Redirect Mode & Token Charge):** `/billing/payments/beginredirect/` and `/billing/payments/charge/`, with a hard guard blocking recurring plans from `beginredirect` (which has no recurrence field and would otherwise charge only one month).
- **Server-to-server verification & replay protection:** verifies payments via `/billing/payments/get/` (with `redirect: "manual"`, avoiding the `/getpaymentinfo/` 302 redirect trap), enforces exact amount matching (`checkPaymentIntegrity`), and blocks transaction replay via a partial unique index (`payment_records_completed_provider_ref_uniq`).
- **Database schema, RLS & profile triggers:** `subscription_plans`, `payment_records`, `user_roles` + `has_role()`, and `trg_guard_profile_subscription` (prevents logged-in users from self-activating subscriptions via `profiles` RLS while remaining compatible with `auth.admin.createUser` and manual access grants).
- **Both Lovable runtimes:** modern TanStack Start server functions/routes on Cloudflare Workers and classic Supabase Edge Functions (`supabase/functions/sumit-payment`).
- **Sumit Accounting & Invoicing API (`/accounting/documents/*`):** creating invoices, quotes, payment requests, and receipts (`Payments` array vs. `Items`, auto-closing payment requests via `OriginalDocumentID`, `CreditReceipt` for duplicate cancellation, and raw PDF download via `getpdf`).

## Install

### Claude Code

```bash
# For all your projects
git clone https://github.com/malachi-user/sumit-payment-lovable.git ~/.claude/skills/sumit-payment-lovable

# Or for a single project
git clone https://github.com/malachi-user/sumit-payment-lovable.git <project>/.claude/skills/sumit-payment-lovable
```

### Codex

```bash
git clone https://github.com/malachi-user/sumit-payment-lovable.git ~/.codex/skills/sumit-payment-lovable
```

Restart the agent session after installing so it discovers the skill.

## What's inside

```text
sumit-payment-lovable/
├── SKILL.md
├── references/
│   ├── database-schema.md    # SQL migration, RLS policies, unique replay index & profile guard trigger
│   ├── server-endpoints.md   # Verified one-time + recurring billing, integrity checks, IPN & cancel flows
│   ├── frontend.md           # SumitCardForm (vault tokenization), Subscribe, PaymentSuccess & MyAccount
│   └── sumit-api.md          # Sumit billing, recurring vault & accounting/invoicing REST API reference
├── README.md
└── LICENSE
```

## License

MIT. No private business material is included.
