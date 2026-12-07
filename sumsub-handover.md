# Sumsub Service – Handover Guide

## 1. What is Sumsub?

Sumsub is a 3rd-party company that does **KYC** (Know Your Customer). KYC means checking that a player is a real person. The player shows an ID document and sometimes a face scan.

In our system, Sumsub is used for two things:

1. **Identity check (KYC)** – the player must pass KYC in order to access the deposit/withdrawal system (unless KYC is disabled in brand).
2. **Face scan** – the player proves it is really them before we reset their 2FA (TOTP).

Main code file: [`packages/common/services/sumsubService.ts`](../packages/common/services/sumsubService.ts)

---

## 2. Simple Words (Glossary)

| Word | Meaning |
| --- | --- |
| **Applicant** | A player's record inside Sumsub. Its ID is saved in our database as `kycId`. |
| **Level** | A set of steps Sumsub asks the player to do (for example: ID + phone check). We have two levels: KYC level (standard) and Facial Scan level (applicant action). |
| **Access token** | A short-lived key. The frontend uses it to open the Sumsub verification screen (SDK). |
| **Webhook** | Sumsub calls our server whenever an event was triggered. |
| **Applicant action** | A one-time extra check for an existing applicant. We use it for the face scan. |
| **GREEN / RED** | GREEN = passed. RED = failed. |
| **externalUserId** | Our player's `externalPlayerId`. This is how we match a Sumsub applicant to our player. |

---

## 3. Sequence Diagram

```text
Frontend                        Backend                  Sumsub
   |  POST /player/kycAccessToken  |                        |
   |------------------------------>|  create access token   |
   |                               |----------------------->|
   |<----------- token ------------|<-----------------------|
   |                                                        |
   |    Player uploads documents/face using Sumsub SDK      |
   |------------------------------------------------------->|
   |                                                        |
   |                               |  POST /player/kyc      |
   |                               |<------ webhook --------|
   |                               | update player in DB    |
```

---

## 4. Flows

### Flow A – Normal KYC

1. Frontend calls `POST /player/kycAccessToken` (player must be logged in).
2. Backend checks: brand has KYC enabled, email is verified, mobile exists, player is not already rejected.
3. Backend asks Sumsub for an access token (`generateAccessToken`) using the **KYC level**.
4. Backend returns the token to Frontend to initiate the SDK.
5. Player completes the steps in the Sumsub SDK screen.
6. Sumsub sends webhooks and update the player's KYC status.

### Flow B – Face scan (for resetting 2FA/TOTP)

1. Frontend calls `POST /player/kycAccessToken` with `verifyFace: true`.
2. Backend checks: player already has a `kycId` and is not rejected.
3. Backend creates an **applicant action** (`createApplicantAction`) and then an access token using the **Facial Scan level**.
4. Backend returns the token to initiate the SDK **and** `externalActionId` for later use.
5. Player does the face scan.
6. Sumsub sends a webhook (`applicantActionReviewed`). If GREEN, we save `externalActionId = true` in Redis for a short time (default 5 minutes).
7. Frontend calls the reset TOTP API with that `externalActionId`. Backend checks Redis. If found, the 2FA is reset (`PlayerService.resetTotp`) and the Redis key is deleted.

---

## 5. API Calls

All calls go through one private method `SumsubService.request`. It adds the security headers for us.

| Method name | Function | In used? |
| --- | --- | --- |
| `generateAccessToken` | Make an access token for the SDK | Yes |
| `createApplicantAction` | Make a face-scan action | Yes |
| `updateApplicant` | Change applicant email / phone / language | Yes (when player changes mobile) |
| `resetApplicantStep` | Ask the player to redo a step (we use the Phone step) | Yes (when player changes mobile) |
| `createApplicant` | Create an applicant manually | No (for CMS use if needed) |
| `getDocumentsInfo` | List the documents of an applicant | No (for CMS use if needed) |
| `getDocumentImage` | Download a document image | No (for CMS use if needed) |

> The applicant is normally created by Sumsub itself when the player starts the SDK. Sumsub then sends the `applicantCreated` webhook.

### How requests are signed

Every request sends 3 headers: `X-App-Token`, `X-App-Access-Ts` (time), and `X-App-Access-Sig` (signature).
The signature is `HMAC-SHA256(timestamp + method + path + body)` using `SUMSUB_API_KEY`. See `SumsubService.headers`.

---

## 6. Webhook

- **Endpoint:** `POST /player/kyc` (player auth not required, in [`player.routes.ts`](../packages/app/src/routes/player.routes.ts))
- **Security:** Sumsub sends header `x-payload-digest`. We compute HMAC-SHA512 of the **raw body** with `SUMSUB_WEBHOOK_SECRET` and compare (`verifySignature`).
- In order to get the raw body, use `express.json({ verify: (...) => {} })` middleware at the base routes
- We reply success **first**, then process (`handleKyc`). So Sumsub never waits for us.

### What `handleKyc` does

First it finds the player by `externalPlayerId` using `externalUserId` from Sumsub. It stops (and only logs a warning) if the player is not found or the brand has `kycEnabled = false`.

| Webhook type | Condition | What we do |
| --- | --- | --- |
| `applicantCreated` | Player has no `kycId` yet | Save `kycId = applicantId`. If the player already has a `kycId`, ignore it. |
| `applicantReviewed` | `completed` + **GREEN** | `kycStatus = approved`, `isMobileVerified = true`, `mobileCooldown` = now + 30 days. |
| `applicantReviewed` | `completed` + **RED** + reject type `RETRY` | `kycStatus = pending` (player can try again). |
| `applicantReviewed` | `completed` + **RED** + reject type `FINAL` | `kycStatus = rejected`. |
| `applicantActionReviewed` | `completed` + **GREEN** | Save face-scan token marker in Redis (face scan passed). |
| `applicantActionReviewed` | `completed` + **RED** | Only log a warning. |
| `applicantReset` | Reset applicant status in Sumsub dashboard | `kycStatus = pending`, `isMobileVerified = false`. |

