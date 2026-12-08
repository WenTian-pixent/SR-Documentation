# Handover: Didit Service

## 1. What is Didit?

Didit is an outside company (a third-party service). We use it for **KYT** checks.

**KYT** means *Know Your Transaction*. It checks if a crypto wallet or a crypto payment is risky. For example, the money may come from crime or a banned wallet.

We call Didit through its API (a web link we send requests to). We do not run Didit ourselves.

## 2. Where is the code?

| What | File |
| --- | --- |
| Main service (calls Didit) | `packages/common/services/diditService.ts` |
| Types and rules (status, severity) | `packages/common/types/didit.types.ts` |
| Settings (API key and host) | `packages/common/config/commonConfig.ts` |
| Example env file | `packages/common/.env-sample` |
| Deposit: automatic check | `packages/payment/src/services/depositIpnService.ts` |
| Deposit: manual check (CMS) | `packages/cms/src/services/adminDepositService.ts` (`depositKyt`) |
| Withdrawal: manual check (CMS) | `packages/cms/src/services/adminWithdrawalService.ts` (`withdrawalKyt`, `withdrawalKytPdf`) |

## 3. Settings you need

Set these two values in the environment (`.env`):

| Name | Meaning |
| --- | --- |
| `DIDIT_API_KEY` | Secret key to use Didit. Sent in the header `x-api-key`. |
| `DIDIT_API_HOST` | Base URL of the Didit API. |

If they are empty, the code does not crash on start. But every Didit call will fail. Do not share or commit the API key.

## 4. What `DiditService` can do

`DiditService` has three calls to Didit and two "check result" helpers.

### Calls to Didit

| Function | Didit endpoint | Used for |
| --- | --- | --- |
| `createTransaction` | `POST /v3/transactions` | **Deposit** check. We send the deposit details. Didit also screens the crypto wallet. |
| `walletScreening` | `POST /v3/wallet-screening/` | **Withdrawal** check. We send the player's wallet address and ask Didit if it is safe. |
| `walletScreeningPdf` | `POST /v3/wallet-screening/pdf` | Make a **PDF report** from a saved withdrawal check result. |

Notes:

- All calls return the raw response as a `Buffer`. The caller must do `JSON.parse(buffer.toString())` to read it.
- If Didit returns an error, the service throws an `Error` that starts with `Didit API error:` and includes the URL, status code and message.

### Check result helpers

| Function | Used for | Returns |
| --- | --- | --- |
| `validateCreateTransactionPayload` | Deposit result | `validTransactionStatus`, `validStatus`, `allowedSeverity` |
| `validateScreeningPayload` | Withdrawal result | `validStatus`, `allowedSeverity` |

The result **passes** only when **all** values are `true`.

## 5. When is a check "pass" or "fail"?

| Check | Pass when |
| --- | --- |
| `validTransactionStatus` (deposit only) | Transaction status is `APPROVED` |
| `validStatus` | Screening status is `SCREENED` (other values: `PENDING`, `ERROR`) |
| `allowedSeverity` | Risk level is `UNKNOWN`, `LOW` or `MEDIUM` |

Risk levels `HIGH` and `CRITICAL` always **fail**. The allowed list is `DiditAllowSeverity` in `didit.types.ts`. Change it there if the business wants a different risk rule.

## 6. How it is used

### 6.1 Deposit (automatic)

File: `depositIpnService.ts`

1. NOWPayments tells us the deposit is **completed** (IPN message).
2. We check the amount is not zero and not below the minimum.
3. We call `createTransaction` to send the deposit to Didit.
4. We check the result:
   - **Pass**: `kytStatus = verifiedPass`. Then we credit the player's wallet.
   - **Fail**: `kytStatus = verifiedFail`, deposit status = `Failed`. We send a "deposit failed" email and an SSE event `DepositRejected`. No credit.
   - **Didit call error** (network down, wrong key, etc.): deposit status = `Failed`, email sent, SSE event `DepositFailed`. `kytStatus` stays `pending`.

