# Server endpoints, verification & recurring billing

This reference shows the production-hardened server logic. It applies identically whether your Lovable project uses **TanStack Start server functions/routes** (`createServerFn` + `/api/public/sumit-webhook`) or **Supabase Edge Functions** (`supabase/functions/sumit-payment/index.ts` + `supabase/functions/sumit-config/index.ts`).

## Core security invariants (must hold in every project)

1. **Derive price and duration on the server:** `create-payment`, `process-token-payment`, and `create-recurring-subscription` receive only `planId` from the client and load `price, duration_months, is_recurring, is_active` from `subscription_plans`.
2. **Block recurring plans from one-time endpoints:** `/billing/payments/beginredirect/` and `/billing/payments/charge/` cannot open a standing order. If `plan.is_recurring` is `true`, throw an error and require `create-recurring-subscription` (`/billing/recurring/charge/`).
3. **Always verify server-to-server via `/billing/payments/get/` (`redirect: "manual"`):**
   - Never use `/billing/payments/getpaymentinfo/` (it returns a `302` redirect to a help article, breaking `fetch()`).
   - Never grant access in `finalize-by-record` based on browser query params (`Code=000` or `OG-PaymentID`) without server-to-server verification.
   - Never let `getPaymentDetailsFromSumit` return a hardcoded `verified: true` fallback that overrides `verifyPaymentWithSumit`.
4. **Always run `checkPaymentIntegrity` before `activateSubscription`:**
   - Exact amount match (`Math.abs(providerAmount - record.amount) <= 0.02`).
   - Replay check: no other `completed` record in `payment_records` has the same `provider_reference`.
   - Catch Postgres error `23505` (unique constraint violation on `payment_records_completed_provider_ref_uniq`) inside `activateSubscription`.

---

## 1. Shared Sumit verification & integrity helpers (`src/lib/sumit.server.ts` or top of Edge Function)