After the database update, we also **delete the player cache in Redis** so the new status shows immediately.

### KYC status enum

`pending` → `approved` or `rejected` (see `KycStatus`).

---

## 7. Configuration (Environment Variables)

Set in the `.env` file. See [`.env-sample`](../packages/common/.env-sample) and [`commonConfig.ts`](../packages/common/config/commonConfig.ts).

| Variable | Meaning | Required at startup? |
| --- | --- | --- |
| `SUMSUB_API_HOST` | Sumsub API URL | Yes |
| `SUMSUB_APP_TOKEN` | App token from Sumsub dashboard | Yes |
| `SUMSUB_API_KEY` | Secret key, used to sign SHA256 requests | Yes |
| `SUMSUB_WEBHOOK_SECRET` | Secret to handshake incoming webhook payload | Yes |
| `SUMSUB_KYC_LEVEL_NAME` | Level name for KYC | Yes |
| `SUMSUB_FACIAL_SCAN_LEVEL_NAME` | Level name for face scan | Yes |
| `SUMSUB_KYC_TTL_IN_SECONDS` | How long the KYC token lives (default `300`) | No |
| `SUMSUB_KYC_ACTION_TTL_IN_SECONDS` | How long the face-scan token and Redis result live (default `300`) | No |

Notes:

- The names must **exactly match** the levels created in the Sumsub dashboard.
- KYC is turned on **per brand** using `kycEnabled` in the brand settings.

---

## 8. Sumsub Dashboard Setup

Please make sure these are set in the Sumsub dashboard:

- Generate the API key & API token, set in `.env`. If the token has a `sbx:` prefix, it is a sandbox key.
- Create KYC level and Facial Scan level, then set the exact names in `.env`.
  - Under `Phone Verification` step, make sure to tick the option to prevent editing phone number 
- Set the webhook path to App endpoint: `https://{domain}/player/kyc`, the hashing to SHA512, store webhook secret to `.env`.
- These webhook events are on: `applicantCreated`, `applicantReviewed`, `applicantReset`, `applicantActionReviewed`.

---

## 9. Where Sumsub Is Used in the Code

| File | Purpose |
| --- | --- |
| [`packages/common/services/sumsubService.ts`](../packages/common/services/sumsubService.ts) | All Sumsub logic |
| [`packages/common/types/sumsub.types.ts`](../packages/common/types/sumsub.types.ts) | Types and enums (event types, GREEN/RED, etc.) |
| [`packages/app/src/routes/player.routes.ts`](../packages/app/src/routes/player.routes.ts) | `POST /player/kyc` (webhook) and `POST /player/kycAccessToken` |
| [`packages/app/src/services/playerService.ts`](../packages/app/src/services/playerService.ts) | `generateKycAccessToken`, `resetTotp`, and mobile change (reset phone step) |

---

## 10. Troubleshooting

| Problem | What to check |
| --- | --- |
| Player finished KYC but status is still `pending` | Check if the webhook arrived. Look for `[kyc]` logs. Check the webhook log in the Sumsub dashboard. |
| Log: `KYC not enabled for brand` | Turn on `kycEnabled` for the brand. |
| Error `kycInvalidConfig` | Level name is empty in `.env`. Get the name from the Sumsub dashboard. |
| Face scan passed but TOTP reset fails (`kycInvalidFaceScanToken`) | Token expired (default 5 minutes), wrong `externalActionId`, or the webhook did not arrive. |
| Player cannot get a token | They need a verified email and a mobile number, and must not be `rejected`. |

---

## 11. Things to Know / Known Limits

- A player that is `rejected` (FINAL) cannot get a new token from our API. To allow them again, it must be handled manually (reset the applicant in the Sumsub dashboard).
- Changing the mobile number resets the Phone step in Sumsub and makes `isMobileVerified = false`. After the player passes again, a **30-day cooldown** for changing mobile starts.
- Under the endpoint: `/app/player/kyc`, we reply to the webhook **before** processing. If our processing fails, Sumsub will not know and will not retry. Check the logs and require manual intervention.
- The face-scan Redis key `kyc:face-scan:{externalPlayerId}` is used as a marker that the player has successfully passed the face-scan applicant action.
- Unused methods (`createApplicant`, `getDocumentsInfo`, `getDocumentImage`) can stay for future use in CMS or be removed.

---

## 12. Appendix

| Resource | URL |
|---|---|
| Main Website | [Visit Website](https://sumsub.com/) |
| API Documentation | [View API Docs](https://docs.sumsub.com/reference/about-sumsub-api) |
| WebSDK Documentation | [View WebSDK Docs](https://docs.sumsub.com/docs/about-web-sdk)

---

1. Applicant list ![sumsub-applicant-list](./images/sumsub-images/sumsub-applicant-list.png)
2. To reset applicant KYC status ![sumsub-reset-applicant](./images/sumsub-images/sumsub-reset-applicant.png)
3. Verification levels ![sumsub-applicant-verification-level](./images/sumsub-images/sumsub-verification-levels.png)
4. Webhook ![sumsub-webhook](./images/sumsub-images/sumsub-webhook.png)
5. App Token ![sumsub-apptoken](./images/sumsub-images/sumsub-apptoken.png)