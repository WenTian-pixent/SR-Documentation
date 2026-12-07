# NOWPayments Service – Handover Guide

## 1. What is NOWPayments?

NOWPayments (short: **NP**) is a 3rd-party company. It helps us accept and send **crypto**.

In our system, NP is used for two things:

1. **Deposit** – the player sends crypto to us. NP gives us a wallet address for the player.
2. **Withdrawal (Payout)** – the player takes crypto out. We ask NP to send crypto to the player's wallet.

Two main files work together:

| File | Role |
| --- | --- |
| [`nowPaymentsService.ts`](../packages/common/services/nowPaymentsService.ts) | The code that talks to the NP API. |
| [`paymentGateways.ts`](../packages/common/models/main/paymentGateways.ts) | The database collection that keeps the NP **login details** (API key, email, password, etc.) for each brand. |

> **Important change:** NP login details are **no longer** only in environment variables.
> They are now saved **per brand** in the `paymentGateways` collection. Each brand can use a different NP account.
> `NowPaymentsService` does **not** read them by itself. The caller must find the gateway first and pass the details in.

NP API reference: <https://documenter.getpostman.com/view/7907941/2s93JusNJt>

---

## 2. Simple Words (Glossary)

| Word | Meaning |
| --- | --- |
| **NP** | Short name for NOWPayments. |
| **Payment gateway** | One saved NP account setting in our database (collection `paymentGateways`). |
| **Transaction type** | `deposit` or `withdraw`. A gateway is for one type only. |
| **IPN** | "Instant Payment Notification". NP calls our server to say "status changed". Same idea as a webhook. |
| **Pay address** | The wallet address where the player sends crypto. |
| **Payout** | Money going out (withdrawal). |
| **Batch ID** | The ID of a payout group. We need it to verify the payout. |
| **JWT token** | A short-lived login key. Payout calls need it. |
| **2FA / TOTP** | A 6-digit code that changes every 30 seconds. NP asks for it to confirm a payout. |
| **IPN secret** | A secret that NP uses to sign each IPN. We use it to check the IPN is real. |
| **KYT** | "Know Your Transaction". We check if a deposit is safe (using Didit). |
| **POB** | Platform → Operator → Brand. Our 3-level structure. |

---

## 3. The `paymentGateways` Collection

Code: [`paymentGateways.ts`](../packages/common/models/main/paymentGateways.ts)

| Field | Meaning | Needed for deposit? | Needed for withdrawal? |
| --- | --- | --- | --- |
| `label` | Name for admin to read. | Yes | Yes |
| `gatewayCode` | Which provider. Today only `nowPayments`. | Yes | Yes |
| `transactionType` | `deposit` or `withdraw`. | Yes | Yes |
| `apiKey` | NP API key. | Yes | Yes |
| `secretIpn` | NP IPN secret. | Yes | Yes |
| `email` | NP account email. | No | Yes |
| `password` | NP account password. | No | Yes |
| `secret2fa` | NP 2FA secret (to make TOTP code). | No | Yes |
| `isActive` | `true` = can be used. `false` = stopped. | Yes | Yes |
| `platform`, `operator`, `brand` | Which POB owns this gateway. | Yes | Yes |

### Rules

- The system finds a gateway by **`brand` + `transactionType`**. So each brand should have **one deposit gateway** and **one withdraw gateway**.
  There is **no unique index** in the database. If you create two for the same brand and type, the system picks one by chance. **Do not create duplicates.**
- `apiKey`, `secret2fa`, `secretIpn`, `password` are saved **encrypted (AES)**. The key to decrypt is `NP_AES_HASH` (environment variable). `email` is saved as plain text.
- The gateway ID and `gatewayCode` are also saved on these records, so we know which gateway they used:
  `crypto_addresses`, `deposit_transactions`, `withdraw_addresses`, `withdrawal_transactions`.

### How the system reads a gateway

