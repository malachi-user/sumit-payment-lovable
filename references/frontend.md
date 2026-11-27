# Frontend (`SumitCardForm`, `Subscribe`, `PaymentSuccess`, `MyAccount`, `useAuth`)

## 1. Embedded Credit-Card Form (`src/components/SumitCardForm.tsx`)

Required for **recurring subscriptions (הוראת קבע)** (and can also be used for one-time token charges).
Card details **never touch our servers**: the browser sends them directly to Sumit's vault (`https://api.sumit.co.il/creditguy/vault/tokenizesingleusejson/`) using `CompanyID` + `APIPublicKey`, receives a `SingleUseToken`, and passes only that token to `create-recurring-subscription`.

```tsx
import { useEffect, useState } from "react";
import { CreditCard, Loader2, Lock } from "lucide-react";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { supabase } from "@/integrations/supabase/client";
import { toast } from "sonner";

interface SumitCardFormProps {
  planId: string;
  planName: string;
  monthlyPrice: number;
  durationMonths: number;
  isRecurring: boolean;
  userName?: string;
  onSuccess: () => void;
  onCancel: () => void;
}

const TOKENIZE_URL = "https://api.sumit.co.il/creditguy/vault/tokenizesingleusejson/";
const digitsOnly = (v: string) => v.replace(/\D/g, "");
const formatCardNumber = (v: string) => digitsOnly(v).slice(0, 19).replace(/(.{4})/g, "$1 ").trim();

export function SumitCardForm({
  planId,
  planName,
  monthlyPrice,
  durationMonths,
  isRecurring,
  userName,
  onSuccess,
  onCancel,
}: SumitCardFormProps) {
  const [config, setConfig] = useState<{ companyId: string; publicKey: string } | null>(null);
  const [loadingConfig, setLoadingConfig] = useState(true);
  const [submitting, setSubmitting] = useState(false);

  const [cardNumber, setCardNumber] = useState("");
  const [expMonth, setExpMonth] = useState("");
  const [expYear, setExpYear] = useState("");
  const [cvv, setCvv] = useState("");
  const [citizenId, setCitizenId] = useState("");
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    (async () => {
      try {
        // Call sumit-config server fn or edge function
        const { data, error: configError } = await supabase.functions.invoke("sumit-config");
        if (configError || !data?.companyId || !data?.publicKey) {
          throw new Error("Missing Sumit configuration");
        }
        setConfig({ companyId: String(data.companyId), publicKey: String(data.publicKey) });
      } catch (err) {
        console.error("[Payment] Failed to load Sumit config:", err);
        setError("שגיאה בטעינת טופס התשלום. אנא נסו שוב מאוחר יותר.");
      } finally {
        setLoadingConfig(false);
      }
    })();
  }, []);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!config) return;

    const card = digitsOnly(cardNumber);
    const month = Number(expMonth);
    const yearDigits = digitsOnly(expYear);
    if (card.length < 13) return setError("מספר כרטיס אשראי לא תקין");
    if (!Number.isInteger(month) || month < 1 || month > 12) return setError("חודש תוקף לא תקין");
    if (yearDigits.length !== 2 && yearDigits.length !== 4) return setError("שנת תוקף לא תקינה");
    if (digitsOnly(cvv).length < 3) return setError("קוד CVV לא תקין");
    if (digitsOnly(citizenId).length < 8) return setError("מספר תעודת זהות לא תקין");

    setError(null);
    setSubmitting(true);

    try {
      const fullYear = yearDigits.length === 2 ? Number(`20${yearDigits}`) : Number(yearDigits);

      // Step 1: Browser-to-Sumit vault tokenization (card details never touch our server)
      const tokenResponse = await fetch(TOKENIZE_URL, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          Credentials: {
            CompanyID: Number(config.companyId),
            APIPublicKey: config.publicKey,
          },
          CardNumber: card,
          ExpirationMonth: month,
          ExpirationYear: fullYear,
          CVV: digitsOnly(cvv),
          CitizenID: digitsOnly(citizenId),
        }),
      });

      const tokenData = await tokenResponse.json();
      if (tokenData?.Status !== 0 || !tokenData?.Data?.SingleUseToken) {
        throw new Error(tokenData?.UserErrorMessage || "פרטי הכרטיס לא התקבלו. אנא בדקו ונסו שוב.");
      }

      // Step 2: Server opens standing order (or charges token) and activates subscription
      const { data, error: chargeError } = await supabase.functions.invoke("sumit-payment", {
        body: {
          action: isRecurring ? "create-recurring-subscription" : "process-token-payment",
          token: tokenData.Data.SingleUseToken,
          planId,
          userName,
          citizenId: digitsOnly(citizenId),
        },
      });

      if (chargeError) throw chargeError;
      if (!data?.success) throw new Error(data?.error || "התשלום לא הושלם");

      if (isRecurring && !data.recurring) {
        toast.warning("התשלום התקבל, אך הוראת הקבע לא נפתחה. ניצור איתך קשר להשלמת המנוי.");
      } else {
        toast.success("התשלום התקבל! המנוי שלך פעיל.");
      }

      onSuccess();
    } catch (err) {
      const msg = err instanceof Error ? err.message : "שגיאה בביצוע התשלום";
      setError(msg);
      toast.error(msg);
    } finally {
      setSubmitting(false);
    }
  };

  if (loadingConfig) return <Loader2 className="h-7 w-7 animate-spin mx-auto my-10" />;

  return (
    <form onSubmit={handleSubmit} className="space-y-4" dir="rtl">
      <div className="space-y-2">
        <Label htmlFor="cardNumber">
          <CreditCard className="inline h-4 w-4 ml-2" />
          מספר כרטיס אשראי
        </Label>
        <Input
          id="cardNumber"
          inputMode="numeric"
          autoComplete="cc-number"
          dir="ltr"
          placeholder="0000 0000 0000 0000"
          value={cardNumber}
          onChange={(e) => setCardNumber(formatCardNumber(e.target.value))}
        />
      </div>
      <div className="grid grid-cols-3 gap-3">
        <div>
          <Label htmlFor="expMonth">חודש</Label>
          <Input id="expMonth" inputMode="numeric" autoComplete="cc-exp-month" dir="ltr" placeholder="12" maxLength={2}
            value={expMonth} onChange={(e) => setExpMonth(digitsOnly(e.target.value).slice(0, 2))} />
        </div>
        <div>
          <Label htmlFor="expYear">שנה</Label>
          <Input id="expYear" inputMode="numeric" autoComplete="cc-exp-year" dir="ltr" placeholder="30" maxLength={4}
            value={expYear} onChange={(e) => setExpYear(digitsOnly(e.target.value).slice(0, 4))} />
        </div>
        <div>
          <Label htmlFor="cvv">CVV</Label>
          <Input id="cvv" inputMode="numeric" autoComplete="cc-csc" dir="ltr" placeholder="123" maxLength={4}
            value={cvv} onChange={(e) => setCvv(digitsOnly(e.target.value).slice(0, 4))} />
        </div>
      </div>
      <div>
        <Label htmlFor="citizenId">תעודת זהות של בעל הכרטיס</Label>
        <Input id="citizenId" inputMode="numeric" dir="ltr" placeholder="000000000" maxLength={9}
          value={citizenId} onChange={(e) => setCitizenId(digitsOnly(e.target.value).slice(0, 9))} />
      </div>
      {error && <p className="text-destructive text-sm text-center" role="alert">{error}</p>}
      <div className="flex gap-3">
        <Button type="submit" className="flex-1 gap-2" disabled={submitting}>
          {submitting ? <Loader2 className="h-4 w-4 animate-spin" /> : <Lock className="h-4 w-4" />}
          אישור ותשלום
        </Button>
        <Button type="button" variant="outline" onClick={onCancel} disabled={submitting}>ביטול</Button>
      </div>
    </form>
  );
}
```

