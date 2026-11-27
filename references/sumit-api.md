# Sumit (סומיט / OfficeGuy) REST API Reference — Billing, Recurring Vault & Accounting

Base URL: `https://api.sumit.co.il`
Swagger spec: `https://app.sumit.co.il/swagger/v1/swagger.json`

All calls are `POST` with `Content-Type: application/json; charset=utf-8` and a `Credentials` object.

## Credentials

- **Server-side calls** (charging, recurring, verification, accounting/invoicing):
  ```json
  { "Credentials": { "CompanyID": 123456, "APIKey": "secret-server-api-key" } }
  ```
- **Client-side / public calls** (browser-to-vault single-use tokenization, `gettransaction`):
  ```json
  { "Credentials": { "CompanyID": 123456, "APIPublicKey": "public-api-key" } }
  ```
- `CompanyID` must be an **integer** (`Number(SUMIT_COMPANY_ID)`), never a string or `0`.

---

## Part 1: Billing, Vault Tokenization & Recurring Subscriptions (הוראת קבע)

### 1.1 Browser-to-Vault Single-Use Tokenization — `POST /creditguy/vault/tokenizesingleusejson/`

Called directly from the browser (`SumitCardForm.tsx`) using `APIPublicKey` so raw card details never touch your server.

```json
{
  "Credentials": { "CompanyID": 123456, "APIPublicKey": "pub_..." },
  "CardNumber": "4580000000000000",
  "ExpirationMonth": 12,
  "ExpirationYear": 2030,
  "CVV": "123",
  "CitizenID": "000000000"
}
```

Response (`Status: 0` = success):
```json
{
  "Status": 0,
  "Data": { "SingleUseToken": "tok_..." },
  "UserErrorMessage": null
}
```

### 1.2 Open Recurring Standing Order (הוראת קבע) — `POST /billing/recurring/charge/`

Charges the first installment immediately **and** opens an automatic recurring standing order in Sumit.
- Inside `Items[0]`:
  - `Duration_Months: 1` = charge every 1 month.
  - `Recurrence: 12` = number of monthly charges in total (e.g. `12` for a 12-month commitment).

```json
{
  "Credentials": { "CompanyID": 123456, "APIKey": "sec_..." },
  "SingleUseToken": "tok_...",
  "Customer": {
    "ID": 987654321,
    "Name": "ישראל ישראלי",
    "EmailAddress": "user@example.com",
    "ExternalIdentifier": "<user-uuid>"
  },
  "Items": [{
    "Item": { "Name": "מנוי חודשי - ₪54.00 לחודש", "Description": "מנוי בהוראת קבע • 12 חיובים חודשיים" },
    "Quantity": 1,
    "UnitPrice": 54.00,
    "Duration_Months": 1,
    "Recurrence": 12,
    "Description": "מנוי בהוראת קבע • 12 חיובים חודשיים"
  }],
  "VATIncluded": true,
  "DocumentType": null,
  "DocumentLanguage": "he",
  "UpdateCustomerByEmail": true,
  "UpdateCustomerByEmail_AttachDocument": true
}
```

Response (`Status: 0`):
- `Data.Payment` — the immediate first-month payment (`ID`, `ValidPayment`, `Amount`, `AuthNumber`).
- `Data.RecurringCustomerItemIDs` — array of standing-order IDs (`[11223344]`). Store `String(RecurringCustomerItemIDs[0])` in `profiles.recurring_item_id` and `payment_records.recurring_item_id`.
- `Data.CustomerID` — numeric Sumit customer ID. Store in `profiles.sumit_customer_id` for future charges and cancellation.

### 1.3 Cancel Recurring Standing Order — `POST /billing/recurring/cancel/`

```json
{
  "Credentials": { "CompanyID": 123456, "APIKey": "sec_..." },
  "Customer": { "ID": 987654321 },
  "RecurringCustomerItemID": 11223344
}
```

### 1.4 Verify Payment Server-to-Server — `POST /billing/payments/get/`

> **CRITICAL:** Use `/billing/payments/get/` with `redirect: "manual"`. Do **not** use `/billing/payments/getpaymentinfo/` — it returns a `302` redirect to a help page, causing `fetch()` to fail with `"Maximum number of redirects"`.

Request:
```json
{
  "Credentials": { "CompanyID": 123456, "APIKey": "sec_..." },
  "PaymentID": "<paymentId>",
  "ID": "<paymentId>"
}
```

Response: `Data.Payment` (or `Data`) contains `ValidPayment: true`, `Amount`, `Status`, `AuthNumber`, `PaymentMethod.CreditCard_CardMask`.

### 1.5 Hosted One-Time Payment Page (Redirect Mode) — `POST /billing/payments/beginredirect/`

> **One-time charges only:** `beginredirect` has **no** `Payments` or recurrence field (only `MaximumPayments` for credit-card installments). Sending `Payments: 12` is silently ignored and charges the customer once. Block `is_recurring` plans from using this endpoint.

