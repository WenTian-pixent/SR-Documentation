# Sumsub Service – Handover Guide

## 1. What is Sumsub?

Sumsub is a 3rd-party company that does **KYC** (Know Your Customer). KYC means checking that a player is a real person. The player shows an ID document and sometimes a face scan.

In our system, Sumsub is used for two things:

1. **Identity check (KYC)** – the player is approved or rejected.
2. **Face scan** – the player proves it is really them before we reset their 2FA (TOTP).

Main code file: [`packages/common/services/sumsubService.ts`](../packages/common/services/sumsubService.ts)

---

## 2. Simple Words (Glossary)

| Word | Meaning |
| --- | --- |
| **Applicant** | A player's record inside Sumsub. Its ID is saved in our database as `kycId`. |
| **Level** | A set of steps Sumsub asks the player to do (for example: ID + phone check). We have two levels: KYC level and Facial Scan level. |
| **Access token** | A short-lived key. The frontend uses it to open the Sumsub verification screen (SDK). |
| **Webhook** | Sumsub calls our server to tell us "the result is ready". |
| **Applicant action** | A one-time extra check for an existing applicant. We use it for the face scan. |
| **GREEN / RED** | GREEN = passed. RED = failed. |
| **externalUserId** | Our player's `externalPlayerId`. This is how we match a Sumsub applicant to our player. |

---

## 3. Big Picture

```text
Frontend                 Our Backend                    Sumsub
   |  POST /player/kycAccessToken  |                        |
   |------------------------------>|  create access token   |
   |                               |----------------------->|
   |<------ token ----------------|<-----------------------|
   |                                                        |
   |  Player uploads ID / face using Sumsub SDK + token     |
   |------------------------------------------------------->|
   |                                                        |
   |                               |  POST /player/kyc      |
   |                               |<---- webhook ----------|
   |                               | check signature        |
   |                               | update player in DB    |
   |                               | send email             |
```

---

## 4. Two Flows

### Flow A – Normal KYC

1. Frontend calls `POST /player/kycAccessToken` (player must be logged in).
2. Backend checks: brand has KYC enabled, email is verified, mobile exists, player is not already rejected.
3. Backend asks Sumsub for an access token (`generateAccessToken`) using the **KYC level**.
4. Player completes the steps in the Sumsub screen.
5. Sumsub sends webhooks. We update the player (see section 6).

### Flow B – Face scan (for resetting 2FA/TOTP)

1. Frontend calls `POST /player/kycAccessToken` with `verifyFace: true`.
2. Backend checks: player already has a `kycId` and is not rejected.
3. Backend creates an **applicant action** (`createApplicantAction`) and then an access token using the **Facial Scan level**.
4. Backend returns the token **and** `externalActionId`.
5. Player does the face scan.
6. Sumsub sends a webhook (`applicantActionReviewed`). If GREEN, we save `externalActionId = true` in Redis for a short time (default 5 minutes).
7. Frontend calls the reset TOTP API with that `externalActionId`. Backend checks Redis. If found, the 2FA is reset (`PlayerService.resetTotp`) and the Redis key is deleted.

---

## 5. API Calls We Make to Sumsub

All calls go through one private method `SumsubService.request`. It adds the security headers for us.

| Method in code | What it does | Used now? |
| --- | --- | --- |
| `generateAccessToken` | Make an access token for the SDK | Yes |
| `createApplicantAction` | Make a face-scan action | Yes |
| `updateApplicant` | Change applicant email / phone / language | Yes (when player changes mobile) |
| `resetApplicantStep` | Ask the player to redo a step (we use the Phone step) | Yes (when player changes mobile) |
| `createApplicant` | Create an applicant manually | No (not called anywhere) |
| `getDocumentsInfo` | List the documents of an applicant | No (not called anywhere) |
| `getDocumentImage` | Download a document image | No (not called anywhere) |

> The applicant is normally created by Sumsub itself when the player starts the SDK. Sumsub then sends the `applicantCreated` webhook.

### How requests are signed

Every request sends 3 headers: `X-App-Token`, `X-App-Access-Ts` (time), and `X-App-Access-Sig` (signature).
The signature is `HMAC-SHA256(timestamp + method + path + body)` using `SUMSUB_API_KEY`. See `SumsubService.headers`.

If Sumsub returns an error, we throw `Sumsub API error: <url> | <status>: <message>`.

---

## 6. Webhook (Sumsub → Us)

- **Endpoint:** `POST /player/kyc` (no login, in [`player.routes.ts`](../packages/app/src/routes/player.routes.ts))
- **Security:** Sumsub sends header `x-payload-digest`. We compute HMAC-SHA512 of the raw body with `SUMSUB_WEBHOOK_SECRET` and compare (`verifySignature`).
  - Header missing → `400`
  - Signature wrong → `401`
- We reply success **first**, then process (`handleKyc`). So Sumsub never waits for us.

### What `handleKyc` does

First it finds the player by `externalUserId`. It stops (and only logs a warning) if the player is not found or the brand has `kycEnabled = false`.

| Webhook type | Condition | What we do |
| --- | --- | --- |
| `applicantCreated` | Player has no `kycId` yet | Save `kycId = applicantId`. If the player already has a `kycId`, ignore it. |
| `applicantReviewed` | `completed` + **GREEN** | `kycStatus = approved`, `isMobileVerified = true`, `mobileCooldown` = now + 30 days. Send **KycApproved** email. |
| `applicantReviewed` | `completed` + **RED** + reject type `RETRY` | `kycStatus = pending` (player can try again). No email. |
| `applicantReviewed` | `completed` + **RED** + reject type `FINAL` | `kycStatus = rejected`. Send **KycRejected** email (with the reason). |
| `applicantActionReviewed` | `completed` + **GREEN** | Save `externalActionId` in Redis (face scan passed). |
| `applicantActionReviewed` | `completed` + **RED** | Only log a warning. |
| `applicantReset` | Status is not already pending | `kycStatus = pending`, `isMobileVerified = false`. |

