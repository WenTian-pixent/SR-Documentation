# Tatum Service – Handover Guide

## 1. What is Tatum?

Tatum is a 3rd-party company. We use it to **watch a crypto wallet address**.

When a player sends crypto to their deposit address, Tatum sees it on the blockchain and calls our server. This call is called a **webhook**.

We use Tatum for **deposit only**. We do not use it for withdrawal.

Main code file: [`packages/common/services/tatumService.ts`](../packages/common/services/tatumService.ts)

Types file: [`packages/common/types/tatum.types.ts`](../packages/common/types/tatum.types.ts)

Tatum API docs: <https://docs.tatum.io>

> Tatum works together with NOWPayments (NP). Please read [nowpayments-handover.md](./nowpayments-handover.md) too.

---

## 2. Simple Words (Glossary)

| Word | Meaning |
| --- | --- |
| **Alert** | A watch on one wallet address. In Tatum's own words it is called a **subscription**. In our code we call it `alert`. |
| **Webhook** | Tatum calls our server to say "money arrived". |
| **Chain** | The blockchain, for example Tron, Ethereum, Bitcoin. |
| **Native coin** | The main coin of a chain, for example BTC, ETH, SOL, TRX. |
| **Fungible token** | A token that lives on a chain. We only support **USDT (Tether)**. |
| **Signature** | A secret stamp (`x-payload-hash`) on each webhook. It proves the message really came from Tatum. |
| **HMAC secret** | The secret password used to make and check the signature. |
| **Finality** | How sure the chain is about the transaction. We use `confirmed`. |
| **Txn hash** | The ID of a blockchain transaction. We save it as `txnHash`. |
| **NP** | NOWPayments. It gives us the deposit address. |
| **IPN** | NP's version of webhook. |

---

## 3. Big Picture

```text
Player        app            Tatum          Blockchain       payment
  | get addr  |                |                |                |
  |---------->| (NP gives address, we save it)  |                |
  |           | create alert ->|                |                |
  |<- address-|                |                |                |
  |                                             |                |
  |-------------- sends crypto ---------------->|                |
  |                            |<-- sees it ----|                |
  |                            |------ webhook (POST /deposit) ->|
  |                            |                |  check, save   |
  |                            |                |  deposit as    |
  |                            |                |  "processing"  |
```

In short:

1. We get an address from NP.
2. We ask Tatum to watch the address (**create alert**).
3. Player sends crypto.
4. Tatum tells us early. We save a deposit record with status `processing`.
5. Later, NP sends its IPN. Then we stop the Tatum alert (**delete alert**).

> **Note:** Tatum only gives an early notice. The final credit to the player wallet is done in the NP IPN flow
> (see NP handover guide, section 6.2). Tatum webhook **never** credits the wallet by itself.
> This is what we understood from reading the code.

---

## 4. Where is Tatum used?

| Place | File | What it does |
| --- | --- | --- |
| Player asks for address | `packages/app/src/services/depositService.ts` | **Create** alert after the address is made. |
| Address expired | `packages/app/src/services/depositService.ts` | **Delete** alert, then delete the old address. |
| Webhook receiver | `packages/payment/src/services/handleDeposit.ts` | Receive `POST /payment/deposit` from Tatum. |
| NP IPN received | `packages/payment/src/services/depositIpnService.ts` | **Delete** alert (not needed anymore). |
| Admin changes player status | `packages/cms/src/services/playerService.ts` | Player not Active → **delete** alerts. Player Active again → **create** alerts. |
| Admin check | `packages/cms/src/routes/tatum.routes.ts` | `GET /tatum/alert/count` – how many alerts we have now (admin only). |

---

## 5. What does `TatumService` do?

All methods are `static`. They are in `tatumService.ts`.

| Method | What it does |
| --- | --- |
| `request` (private) | Sends the HTTP call to Tatum with our API key. If Tatum answers with an error, it throws an `Error`. |
| `getAlerts` | List alerts. Can filter by `address`. |
| `getAlertCount` | Count all alerts. Used by admin. |
| `createAlert` | Create an alert for one address. **Safe to call again**: if the alert already exists, it does nothing and returns `true`. If the coin is not supported, it returns `false`. |
| `deleteAlert` | Delete the alert for one address. If there is no alert, it does nothing and returns `true`. |
| `verifySignature` | Check the webhook signature (HMAC SHA-512, base64). |
| `translateNpCurrencyToAlert` | NP coin code → Tatum chain and "is it USDT". Used when we **create** an alert. |
| `translateAlertToNpCurrency` | Tatum webhook coin/chain → NP coin code. Used when we **receive** a webhook. |

