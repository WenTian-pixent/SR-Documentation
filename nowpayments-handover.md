# NOWPayments Service – Handover Guide

## 1. What is NOWPayments?

NOWPayments (short: **NP**) is a 3rd-party company that helps us accept and send **crypto**.

In our system, NP is used for two things:

1. **Deposit** – the player sends crypto to us. NP gives us a wallet address for the player.
2. **Withdrawal (Payout)** – the player takes crypto out. We ask NP to send crypto to the player's wallet address.

Main code file: [`packages/common/services/nowPaymentsService.ts`](../packages/common/services/nowPaymentsService.ts)

NP API reference: <https://documenter.getpostman.com/view/7907941/2s93JusNJt>

---

## 2. Simple Words (Glossary)

| Word | Meaning |
| --- | --- |
| **NP** | Short name for NOWPayments. In code, many names start with `Np`. |
| **IPN** | "Instant Payment Notification". NP calls our server to say "the status changed". It is the same idea as a webhook. |
| **Pay address** | The crypto wallet address where the player sends money (deposit). |
| **Payment** | An NP record. We create one only to get a pay address. |
| **Payout** | An NP record for money going out (withdrawal). |
| **Batch ID** | The ID of a payout group. We need it to verify the payout. |
| **JWT token** | A short-lived login key. Payout calls need it. |
| **2FA / TOTP** | A 6-digit code that changes every 30 seconds. NP asks for it to confirm a payout. |
| **Signature** | A secret stamp (`x-nowpayments-sig`) on each IPN. It proves the message really came from NP. |
| **KYT** | "Know Your Transaction". We check if the deposit is safe. We use Didit for this. |
| **Tatum** | Another 3rd-party service. We use it to watch a wallet address. |

---

## 3. Big Picture

```text
                 DEPOSIT
Player      app (backend)         NP            Blockchain
  | get address |                  |                |
  |------------>| create payment   |                |
  |             |----------------->|                |
  |<- address --|<--- pay_address -|                |
  |                                                  |
  |------------- sends crypto ---------------------->|
  |                                |<---- seen -----|
  |                  payment       |                |
  |             |<---- IPN --------|                |
  |             | (check, KYT, credit wallet)       |

                 WITHDRAWAL
Player      app          CMS (admin)         NP
  | request |             |                  |
  |-------->| (wait)      |                  |
  |         |  admin approves                |
  |         |------------>| create payout -->|
  |         |             | verify (2FA) --->|
  |         |             |<---- IPN --------|
  |         |<- refund if failed / done if finished
```

---

## 4. Which Package Does What?

| Package | What it does with NP |
| --- | --- |
| `common` | Has `NowPaymentsService` (the NP client). Also the state machines and types. |
| `app` | Player side. Creates the deposit address ([`depositService.ts`](../packages/app/src/services/depositService.ts)). |
| `payment` | Receives the IPN from NP ([`ipnController.ts`](../packages/payment/src/controllers/ipnController.ts)). Route: `POST /ipn`. |
| `cms` | Admin side. Approves withdrawals ([`adminWithdrawalService.ts`](../packages/cms/src/services/adminWithdrawalService.ts)). Adds crypto currencies. |

---

## 5. What Is Inside `NowPaymentsService`?

All methods are `static`. Call them like `NowPaymentsService.getBalance()`.

| Method | NP endpoint | What it does | Used by |
| --- | --- | --- | --- |
| `getAvailableCurrencies()` | `GET /v1/full-currencies` | Gets the coins NP supports now. | – |
| `getDepositMinimumAmount(coin)` | `GET /v1/min-amount` | Minimum deposit for a coin. | CMS (add currency) |
| `getWithdrawalMinimumAmount(coin)` | `GET /v1/payout-withdrawal/min-amount/{coin}` | Minimum withdrawal for a coin. Retries up to 10 times (5 seconds apart) if NP gives an empty answer. | CMS (add currency) |
| `createPaymentAddress(coin, orderId, min?)` | `POST /v1/payment` | Creates the deposit address for a player. | app `DepositService` |
| `getPaymentStatus(paymentId)` | `GET /v1/payment/{id}` | Gets the blockchain hash (`payin_hash`) and `outcome_amount`. | Deposit state machine, CMS |
| `createPayout(...)` | `POST /v1/payout` | Creates a withdrawal. It is **not sent yet**. | CMS approve |
| `verifyPayout(batchId)` | `POST /v1/payout/{id}/verify` | Confirms the payout with a 2FA code. NP sends the money after this. | CMS approve |
| `withdraw(...)` | – | `createPayout` + `verifyPayout` in one call. | Not used in main flow |
| `getBalance()` | `GET /v1/balance` | Our NP account balance per coin. | – |
| `verifyIpnSignature(payload, sig)` | – | Checks the IPN signature. | `payment` IPN controller |

### Two types of login

| Call type | Header used |
| --- | --- |
| Normal calls (currencies, payment, balance, min amount) | `x-api-key` only |
| Payout calls (`createPayout`, `verifyPayout`) | `x-api-key` **and** `Authorization: Bearer <JWT>` |

