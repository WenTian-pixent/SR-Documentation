# NOWPayments Service – Handover Guide

## 1. What is NOWPayments?

NOWPayments (short: **NP**) is a 3rd-party payment gateway. It helps us accept and send **crypto**.

In our system, NP is used for two things:

1. **Deposit** – the player sends crypto to us. NP gives us a wallet address for the player.
2. **Withdrawal (Payout)** – the player takes crypto out. We ask NP to send crypto to the player's wallet.

Two main files work together:

Main code file: `packages/common/services/nowPaymentsService.ts`
Prerequisite file: `packages/common/models/main/paymentGateways.ts`

> NP login details are saved **per brand** in the `paymentGateways` collection. Each brand can use a different NP account. 
> `NowPaymentsService` does **not** read them by itself. The caller must find the gateway first and pass the details in.

---

## 2. Simple Words (Glossary)

| Word | Meaning |
| --- | --- |
| **NP** | Short name for NOWPayments. |
| **Payment gateway** | NP account credentials config (collection `paymentGateways`). |
| **Transaction type** | `deposit` or `withdraw`. Each type per brand. |
| **IPN** | "Instant Payment Notification". NP calls our server to notify transaction status change. Same as a webhook. |
| **Batch ID** | The NP ID of a payout group. We need it to verify the payout. |
| **2FA / TOTP** | A 6-digit code that changes every 30 seconds. NP asks for it to confirm a payout. |
| **KYT** | "Know Your Transaction". We check if the deposit is malicious (using Didit). |
| **POB** | Platform → Operator → Brand. Our 3-level structure. |

---

## 3. The `PaymentGatewayCollection`

| Field | Meaning | Needed for deposit? | Needed for withdrawal? |
| --- | --- | --- | --- |
| `label` | Name of gateway. | Yes | Yes |
| `gatewayCode` | Gateway enum. Only `nowPayments` for now. | Yes | Yes |
| `transactionType` | `deposit` or `withdraw`. | Yes | Yes |
| `apiKey` | NP API key. | Yes | Yes |
| `secretIpn` | NP IPN secret. | Yes | Yes |
| `email` | NP account email. | No | Yes |
| `password` | NP account password. | No | Yes |
| `secret2fa` | NP 2FA secret (to make TOTP code). | No | Yes |
| `isActive` | `true` = can be used. `false` = stopped. | Yes | Yes |
| `platform`, `operator`, `brand` | Which POB owns this gateway. | Yes | Yes |

Notes:

- The system finds a gateway by **`brand` + `transactionType`**. So each brand should have **one deposit gateway** and **one withdraw gateway** (consider adding unique index).
- `apiKey`, `secret2fa`, `secretIpn`, `password` are saved **encrypted (AES)**. The key to decrypt is `NP_AES_HASH` env. `email` is saved as plain text.
- The gateway `_id` and `gatewayCode` are also saved on these collections, so we know which gateway they used:
`crypto_addresses`, `deposit_transactions`, `withdraw_addresses`, `withdrawal_transactions`.

---

### CMS APIs

All routes need admin login.

| Route | What it does |
| --- | --- |
| `GET /paymentGateway/gatewayCodes` | List of payment provider codes. |
| `GET /paymentGateway/list?brand=...` | List gateways by brand (no secrets shown). |
| `GET /paymentGateway/info/:id` | Gateway details. Secrets show as `******`. |
| `POST /paymentGateway/create` | Create. Secrets are encrypted before saving. |
| `POST /paymentGateway/update/:id` | Update. Secrets are encrypted again. The Redis cache is cleared. |
| `DELETE /paymentGateway/delete/:id` | Delete. The Redis cache is cleared. |

Notes:

- The schema is based on **NP requirements** in mind, update accordingly for different 3rd-party payment gateways.
- You **cannot** change `transactionType`, `platform`, `operator`, `brand` after create. Delete and create again.
- Do not send `******` back in an update. It would be saved as the real secret.

---

## 4. Sequence Diagram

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

