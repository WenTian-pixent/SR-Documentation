# EliteHubz Service – Handover Guide

## 1. What is EliteHubz?

EliteHubz is a 3rd-party **game aggregator**. One EliteHubz connection gives us games from many game companies (for example JILI, Habanero, BNG).

We use EliteHubz in **two directions**:

| Direction | Who calls who | What for |
| --- | --- | --- |
| **Outgoing** | Our server → EliteHubz | Get game list, open a game, get round history |
| **Incoming** | EliteHubz → our server | Check player, check balance, bet, win, refund (this is the **wallet API**) |

Our site uses the **Seamless Wallet** model. This means the player's money stays in **our** system. EliteHubz asks us to add or remove money every time the player plays.

Main code files:

| File | Purpose |
| --- | --- |
| [`packages/common/helpers/functions/elitehubz.ts`](../packages/common/helpers/functions/elitehubz.ts) | **Outgoing** calls to EliteHubz |
| [`packages/gameHub/src/routes/eliteHubzRouter.ts`](../packages/gameHub/src/routes/eliteHubzRouter.ts) | **Incoming** calls from EliteHubz (our API endpoints) |
| [`packages/gameHub/src/validators/eliteHubzValidator.ts`](../packages/gameHub/src/validators/eliteHubzValidator.ts) | Checks the shape of incoming request body |
| [`packages/gameHub/src/error/eliteHubzError.ts`](../packages/gameHub/src/error/eliteHubzError.ts) | List of response codes we send back |
| [`packages/common/helpers/functions/gameProvideFactory.ts`](../packages/common/helpers/functions/gameProvideFactory.ts) | Picks the `EliteHubz` class for each provider |
| [`packages/common/types/common.enums.ts`](../packages/common/types/common.enums.ts) | Provider IDs and `EliteHubzProviders` code map |

---

## 2. Simple Words (Glossary)

| Word | Meaning |
| --- | --- |
| **Provider** | A game company, for example JILI. In our system each one has a `Providers` ID. |
| **Aggregator** | A company that brings many providers together. EliteHubz is one. |
| **Seamless Wallet** | Money stays in our system. EliteHubz calls us for every bet and win. |
| **Round** | One play of a game (one spin, one hand). Has a `GameRoundId`. |
| **Transaction** | One money movement inside a round. Has a `TransactionId`. |
| **Deduct** | Take money from the player (a bet). |
| **Win** | Give money to the player. |
| **Refund / Cancel** | Cancel a bet or round and return the money. |
| **Reserve** | Hold some money first, then use it little by little. Used by some games. |
| **Idempotent / Duplicate** | If EliteHubz sends the same `TransactionId` again, we must **not** charge twice. We return "Duplicate transaction" instead. |
| **AuthToken / SessionToken** | A temporary key that tells us which player is playing. |
| **Signature** | A secret stamp on each request (`X-Sign`) to prove the sender is real. |
| **Site Code** | Our ID at EliteHubz. It is `E1005` (set in `EliteHubz.siteCode`). |
| **Tier** | A config level (for example live / test settings) under each currency. |

---

## 3. Supported Providers

All of these use the same code. The only difference is the provider ID and the code that EliteHubz sends in `ProviderCode`.

| Our name (`Providers`) | ID | `ProviderCode` |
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

## 4. Big Picture

```text
Player        Our app / API        EliteHubz           Game company
  | open game    |                    |                     |
  |------------->| POST /start ------>|                     |
  |              |<---- game URL -----|                     |
  |<-- URL ------|                    |                     |
  |                                   |                     |
  |---------------- plays game ------------------------------>|
  |              |                    |<---- game events ---|
  |              |<-- /auth, /deduct, /win, ... (wallet) ---|
  |              |--- new balance --->|                     |
```

1. Our server calls EliteHubz to get a **game URL**. We send a token for the player.
2. Player opens the URL and plays.
3. EliteHubz calls **our** endpoints to check the player and change the balance.
4. We always answer with the same JSON shape (see section 6).

---

## 5. Outgoing Calls (Our Server → EliteHubz)

