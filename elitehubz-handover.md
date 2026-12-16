# EliteHubz Service – Handover Guide

## 1. What is EliteHubz?

EliteHubz is a 3rd-party **game aggregator**. EliteHubz gives us games from multiple game providers (ex. JILI, Habanero, BNG).

We use EliteHubz in **two directions**:

| Direction | Who calls who | Purpose |
| --- | --- | --- |
| **Outgoing** | Our server → EliteHubz | Get game list, open a game, get round history |
| **Incoming** | EliteHubz → our server | Authenticate player session token, check balance, bet, win, refund, batch |

Our site uses the **Seamless Wallet** model. This means the player's money stays in **our** system. EliteHubz asks us to add or subtract money every time the player plays.


| File | Purpose |
| --- | --- |
| `packages/common/helpers/functions/elitehubz.ts` | **Outgoing** calls to EliteHubz |
| `packages/gameHub/src/routes/eliteHubzRouter.ts` | **Incoming** calls from EliteHubz (our API endpoints) |
| `packages/gameHub/src/validators/eliteHubzValidator.ts` | Checks the shape of incoming request body |
| `packages/gameHub/src/error/eliteHubzError.ts` | List of response codes we send back |
| `packages/common/types/common.enums.ts` | Provider IDs and `EliteHubzProviders` code map |

---

## 2. Simple Words (Glossary)

| Word | Meaning |
| --- | --- |
| **Provider** | A game company (ex. JILI). In our system each one has an ID. |
| **Aggregator** | A company that brings many providers together. EliteHubz is one. |
| **Seamless Wallet** | Money stays in our system. EliteHubz calls us for every bet and win. |
| **Idempotent / Duplicate** | If EliteHubz sends the same `TransactionId` again, we must **not** charge twice. We return "Duplicate transaction" instead. |
| **AuthToken / SessionToken** | A temporary key that tells us which player is playing. |
| **Site Code** | EliteHubz unique ID for each different currency. It is `E1005` for MYR currency. |

---

## 3. Supported Providers

| Name (`Providers`) | ID | `ProviderCode` |
| --- | --- | --- |
| `JiliEliteHubz` | 16 | `JILI` |
| `HabaneroEliteHubz` | 17 | `HABA` |
| `PocketGamesSoftEliteHubz` | 18 | `PGS` |
| `BngEliteHubz` | 19 | `BNG` |
| `AdvantPlayEliteHubz` | 20 | `ADVP` |

To add a new EliteHubz provider, update these places:

1. `Providers` enum and `EliteHubzProviders` map in `common.enums.ts`.
2. `case` list in `gameProvideFactory.ts`.
3. `isProviderUseCustomToken()` list in `gameProviderBase.ts`.

> Note: In `playerSessionServices.ts`, all EliteHubz providers are treated as `JiliEliteHubz` when we look for a player session. So they all share the same session.

---

## 4. Outgoing Calls (Our Server → EliteHubz)


| Method | What it does |
| --- | --- |
| `getGameList` | Get games by provider. Saves them as `Pending` status. Unknown game types are skipped. |
| `requestGameUrl` | Get the URL to launch game. |
| `getRoundDetails` | Get a URL to show round history. Fails if `Status` is not `0`. |

### 4.1 Game Types

EliteHubz `Type` → our `GameType`: 1 Slots, 2 LiveCasino, 3 Sports, 6 Fishing, 9 Virtual, 10 Lottery, 99 Others.

### 4.2 Languages

English, Chinese (Simplified / Traditional), Thai, Vietnamese, Indonesian, Japanese, Korean. If the language is not in the list, we use English.

### 4.3 Launch Game

| Field | Value |
| --- | --- |
| `Platform` | `1` (Web) |
| `Orientation` | `1` (Horizontal) |
| `AuthToken` | The player's custom token |
| `BackUrl` | The home URL from the request |

### 4.4 Config Credentials