Code: `CryptoCurrencyService.getPaymentGateway(brandId, transactionType)` in [`cryptoCurrencyService.ts`](../packages/common/services/cryptoCurrencyService.ts)

1. Look in Redis cache (key `paymentGateway:<brandId>:<transactionType>`).
2. If not found, read from MongoDB, **decrypt** the secrets, and save in Redis.
3. Return the gateway.

> The cache keeps the secrets **decrypted**. Keep Redis private and safe.

### How admin manages gateways (CMS)

Code: [`paymentGatewayService.ts`](../packages/cms/src/services/paymentGatewayService.ts), routes in [`paymentGateway.routes.ts`](../packages/cms/src/routes/paymentGateway.routes.ts). All routes need admin login.

| Route | What it does |
| --- | --- |
| `GET /paymentGateway/gatewayCodes` | List of provider codes. |
| `GET /paymentGateway/list?brand=...` | List gateways of a brand (no secrets shown). |
| `GET /paymentGateway/info/:id` | One gateway. Secrets show as `******`. |
| `POST /paymentGateway/create` | Create. Secrets are encrypted before saving. |
| `POST /paymentGateway/update/:id` | Update. Secrets are encrypted again. The Redis cache is cleared. |
| `DELETE /paymentGateway/delete/:id` | Delete. The Redis cache is cleared. |

Notes:

- You **cannot** change `transactionType`, `platform`, `operator`, `brand` after create. Delete and create again.
- Do not send `******` back in an update. It would be saved as the real secret.

---

## 4. Big Picture

```text
                       DEPOSIT
Player          app                  NP              payment (IPN)
  | get address  |                   |                    |
  |------------->| find deposit gateway (brand)           |
  |              | create payment -->|                    |
  |<-- address --|<-- pay_address ---|                    |
  |----------- sends crypto ------------>                  |
  |              |                   |--- IPN ----------->|
  |              |                   |  find brand by address
  |              |                   |  find gateway -> check signature
  |              |                   |  KYT check, credit wallet

                       WITHDRAWAL
Player      app                CMS (admin)               NP        payment (IPN)
  | request  | find withdraw gateway (must be active)
  |--------->| save withdrawal (pendingLock)
  |          |   admin lock + approve
  |          |------------>| find withdraw gateway (brand)
  |          |             | create payout --------------->|
  |          |             | verify with 2FA ------------->|
  |          |             |                               |-- IPN -->|
  |          |             |                find gateway -> check signature
  |          |             |                refund if failed / done if finished
```

---

## 5. Which Package Does What?

| Package | What it does with NP |
| --- | --- |
| `common` | `NowPaymentsService` (NP client), `paymentGateways` model, `CryptoCurrencyService.getPaymentGateway`, state machines, types. |
| `app` | Player side. Creates deposit address ([`depositService.ts`](../packages/app/src/services/depositService.ts)). Creates withdrawal ([`withdrawalService.ts`](../packages/app/src/services/withdrawalService.ts)) and withdraw address ([`withdrawAddressService.ts`](../packages/app/src/services/withdrawAddressService.ts)). |
| `payment` | Receives the IPN ([`ipnController.ts`](../packages/payment/src/controllers/ipnController.ts)), route `POST /ipn`. |
| `cms` | Admin side. Manage gateways. Approve withdrawals ([`adminWithdrawalService.ts`](../packages/cms/src/services/adminWithdrawalService.ts)). Add currencies. |
| `cron` | Runs `CryptoCurrencyService.syncFromNp()` to update minimum amounts. |

---

## 6. What Is Inside `NowPaymentsService`?

All methods are `static`.

