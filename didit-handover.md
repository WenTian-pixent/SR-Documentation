# Didit Service - Handover Guide

## 1. What is Didit?

Didit is a 3rd-party service that does **KYT** (Know Your Transaction). KYT means checking if a crypto wallet or a crypto transaction is risky. For example, the crypto may come from a malicious or a banned wallet.

In our system, Didit is used for two things to assess whether it is linked to suspicious, illicit, sanctioned, high-risk wallets, or activities:

1. Check incoming deposit transaction hash
2. Check player withdrawal address

Main code file: `packages/common/services/diditService.ts`

> Didit works together with NOWPayments (NP). Please read `nowpayments-paymentgateway-handover.md`.

---

## 2. Where is Didit Used?

| File | Purpose |
| --- | --- |
| `packages/common/services/diditService.ts` | All Didit logic | 
| `packages/common/types/didit.types.ts` | Types, maps, enums |
| `packages/payment/src/services/depositIpnService.ts` | Deposit: automatic check |
| `packages/cms/src/services/adminDepositService.ts` | Deposit: manual check (CMS) |
| `packages/cms/src/services/adminWithdrawalService.ts` | Withdrawal: manual check & PDF report (CMS) | 

---

## 3. Settings (Environment Variables)

Set in the `.env` file. See `.env-sample` and `commonConfig.ts`.

| Name | Meaning |
| --- | --- |
| `DIDIT_API_KEY` | Our Didit API key. Sent in the header `x-api-key`. |
| `DIDIT_API_HOST` | Didit API URL |

---

## 4. What Does `DiditService` do?

| Method | Function |
| --- | --- |
| `createTransaction` | **Deposit** check. We send the deposit details to perform crypto screening. |
| `walletScreening` | **Withdrawal** check. We send the player's wallet address to check if it's safe. |
| `walletScreeningPdf` | Make a **PDF report** from a saved withdrawal check result. |

Notes:

- All calls return the raw response as a `Buffer`. The caller must do `JSON.parse(buffer.toString())` to read it.

### 4.1 Check Result Helpers

| Function | Used for |
| --- | --- |
| `validateCreateTransactionPayload` | Deposit result |
| `validateScreeningPayload` | Withdrawal result |

The result **passes** only when **all** values are `true`.

### 4.2 When is a Check "pass" or "fail"?

| Check | Pass when |
| --- | --- |
| `validTransactionStatus` (deposit only) | Transaction status is `APPROVED` |
| `validStatus` | Screening status is `SCREENED` (other values: `PENDING`, `ERROR`) |
| `allowedSeverity` | Risk level is `UNKNOWN`, `LOW` or `MEDIUM` |

Risk levels `HIGH` and `CRITICAL` always **fail**. The allowed list is `DiditAllowSeverity` in `didit.types.ts`.

---

## 5. Flows

### 5.1 Deposit (NowPayments IPN)

1. NOWPayments tells us the deposit is **completed** (IPN message).
2. We check the amount is not zero and not below the minimum.
3. We call `createTransaction` to send the deposit to Didit.
4. We check the result:
   - **Pass**: `kytStatus = verifiedPass`. Then we credit the player's wallet.
   - **Fail**: `kytStatus = verifiedFail`, deposit status = `Failed`. We send a "deposit failed" email and an SSE event `DepositRejected`. No credit.

### 5.2 Deposit (CMS Manual)

- Admin runs the check for deposits where `kytStatus` is still `pending`.
- If `kytStatus` is not `pending`, it throws `kytAlreadyVerified`.
- On fail, the deposit becomes `Failed` and a `DepositRejected` event is sent.

### 5.3 Withdrawal (CMS Manual)

- Admin runs the check when `kytStatus` is `pending`.
- Call `walletScreening` with `direction = outbound`.
- Save the raw Didit response in the field `kytRawBody`.
- Set `kytStatus` to `verifiedPass` or `verifiedFail`.
- When the admin approves the withdrawal:
  - Normal approve needs `kytStatus = verifiedPass`.
  - **Force approve** is allowed if the KYT is not `pending` (so a `verifiedFail` can be forced). It cannot be forced while still `pending`.

### 5.4 Generate Withdrawal PDF report

`withdrawalKytPdf` reads `kytRawBody` and calls `walletScreeningPdf` to get PDF. If `kytRawBody` is empty, it throws `noDataToGeneratePdf`. So run `withdrawalKyt` first.

---

## 6. KYT Status Enum

`pending` → `verifiedPass` or `verifiedFail` (see `KytStatus`).

---

## 7. Didit Deposit Request Body

In `createTransaction`:

- `transaction_id` and `payment_reference_id` = the blockchain transaction hash (`txnHash`).
- `currency` is changed to the Didit format using `NpCurrencyDiditCurrencyMap` (for example NOWPayments Tron USDT → Didit Tether).
- `subject` is our company (`StackRoll`). Its `vendor_data` is `playerId_SK_currency`.
- `counterparty` is the player. Its `vendor_data` is `playerId_SK`.
- `include_crypto_screening: true` to perform crypto screening.

If you add a **new coin**, add it to `NpCurrencyDiditCurrencyMap`.

---

## 8. Things to Know / Known Limits

1. **No retry.** If Didit is down, the call fails once. A deposit will become `Failed`. Require admin manual intervention.
2. The `assetSymbol` is sent to Didit as `blockchain` in `walletScreening`. Make sure the value matches what Didit accepts.
3. In `NpCurrencyDiditCurrencyMap`, Binance USDT uses `BNB` value. But Tron USDT uses `USDT` value. Make sure to test `createTransaction` for future blockchain USDT. Didit documentation fails to specify the correct value.
4. CMS can only view the withdrawal screening PDF report. Deposit screening PDF report can only be viewed in the Didit dashboard.

---

## 9. Troubleshooting

| Problem | What to check |
| --- | --- |
| Good deposits keep failing | Check the Didit response (`status`, `provider_results[0].status`, `severity`). Check `DiditAllowSeverity`. |
| `kytAlreadyVerified` in CMS | The check was already done. It only runs when `kytStatus = pending`. |
| `noDataToGeneratePdf` | Run `withdrawalKyt` first so that `kytRawBody` is saved. |

---

## 10. Test Plan
- Didit doesn't have a testing environment for deposit transaction & wallet screening, it will return a positive screening result.
- Top-up the Didit development account to proceed with live screening.
- Deposit the minimum amount of crypto to a player's wallet in development environment and retrieve the screening logs.

---

## 11. Appendix

| Resource | URL |
|---|---|
| Main Website | [Visit Website](https://didit.me/) |
| API Documentation | [View API Docs](https://docs.didit.me/api-reference/overview) |
| Create Transaction Currency Value | [View Create Transaction Doc](https://docs.didit.me/management-api/transactions/create#body-transaction-details-currency)
| SR Postman | [View SR Postman](https://grey-rocket-454011.postman.co/workspace/StackRoll~6c046d6f-991e-4bf3-9283-9833cf4aad10/folder/34679546-e69db6fe-14f8-4adb-9b60-c39d770dc0cc?action=share&source=copy-link&creator=36650628) |

---

1. API Key ![didit-api-key](./images/didit-images/didit-api-key.png)
2. Deposit Transaction List ![didit-deposit-list](./images/didit-images/didit-deposit-list.png)
3. Deposit Transaction Download PDF ![didit-deposit-pdf](./images/didit-images/didit-deposit-pdf.png)
4. Deposit Transaction Rules ![didit-transaction-rules](./images/didit-images/didit-transaction-rules.png)
5. Low Balance Alert ![didit-low-balance-alert](./images/didit-images/didit-low-balance-alert.png)