The JWT comes from `POST /v1/auth` using the NP account email and password.
We save the JWT in **Redis** for **4 minutes** (NP token lasts about 5 minutes).
All servers share the same token.

---

## 6. Deposit Flow (Step by Step)

### 6.1 Player asks for a deposit address

Code: `DepositService.getOrCreateDepositAddress` in the `app` package.

1. Check the player: email must be verified. If the brand needs KYC, KYC must be approved.
2. Look in `crypto_addresses` (our database). If the player already has an address for this coin:
   - IPN was already called → return the same address.
   - IPN not called yet but the address is **not expired** → return the same address.
   - Not called and **expired** → delete it and make a new one.
3. Check the coin is active in our `cryptoCurrencies` list.
4. Call `createPaymentAddress`. We send:
   - `price_currency` = `pay_currency` = the coin (for example `usdttrc20`).
   - `price_amount` = our minimum deposit for that coin.
   - `order_id` = `<playerId>_<coin>`.
   - `ipn_callback_url` = `<PAYMENT_PUBLIC_URL>/ipn`.
5. Save the new address in `crypto_addresses`.
6. Create a Tatum alert for this address.

> **Note:** The address belongs to the player. After the first deposit, the player keeps using it.
> `price_amount` is only a "dummy" amount to get the address. We always credit the real amount from `actually_paid`.

### 6.2 Player sends crypto → NP sends IPN

Code: `ipnController.ts` then `DepositIpnService.processIpn` in the `payment` package.

1. IPN arrives at `POST /ipn`.
2. Check the `x-nowpayments-sig` header. Missing → `400`. Wrong → `401`.
3. Reply `200 OK` **immediately** (so NP will not retry). The work then continues in the background.
4. Decide the type of IPN:
   - Has `id` but **no** `payment_id` → **payout IPN** (withdrawal).
   - Has `payment_id` → **deposit IPN**.
5. For deposit IPN:
   - Status `waiting` → ignore.
   - Find the player from `pay_address` + `pay_currency` in `crypto_addresses`.
   - Turn off the Tatum alert for the address.
   - `confirming` / `confirmed` → update status to `processing` and tell the player (SSE event).
   - `finished` → status `completed`, then:
     1. `actually_paid` must be above 0.
     2. `actually_paid` must be at least the minimum deposit. If not → `failed` (`isBelowMinAmount`).
     3. **KYT check** with Didit. If it fails → `failed`, send email, tell the player.
     4. Credit the wallet (`DepositCreditService.credit`). It is safe to run twice (no double credit).
     5. Tell the player the deposit is completed.
   - `failed` / `refunded` / `expired` → set that status and tell the player.

### 6.3 NP status → Our status

| NP status | Our `DepositStatus` |
| --- | --- |
| `finished` | `completed` |
| `failed` | `failed` |
| `refunded` | `refunded` |
| `expired` | `expired` |
| everything else (`confirming`, `confirmed`, `sending`, `partially_paid`) | `processing` |

### 6.4 About the first IPN

On the first IPN there is no deposit record yet. `DepositStateMachine` then calls `getPaymentStatus` to get the blockchain hash (`payin_hash`) and creates the record.
If NP has no `payin_hash` yet, the IPN is skipped. NP sends more IPNs later, so this is normal.

---

## 7. Withdrawal Flow (Step by Step)

### 7.1 Admin approves

Code: `AdminWithdrawalService` in the `cms` package.

Withdrawal states: `pendingLock` → `pendingApproval` → `processing` → `completed`
(other end states: `failed`, `rejected`).

1. Admin **locks** the withdrawal (`pendingLock` → `pendingApproval`).
2. Admin **approves**. KYT must be `verifiedPass`, unless the admin uses `forceApprove`.
3. State changes to `processing`.
4. Call `createPayout`.
   - If NP rejects it → state `failed` and the player gets an **auto refund**.
5. Save `payoutId` in our `withdrawal_transactions`.
6. Call `verifyPayout`. It makes a TOTP code from the 2FA secret and sends it to NP. NP will now send the crypto.
   - If this fails, the withdrawal stays in `processing`. Check it by hand (see section 9).

If admin **rejects**, the player is refunded.

### 7.2 NP sends payout IPN

Code: `WithdrawalIpnService.processPayoutIpn` in the `payment` package.

1. Find our withdrawal by `payoutId` (the `id` in the IPN).
2. Change the state using `WithdrawalStateMachine`. Duplicate or old IPN is ignored.
3. If `failed` → **refund** the player and tell the player.
4. If `completed` → update the player's withdrawal summary, save the USD amount, and tell the player.

| NP payout status | Our `WithdrawalStatus` |
| --- | --- |
| `finished` | `completed` |
| `creating`, `waiting`, `processing`, `sending` | `processing` |
| anything else (for example `failed`, `rejected`) | `failed` (and refund) |

---

## 8. Settings (Environment Variables)

Set these on the servers. The code reads them in [`commonConfig.ts`](../packages/common/config/commonConfig.ts) (`nowPayments`).