### 5.1 Alert types

| Type | Used for |
| --- | --- |
| `INCOMING_NATIVE_TX` | Native coin (BTC, ETH, SOL, TRX). |
| `INCOMING_FUNGIBLE_TX` | USDT token. |

### 5.2 Supported coins

| Chain | Native coin | USDT |
| --- | --- | --- |
| Tron (`tron-mainnet`) | Yes (TRX) | Yes |
| BNB Smart Chain (`bsc-mainnet`) | **No** | Yes |
| Ethereum (`ethereum-mainnet`) | Yes (ETH) | **No** |
| Solana (`solana-mainnet`) | Yes (SOL) | **No** |
| Bitcoin (`bitcoin-mainnet`) | Yes (BTC) | – |

To add a new coin, you must change **both** `translateNpCurrencyToAlert` and `translateAlertToNpCurrency`.
You must also update `TatumChain` / `TatumCurrency` in `tatum.types.ts`.

### 5.3 Special setting for Tron, Ethereum, BNB

For these 3 chains, when we create an alert we add:

- `finality = 'confirmed'`
- `templateId = 'enriched'`

This changes the webhook format. Because of this, the webhook data has **two shapes**:

| Chain | Address field | Amount field |
| --- | --- | --- |
| Bitcoin, Solana | `address` | `amount` |
| Tron, Ethereum, BNB | `to` | `value` |

The code handles both: `payload.to ?? payload.address` and `payload.value ?? payload.amount`.

---

## 6. Webhook Flow (Step by Step)

Code: `handleDeposit` in `packages/payment/src/services/handleDeposit.ts`

Route: `POST /payment/deposit` (public route, no login). The URL we give to Tatum is `<PAYMENT_PUBLIC_URL>/deposit`.

1. Read the `x-payload-hash` header. Missing → `400`.
2. Check the signature with `verifySignature`. Wrong → `401`.
3. Reply `200 OK` **immediately**. The work then continues in the background.
4. Get `address`, `txnHash` and `amount` from the data.
5. If the type is USDT, check the `contractAddress` is a USDT contract we support. If not → ignore.
6. If `amount` is zero or less → ignore.
7. Change Tatum coin/chain to NP coin code. If not supported → ignore.
8. Find the address in `crypto_addresses`. Not found → ignore.
9. If NP IPN was already called for this address and the alert is still on:
   - Delete the Tatum alert.
   - Set `isSubscribed = false`.
   - Stop here (NP will handle this deposit).
10. Get the minimum deposit for this coin. If the amount is lower → mark the deposit as `failed` (`isBelowMinAmount = true`).
11. Save a record in `DepositTransactionCollection`:
    - Status `processing` (or `failed` if below minimum).
    - `txnHash` has a unique index. If the same `txnHash` comes again (Tatum retry) → ignore.

"Ignore" means we only write a log (`[tatum] ...`) and do nothing else.

---

## 7. Alert Life Cycle (When is an alert created / deleted?)

| Event | Alert action | `isSubscribed` in `crypto_addresses` |
| --- | --- | --- |
| New address created | Create | `true` |
| Player asks address again, IPN not called, alert missing | Create again | `true` |
| NP IPN received for this address | Delete | `false` |
| Tatum webhook arrives after IPN was called | Delete | `false` |
| Address expired (IPN never called) | Delete, then delete the address | – |
| Admin sets player to not Active (single or bulk) | Delete | `false` |
| Admin sets player to Active (single or bulk) | Create | `true` |

> Only addresses with `isNpIpnCalled = false` are changed when player status changes.
> Reason: after NP IPN is called, the alert is already deleted and we do not need it anymore.

---

## 8. Settings (Environment Variables)

Set in `.env` (see [`packages/common/.env-sample`](../packages/common/.env-sample)).
All of them are checked at startup in `validateConfig.ts`.