| Package | Purpose |
| --- | --- |
| `common` | `NowPaymentsService` (NP client), `paymentGateways` model, `CryptoCurrencyService.getPaymentGateway`, NP state machines, enums. |
| `app` | Player side. Creates deposit address (`depositService.ts`). Creates withdrawal (`withdrawalService.ts`) and withdraw address (`withdrawAddressService.ts`). |
| `payment` | Receives the IPN (`ipnController.ts`), route `POST /ipn`. |
| `cms` | Admin side. Manage gateways. Approve withdrawals (`adminWithdrawalService.ts`). Add crypto currency config. |
| `cron` | Runs `CryptoCurrencyService.syncFromNp()` to update minimum amounts. |

---

## 6. What Does `NowPaymentsService` do?

| Method  | Function | API Key |
| --- | --- | --- |
| `getAvailableCurrencies` | Crypto NP account supports. | **Global** |
| `getDepositMinimumAmount(crypto)` | Minimum deposit for a crypto. | **Global** |
| `getWithdrawalMinimumAmount(crypto)` | Minimum withdrawal. Retries up to 10 times (5 seconds apart) if NP gives an empty answer. | **Global** |
| `createPaymentAddress(apiKey, crypto, orderId, min?)` | Creates the deposit address. | **Gateway** |
| `getPaymentStatus(apiKey, paymentId)` | Gets `payin_hash` and `outcome_amount`. | **Gateway** |
| `createPayout(credentials, ...)` | Creates a withdrawal. **Not sent yet.** | **Gateway** |
| `verifyPayout(credentials, batchId)` | Confirms the payout with TOTP. NP sends the money after this. | **Gateway** |
| `withdraw(credentials, ...)` | Not in used. | **Gateway** |
| `getBalance` | Not in used. | **Global** |
| `verifyIpnSignature({ secretIpn }, payload, sig)` | Checks the IPN signature. | **Gateway** |

### Two Types of API Header

| Call type | Header |
| --- | --- |
| Normal calls | `x-api-key` |
| Payout calls | `x-api-key` **and** `Authorization: Bearer {JWT}` |

The JWT comes from `POST /v1/auth` (using gateway `email` + `password`).
It is saved in **Redis** for **4 minutes** (NP token lasts about 5 minutes).
The Redis key is **per gateway**: `np:payout:jwt:{paymentGatewayId}`.

---

## 7. Deposit Flow

### 7.1 Player Asks for a Deposit Address

1. Check the player: email verified. If the brand needs KYC, KYC must be approved.
2. Find the **deposit gateway** for the player's brand using Redis.
3. Find the player's existing deposit address and if it exists:
   - `isNpIpnCalled` = `true` → return the same address.
   - `isNpIpnCalled` = `false`, **not expired** → return the same address.
   - `isNpIpnCalled` = `false`, **expired** → delete it and make a new one.
4. Check the crypto is active in our `cryptoCurrencies`.
5. Call `createPaymentAddress` using the gateway `apiKey`. We send:
   - `price_currency` = `pay_currency` = the crypto (for example `usdttrc20`)
   - `price_amount` = our minimum deposit for that crypto
   - `order_id` = `{playerId}_{crypto}`
   - `ipn_callback_url` = `{PAYMENT_PUBLIC_URL}/ipn`
6. Save the address in `crypto_addresses`.
7. Create a Tatum alert for the address (Tatum watches the wallet).

> The address belongs to the player. After the first deposit, the player keeps using it.
> `price_amount` is only a dummy amount to get the address. We always credit the real amount from `actually_paid`.

### 7.2 Player Sends Crypto → NP Sends IPN

1. IPN arrives at `POST /ipn`.
2. Find the **brand** from the IPN:
   - Deposit IPN (has `payment_id`): search `crypto_addresses` by `pay_address` + `pay_currency`.
   - Payout IPN (has `id`, no `payment_id`): search `withdraw_addresses` by `address`.
3. Find the gateway of that brand (`deposit` or `withdraw`).
4. Reply `200 OK` **immediately** (so NP will not retry). The work continues in the background.
5. For deposit IPN:
   - `waiting` → ignore.
   - `confirming` / `confirmed` → status `processing`, tell the player (SSE event).
   - `finished` → status `completed`, then:
     1. `actually_paid` must be more than 0.
     2. `actually_paid` must be at least the minimum deposit. If not → `failed`.
     3. **KYT check** (Didit). If fail → `failed`, send email, tell the player.
     4. Credit the wallet.
     5. Tell the player the deposit is completed.
   - `failed` / `refunded` / `expired` → set that status and tell the player.