File: `elitehubz.ts`. Class: `EliteHubz`.

| Method | EliteHubz path | What it does |
| --- | --- | --- |
| `getGameList()` | `/api/sm/services/games` | Get games (first 1000). Saves them as `Pending` status. Unknown game types are skipped. |
| `requestGameUrl()` | `/api/sm/services/start` | Get the URL to open a game. Also used for demo mode. |
| `getRoundDetails()` | `/api/sm/services/game-result` | Get a URL to show round history. Fails if `Status` is not `0`. |
| `logout()` | – | **Not done.** It throws "Method not implemented". |

### Game types

EliteHubz `Type` → our `GameType`: 1 Slots, 2 LiveCasino, 3 Sports, 6 Fishing, 9 Virtual, 10 Lottery, 99 Others.

### Languages

English, Chinese (Simplified / Traditional), Thai, Vietnamese, Indonesian, Japanese, Korean. If the language is not in the list, we use English.

### Launch game – fixed values

| Field | Value |
| --- | --- |
| `Platform` | `1` (Web) |
| `Orientation` | `1` (Horizontal) |
| `AuthToken` | The player's custom token |
| `BackUrl` | The home URL from the request |

### Config (secret keys)

URL, `sn` and `secret` are loaded from **provider keys** (`ProviderKeysService`) in this path:

```text
external → [currency] → [tier] → { url, sn, secret }
```

If `sn` is missing, we throw `Provider sync key is missing`. So if a new currency or tier does not work, **check this config first**.

### How we sign every outgoing request

Every call has these headers: `X-Sign` and `X-Ts`.

1. Flatten the body to `key=value` pairs. Skip empty values.
2. Sort keys A–Z.
3. URL-encode, and make the `%XX` hex **lowercase**.
4. Join with `&`.
5. Add `|` and the timestamp (milliseconds) at the end.
6. Make **HMAC-SHA256** with the tier `secret`, then **Base64**.

This is in `buildApiHeaders`, `signatureSigning` and `toQueryStringFormat`. The lowercase hex rule is easy to break. Be careful if you change it.

---

## 6. Incoming Calls (EliteHubz → Our Server)

File: `eliteHubzRouter.ts`. All paths start with `/gamehub/elitehubz`.

### Normal endpoints

| Path | What it does | Main service used |
| --- | --- | --- |
| `POST /auth` | Check `AuthToken`, return player info and balance | `PlayerInfoServices` |
| `POST /balance` | Return balance and session token | `PlayerInfoServices` |
| `POST /refreshtoken` | Same as balance (return a session token) | `PlayerInfoServices` |
| `POST /deduct` | Bet (take money) or reserve money | `BetServices` / `ReserveServices` |
| `POST /win` | Win, or re-settle a round | `WinServices` / `ReSettleServices` |
| `POST /refund` | Cancel, adjust, release reserve, unsettle | See table in 6.2 |
| `POST /complete` | Finish a round, pay the pending win | `CompletePendingWinService` |
| `POST /promowin` | Promo money in or out (positive = deposit, negative = withdraw) | `BonusServices` |
| `POST /wallet` | Direct wallet debit / credit (bet + settle in one step) | `BetNSettleServices` |
| `POST /betnsettle` | Bet and win in one request | `BetNSettleServices` |
| `POST /reopenround` | Undo a settled round (can restore the previous win) | `RollbackServices` |

### Batch endpoints

`/batch/deduct`, `/batch/win`, `/batch/refund`, `/batch/promowin`, `/batch/complete`

One request has many transactions (`Transactions`). Two options control the behavior:

| `ProcessInSequence` | `AllMustSuccess` | What happens |
| --- | --- | --- |
| false | false | All run at the same time. Each one succeeds or fails alone. |
| true | false | Run one by one. Each one succeeds or fails alone. |
| any | true | Run in **one database transaction**. If one fails, **all are rolled back** and we return "One of the transaction failed to complete". |

### 6.1 `Type` values (from EliteHubz)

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

### 6.2 What `/refund` does for each Type