---

## 2. Self-service standing-order cancellation (`MyAccount.tsx`)

Display the user's `subscription_status`, `subscription_end_date`, and whether `recurring_item_id` is active. When `recurring_item_id` is non-null, show a "ביטול הוראת הקבע" button that invokes `cancel-recurring`:

```tsx
const handleCancelRecurring = async () => {
  if (!window.confirm("לבטל את הוראת הקבע? החיובים החודשיים ייפסקו, והגישה לתכנים תישאר עד סוף התקופה ששולמה.")) {
    return;
  }
  const { data, error } = await supabase.functions.invoke("sumit-payment", {
    body: { action: "cancel-recurring" },
  });
  if (error || !data?.success) {
    toast.error(data?.error || "שגיאה בביטול הוראת הקבע");
    return;
  }
  toast.success("הוראת הקבע בוטלה. הגישה שלך נשמרת עד סוף התקופה ששולמה.");
  await fetchSubscription();
};
```

---

## 3. `PaymentSuccess.tsx` — return from Redirect Mode (one-time plans)

When using Redirect Mode for one-time plans, `PaymentSuccess` extracts `record`, `Code`, and `OG-PaymentID` / `ID`, calls `finalize-by-record` (which performs server-to-server verification against `/billing/payments/get/`), and polls `refreshAccess()` with backoff before enabling the "כניסה לאזור האישי" button.

---

## 4. `zod@4` vs `@hookform/resolvers@3` form resolver fix (`src/lib/zodFormResolver.ts`)

Many Lovable projects ship with `zod@4.x` alongside `@hookform/resolvers@3.x`. On invalid input, `zodResolver` throws the raw issues array instead of returning `{ errors }`, causing `handleSubmit` on `/subscribe` and `/auth` to silently die with no field error message when a user misses the privacy checkbox or enters a short password.

Use this lightweight resolver wrapper instead of `zodResolver`:

```ts
import type { FieldErrors, FieldValues, Resolver } from "react-hook-form";
import type { z } from "zod";

export function zodFormResolver<T extends FieldValues>(schema: z.ZodType<T>): Resolver<T> {
  return async (values) => {
    const result = await schema.safeParseAsync(values);
    if (result.success) {
      return { values: result.data, errors: {} };
    }
    const fieldErrors: Record<string, { type: string; message: string }> = {};
    for (const issue of result.error.issues) {
      const path = issue.path.join(".");
      if (path && !fieldErrors[path]) {
        fieldErrors[path] = { type: issue.code, message: issue.message };
      }
    }
    return { values: {}, errors: fieldErrors as FieldErrors<T> };
  };
}
```