| Method | NP endpoint | What it does | Which login it uses |
| --- | --- | --- | --- |
| `getAvailableCurrencies()` | `GET /v1/full-currencies` | Coins NP supports now. | **Global** `NP_API_KEY` |
| `getDepositMinimumAmount(coin)` | `GET /v1/min-amount` | Minimum deposit for a coin. | **Global** `NP_API_KEY` |
| `getWithdrawalMinimumAmount(coin)` | `GET /v1/payout-withdrawal/min-amount/{coin}` | Minimum withdrawal. Retries up to 10 times (5 seconds apart) if NP gives an empty answer. | **Global** `NP_API_KEY` |
| `createPaymentAddress(apiKey, coin, orderId, min?)` | `POST /v1/payment` | Creates the deposit address. | **Gateway** `apiKey` |
| `getPaymentStatus(paymentId)` | `GET /v1/payment/{id}` | Gets `payin_hash` and `outcome_amount`. | **Global** `NP_API_KEY` |
| `createPayout(credentials, ...)` | `POST /v1/payout` | Creates a withdrawal. **Not sent yet.** | **Gateway** (`apiKey`, `email`, `password`) |
| `verifyPayout(credentials, batchId)` | `POST /v1/payout/{id}/verify` | Confirms the payout with TOTP. NP sends the money after this. | **Gateway** (also `secret2fa`) |
| `withdraw(credentials, ...)` | – | `createPayout` + `verifyPayout`. | **Gateway** (not used in main flow) |
| `getBalance()` | `GET /v1/balance` | Our NP balance per coin. | **Global** `NP_API_KEY` |
| `verifyIpnSignature({ secretIpn }, payload, sig)` | – | Checks the IPN signature. | **Gateway** `secretIpn` |

`credentials` for payout = `{ apiKey, paymentGatewayId, email, password, secret2fa }` (all from the gateway).

### Two types of login

| Call type | Header |
| --- | --- |
| Normal calls | `x-api-key` |
| Payout calls | `x-api-key` **and** `Authorization: Bearer <JWT>` |

The JWT comes from `POST /v1/auth` (using gateway `email` + `password`).
It is saved in **Redis** for **4 minutes** (NP token lasts about 5 minutes).
The Redis key is **per gateway**: `np:payout:jwt:<paymentGatewayId>`.

---

## 7. Deposit Flow (Step by Step)

### 7.1 Player asks for a deposit address

Code: `DepositService.getOrCreateDepositAddress` in `app`.

1. Check the player: email verified. If the brand needs KYC, KYC must be approved.
2. Find the **deposit gateway** for the player's brand. If missing or `isActive = false` → error `invalidPaymentGatewayDeposit`.
3. Look in `crypto_addresses` for this player and coin:
   - IPN already called → return the same address.
   - IPN not called, **not expired** → return the same address.
   - IPN not called, **expired** → delete it and make a new one.
4. Check the coin is active in our `cryptoCurrencies`.
5. Call `createPaymentAddress` using the gateway `apiKey`. We send:
   - `price_currency` = `pay_currency` = the coin (for example `usdttrc20`)
   - `price_amount` = our minimum deposit for that coin
   - `order_id` = `<playerId>_<coin>`
   - `ipn_callback_url` = `<PAYMENT_PUBLIC_URL>/ipn`
6. Save the address in `crypto_addresses` (with `paymentGateway` and `gatewayCode`).
7. Create a Tatum alert for the address (Tatum watches the wallet).

> The address belongs to the player. After the first deposit, the player keeps using it.
> `price_amount` is only a dummy amount to get the address. We always credit the real amount from `actually_paid`.

### 7.2 Player sends crypto → NP sends IPN

Code: `handleIpn` in [`ipnController.ts`](../packages/payment/src/controllers/ipnController.ts), then `DepositIpnService.processIpn`.

1. IPN arrives at `POST /ipn`. No `x-nowpayments-sig` header → `400`.
2. Find the **brand** from the IPN:
   - Deposit IPN (has `payment_id`): search `crypto_addresses` by `pay_address` + `pay_currency`.
   - Payout IPN (has `id`, no `payment_id`): search `withdraw_addresses` by `address`.
   - Not found → `401` (`addressNotFound`).