| Variable | What it is |
| --- | --- |
| `NP_API_HOST` | NP API base URL. |
| `NP_API_KEY` | NP API key. |
| `NP_IPN_SECRET` | Secret to check IPN signatures. Must be the same as in the NP dashboard. |
| `PAYMENT_PUBLIC_URL` | Public URL of the `payment` service. NP calls `<PAYMENT_PUBLIC_URL>/ipn`. |
| `NP_EMAIL` | NP account email. **Encrypted** with AES. |
| `NP_PASSWORD` | NP account password. **Encrypted** with AES. |
| `NP_2FA_SECRET` | NP 2FA secret (for TOTP). **Encrypted** with AES. |
| `NP_AES_HASH` | The key used to decrypt the 3 values above. |

> **Security:** Never put real secrets in Git. Never print them in logs. Hand over the real values using the company's secure way (password manager).

Other data the service uses:

- **Redis** – saves the payout JWT.
- **MongoDB** – `crypto_addresses`, `cryptoCurrencies`, `deposit_transactions`, `withdrawal_transactions`.

---

## 9. Things To Know (Gotchas)

1. **IPN URL must be public.** If `PAYMENT_PUBLIC_URL` is wrong or blocked, deposits and withdrawals will not update.
2. **IPN reply is always fast.** We reply `200` first, then process. If processing fails, only a log is written (`[IPN] Processing error`). NP will **not** retry. Watch the logs.
3. **IPN can arrive many times or out of order.** The state machines ignore duplicates. Do not remove this protection.
4. **Signature check.** NP signs the body with HMAC-SHA512 after sorting the keys. If you change how `req.body` is parsed, the signature will fail.
5. **Withdrawal stuck in `processing`.** Usually `verifyPayout` failed (log: `Verify unconfirmed — left processing`). Check the payout in the NP dashboard. Confirm there or ask for a fix.
6. **Refund failed.** If you see `reconciliation needed` in logs, the player may not have got the money back. Fix it by hand.
7. **NP balance.** NP must have enough balance for payouts. Use `getBalance()` or the NP dashboard to check.
8. **Minimum amounts are saved in our database** when the admin adds a currency in CMS (`npDepositMinAmount`, `npWithdrawalMinAmount`). They do not update by themselves.
9. **Supported coins** are in the `NpCurrencyCode` enum ([`nowPayments.types.ts`](../packages/common/types/nowPayments.types.ts)): `btc`, `eth`, `sol`, `trx`, `usdttrc20`, `usdtbsc`. To add a coin, add it to the enum and to all maps in that file (network, asset symbol, precision).
10. **Address expiry.** An address that never got an IPN expires (`npExpireDate`). The player will get a new address on the next request.

---

## 10. Where To Look When Something Is Wrong

| Problem | Where to check |
| --- | --- |
| Player cannot get a deposit address | Log `[DepositService] NOWPayments createPaymentAddress failed`. Check `NP_API_KEY`, `NP_API_HOST`, and that the coin is active. |
| Deposit not credited | Search logs for `[IPN]` with the `payment_id`. Check the NP dashboard, KYT status, and minimum amount. |
| IPN returns `401` | `NP_IPN_SECRET` is not the same as the NP dashboard. |
| Payout cannot be created | Log `NOWPayments create payout failed`. Check NP balance and the address. |
| Payout auth failed | Check `NP_EMAIL`, `NP_PASSWORD`, `NP_AES_HASH`. Also remove the Redis token key `RedisPrefix.NpPayoutJwt` if needed. |
| Verify failed | Check `NP_2FA_SECRET` and the server clock (TOTP needs the correct time). |

---

## 11. Key Files

| File | Purpose |
| --- | --- |
| [`packages/common/services/nowPaymentsService.ts`](../packages/common/services/nowPaymentsService.ts) | NP API client |
| [`packages/common/types/nowPayments.types.ts`](../packages/common/types/nowPayments.types.ts) | NP types, supported coins and maps |
| [`packages/common/services/depositStateMachine.ts`](../packages/common/services/depositStateMachine.ts) | Deposit status rules |
| [`packages/common/services/withdrawalStateMachine.ts`](../packages/common/services/withdrawalStateMachine.ts) | Withdrawal status rules |
| [`packages/app/src/services/depositService.ts`](../packages/app/src/services/depositService.ts) | Create / get deposit address |
| [`packages/payment/src/controllers/ipnController.ts`](../packages/payment/src/controllers/ipnController.ts) | IPN entry point |
| [`packages/payment/src/services/depositIpnService.ts`](../packages/payment/src/services/depositIpnService.ts) | Deposit IPN logic |
| [`packages/payment/src/services/withdrawalIpnService.ts`](../packages/payment/src/services/withdrawalIpnService.ts) | Payout IPN logic |
| [`packages/cms/src/services/adminWithdrawalService.ts`](../packages/cms/src/services/adminWithdrawalService.ts) | Admin approve / reject withdrawal |
| [`packages/cms/src/services/cryptoCurrencyService.ts`](../packages/cms/src/services/cryptoCurrencyService.ts) | Admin adds crypto currency |
| [`packages/payment/test/services/nowPaymentsService.test.ts`](../packages/payment/test/services/nowPaymentsService.test.ts) | Tests |