### 7.3 NP Status → Our Status

| NP status | Our `DepositStatus` |
| --- | --- |
| `finished` | `completed` |
| `failed` | `failed` |
| `refunded` | `refunded` |
| `expired` | `expired` |
| others (`confirming`, `confirmed`, `sending`, `partially_paid`) | `processing` |

Notes:

- The deposit IPN payload doesn't return the transaction hash. `DepositStateMachine` calls `getPaymentStatus` to get the blockchain hash (`payin_hash`) and creates the record.
- If our server is down, NP will continue to deliver the IPN (retry attempt configured at NP dashboard settings)

---

## 8. Withdrawal Flow

### 8.1 Player Create Withdraw Address and Requests Withdrawal

- Both find the **withdraw gateway** of the brand.
- Withdraw address is configured based on selected blockchain only or with selected asset symbol.
- For the very first withdrawal address, there is **no cooldown** applied. Afterwards there will be a **6-hour cooldown** before the address can be used.
- The `paymentGateway` and `gatewayCode` are saved on the withdraw address and on the withdrawal record.
- The withdrawal starts at `pendingLock`. The player's balance is taken first.

### 8.2 CMS Admin Approval

Withdrawal states: `pendingLock` → `pendingApproval` → `processing` → `completed`
(other end states: `failed`, `rejected`).

1. Admin **locks** the withdrawal.
2. Admin **approves**:
   - Admin can only approve locked transactions under the same admin.
   - The withdraw gateway of the brand must have `secret2fa`, `email`, `password`, and be `isActive`. If not → `invalidPaymentGatewayWithdrawal`.
   - KYT must be `verifiedPass`, unless admin uses `forceApprove`.
3. State changes to `processing`.
4. `createPayout` (with gateway credentials).
   - If NP rejects → state `failed` and the player is **auto refunded**.
5. Save `payoutId` in `withdrawal_transactions`.
6. `verifyPayout` makes a TOTP code from `secret2fa` and sends it to NP. NP then sends the crypto.
   - `verifyPayout` is needed in order to automatically allow withdrawal without going through the dashboard.
   - If this fails, the withdrawal stays in `processing`. Require admin intervention.

If admin **rejects**, the player is refunded.

### 8.3 NP Sends Payout IPN

1. Find withdrawal transaction by `payoutId`.
2. Change the state using `WithdrawalStateMachine`. Duplicate or old IPN is ignored.
3. `failed` → **refund** the player and tell the player.
4. `completed` → update the player summary, inform player.

### 8.4 NP Status → Our Status

| NP payout status | Our `WithdrawalStatus` |
| --- | --- |
| `finished` | `completed` |
| `creating`, `waiting`, `processing`, `sending` | `processing` |
| anything else (`failed`, `rejected`) | `failed` (and refund) |

---

## 9. Settings (Environment Variables)

Set in the `.env` file. See `.env-sample` and `commonConfig.ts`.

**Still used:**

| Variable | What it is |
| --- | --- |
| `NP_API_HOST` | NP API base URL. |
| `NP_API_KEY` | **Global** API key. Still used by calls that do not use a gateway (see section 6). |
| `PAYMENT_PUBLIC_URL` | Public URL of the `payment` service. NP calls `{PAYMENT_PUBLIC_URL}/ipn`. |
| `NP_AES_HASH` | The key to encrypt / decrypt gateway secrets. **If this changes, all saved gateway secrets cannot be read.** |

---

## 10. Things to Know / Known Limits

