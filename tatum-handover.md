# Tatum Service – Handover Guide

## 1. What is Tatum?

Tatum is a 3rd-party service. We use it to **listen to expired NowPayments deposit address**.

When a player sends crypto to their expired NowPayments deposit address, NowPayments doesn't call our IPN webhook.
To circumvent this, our Tatum webhook will create a deposit transaction which our tech support team requires manual approval to credit into the player's balance. 

We use Tatum for **deposit only**. We do not use it for withdrawal.

Main code file: `packages/common/services/tatumService.ts`

> Tatum works together with NOWPayments (NP). Please read `nowpayments-paymentgateway-handover.md`.

---

## 2. Simple Words (Glossary)

| Word | Meaning |
| --- | --- |
| **Alert** | Watch player's wallet address activity. In our code we call it `alert`. |
| **Chain** | The blockchain, for example Tron, Ethereum, Bitcoin. |
| **Native coin** | The main coin of a chain, for example BTC, ETH, SOL, TRX. |
| **Fungible token** | A token that lives on a chain. We only support **USDT (Tether)**. |
| **Finality** | How sure the chain is about the transaction. We use `confirmed`. |
| **Template** | The webhook payload format config. |
| **NP** | NOWPayments. It gives us the deposit address. |
| **IPN** | NP's webhook. |

---

## 3. Sequence Diagram

![tatum-sequence](./images/tatum-images/tatum-sequence.png)

In short:

1. We get an address from NP.
2. We ask Tatum to watch the address (**create alert**).
3. Player sends crypto.
4. Tatum tells us early. We save a deposit record.
5. Later, NP sends its IPN then we stop the Tatum alert (**delete alert**).
6. If the player doesn't send crypto within **7 days**, NP no longer sends its IPN and future player deposits will only come from Tatum webhook until the player generates a new deposit address in App.

---

## 4. Where is Tatum Used?

| File | Purpose |
| --- | --- |
| `packages/common/services/tatumService.ts` | All Tatum logic |
| `packages/common/types/tatum.types.ts` | Types and enums |
| `packages/app/src/services/depositService.ts` | **Create** alert after the address is made. |
| `packages/payment/src/services/handleDeposit.ts` | Receive `POST /payment/deposit` from Tatum. |
| `packages/payment/src/services/depositIpnService.ts` | **Delete** alert (not needed anymore). |
| `packages/cms/src/services/playerService.ts` | If player deposit address `isNpIpnCalled` is false, player not active → **delete** alerts. Player active again → **create** alerts. |
| `packages/cms/src/routes/tatum.routes.ts` | `GET /tatum/alert/count` – how many alerts we have now (admin only). |

---

## 5. What Does `TatumService` do?

| Method | Function |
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

| Event | Alert action | `isSubscribed` in `CryptoAddressesCollection` |
| --- | --- | --- |
| New address created | Create | `true` |
| Player asks address again, IPN not called, alert missing | Create again | `true` |
| NP IPN received for this address | Delete | `false` |
| Tatum webhook arrives after IPN was called | Delete | `false` |
| Address expired (IPN never called) | Delete, then delete the address | `false` |
| Admin update player status | Create/Delete | `true/false` |

---

## 8. Settings (Environment Variables)

Set in the `.env` file. See `.env-sample` and `commonConfig.ts`.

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

## 13. Test Plan
- Use your own Tatum account API key.
- There is maximum number of 5 saved alerts and 100 alert notifications for the free plan.
- Use the provided APIs saved in Postman for development purposes (use the correct API key).

---

## 14. Appendix

### 14.1 Links