| Variable | Meaning |
| --- | --- |
| `TATUM_API_KEY` | Our Tatum API key. Sent in header `x-api-key`. |
| `TATUM_API_HOST` | Tatum API URL, for example `https://api.tatum.io`. |
| `TATUM_WEBHOOK_SECRET` | The HMAC secret. Must be the **same** as the one saved in Tatum. |
| `PAYMENT_PUBLIC_URL` | Public URL of the `payment` service. Tatum calls `<PAYMENT_PUBLIC_URL>/deposit`. It must be reachable from the internet. |

### 8.1 How to set the webhook secret in Tatum (one time per environment)

Run this once, so Tatum knows which secret to use for the signature:

```bash
curl --request PUT \
     --url https://api.tatum.io/v4/subscription \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --header 'x-api-key: <TATUM_API_KEY>' \
     --data '{ "hmacSecret": "<TATUM_WEBHOOK_SECRET>" }'
```

If the secret in Tatum and in our `.env` is different, **every webhook will fail with `401`**.

---

## 9. Things to Know / Be Careful

1. **Reply first, work later.** We reply `200` before we process the data. If our process fails after that, Tatum will **not** retry. Check the logs with `[tatum]`.
2. **Signature check uses `JSON.stringify(req.body)`.** It does not use the raw body. If Tatum changes the JSON format (spacing, key order), the signature may fail. If all webhooks suddenly fail with `401`, check this first.
3. **Tatum is not the final credit.** It only creates a `processing` record. If a player says "I sent but no credit", check both Tatum webhook logs and NP IPN logs.
4. **Alert limit.** Tatum plan has a limit of alerts. Use `GET /tatum/alert/count` (admin) to check. Deleting alerts early (section 7) keeps the number low.
5. **`deleteAlert` and `getAlerts` only read the first alert** of an address (`pageSize: 1`). We expect one alert per address.
6. **Ethereum, Solana USDT and BNB native coin are not supported.** The webhook is ignored with a warning log.
7. **API errors.** If Tatum is down or the key is wrong, `createAlert` throws an error. For address creation, the player gets `addressCreationFailed`. For IPN, we only log a warning and continue.
8. **Different environments need their own setup.** Each environment (dev, staging, production) needs its own API key, secret, and public URL.

---

## 10. Quick Troubleshooting

| Problem | What to check |
| --- | --- |
| Webhook returns `401` | `TATUM_WEBHOOK_SECRET` is different from Tatum's secret. Run the curl in section 8.1 again. |
| Webhook returns `400` | Missing `x-payload-hash` header. The request may not come from Tatum. |
| No webhook comes | Is `PAYMENT_PUBLIC_URL` correct and public? Does the alert exist? (`getAlerts` with the address). Is `isSubscribed` true? Is the player Active? |
| Log: `unknown address` | The address is not in `crypto_addresses`, or the coin code is different. |
| Log: `Unsupported currency` | The chain/coin is not in section 5.2. |
| Log: `unsupported fungible token` | The token is not a USDT contract we support (`CryptoSmartContractAddress`). |
| Log: `below minimum amount` | Player sent less than the minimum. Record is saved as `failed`. |
| Log: `duplicate index` | Same `txnHash` was received before. Normal when Tatum retries. |
| `createAlert failed` in log | Tatum API key / host wrong, or alert limit reached. |

---

## 11. File Map

| File | Purpose |
| --- | --- |
| `packages/common/services/tatumService.ts` | All Tatum API calls and coin translation. |
| `packages/common/types/tatum.types.ts` | Webhook payload, alert body, enums. |
| `packages/common/config/commonConfig.ts` | Reads Tatum env variables (`tatum` section). |
| `packages/common/config/validateConfig.ts` | Checks that the env variables are set. |
| `packages/payment/src/routes/base.ts` | Route `POST /payment/deposit`. |
| `packages/payment/src/services/handleDeposit.ts` | Webhook handler. |
| `packages/payment/src/services/depositIpnService.ts` | Deletes alert when NP IPN arrives. |
| `packages/app/src/services/depositService.ts` | Creates / deletes alert when address is made or expired. |
| `packages/cms/src/services/playerService.ts` | Creates / deletes alerts when player status changes. |
| `packages/cms/src/routes/tatum.routes.ts` | Admin route for alert count. |