Always call with `redirect: "manual"` and check that `Status === 0` and `Data.RedirectURL` is returned. Save `extractProviderId(Data)` into `payment_records.provider_reference` immediately upon creation.

---

## Part 2: Accounting & Invoicing Documents (`/accounting/documents/*`)

When generating accounting documents programmatically (invoices, receipts, quotes, payment requests, credit notes):

### 2.1 Document Types (`Details.Type`)

Pass `Details.Type` as a **plain string** (never Swagger's `"PriceQuotation (12)"` format, which causes a parse error) or numeric enum when listing:

| Plain string (`create`) | Numeric `Type` (`list`) | Hebrew name | Structure required |
|---|---|---|---|
| `Invoice` | `0` | חשבונית מס | `Items: [...]` |
| `InvoiceAndReceipt` | `1` | חשבונית מס-קבלה | `Items: [...]` + `Payments: [...]` |
| `Receipt` | `2` | קבלה | **`Payments: [...]` and `Items: null`** |
| `PriceQuotation` | `3` / `12` | הצעת מחיר | `Items: [...]` |
| `DonationReceipt` | `4` | קבלה על תרומה | `Payments: [...]` |
| `CreditInvoice` | `5` | חשבונית זיכוי | `Items: [...]` + `OriginalDocumentID` |
| `CreditInvoiceAndReceipt` | `6` | חשבונית זיכוי-קבלה | `Items` + `Payments` + `OriginalDocumentID` |
| `CreditReceipt` | `7` | קבלת זיכוי | `Payments: [...]` + `OriginalDocumentID` |
| `Order` | `8` | הזמנה | `Items: [...]` |
| `PaymentRequest` | `13` | דרישת תשלום | `Items: [...]` |

### 2.2 Critical Receipt (`Type: "Receipt"`) Rules

1. **Receipts use `Payments`, NOT `Items`:**
   In Sumit, a `Receipt` (`Type: "Receipt"`) is built with `Items: null` and a `Payments` array specifying the actual payment method (`Cash`, `BankTransfer`, `Cheque`, `CreditCard`, `Digital`, `Other`). Never guess the payment method — confirm how the payment was received first.
   ```json
   {
     "Credentials": { "CompanyID": 123456, "APIKey": "sec_..." },
     "Details": {
       "IsDraft": false,
       "Type": "Receipt",
       "Date": "2026-08-14",
       "Customer": { "ID": 1687707014 },
       "Description": "תיאור הקבלה",
       "ExternalReference": "unique-idempotency-key"
     },
     "Items": null,
     "Payments": [
       {
         "Amount": 500,
         "Type": "BankTransfer",
         "Details_BankTransfer": {}
       }
     ],
     "OriginalDocumentID": 2232478627
   }
   ```
2. **Auto-closing a `PaymentRequest` via `OriginalDocumentID`:**
   - Before issuing a receipt for an existing `PaymentRequest` (דרישת תשלום), call `/accounting/documents/getdetails/` on the payment request and check `IsClosed`.
   - Passing `"OriginalDocumentID": <payment_request_doc_id>` in `/accounting/documents/create/` links the receipt **and automatically closes the original payment request** (`IsClosed` flips to `true` without a separate API call).
3. **Preventing & reversing duplicate finalized receipts:**
   - Always pass a stable `ExternalReference` and check existing documents before calling `create`; never retry document creation blindly.
   - Finalized receipts (`IsDraft: false`) cannot be deleted. To reverse a duplicate receipt, create a linked `CreditReceipt` (`Type: "CreditReceipt"`) with `OriginalDocumentID` pointing to the duplicate receipt's `DocumentID`, the same `Customer`, the same `Payments` method/amount, and an explicit `Description`.
   - Draft documents (`IsDraft: true`) cannot be cancelled via `/accounting/documents/cancel/` — they can only be deleted in the Sumit UI.
4. **Downloading the real PDF — `POST /accounting/documents/getpdf/`:**
   - `DocumentDownloadURL` returned by `create`/`list` is an HTML viewer page, **not** a raw PDF file.
   - To get raw PDF bytes (`Content-Type: application/pdf`), POST `{ "Credentials": ..., "DocumentID": 123456789 }` to `/accounting/documents/getpdf/`.
5. **Listing documents & exchange rates:**
   - List documents with pagination: `POST /accounting/documents/list/` with `{ Credentials, DateFrom: "YYYY-MM-DDT00:00:00", DateTo: "YYYY-MM-DDT23:59:59", IncludeDrafts: false, Paging: { StartIndex: 0, PageSize: 1000 } }`. Each item includes `DocumentValue` (in document currency) and `CompanyValue` (Sumit's ILS conversion).
   - Exchange rates to ILS: `POST /accounting/general/getexchangerate/` with `{ Credentials, Currency: 1, Date: "YYYY-MM-DDT00:00:00" }` (`0 = ILS`, `1 = USD`, `2 = EUR`).