1. **Each brand needs its own gateways.** A new brand cannot deposit or withdraw until admin creates an **active** `deposit` gateway and `withdraw` gateway.
2. **Some calls still use the global `NP_API_KEY`, not the gateway key.** These are `getDepositMinimumAmount`, `getWithdrawalMinimumAmount`, `getBalance` and `getAvailableCurrencies`.
3. **Currency minimum amounts are shared by all brands.** They are checked with the global key, and a cron job (`syncFromNp`) updates them.
4. **Withdrawal approve uses the brand's *current* gateway , not the one saved on the transaction record.** If you change the gateway while a withdrawal is waiting, the new gateway is used.
5. **Stop a gateway by setting `isActive = false`.** New deposit addresses and new withdrawals are blocked. Old addresses may still receive money, and IPN for them still works if the gateway still has `secretIpn`.
6.  **IPN can come many times or out of order.** The transaction status can come in any order depending on the time when NP sent the IPN and the state of our server webhook.
7.  **Withdrawal stuck in `processing`.** Usually `verifyPayout` failed (log: `Verify unconfirmed — left processing`). Check the payout in the NP dashboard.
8.  **NP balance.** NP must have enough balance for payouts. Check in the NP dashboard.
9.  **Supported coins** are in the `NpCurrencyCode` enum. To add a crypto, add it to the enum and to all maps in that file.
10. **Address expiry.** An address that never got an IPN expires (`npExpireDate`) after 7 days. The player gets a new one on the next `getOrCreateDepositAddress`.

---

## 11. Troubleshooting

| Problem | What to check |
| --- | --- |
| Error `invalidPaymentGatewayDeposit` / `invalidPaymentGatewayWithdrawal` | The brand has no gateway, or `isActive` is false, or (withdraw) `email` /  `password` / `secret2fa` is empty. |
| Player cannot get a deposit address | Search logs and check gateway `apiKey`, `NP_API_HOST`, and that the crypto is active. |
| Deposit not credited | Search logs and check NP dashboard, KYT status, minimum amount, and `NP_API_KEY`. |
| Payout cannot be created | Check NP balance and the address. |
| Payout auth failed | Check gateway `email` / `password`. Delete Redis cache if needed. |
| Verify failed | Check gateway `secret2fa` and the server clock (TOTP needs correct time). |
| Cannot decrypt gateway credentials | `NP_AES_HASH` is different from the one used when the gateway was saved. |

---

## 12. Where NowPayments is Used in the Code

| File | Purpose |
| --- | --- |
| `packages/common/services/nowPaymentsService.ts` | All NP logic |
| `packages/common/models/main/paymentGateways.ts` | Gateway collection (NP credentials per brand) |
| `packages/common/services/cryptoCurrencyService.ts` | `getPaymentGateway`, `syncFromNp` |
| `packages/common/types/nowPayments.types.ts` | NP types, supported cryptos,  maps, enums |
| `packages/common/services/depositStateMachine.ts` | Deposit state machine |
| `packages/common/services/withdrawalStateMachine.ts` | Withdrawal state machine |
| `packages/app/src/services/depositService.ts` | Create / get deposit address |
| `packages/app/src/services/withdrawalService.ts` | Player withdrawal request |
| `packages/app/src/services/withdrawAddressService.ts` | Player withdraw address |
| `packages/payment/src/controllers/ipnController.ts` | IPN entry point |
| `packages/payment/src/services/depositIpnService.ts` | Deposit IPN logic |
| `packages/payment/src/services/withdrawalIpnService.ts` | Payout IPN logic |
| `packages/cms/src/services/paymentGatewayService.ts` | Admin manages gateways |
| `packages/cms/src/services/adminDepositService.ts` | Admin approve deposits / sync processing fee |
| `packages/cms/src/services/adminWithdrawalService.ts` | Admin approve / reject withdrawals |
| `packages/cms/src/services/cryptoCurrencyService.ts` | Admin adds crypto currency |

## Appendix

| Resource | URL |
|---|---|
| Main Website | [Visit Website](https://nowpayments.io/) |
| API Documentation | [View Link](https://nowpayments.io/api) [View Postman](https://documenter.getpostman.com/view/7907941/2s93JusNJt) |

1. Deposit List ![np-deposit-list](./images/np-images/np-deposit-list.png)
2. Custody ![np-custody](./images/np-images/np-custody.png)
3. Withdrawal List ![np-withdrawal-list](./images/np-images/np-withdrawal-list.png)
4. API Key ![np-api-key](./images/np-images/np-api-key.png)
5. Payment Config ![np-payment-config](./images/np-images/np-payment-config.png)
6. IPN ![np-ipn](./images/np-images/np-ipn.png)
7. Invite Team ![np-invite-team](./images/np-images/np-invite-team.png)