| Type | Action |
| --- | --- |
| CancelRound | Void the whole round |
| CancelRoundTransaction | Void one transaction |
| Adjustment | Re-settle the round (balance can go negative) |
| ReleaseReserve | Give back the unused reserve |
| Unsettle | Re-settle and take back the previous win (balance can go negative) |

### 6.3 Response format

Every response is **HTTP 200** with this JSON:

```json
{ "Code": 0, "Message": "Success", "Value": { } }
```

For money endpoints, `Value` has: `GameRoundId`, `TransactionId`, `ExternalTransactionId` (our ID), `ProcessAt`, `StartBalance`, `EndBalance`, `CurrentBalance`.

Important rules:

- **Even errors return HTTP 200.** Look at `Code` to know the result.
- Balance is a **string** with 4 decimals (`/auth` uses 8).
- `PlayerCode` is **lowercase** when we send it to EliteHubz, but **UPPERCASE** inside our system.
- Same `TransactionId` again → `Code 502` Duplicate, with the same balances. Money is not changed again.

### 6.4 Response codes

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

The error mapping is in the `errorHandler()` function at the bottom of `eliteHubzRouter.ts`. Any error that is not mapped goes to **-1 Unknown error** and is logged as `[EliteHubz] Unhandled error:`.

---

## 7. Token Flow

1. When the player opens a game, we create a game session with a **custom token**.
2. We send this token as `AuthToken` to EliteHubz.
3. EliteHubz calls `/auth` with the token. We find the session and return the player info.
4. Later calls use `PlayerCode`. `/balance` and `/refreshtoken` return the current `SessionToken`.

`isProviderUseCustomToken()` in `gameProviderBase.ts` decides which providers use this custom token. A new provider **must** be added there.

---

## 8. Known Issues and Things to Watch

1. **No incoming signature check.** `EliteHubz` does not override `validateHash()`, so it always returns `true`. We do not check `X-Sign` from EliteHubz. Please ask EliteHubz about their rule and add it (or limit access by IP / network).
2. **`logout()` is not implemented.**
3. **`/auth` has hard-coded values.** `Country` is `MY`, and `City` / `Ip` are empty. The code has a `TODO` about the QAT (VENUS) provider needing the real country code.
4. **Game list is limited to 1000** (`PageSize: 1000`, only page 1). If EliteHubz has more games, add paging.
5. **Outgoing timeout is 5 seconds** (`curlProviderApi`).
6. **Duplicate code in the router.** The balance building and the "duplicate" reply are repeated in many handlers. Be careful to change all places.
7. In `errorHandler()`, there are two `InvalidPlayerError` checks. The second one is never reached, so code `202` (Player inactive) is never sent.

---

## 9. How to Debug

| Problem | Where to look |
| --- | --- |
| Player cannot open game | `Provider sync key is missing`, wrong tier/currency in provider keys, wrong `url` |
| EliteHubz says "Invalid sign" on our call | Check `secret`, sort order, lowercase hex in `toQueryStringFormat` |
| Money is wrong / charged twice | Check `TransactionId` in `GameRoundsCollection`. Check that `enableIdempotency` is on |
| Code `-1` | Search logs for `[EliteHubz] Unhandled error:` |
| Code `203` | Token not found. Check `customToken` in `PlayerGameSessionCollection` |
| Batch fails all | Only when `AllMustSuccess = true`. One item failed, so the whole database transaction was rolled back |
| Game list is empty | Game `Type` is not in `gameTypeMap` (it is skipped on purpose) |

Incoming requests are logged by `requestLogger`. Check these logs first for any EliteHubz problem.

---

## 10. Quick Checklist for the New Owner

- [ ] Get EliteHubz API docs and contact person from the business team.
- [ ] Check provider keys (`external → currency → tier`) for each environment.
- [ ] Confirm EliteHubz has our callback URL: `https://<our-domain>/gamehub/elitehubz/...`
- [ ] Confirm Site Code `E1005` is correct for each environment.
- [ ] Decide what to do about the issues in section 8, especially **#1**.