```ts
const SUMIT_BASE = "https://api.sumit.co.il";
const AMOUNT_TOLERANCE = 0.02;

type JsonRecord = Record<string, unknown>;

export function sumitCredentials() {
  const CompanyID = Number(process.env.SUMIT_COMPANY_ID);
  const APIKey = process.env.SUMIT_API_KEY;
  if (!CompanyID || !APIKey || Number.isNaN(CompanyID)) {
    throw new Error("חסרים פרטי התחברות ל-Sumit (CompanyID / APIKey).");
  }
  return { CompanyID, APIKey };
}

export function extractProviderId(data: JsonRecord | undefined | null): string | null {
  if (!data) return null;
  const possibleFields = [
    "ID", "id",
    "PaymentId", "PaymentID", "paymentId", "paymentid", "payment_id",
    "OG-PaymentID", "og-paymentid",
    "DocumentId", "DocumentID", "documentId", "documentid", "document_id",
  ];
  for (const field of possibleFields) {
    if (data[field] !== undefined && data[field] !== null && String(data[field]).trim() !== "") {
      return String(data[field]);
    }
  }
  return null;
}

/**
 * Server-to-server payment verification against Sumit.
 * IMPORTANT: Use /billing/payments/get/ with redirect: "manual".
 * Do NOT use /billing/payments/getpaymentinfo/ (returns a 302 redirect to a help page).
 */
export async function verifyPaymentWithSumit(
  paymentId: string,
  companyId: number,
  apiKey: string,
): Promise<{ verified: boolean; status?: string; error?: string; data?: JsonRecord }> {
  try {
    const response = await fetch(`${SUMIT_BASE}/billing/payments/get/`, {
      method: "POST",
      headers: { "Content-Type": "application/json", Accept: "application/json" },
      redirect: "manual",
      body: JSON.stringify({
        Credentials: { CompanyID: companyId, APIKey: apiKey },
        PaymentID: paymentId,
        ID: paymentId,
      }),
    });

    if (response.status >= 300 && response.status < 400) {
      return { verified: false, error: "Verification endpoint returned a redirect" };
    }

    const data = (await response.json()) as JsonRecord;
    if (data.Status === 0 && data.Data) {
      const dataObj = data.Data as JsonRecord;
      const payment = (dataObj.Payment as JsonRecord | undefined) ?? dataObj;
      const statusCode = payment.Status;
      const isPaid =
        payment.ValidPayment === true ||
        payment.IsPaid === true ||
        statusCode === "000" ||
        statusCode === 0 ||
        statusCode === 1;

      if (isPaid) {
        return { verified: true, status: "completed", data: payment };
      }
      return {
        verified: false,
        status: statusCode !== undefined && statusCode !== null ? String(statusCode) : undefined,
        error: "Payment not completed",
      };
    }

    return {
      verified: false,
      error: String(data.UserErrorMessage || data.ErrorMessage || "Verification failed"),
    };
  } catch (error) {
    console.error("[sumit] verification error:", error);
    return { verified: false, error: "Failed to verify payment with gateway" };
  }
}

/**
 * SECURITY: Ensure the verified transaction matches the payment record's exact amount
 * and has not already been consumed by another completed record (replay protection).
 */
export async function checkPaymentIntegrity(
  supabaseAdmin: any,
  recordId: string,
  expectedAmount: unknown,
  providerRef: string,
  verifiedData: JsonRecord | undefined,
): Promise<{ ok: boolean; reason?: string }> {
  const rawAmount =
    verifiedData?.Amount ?? verifiedData?.amount ?? verifiedData?.TotalAmount ?? verifiedData?.Sum;

  const providerAmount = rawAmount == null ? NaN : Math.abs(Number(rawAmount));
  const expected = expectedAmount == null ? NaN : Math.abs(Number(expectedAmount));

  if (!Number.isFinite(providerAmount)) {
    return { ok: false, reason: "Provider did not return a payment amount" };
  }
  if (!Number.isFinite(expected)) {
    return { ok: false, reason: "Payment record has no amount to compare against" };
  }
  if (Math.abs(providerAmount - expected) > AMOUNT_TOLERANCE) {
    return { ok: false, reason: "Payment amount does not match the purchased plan" };
  }

  const { data: existing, error: existingError } = await supabaseAdmin
    .from("payment_records")
    .select("id")
    .eq("status", "completed")
    .neq("id", recordId)
    .or(`provider_reference.eq.${providerRef},sumit_payment_id.eq.${providerRef}`)
    .limit(1)
    .maybeSingle();

  if (existingError) {
    return { ok: false, reason: "Could not validate transaction uniqueness" };
  }
  if (existing) {
    return { ok: false, reason: "Transaction already used for another payment" };
  }

  return { ok: true };
}

/**
 * Unified activation helper — updates payment_records first (catching 23505 unique replay violations),
 * then sets an explicit subscription_end_date on profiles.
 */
export async function activateSubscription(
  supabaseAdmin: any,
  recordId: string,
  userId: string,
  durationMonths: number,
  providerReference: string | null,
  providerPayload: JsonRecord,
): Promise<{ success: boolean; error?: string; replay?: boolean }> {
  const subscriptionEndDate = new Date();
  subscriptionEndDate.setMonth(subscriptionEndDate.getMonth() + durationMonths);
  const now = new Date().toISOString();

  const { error: updatePaymentError } = await supabaseAdmin
    .from("payment_records")
    .update({
      status: "completed",
      sumit_payment_id: providerReference,
      provider_reference: providerReference,
      provider_payload: providerPayload,
      completed_at: now,
      updated_at: now,
    })
    .eq("id", recordId);

  if (updatePaymentError) {
    const code = (updatePaymentError as { code?: string }).code;
    const message = updatePaymentError.message || "";
    if (code === "23505" || /duplicate key value|unique constraint/i.test(message)) {
      return { success: false, replay: true, error: "Transaction already used for another payment" };
    }
    return { success: false, error: "Failed to update payment record" };
  }

  // Always set an explicit subscription_end_date matching the committed period.
  // For recurring plans that period is covered by a Sumit standing order; if cancelled,
  // access still runs until the end of what was paid for.
  const { error: profileError } = await supabaseAdmin.from("profiles").upsert(
    {
      id: userId,
      subscription_status: "active",
      subscription_end_date: subscriptionEndDate.toISOString(),
      updated_at: now,
    },
    { onConflict: "id", ignoreDuplicates: false },
  );

  if (profileError) {
    return { success: false, error: "Failed to update profile" };
  }

  return { success: true };
}
```