3. Find the gateway of that brand (`deposit` or `withdraw`). No `secretIpn` → `400`.
4. Check the signature with `secretIpn`. Wrong → `401`.
5. Reply `200 OK` **immediately** (so NP will not retry). The work continues in the background.
6. For deposit IPN:
   - `waiting` → ignore.
   - `confirming` / `confirmed` → status `processing`, tell the player (SSE event).
   - `finished` → status `completed`, then:
     1. `actually_paid` must be more than 0.
     2. `actually_paid` must be at least the minimum deposit. If not → `failed`.
     3. **KYT check** (Didit). If fail → `failed`, send email, tell the player.
     4. Credit the wallet (`DepositCreditService.credit`). Safe to run twice (no double credit).
     5. Tell the player the deposit is completed.
   - `failed` / `refunded` / `expired` → set that status and tell the player.

### 7.3 NP status → Our status

| NP status | Our `DepositStatus` |
| --- | --- |
| `finished` | `completed` |
| `failed` | `failed` |
| `refunded` | `refunded` |
| `expired` | `expired` |
| others (`confirming`, `confirmed`, `sending`, `partially_paid`) | `processing` |

### 7.4 About the first IPN

On the first IPN there is no deposit record yet. `DepositStateMachine` calls `getPaymentStatus` to get the blockchain hash (`payin_hash`) and creates the record.
If NP has no `payin_hash` yet, the IPN is skipped. NP sends more IPNs later, so this is normal.

---

## 8. Withdrawal Flow (Step by Step)

### 8.1 Player sets up a withdraw address and requests withdrawal

Code: `WithdrawAddressService` and `WithdrawalService` in `app`.

- Both find the **withdraw gateway** of the brand. Missing or not active → error `invalidPaymentGatewayWithdrawal`.
- The `paymentGateway` and `gatewayCode` are saved on the withdraw address and on the withdrawal record.
- The withdrawal starts at `pendingLock`. The player's balance is taken first.

### 8.2 Admin approves

Code: `AdminWithdrawalService.approve` in `cms`.

Withdrawal states: `pendingLock` → `pendingApproval` → `processing` → `completed`
(other end states: `failed`, `rejected`).

1. Admin **locks** the withdrawal.
2. Admin **approves**:
   - The withdraw gateway of the brand must have `secret2fa`, `email`, `password`, and be `isActive`. If not → `invalidPaymentGatewayWithdrawal`.
   - KYT must be `verifiedPass`, unless admin uses `forceApprove`.
3. State changes to `processing`.
4. `createPayout` (with gateway credentials).
   - If NP rejects → state `failed` and the player is **auto refunded**.
5. Save `payoutId` in `withdrawal_transactions`.
6. `verifyPayout` makes a TOTP code from `secret2fa` and sends it to NP. NP then sends the crypto.
   - If this fails, the withdrawal stays in `processing`. Check by hand (see section 11).

If admin **rejects**, the player is refunded.

### 8.3 NP sends payout IPN

Code: `WithdrawalIpnService.processPayoutIpn` in `payment`.

1. Find our withdrawal by `payoutId`.
2. Change the state using `WithdrawalStateMachine`. Duplicate or old IPN is ignored.
3. `failed` → **refund** the player and tell the player.
4. `completed` → update the player summary, save USD amount, tell the player.

| NP payout status | Our `WithdrawalStatus` |
| --- | --- |
| `finished` | `completed` |
| `creating`, `waiting`, `processing`, `sending` | `processing` |
| anything else (`failed`, `rejected`) | `failed` (and refund) |

---

## 9. Settings (Environment Variables)

Read in [`commonConfig.ts`](../packages/common/config/commonConfig.ts) (`nowPayments`).

**Still used:**

