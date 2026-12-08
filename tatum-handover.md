# Tatum Service – Handover Guide

## 1. What is Tatum?

Tatum is a 3rd-party service. We use it to **listen to expired NowPayments deposit address**.

When a player sends crypto to their expired NowPayments deposit address, NowPayments doesn't call our IPN webhook.
To circumvent this, our Tatum webhook will create a deposit transaction which our tech support team requires manual approval to credit into the player's balance. 

We use Tatum for **deposit only**. We do not use it for withdrawal.

Main code file: [`packages/common/services/tatumService.ts`](../packages/common/services/tatumService.ts)

> Tatum works together with NOWPayments (NP). Please read [nowpayments-paymentgateway-handover.md](./nowpayments-handover.md) too.

---

## 2. Simple Words (Glossary)

| Word | Meaning |
| --- | --- |
| **Alert** | A watch on one wallet address. In Tatum's own words it is called a **subscription**. In our code we call it `alert`. |
| **Chain** | The blockchain, for example Tron, Ethereum, Bitcoin. |
| **Native coin** | The main coin of a chain, for example BTC, ETH, SOL, TRX. |
| **Fungible token** | A token that lives on a chain. We only support **USDT (Tether)**. |
| **Finality** | How sure the chain is about the transaction. We use `confirmed`. |
| **NP** | NOWPayments. It gives us the deposit address. |
| **IPN** | NP's webhook. |

---

## 3. Sequence Diagram

```text
Player       App            Tatum          Blockchain       payment
  | get addr  |                |                |                |
  |---------->| (NP generate deposit address)   |                |
  |           | create alert ->|                |                |
  |<- address-|                |                |                |
  |-------------- sends crypto ---------------->|                |
  |                            |<-- sees it ----|                |
  |                            |------ webhook (POST /deposit) ->|
  |                            |                |  check, save   |
  |                            |                |  deposit txn   |
```

In short:

1. We get an address from NP.
2. We ask Tatum to watch the address (**create alert**).
3. Player sends crypto.
4. Tatum tells us early. We save a deposit record.
5. Later, NP sends its IPN then we stop the Tatum alert (**delete alert**).
6. If the player doesn't send crypto within **7 days**, the player's deposit transaction will only come from Tatum webhook until the player generates a new deposit address in App.

---

## 4. Where is Tatum Used?

| Place | File | What it does |
| --- | --- | --- |
| Generate player deposit address | `packages/app/src/services/depositService.ts` | **Create** alert after the address is made. |
| Webhook | `packages/payment/src/services/handleDeposit.ts` | Receive `POST /payment/deposit` from Tatum. |
| NP IPN | `packages/payment/src/services/depositIpnService.ts` | **Delete** alert (not needed anymore). |
| Admin changes player status | `packages/cms/src/services/playerService.ts` | Player not Active → **delete** alerts. Player Active again → **create** alerts. |
| Admin check | `packages/cms/src/routes/tatum.routes.ts` | `GET /tatum/alert/count` – how many alerts we have now (admin only). |

---

## 5. What Does `TatumService` do?

| Method | What it does |
| --- | --- |
| `getAlerts` | List alerts. Can filter by `address`. Used to identify whether alert already exists. |
| `getAlertCount` | Count all alerts. Used by admin. |
| `createAlert` | Create an alert for one address. If the alert already exists, it does nothing and returns `true`. |
| `deleteAlert` | Delete the alert for one address. If there is no alert, it does nothing and returns `true`. |
| `verifySignature` | Check the webhook signature (HMAC SHA-512, base64). |
| `translateNpCurrencyToAlert` | To translate NP crypto code to Tatum equivalent
| `translateAlertToNpCurrency` | To translate Tatum crypto code to NP equivalent |

### 5.1 Alert Types

| Type | Used for |
| --- | --- |
| `INCOMING_NATIVE_TX` | Native coin (BTC, ETH, SOL, TRX). |
| `INCOMING_FUNGIBLE_TX` | USDT token. |

### 5.2 Supported Coins

| Chain | Native coin | USDT |
| --- | --- | --- |
| Tron (`tron-mainnet`) | Yes (TRX) | Yes |
| BNB Smart Chain (`bsc-mainnet`) | **No** | Yes |
| Ethereum (`ethereum-mainnet`) | Yes (ETH) | **No** |
| Solana (`solana-mainnet`) | Yes (SOL) | **No** |
| Bitcoin (`bitcoin-mainnet`) | Yes (BTC) | **No** |

To add a new coin, you must update **both** `translateNpCurrencyToAlert` and `translateAlertToNpCurrency`.
You must also update `TatumChain` / `TatumCurrency` in `tatum.types.ts`.

### 5.3 Webhook Special Setting

We create an alert with parameters:

- `finality = 'confirmed'`
- `templateId = 'enriched'`

This changes the webhook format.
Only Bitcoin and Solana chain can't assign a template.
Because of this, the webhook data has **two forms**:

| Chain | Address field | Amount field |
| --- | --- | --- |
| Bitcoin, Solana | `address` | `amount` |
| Tron, Ethereum, BNB | `to` | `value` |