---

## 2. Public config (`sumit-config`)

Returns only `companyId` and `publicKey` (for client-side vault tokenization in `SumitCardForm`). Never return `SUMIT_API_KEY`.

```ts
export async function handleGetSumitConfig() {
  const companyId = process.env.SUMIT_COMPANY_ID;
  const publicKey = process.env.SUMIT_PUBLIC_KEY;
  if (!companyId || !publicKey) throw new Error("Sumit public config missing");
  return { companyId: String(companyId), publicKey: String(publicKey) };
}
```

---

## 3. One-time checkout via Redirect Mode (`create-payment`)

Loads the plan from `subscription_plans` on the server, **blocks recurring plans**, creates a `pending` record, calls `/billing/payments/beginredirect/` with `redirect: "manual"`, and stores `provider_reference` immediately.

```ts
export async function handleCreatePayment(
  supabaseAdmin: any,
  user: { id: string; email?: string; user_metadata?: { full_name?: string } },
  input: { planId: string; userName?: string; origin: string; ipnUrl: string },
) {
  const { data: plan, error: planError } = await supabaseAdmin
    .from("subscription_plans")
    .select("id, name, description, price, duration_months, is_recurring, is_active")
    .eq("id", input.planId)
    .eq("is_active", true)
    .maybeSingle();

  if (planError || !plan) throw new Error("Subscription plan not found");

  // Hard block: beginredirect cannot open a standing order (הוראת קבע).
  if (plan.is_recurring) {
    throw new Error("תוכנית מנוי מתחדשת חייבת לעבור דרך טופס האשראי המוטמע (create-recurring-subscription).");
  }

  const planPrice = Number(plan.price);
  const durationMonths = Number(plan.duration_months) || 1;
  if (!user.email || !Number.isFinite(planPrice) || planPrice <= 0) {
    throw new Error("Invalid account or plan configuration");
  }

  const { data: paymentRecord, error: recordError } = await supabaseAdmin
    .from("payment_records")
    .insert({
      user_id: user.id,
      plan_id: plan.id,
      amount: planPrice,
      status: "pending",
    })
    .select()
    .single();

  if (recordError || !paymentRecord) throw new Error("Failed to create payment record");

  const creds = sumitCredentials();
  const durationText =
    durationMonths === 1 ? "חודש אחד" : durationMonths === 12 ? "שנה מלאה (12 חודשים)" : `${durationMonths} חודשים`;

  const sumitPayload = {
    Credentials: creds,
    ResponseLanguage: "he",
    Customer: {
      Name: input.userName || user.user_metadata?.full_name || user.email.split("@")[0],
      EmailAddress: user.email,
    },
    Items: [
      {
        Item: {
          Name: `${plan.name} - ${durationText}`,
          Description: plan.description || `מנוי ל${durationText}`,
        },
        Quantity: 1,
        UnitPrice: planPrice,
      },
    ],
    VATIncluded: true,
    DocumentType: null,
    DocumentLanguage: "he",
    SendUpdateByEmailAddress: user.email,
    RedirectURL: `${input.origin}/payment-success?record=${paymentRecord.id}`,
    CancelRedirectURL: `${input.origin}/subscribe`,
    IPNURL: input.ipnUrl,
    ExternalIdentifier: `${paymentRecord.id}:${user.id}:${plan.id}:${durationMonths}:0`,
  };

  const sumitResponse = await fetch(`${SUMIT_BASE}/billing/payments/beginredirect/`, {
    method: "POST",
    headers: { "Content-Type": "application/json", Accept: "application/json" },
    body: JSON.stringify(sumitPayload),
    redirect: "manual",
  });

  if (sumitResponse.status >= 300 && sumitResponse.status < 400) {
    await supabaseAdmin.from("payment_records").update({ status: "failed" }).eq("id", paymentRecord.id);
    throw new Error("Sumit מחזיר הפניה במקום תשובת API. בדוק שפרטי ההתחברות תקינים.");
  }

  const sumitData = (await sumitResponse.json()) as JsonRecord;
  const dataObj = sumitData?.Data as JsonRecord | undefined;
  const redirectUrl = (dataObj?.RedirectURL ?? sumitData?.RedirectURL) as string | undefined;

  if (sumitData?.Status === 0 && redirectUrl) {
    const providerRef = extractProviderId(dataObj);
    await supabaseAdmin
      .from("payment_records")
      .update({
        sumit_payment_id: providerRef,
        provider_reference: providerRef,
        provider_payload: { begin: sumitData },
      })
      .eq("id", paymentRecord.id);

    return { success: true, redirectUrl, recordId: paymentRecord.id };
  }

  await supabaseAdmin.from("payment_records").update({ status: "failed" }).eq("id", paymentRecord.id);
  throw new Error(String(sumitData?.UserErrorMessage || sumitData?.ErrorMessage || "Payment creation failed"));
}
```