URL, `sn` which is `SiteCode` and `secret` is the api key are loaded from **provider keys** (`ProviderKeysService`) in this path:

```text
external → [currency] → [tier] → { url, sn, secret }
```

### 4.5 How we sign every outgoing request

Every call has these headers: `X-Sign` and `X-Ts`.

1. Flatten the body to `key=value` pairs. Skip empty values.
2. Sort keys A–Z.
3. URL-encode, and make the `%XX` hex **lowercase**.
4. Join with `&`.
5. Add `|` and the timestamp (milliseconds) at the end.
6. Make **HMAC-SHA256** with the tier `secret`, then **Base64**.

This is in `buildApiHeaders`, `signatureSigning` and `toQueryStringFormat`. The lowercase hex rule is easy to break. Be careful if you change it.

---

## 5. Incoming Calls (EliteHubz → Our Server)

### 5.1 Normal endpoints

| Path | What it does |
| --- | --- |
| `POST /auth` | Check `AuthToken`, return player info and balance |
| `POST /balance` | Return balance and session token |
| `POST /refreshtoken` | Same as balance (return a session token) |
| `POST /deduct` | Bet or reserve |
| `POST /win` | Win, or re-settle round |
| `POST /refund` | Cancel, adjust, release reserve, unsettle |
| `POST /complete` | Finish a round |
| `POST /promowin` | Promo money in or out (positive = deposit, negative = withdraw) |
| `POST /wallet` | Direct wallet debit / credit (bet and win in one request) |
| `POST /betnsettle` | Bet and win in one request |
| `POST /reopenround` | Undo a settled round (can restore the previous win) |

### 5.2 Batch endpoints

`/batch/deduct`, `/batch/win`, `/batch/refund`, `/batch/promowin`, `/batch/complete`

One request has many transactions (`Transactions`). Two options control the behavior:

| `ProcessInSequence` | `AllMustSuccess` | What happens |
| --- | --- | --- |
| false | false | All run at the same time. Each one succeeds or fails alone. |
| true | false | Run one by one. Each one succeeds or fails alone. |
| any | true | Run in **one database transaction**. If one fails, **all are rolled back**. |

### 5.3 `Type` values (from EliteHubz)

| Type | Name | Used in |
| --- | --- | --- |
| 1 | Bet | deduct |
| 2 | Win | win |
| 3 | Resettle | win |
| 4 | CancelRound | refund |
| 7 | Gift (free spin bet) | deduct |
| 8 | Adjustment | refund |
| 9 | CancelRoundTransaction | refund |
| 10 | Reserve | deduct |
| 11 | ReleaseReserve | refund |
| 12 | ReserveBet | deduct |
| 15 | WalletDebit | wallet |
| 16 | WalletCredit | wallet |
| 17 | Unsettle | refund |

### 5.4 What `/refund` does for each Type

| Type | Action |
| --- | --- |
| CancelRound | Void the whole round |
| CancelRoundTransaction | Void one transaction |
| Adjustment | Re-settle the round (balance can go negative) |
| ReleaseReserve | Give back the unused reserve |
| Unsettle | Re-settle and take back the previous win (balance can go negative) |

### 5.5 Response format

Every response is **HTTP 200** with this JSON:

```json
{ "Code": 0, "Message": "Success", "Value": {} }
```

For money endpoints, `Value` has: `GameRoundId`, `TransactionId`, `ExternalTransactionId` (our ID), `ProcessAt`, `StartBalance`, `EndBalance`, `CurrentBalance`.

Important rules:

- **Even errors return HTTP 200.** Look at `Code` to know the result.
- Balance is a **string** with 4 decimals (`/auth` uses 8).
- `PlayerCode` is **lowercase** when EliteHubz send it to us, but **uppercase** inside our system.

### 5.6 Response codes