| Variable | What it is |
| --- | --- |
| `NP_API_HOST` | NP API base URL. |
| `NP_API_KEY` | **Global** API key. Still used by calls that do not use a gateway (see section 6). |
| `PAYMENT_PUBLIC_URL` | Public URL of the `payment` service. NP calls `<PAYMENT_PUBLIC_URL>/ipn`. |
| `NP_AES_HASH` | The key to encrypt / decrypt gateway secrets. **If this changes, all saved gateway secrets cannot be read.** |

**Not used by the code anymore** (now in `paymentGateways`): `NP_IPN_SECRET`, `NP_EMAIL`, `NP_PASSWORD`, `NP_2FA_SECRET`.

> **Security:** Never put real secrets in Git. Never print them in logs. Hand over real values using the company's secure way (password manager).

Other data the service uses:

- **Redis** – gateway cache and payout JWT.
- **MongoDB** – `paymentGateways`, `crypto_addresses`, `cryptoCurrencies`, `deposit_transactions`, `withdraw_addresses`, `withdrawal_transactions`.

---

## 10. Things To Know (Gotchas)

1. **Each brand needs its own gateways.** A new brand cannot deposit or withdraw until admin creates an **active** `deposit` gateway and `withdraw` gateway for it.
2. **One gateway per brand per type.** No database rule stops duplicates. Do not create two.
3. **Some calls still use the global `NP_API_KEY`, not the gateway key.** These are `getPaymentStatus` (used in the first deposit IPN and in CMS "sync processing fee"), `getDepositMinimumAmount`, `getWithdrawalMinimumAmount`, `getBalance` and `getAvailableCurrencies`.
   If a brand uses a **different NP account** from the global key, `getPaymentStatus` can fail for that brand's payments. Then the first deposit IPN will not create the deposit record. This is the biggest risk if you use many NP accounts. Keep `NP_API_KEY` as a valid key, or change the code to pass the gateway key.
4. **Currency minimum amounts are shared by all brands.** They are checked with the global key, and a cron job (`syncFromNp`) updates them.
5. **Withdrawal approve uses the brand's gateway *now*, not the one saved on the record.** If you change or replace the gateway while a withdrawal is waiting, the new gateway is used.
6. **Stop a gateway by setting `isActive = false`.** New deposit addresses and new withdrawals are blocked. Old addresses may still receive money, and IPN for them still works if the gateway still has `secretIpn`.
7. **IPN secret must match.** `secretIpn` in the gateway must be the same as the IPN secret in that NP account dashboard. If not, IPN returns `401`.
8. **The IPN URL is the same for all gateways** (`<PAYMENT_PUBLIC_URL>/ipn`). The brand is found from the **address** in our database.
   A withdraw IPN is matched by address only (not by player). Make sure the same wallet address is not used for different brands with different gateways.
9. **IPN reply is fast.** We reply `200` first, then process. If processing fails, only a log is written (`[IPN] ... processing error`). NP will **not** retry. Watch the logs.
10. **IPN can come many times or out of order.** The state machines ignore duplicates. Do not remove this protection.
11. **Signature check.** NP signs the body with HMAC-SHA512 after sorting the keys. If you change how `req.body` is parsed, the signature will fail.
12. **Withdrawal stuck in `processing`.** Usually `verifyPayout` failed (log: `Verify unconfirmed — left processing`). Check the payout in the NP dashboard.
13. **Refund failed.** If logs say `reconciliation needed`, the player may not have got the money back. Fix by hand.
14. **NP balance.** NP must have enough balance for payouts. Check in the NP dashboard.
15. **Supported coins** are in the `NpCurrencyCode` enum ([`nowPayments.types.ts`](../packages/common/types/nowPayments.types.ts)): `btc`, `eth`, `sol`, `trx`, `usdttrc20`, `usdtbsc`. To add a coin, add it to the enum and to all maps in that file.
16. **Address expiry.** An address that never got an IPN expires (`npExpireDate`). The player gets a new one on the next request.
17. **Cache.** After editing a gateway in CMS, Redis cache is cleared. If you change the database by hand, delete the Redis key `paymentGateway:<brandId>:<transactionType>` yourself.