---

## 4. True recurring subscription / הוראת קבע (`create-recurring-subscription`)

Called after the browser tokenizes the card directly against Sumit's vault (`/creditguy/vault/tokenizesingleusejson/`) and receives `SingleUseToken`. Charges month 1 immediately and opens a recurring standing order in Sumit that charges every month (`Duration_Months: 1`), `Recurrence` times in total.

```ts
export async function handleCreateRecurringSubscription(
  supabaseAdmin: any,
  user: { id: string; email?: string; user_metadata?: { full_name?: string } },
  input: { token: string; planId: string; userName?: string },
) {
  if (!input.token || !input.planId) {
    throw new Error("Missing required fields for recurring subscription");
  }

  const { data: plan, error: planError } = await supabaseAdmin
    .from("subscription_plans")
    .select("id, name, price, duration_months, is_recurring, is_active")
    .eq("id", input.planId)
    .eq("is_active", true)
    .maybeSingle();

  if (planError || !plan) throw new Error("Subscription plan not found");

  const monthlyPrice = Number(plan.price);
  const durationMonths = Math.max(1, Number(plan.duration_months) || 1);
  const isRecurring = Boolean(plan.is_recurring);

  if (!user.email || !Number.isFinite(monthlyPrice) || monthlyPrice <= 0) {
    throw new Error("Invalid account or plan configuration");
  }

  const creds = sumitCredentials();

  // Reuse existing Sumit CustomerID if the user already has one
  const { data: existingProfile } = await supabaseAdmin
    .from("profiles")
    .select("sumit_customer_id")
    .eq("id", user.id)
    .maybeSingle();

  const existingCustomerId = existingProfile?.sumit_customer_id
    ? Number(existingProfile.sumit_customer_id)
    : null;

  // Record what is actually charged right now (one month), NOT the annual total
  const { data: paymentRecord, error: recordError } = await supabaseAdmin
    .from("payment_records")
    .insert({
      user_id: user.id,
      plan_id: plan.id,
      amount: monthlyPrice,
      status: "processing",
    })
    .select()
    .single();

  if (recordError || !paymentRecord) throw new Error("Failed to create payment record");

  const recurrence = isRecurring ? durationMonths : 1;
  const itemName = `${plan.name} - ₪${monthlyPrice.toFixed(2)} לחודש`;
  const itemDescription = isRecurring
    ? `מנוי בהוראת קבע • ${recurrence} חיובים חודשיים של ₪${monthlyPrice.toFixed(2)} • סה"כ ₪${(monthlyPrice * recurrence).toFixed(2)}`
    : `מנוי לחודש אחד`;

  const sumitPayload = {
    Credentials: creds,
    SingleUseToken: input.token,
    Customer: {
      ...(existingCustomerId ? { ID: existingCustomerId } : {}),
      Name: input.userName || user.user_metadata?.full_name || user.email.split("@")[0],
      EmailAddress: user.email,
      ExternalIdentifier: user.id,
    },
    Items: [
      {
        Item: { Name: itemName, Description: itemDescription },
        Quantity: 1,
        UnitPrice: monthlyPrice,
        // Duration_Months: 1 = charge every month.
        // Recurrence = total number of monthly charges (e.g. 12 = one year).
        Duration_Months: 1,
        Recurrence: recurrence,
        Description: itemDescription,
      },
    ],
    VATIncluded: true,
    DocumentType: null,
    DocumentLanguage: "he",
    UpdateCustomerByEmail: true,
    UpdateCustomerByEmail_AttachDocument: true,
    FirstDocumentDescription: itemDescription,
  };

  const sumitResponse = await fetch(`${SUMIT_BASE}/billing/recurring/charge/`, {
    method: "POST",
    headers: { "Content-Type": "application/json", Accept: "application/json" },
    body: JSON.stringify(sumitPayload),
  });

  const sumitData = (await sumitResponse.json()) as JsonRecord;
  if (sumitData?.Status !== 0 || !sumitData?.Data) {
    const failureReason = String(
      sumitData?.UserErrorMessage || sumitData?.ErrorMessage || sumitData?.Message || "Payment failed",
    );
    await supabaseAdmin
      .from("payment_records")
      .update({ status: "failed", failure_reason: failureReason })
      .eq("id", paymentRecord.id);
    throw new Error(failureReason);
  }

  const data = sumitData.Data as JsonRecord;
  const payment = (data.Payment as JsonRecord | undefined) ?? {};
  const providerRef = extractProviderId(payment) ?? extractProviderId(data);
  const recurringIds = Array.isArray(data.RecurringCustomerItemIDs)
    ? (data.RecurringCustomerItemIDs as unknown[])
    : [];
  const recurringItemId = recurringIds.length > 0 ? String(recurringIds[0]) : null;
  const sumitCustomerId = data.CustomerID != null ? Number(data.CustomerID) : null;

  if (isRecurring && !recurringItemId) {
    console.error("[sumit] Recurring charge succeeded WITHOUT a standing order", { providerRef });
  }

  const activationResult = await activateSubscription(
    supabaseAdmin,
    paymentRecord.id,
    user.id,
    durationMonths,
    providerRef,
    sumitData,
  );

  if (!activationResult.success) {
    throw new Error(activationResult.error || "Failed to activate subscription");
  }

  await supabaseAdmin
    .from("payment_records")
    .update({ recurring_item_id: recurringItemId })
    .eq("id", paymentRecord.id);

  await supabaseAdmin
    .from("profiles")
    .update({
      sumit_customer_id: sumitCustomerId,
      recurring_item_id: recurringItemId,
      subscription_cancelled_at: null,
    })
    .eq("id", user.id);

  return {
    success: true,
    paymentId: providerRef,
    recurringItemId,
    recurring: Boolean(recurringItemId),
  };
}
```

---

## 5. Cancel recurring standing order (`cancel-recurring`)

Cancels the active standing order in Sumit (`/billing/recurring/cancel/`), clears `profiles.recurring_item_id`, and **keeps `subscription_end_date`** so the customer keeps access until the end of the period already paid for.

```ts
export async function handleCancelRecurring(supabaseAdmin: any, userId: string) {
  const { data: profile, error: profileError } = await supabaseAdmin
    .from("profiles")
    .select("sumit_customer_id, recurring_item_id, subscription_end_date")
    .eq("id", userId)
    .maybeSingle();

  if (profileError || !profile?.recurring_item_id) {
    throw new Error("לא נמצאה הוראת קבע פעילה לחשבון הזה");
  }

  const creds = sumitCredentials();
  const cancelResponse = await fetch(`${SUMIT_BASE}/billing/recurring/cancel/`, {
    method: "POST",
    headers: { "Content-Type": "application/json", Accept: "application/json" },
    body: JSON.stringify({
      Credentials: creds,
      Customer: profile.sumit_customer_id ? { ID: Number(profile.sumit_customer_id) } : undefined,
      RecurringCustomerItemID: Number(profile.recurring_item_id),
    }),
  });

  const cancelData = (await cancelResponse.json()) as JsonRecord;
  if (cancelData?.Status !== 0) {
    throw new Error(
      String(cancelData?.UserErrorMessage || cancelData?.ErrorMessage || cancelData?.Message || "Cancellation failed"),
    );
  }

  await supabaseAdmin
    .from("profiles")
    .update({
      recurring_item_id: null,
      subscription_cancelled_at: new Date().toISOString(),
    })
    .eq("id", userId);

  return {
    success: true,
    activeUntil: profile.subscription_end_date,
  };
}
```

---

## 6. Finalize by record (`finalize-by-record`) — with mandatory server-to-server verification

Called from `PaymentSuccess.tsx` after Sumit redirects the browser back. **Never activate solely on query params** — verify via `verifyPaymentWithSumit` + `checkPaymentIntegrity`.

```ts
export async function handleFinalizeByRecord(
  supabaseAdmin: any,
  userId: string,
  input: {
    recordId: string;
    providerReferenceOverride?: string;
    codeFromRedirect?: string;
    returnParams?: Record<string, string>;
  },
) {
  const { data: record, error: recordError } = await supabaseAdmin
    .from("payment_records")
    .select("*, subscription_plans(*)")
    .eq("id", input.recordId)
    .maybeSingle();

  if (recordError || !record) {
    return { success: false, activated: false, error: "Payment record not found" };
  }
  if (record.user_id !== userId) {
    throw new Error("Payment record does not belong to authenticated user");
  }
  if (record.status === "completed") {
    return { success: true, activated: true, alreadyCompleted: true };
  }

  let providerRef = record.provider_reference || record.sumit_payment_id || input.providerReferenceOverride;
  if (input.providerReferenceOverride && !record.provider_reference && !record.sumit_payment_id) {
    providerRef = input.providerReferenceOverride;
    await supabaseAdmin
      .from("payment_records")
      .update({
        provider_reference: providerRef,
        sumit_payment_id: providerRef,
        provider_payload: {
          ...(record.provider_payload || {}),
          from_redirect_override: true,
          redirect_params: input.returnParams,
          code_from_redirect: input.codeFromRedirect,
        },
      })
      .eq("id", input.recordId);
  }

  if (!providerRef) {
    return { success: false, activated: false, pending: true, reason: "missing_provider_reference" };
  }

  const creds = sumitCredentials();
  const verification = await verifyPaymentWithSumit(providerRef, creds.CompanyID, creds.APIKey);
  if (!verification.verified) {
    return { success: false, activated: false, pending: true, reason: "not_completed_yet" };
  }

  const integrity = await checkPaymentIntegrity(
    supabaseAdmin,
    input.recordId,
    record.amount,
    providerRef,
    verification.data,
  );

  if (!integrity.ok) {
    await supabaseAdmin
      .from("payment_records")
      .update({ status: "verification_failed", failure_reason: integrity.reason })
      .eq("id", input.recordId);
    return { success: false, activated: false, reason: "integrity_check_failed", message: integrity.reason };
  }

  const durationMonths = record.subscription_plans?.duration_months || 1;
  const activationResult = await activateSubscription(
    supabaseAdmin,
    input.recordId,
    record.user_id,
    durationMonths,
    providerRef,
    {
      ...(record.provider_payload || {}),
      finalized_from_client: true,
      timestamp: new Date().toISOString(),
    },
  );

  if (activationResult.replay) {
    return { success: false, activated: false, reason: "replay_rejected" };
  }

  return {
    success: activationResult.success,
    activated: activationResult.success,
    paymentId: providerRef,
  };
}
```

---

## 7. IPN Webhook (`/api/public/sumit-webhook` or Edge Function webhook branch)

Accepts both `application/json` and `application/x-www-form-urlencoded`. Reloads the trusted record from the DB, checks provider reference consistency, verifies via `verifyPaymentWithSumit` + `checkPaymentIntegrity`, and restricts failure updates to `pending`/`processing` records.

```ts
export async function handleSumitWebhook(supabaseAdmin: any, body: JsonRecord) {
  const paymentStatus = body.Status ?? body.status ?? body.valid;
  const externalId = String(body.ExternalIdentifier ?? body.externalIdentifier ?? body.externalidentifier ?? "");
  const sumitPaymentId = extractProviderId(body);
  const webhookPayload = { ...body, received_at: new Date().toISOString() };

  const isSuccess = paymentStatus === 0 || paymentStatus === "0" || paymentStatus === 1 || paymentStatus === "1";

  if (!isSuccess) {
    // Hardened failure branch: only flip records still awaiting a result (pending/processing)
    if (externalId) {
      const [failedRecordId] = externalId.split(":");
      if (failedRecordId) {
        await supabaseAdmin
          .from("payment_records")
          .update({ status: "failed", provider_payload: webhookPayload })
          .eq("id", failedRecordId)
          .in("status", ["pending", "processing"]);
      }
    }
    return { received: true, status: "ok" };
  }

  let recordId: string | null = externalId ? externalId.split(":")[0] || null : null;

  if (!recordId && sumitPaymentId) {
    const { data: fallbackRecord } = await supabaseAdmin
      .from("payment_records")
      .select("id")
      .or(`provider_reference.eq.${sumitPaymentId},sumit_payment_id.eq.${sumitPaymentId}`)
      .eq("status", "pending")
      .order("created_at", { ascending: false })
      .limit(1)
      .maybeSingle();
    if (fallbackRecord) recordId = fallbackRecord.id;
  }

  if (!recordId || !sumitPaymentId) {
    return { received: true, status: "ignored" };
  }

  const { data: trustedRecord } = await supabaseAdmin
    .from("payment_records")
    .select("id, user_id, plan_id, status, amount, provider_reference, sumit_payment_id, subscription_plans(duration_months)")
    .eq("id", recordId)
    .maybeSingle();

  if (!trustedRecord) return { received: true, error: "Payment record not found" };
  if (trustedRecord.status === "completed") return { received: true, status: "already_completed" };

  const storedProviderRef = trustedRecord.provider_reference || trustedRecord.sumit_payment_id;
  if (storedProviderRef && storedProviderRef !== sumitPaymentId) {
    return { received: true, error: "Provider reference mismatch" };
  }

  const creds = sumitCredentials();
  const verification = await verifyPaymentWithSumit(sumitPaymentId, creds.CompanyID, creds.APIKey);
  if (!verification.verified) {
    await supabaseAdmin
      .from("payment_records")
      .update({
        status: "verification_failed",
        failure_reason: verification.error,
        provider_payload: webhookPayload,
      })
      .eq("id", recordId);
    return { received: true, verified: false };
  }

  const integrity = await checkPaymentIntegrity(
    supabaseAdmin,
    recordId,
    trustedRecord.amount,
    sumitPaymentId,
    verification.data,
  );

  if (!integrity.ok) {
    await supabaseAdmin
      .from("payment_records")
      .update({
        status: "verification_failed",
        failure_reason: integrity.reason,
        provider_payload: webhookPayload,
      })
      .eq("id", recordId);
    return { received: true, verified: false, error: integrity.reason };
  }

  const durationMonths = trustedRecord.subscription_plans?.duration_months || 1;
  await activateSubscription(
    supabaseAdmin,
    recordId,
    trustedRecord.user_id,
    durationMonths,
    sumitPaymentId,
    webhookPayload,
  );

  return { received: true, status: "ok" };
}
```