After the database update, we also **delete the player cache in Redis** so the new status shows immediately.

Good to know:

- The code ignores repeated webhooks (for example: already approved, already pending). This makes it safe if Sumsub sends the same webhook twice.
- Emails are sent without waiting. If email fails, we only log the error. KYC status is still saved.

### KYC status values

`pending` → `approved` or `rejected` (see `KycStatus`).

---

## 7. Configuration (Environment Variables)

Set in the `.env` file. See [`.env-sample`](../packages/common/.env-sample) and [`commonConfig.ts`](../packages/common/config/commonConfig.ts).

| Variable | Meaning | Required at startup? |
| --- | --- | --- |
| `SUMSUB_API_HOST` | Sumsub API URL | Yes |
| `SUMSUB_APP_TOKEN` | App token from Sumsub dashboard | Yes |
| `SUMSUB_API_KEY` | Secret key, used to sign requests | Yes |
| `SUMSUB_WEBHOOK_SECRET` | Secret to check incoming webhooks | Yes |
| `SUMSUB_KYC_LEVEL_NAME` | Level name for normal KYC | Yes |
| `SUMSUB_FACIAL_SCAN_LEVEL_NAME` | Level name for face scan | Yes |
| `SUMSUB_KYC_TTL_IN_SECONDS` | How long the KYC token lives (default `300`) | No |
| `SUMSUB_KYC_ACTION_TTL_IN_SECONDS` | How long the face-scan token and Redis result live (default `300`) | No |

Notes:

- The names must **exactly match** the levels created in the Sumsub dashboard.
- `.env-sample` lists `SUMSUB_WEBHOOK_SECRET` two times. It is a small mistake in the sample file; only one is needed.
- KYC is turned on **per brand** using `kycEnabled` in the brand settings.

---

## 8. Sumsub Dashboard Setup (Checklist)

Please make sure these are set in the Sumsub dashboard:

- [ ] An App Token and Secret Key (API key) are created.
- [ ] The KYC level and Facial Scan level exist, with the same names as in `.env`.
- [ ] A webhook is pointed to `https://<our-api-domain>/player/kyc` (check the real base path of your environment).
- [ ] The webhook secret is the same as `SUMSUB_WEBHOOK_SECRET`.
- [ ] These webhook events are on: `applicantCreated`, `applicantReviewed`, `applicantReset`, `applicantActionReviewed`.

> The account owner/login for the Sumsub dashboard must be handed over separately and securely. Do not write passwords or keys in this file.

---

## 9. Where Sumsub Is Used in the Code

| File | Purpose |
| --- | --- |
| [`packages/common/services/sumsubService.ts`](../packages/common/services/sumsubService.ts) | All Sumsub logic |
| [`packages/common/types/sumsub.types.ts`](../packages/common/types/sumsub.types.ts) | Types and enums (event types, GREEN/RED, etc.) |
| [`packages/common/config/commonConfig.ts`](../packages/common/config/commonConfig.ts) | Reads the env variables |
| [`packages/common/config/validateConfig.ts`](../packages/common/config/validateConfig.ts) | Stops the app if required variables are missing |
| [`packages/app/src/routes/player.routes.ts`](../packages/app/src/routes/player.routes.ts) | `POST /player/kyc` (webhook) and `POST /player/kycAccessToken` |
| [`packages/app/src/services/playerService.ts`](../packages/app/src/services/playerService.ts) | `generateKycAccessToken`, `resetTotp`, and mobile change (reset phone step) |

---

## 10. Troubleshooting

| Problem | What to check |
| --- | --- |
| Player finished KYC but status is still `pending` | Check if the webhook arrived. Look for `[kyc]` logs. Check the webhook log in the Sumsub dashboard. |
| Webhook returns `401 Invalid signature` | `SUMSUB_WEBHOOK_SECRET` is different from the dashboard. Also, the raw body (`req.rawBody`) must not be changed. |
| Log: `Player not found for externalUserId` | The player `externalPlayerId` does not match the Sumsub `externalUserId`. |
| Log: `KYC not enabled for brand` | Turn on `kycEnabled` for the brand. |
| `Sumsub API error ... 401/403` | `SUMSUB_APP_TOKEN` or `SUMSUB_API_KEY` is wrong, or the server clock is wrong (the signature uses time). |
| `Sumsub API error ... 404` on level | Level name in `.env` does not exist in Sumsub. |
| Error `kycInvalidConfig` | Level name is empty in `.env`. |
| Face scan passed but TOTP reset fails (`kycInvalidFaceScanToken`) | Token expired (default 5 minutes), wrong `externalActionId`, or the webhook did not arrive. |
| Player cannot get a token | They need a verified email and a mobile number, and must not be `rejected`. |

---

## 11. Things to Know / Known Limits

- A player that is `rejected` (FINAL) cannot get a new token from our API. To allow them again, it must be handled manually (reset the applicant in the Sumsub dashboard and fix `kycStatus`).
- Changing the mobile number resets the Phone step in Sumsub and makes `isMobileVerified = false`. After the player passes again, a **30-day cooldown** for changing mobile starts.
- We reply to the webhook **before** processing. If our processing fails, Sumsub will not know and will not retry. Check the logs if data looks wrong.
- The face-scan Redis key stores only the latest result per player.
- Unused methods (`createApplicant`, `getDocumentsInfo`, `getDocumentImage`) can stay for future use or be removed.
- There are no automated tests for `SumsubService`. Please test KYC in the Sumsub **sandbox** first (the webhook payload has a `sandboxMode` field).