---

## 11. Where To Look When Something Is Wrong

| Problem | Where to check |
| --- | --- |
| Error `invalidPaymentGatewayDeposit` / `invalidPaymentGatewayWithdrawal` | The brand has no gateway, or `isActive` is false, or (withdraw) `email` / `password` / `secret2fa` is empty. |
| Player cannot get a deposit address | Log `[DepositService] NOWPayments createPaymentAddress failed`. Check gateway `apiKey`, `NP_API_HOST`, and that the coin is active. |
| Deposit not credited | Search logs for `[IPN]` with the `payment_id`. Check NP dashboard, KYT status, minimum amount, and `NP_API_KEY` (see gotcha 3). |
| IPN `401` "Invalid signature" | Gateway `secretIpn` is not the same as the NP dashboard. |
| IPN `401` "address not found" | The address is not in `crypto_addresses` / `withdraw_addresses`. |
| IPN `400` "Missing IPN secret" | The gateway has no `secretIpn`, or is missing for that brand and type. |
| Payout cannot be created | Log `NOWPayments create payout failed`. Check NP balance and the address. |
| Payout auth failed | Check gateway `email` / `password`. Delete Redis key `np:payout:jwt:<gatewayId>` if needed. |
| Verify failed | Check gateway `secret2fa` and the server clock (TOTP needs correct time). |
| Cannot decrypt / garbage secret | `NP_AES_HASH` is different from the one used when the gateway was saved. |

---

## 12. Key Files

| File | Purpose |
| --- | --- |
| [`packages/common/services/nowPaymentsService.ts`](../packages/common/services/nowPaymentsService.ts) | NP API client |
| [`packages/common/models/main/paymentGateways.ts`](../packages/common/models/main/paymentGateways.ts) | Gateway collection (NP login details per brand) |
| [`packages/common/services/cryptoCurrencyService.ts`](../packages/common/services/cryptoCurrencyService.ts) | `getPaymentGateway` (read + decrypt + cache), `syncFromNp` |
| [`packages/common/types/nowPayments.types.ts`](../packages/common/types/nowPayments.types.ts) | NP types, supported coins and maps |
| [`packages/common/services/depositStateMachine.ts`](../packages/common/services/depositStateMachine.ts) | Deposit status rules |
| [`packages/common/services/withdrawalStateMachine.ts`](../packages/common/services/withdrawalStateMachine.ts) | Withdrawal status rules |
| [`packages/app/src/services/depositService.ts`](../packages/app/src/services/depositService.ts) | Create / get deposit address |
| [`packages/app/src/services/withdrawalService.ts`](../packages/app/src/services/withdrawalService.ts) | Player withdrawal request |
| [`packages/app/src/services/withdrawAddressService.ts`](../packages/app/src/services/withdrawAddressService.ts) | Player withdraw address |
| [`packages/payment/src/controllers/ipnController.ts`](../packages/payment/src/controllers/ipnController.ts) | IPN entry point (find brand, gateway, check signature) |
| [`packages/payment/src/services/depositIpnService.ts`](../packages/payment/src/services/depositIpnService.ts) | Deposit IPN logic |
| [`packages/payment/src/services/withdrawalIpnService.ts`](../packages/payment/src/services/withdrawalIpnService.ts) | Payout IPN logic |
| [`packages/cms/src/services/paymentGatewayService.ts`](../packages/cms/src/services/paymentGatewayService.ts) | Admin manages gateways |
| [`packages/cms/src/services/adminWithdrawalService.ts`](../packages/cms/src/services/adminWithdrawalService.ts) | Admin approve / reject withdrawal |
| [`packages/cms/src/services/cryptoCurrencyService.ts`](../packages/cms/src/services/cryptoCurrencyService.ts) | Admin adds crypto currency |