| Code | Meaning |
| --- | --- |
| 0 | Success |
| -1 | Unknown error / one batch item failed |
| 201 | Player not found |
| 202 | Player inactive |
| 203 | Player session expired |
| 206 | User wallet inactive (currency problem) |
| 301 | Insufficient balance |
| 401 | Game round not found |
| 402 | Duplicate round |
| 403 | Game round refunded |
| 501 | Transaction not found |
| 502 | Duplicate transaction |
| 601 | Reserve transaction not found |
| 602 | Duplicate reserve transaction |
| 603 | Reserve transaction refunded |
| 604 | Reserve already released |
| 605 | Insufficient reserved amount |
| 904 | Service maintenance (platform inactive, or bad round state) |
| 905 | Bad parameter (game or provider not found) |
| 907 | Invalid sign |

The error mapping is in the `errorHandler` function at the bottom of `eliteHubzRouter.ts`. Any error that is not mapped goes to **-1 Unknown error** and is logged as `[EliteHubz] Unhandled error:`.

---

## 6. Token Flow

1. When the player opens a game, we create a game session with a **custom token**.
2. We send this token as `AuthToken` to EliteHubz.
3. EliteHubz calls `/auth` with the token. We find the session and return the player info.
4. Later calls use `PlayerCode`. `/balance` and `/refreshtoken` return the current `SessionToken`.

`isProviderUseCustomToken` in `gameProviderBase.ts` decides which providers use this custom token. A new EliteHubz provider **must** be added there.

---

## 7. Known Issues and Things to Watch

1. **`/auth` has hard-coded values.** `Country` is `MY`, and `City` / `Ip` are empty. Because in the QAT test, the full suite profile `VENUS` requires a valid `Country` value. Therefore, hard-coded `MY` because Stackroll doesn't store player country.
2. **Provider game list is limited to 1000** (`PageSize: 1000`, only page 1). If EliteHubz provider has more games, add paging.
3. For development, EliteHubz can only provide `JILI` provider for testing in `dev`. Other providers have to be tested in production environment using the smallest available bet.
4. Confirm EliteHubz has our callback URL: `https://{domain}/gamehub/elitehubz`

---

## 8. Troubleshooting

| Problem | What to check |
| --- | --- |
| Unable to launch game | Search logs for `Error calling provider API: ` |
| EliteHubz says "Invalid sign" on our call | Check `secret`, sort order, lowercase hex in `toQueryStringFormat` |
| Code `-1` | Search logs for `[EliteHubz] Unhandled error:` |
| Code `203` | Token not found. Check `customToken` in `PlayerGameSessionCollection` |
| Batch fails all | Only when `AllMustSuccess = true`. One item failed, so the whole database transaction was rolled back |

---

## 9. Test Plan

- Open the QAT Testing website and load the following test number:
  - `TCKT-20261207104741` - Passed
  - `TCKT-20261119035652` - Failed
- Copy the request body in the website, modify accordingly, then paste and run in Postman
- An alternative method is to establish a Ngrok connection. Inform EliteHubz tech support to change the callback URL.
- In the QAT testing website, configure the setup as follow:
  - Select `Full Suite (JILI)`.
  - Currency `MYR` and amount.
  - Site Code `E1005` for `MYR` currency.
  - Callback URL either the dev domain or your own Ngrok.
  - Prepare 3 unique players launch the JILI game `Chin Shi Huang` (game ID: `JILI_2`)
  - Get the `customToken` in `playerGameSessions` collection, then paste in the 3 input boxes
  - Fill in the API key input box (value is unique to each `SiteCode`)

---

## 10. Appendix

| Resource | URL |
|---|---|
| API Documentation | [View API Docs](https://docs.google.com/document/d/1lrEjsK5tN7cUkBtpIz0TEh9lsk5dsXqt/edit?usp=sharing&ouid=105907684532571793485&rtpof=true&sd=true) |
| QAT Testing | [View Site](https://apitest-suite-staging.thisiscallbackurl.com)

1. QAT Testing ![elitehubz-qat](./images/elitehubz-images/elitehubz-qat.png)