| Resource | URL |
|---|---|
| Main Website | [Visit Website](https://tatum.io/) |
| API Documentation | [View API Docs](https://docs.tatum.io/reference/getting-started) |
| Pricing (Alerts limit) | [View Pricing](https://tatum.io/pricing) |
| SR Postman | [View SR Postman](https://grey-rocket-454011.postman.co/workspace/StackRoll~6c046d6f-991e-4bf3-9283-9833cf4aad10/folder/34679546-5c53782e-425c-4ceb-9488-6b1ec6374457?action=share&source=copy-link&creator=36650628) |

---

### 14.2 Dashboard

1. API Keys ![tatum-apikeys](./images/tatum-images/tatum-apikeys.png)
2. Alerts ![tatum-alerts](./images/tatum-images/tatum-alerts.png)
3. Create Alert ![tatum-create-alert](./images/tatum-images/tatum-create-alert.png)

---

### 14.3 Webhook Payload

```json
// Tron Tether
// Payload with default template
{
  "kind": "token_transfer",
  "blockHash": "00000000051e2a883a92943274f7cbc4ca8eec461b6eab83db883442c9545b8c",
  "blockNumber": 85863048,
  "blockTimestamp": 1788260715000,
  "txId": "ad9821487df8494f930cdaac215d84705ea244a2072069facdb55883069cf6e3",
  "txTimestamp": 1788260711828,
  "from": "TZ4F3fQsKXKVjBJnAkcXtLrtBQzszrtfJ5",
  "to": "TYDhcJd3c9GiwCHUQDb5eM5vtU3H3oZ74w",
  "value": "13",
  "contractAddress": "TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t",
  "currency": "TRON",
  "logIndex": 1,
  "tokenMetadata": {
    "type": "fungible",
    "symbol": "USDT",
    "name": "TetherToken",
    "decimals": 6
  },
  "chain": "tron-mainnet",
  "subscriptionId": "6a96aed98a83967fc3881676",
  "subscriptionType": "INCOMING_FUNGIBLE_TX"
}
```
```json
// Ethereum Tether
// Payload with default template
{
  "kind": "token_transfer",
  "blockHash": "0x044b2ea68a0e7f18c3fd75c13e77eda143448cb9a67b99708a6db50768132ef4",
  "blockNumber": 25793550,
  "blockTimestamp": 1787195411000,
  "txId": "0x8e21d10695907e2405c7352089c21e6d626fc45ef18d859e7bec71c77027b04a",
  "txTimestamp": 1787195411000,
  "from": "0xc1746ef37fb8d2a9e5706b414a0566fd0f158458",
  "to": "0xaa8ba7d4611437141192e7ceced531bc0a133efb",
  "value": "82.455614",
  "contractAddress": "0xdac17f958d2ee523a2206206994597c13d831ec7",
  "currency": "ETH",
  "logIndex": 0,
  "tokenMetadata": {
    "type": "fungible",
    "symbol": "USDT",
    "name": "Tether USD",
    "decimals": 6
  },
  "chain": "ethereum-mainnet",
  "subscriptionId": "6a866fe7f25d230b178b1a70",
  "subscriptionType": "INCOMING_FUNGIBLE_TX"
}
```
```json
// Tron Native
// Payload with default template
{
  "kind": "transfer",
  "blockHash": "00000000051ef1ed024bc144f5c5b3a67ecc7eb65bc066b69f3075e565126208",
  "blockNumber": 85914093,
  "blockTimestamp": 1788413901000,
  "txId": "7284ae6015054bca45304e40b6775ceb00b11adb95c4f2c54df06912d9ebc984",
  "txTimestamp": 1788413893590,
  "from": "TFgkVL1eB3LzYvtCnon5TEiAiUowQVZwf1",
  "to": "TRFDKBJghpLVs3WH7ebwxrML5533333333",
  "value": "2",
  "currency": "TRON",
  "tokenMetadata": {
    "type": "native",
    "symbol": "TRX",
    "name": "Tronix",
    "decimals": 6
  },
  "chain": "tron-mainnet",
  "subscriptionId": "6a9907b01af6511fdf412e89",
  "subscriptionType": "INCOMING_NATIVE_TX"
}
```
```json
// Bitcoin Native
// Payload without template
{
  "currency": "BTC",
  "chain": "bitcoin-mainnet",
  "amount": "3.14673093",
  "address": "bc1qwzrryqr3ja8w7hnja2spmkgfdcgvqwp5swz4af4ngsjecfz0w0pqud7k38",
  "subscriptionId": "6a85c3f63e580bed092701c9",
  "subscriptionType": "INCOMING_NATIVE_TX",
  "blockNumber": 963186,
  "txId": "223507a3527a8c662be7b9d005427759b55ef8c0cad496efd0fea1553ae4f783",
  "mempool": false,
  "timestamp": 1787152659753
}
```
```json
// Solana Native
// Payload without template
{
  "currency": "SOL",
  "chain": "solana-mainnet",
  "amount": "3.043468824",
  "address": "5gUuDFHswKi2QMA1qJHf6FEVhNCrHnyAdfWniMaUUPE4",
  "counterAddresses": [
    "4a9cYDxkfsL9xDT8mhYdxC6Em1bu1gWuh7d3mFQwxUeG",
    "AnppRemLRErjaq6cMRhDLNPssZvzQzDdWhkPFdT4Z55e"
  ],
  "subscriptionId": "6a8591edb236cfd2703a1e5a",
  "subscriptionType": "INCOMING_NATIVE_TX",
  "blockNumber": 440256206,
  "txId": "4sAQJpuFHzez5icgSbzBCsvKKWR6v8cP7XvDkn81hvpVRM8HnkDtwR48iMbciUYtLYSRp6tswyqf8Ry3AqzmtFKX",
  "mempool": false,
  "timestamp": 1787138695261
}
```