The code handles both: `payload.to ?? payload.address` and `payload.value ?? payload.amount`.

---

## 6. Webhook

**Endpoint**: `POST /payment/deposit` (public route)

1. Read the `x-payload-hash` header.
2. Check the signature with `verifySignature`.
3. Get `address`, `txnHash` and `amount` from the payload.
4. If the type is USDT, check the `contractAddress` is a USDT contract we support.
5. If `amount` is zero or less → ignore.
6. Change Tatum coin/chain to NP coin code.
7. Find the address in `crypto_addresses`.
8. If NP IPN was already called for this address and the alert is still on:
   - Delete the Tatum alert.
   - Set `isSubscribed = false`.
   - Stop here (NP will handle this deposit).
9.  Get the minimum deposit for this coin. If the amount is lower → mark the deposit as `failed` (`isBelowMinAmount = true`).
10. Save a record in `DepositTransactionCollection` with status `processing` (or `failed` if below minimum).

---

## 7. Alert Life Cycle

| Event | Alert action | `isSubscribed` in `crypto_addresses` |
| --- | --- | --- |
| New address created | Create | `true` |
| Player asks address again, IPN not called, alert missing | Create again | `true` |
| NP IPN received for this address | Delete | `false` |
| Tatum webhook arrives after IPN was called | Delete | `false` |
| Address expired (IPN never called) | Delete, then delete the address | – |
| Admin sets player to not Active (single or bulk) | Delete | `false` |
| Admin sets player to Active (single or bulk) | Create | `true` |

---

## 8. Settings (Environment Variables)

Set in the `.env` file. See [`.env-sample`](../packages/common/.env-sample) and [`commonConfig.ts`](../packages/common/config/commonConfig.ts).

| Variable | Meaning |
| --- | --- |
| `TATUM_API_KEY` | Our Tatum API key. Sent in header `x-api-key`. |
| `TATUM_API_HOST` | Tatum API URL |
| `TATUM_WEBHOOK_SECRET` | Secret to handshake incoming webhook payload |

### 8.1 How to set the Webhook Secret in Tatum (One Time per Environment)

Run this once to configure Tatum webhook secret to use for the webhook signature handshake:

```bash
curl --request PUT \
     --url https://api.tatum.io/v4/subscription \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --header 'x-api-key: <TATUM_API_KEY>' \
     --data '{ "hmacSecret": "<TATUM_WEBHOOK_SECRET>" }'
```

If the secret in Tatum and in our `.env` is different, **every webhook will fail**.

---

## 9. Things to Know / Be Careful

1. **Tatum webhook doesn't credit to balance.** It only creates a deposit transaction record. Require CMS admin intervention.
2. **Alert limit.** Only a number of alerts can be active per API key. Use `GET /tatum/alert/count` (admin) to check. Either delete existing alerts or purchase another Tatum dedicated API key, best to contact sales team.
3. **Different environments need its own setup.** Each environment (dev, staging, production) needs its own API key and webhook secret.

---

## 10. Troubleshooting

| Problem | What to check |
| --- | --- |
| No webhook comes | Is `PAYMENT_PUBLIC_URL` correct and public? Does the alert exist? (`getAlerts` with the address). Is `isSubscribed` true? Is the player Active? |
| Log: `unsupported fungible token` | The token is not a USDT contract we support (refer to `CryptoSmartContractAddress` enum). |
| Log: `below minimum amount` | Player sent less than the minimum. Record is saved as `failed`. |
| `createAlert failed` in log | Tatum API key / host wrong, or alert limit reached. |

---

## 11. Where Tatum is Used in the Code

| File | Purpose |
| --- | --- |
| `packages/common/services/tatumService.ts` | All Tatum API calls and coin translation. |
| `packages/common/types/tatum.types.ts` | Webhook payload, alert body, enums. |
| `packages/payment/src/routes/base.ts` | Route `POST /payment/deposit` and return raw body. |
| `packages/payment/src/services/handleDeposit.ts` | Webhook handler. |
| `packages/payment/src/services/depositIpnService.ts` | Deletes alert when NP IPN arrives. |
| `packages/app/src/services/depositService.ts` | Creates / deletes alert when address is made or expired. |
| `packages/cms/src/services/playerService.ts` | Creates / deletes alerts when player status changes. |
| `packages/cms/src/routes/tatum.routes.ts` | Admin route for alert count. |

---

## 12. Appendix

| Resource | URL |
|---|---|
| Main Website | [Visit Website](https://tatum.io/) |
| API Documentation | [View API Docs](https://docs.tatum.io/reference/getting-started) |
| Pricing (Alerts limit) | [View Pricing](https://tatum.io/pricing) |

---

1. API Keys ![tatum-apikeys](./images/tatum-images/tatum-apikeys.png)
2. Alerts ![tatum-alerts](./images/tatum-images/tatum-alerts.png)
3. Create Alert ![tatum-create-alert](./images/tatum-images/tatum-create-alert.png)