### 6.2 Deposit (manual, from CMS)

File: `adminDepositService.ts` → `depositKyt`

- Used by an admin to run the check again, for deposits where `kytStatus` is still `pending`.
- If `kytStatus` is not `pending`, it throws `kytAlreadyVerified`.
- Same pass/fail rule as above.
- On fail, the deposit becomes `Failed` and a `DepositRejected` event is sent.

### 6.3 Withdrawal (manual, from CMS)

File: `adminWithdrawalService.ts` → `withdrawalKyt`

- An admin runs the check. Only works when `kytStatus` is `pending`.
- We call `walletScreening` with `direction = outbound`.
- We save the raw Didit response in the field `kytRawBody`.
- We set `kytStatus` to `verifiedPass` or `verifiedFail`.
- When the admin approves the withdrawal:
  - Normal approve needs `kytStatus = verifiedPass`.
  - **Force approve** is allowed if the KYT is not `pending` (so a `verifiedFail` can be forced). It cannot be forced while still `pending`.

### 6.4 Withdrawal PDF report

`withdrawalKytPdf` reads `kytRawBody` and calls `walletScreeningPdf` to get a PDF. If `kytRawBody` is empty, it throws `noDataToGeneratePdf`. So run `withdrawalKyt` first.

## 7. KYT status values

| Value | Meaning |
| --- | --- |
| `pending` | Not checked yet (default) |
| `verifiedPass` | Check passed |
| `verifiedFail` | Check failed |

## 8. What we send to Didit for a deposit

In `createTransaction`:

- `transaction_id` and `payment_reference_id` = the blockchain transaction hash (`txnHash`).
- `currency` is changed to the Didit format using `NpCurrencyDiditCurrencyMap` (for example NOWPayments Tron USDT → Didit Tether).
- `subject` is our company (`StackRoll`). Its `vendor_data` is `playerId_SK_currency`.
- `counterparty` is the player. Its `vendor_data` is `playerId_SK`.
- `include_crypto_screening: true` makes Didit also check the wallet.

If you add a **new coin**, add it to `NpCurrencyDiditCurrencyMap`. If not, the currency will be `undefined`.

## 9. Things to be careful about (known issues)

1. **No retry.** If Didit is down, the call fails once. A deposit will become `Failed`. Admin may need to check it by hand.
2. **`walletScreeningPdf` sends `input.toString()`.** It turns the saved Buffer into text before sending. Test this if the PDF looks wrong.
3. **`customHeaders` is not used.** The `request` function accepts `customHeaders`, but it always uses the default headers (`Content-Type` and `x-api-key`).
4. **Error message only shows the first field** of Didit's error response (`parseErrorDetail`).
5. **No timeout** is set on `fetch`.
6. **`DIDIT_API_HOST` has no default.** It must be set in every environment.
7. The `assetSymbol` is sent to Didit as `blockchain` in `walletScreening`. Make sure the value matches what Didit accepts.

## 10. Quick troubleshooting

| Problem | What to check |
| --- | --- |
| `Didit API error: ... 401/403` | `DIDIT_API_KEY` is wrong or expired. |
| `fetch failed` or invalid URL | `DIDIT_API_HOST` is empty or wrong. |
| `Didit API error: ... 400` | Read the message. Maybe the currency is not mapped, or the address is invalid. |
| Good deposits keep failing | Check the Didit response (`status`, `provider_results[0].status`, `severity`). Check `DiditAllowSeverity`. |
| `kytAlreadyVerified` in CMS | The check was already done. It only runs when `kytStatus = pending`. |
| `noDataToGeneratePdf` | Run `withdrawalKyt` first so that `kytRawBody` is saved. |

## 11. Other notes

- Didit has its own dashboard and docs. Ask the team lead for account access. Make sure the account uses a company email, not a personal one.
- The API key is a secret. Rotate it if you think it leaked.
