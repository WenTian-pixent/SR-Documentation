# Sumsub Service – Handover Guide

## 1. What is Sumsub?

Sumsub is a 3rd-party service that does **KYC** (Know Your Customer). KYC means checking that a player is a real person. The player shows an ID document and sometimes a face scan.

In our system, Sumsub is used for two things:

1. **Identity check (KYC)** – the player must pass KYC in order to access the deposit/withdrawal system (unless KYC is disabled in brand).
2. **Face scan** – the player proves it is really them before we reset their 2FA (TOTP).

Main code file: `packages/common/services/sumsubService.ts`

---

## 2. Simple Words (Glossary)

| Word                 | Meaning                                                                                                                                                         |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Applicant**        | A player's record inside Sumsub. Its ID is saved in our database as `kycId`.                                                                                    |
| **Level**            | A set of steps Sumsub asks the player to do (for example: ID + phone check). We have two levels: KYC level (standard) and Facial Scan level (applicant action). |
| **Applicant action** | A one-time extra check for an existing applicant. We use it for the face scan.                                                                                  |
| **GREEN / RED**      | GREEN = passed. RED = failed.                                                                                                                                   |
| **externalUserId**   | Our player's `externalPlayerId`. This is how we match a Sumsub applicant to our player.                                                                         |

---

## 3. Sequence Diagram

![sumsub-sequence](./images/sumsub-images/sumsub-sequence.png)

---

## 4. Flows

### 4.1 Normal KYC

1. Frontend calls `POST /player/kycAccessToken` (player must be logged in).
2. Backend checks: brand has KYC enabled, email is verified, mobile exists, player is not already rejected.
3. Backend asks Sumsub for an access token (`generateAccessToken`) using the **KYC level**.
4. Backend returns the token to Frontend to initiate the SDK.
5. At this point, Sumsub will **create** the applicant and sends a webhook (`applicantCreated`).
6. Player completes the steps in the Sumsub SDK screen.
7. Sumsub sends webhooks and update the player's KYC status.

### 4.2 Face Scan (For Resetting 2FA/TOTP)

1. Frontend calls `POST /player/kycAccessToken` with `verifyFace: true`.
2. Backend checks: player already has a `kycId` and is not rejected.
3. Backend creates an **applicant action** (`createApplicantAction`) and then an access token using the **Facial Scan level**.
4. Backend returns the token to initiate the SDK **and** `externalActionId` for later use.
5. Player does the face scan.
6. Sumsub sends a webhook (`applicantActionReviewed`). If GREEN, we save `externalActionId = true` in Redis for a short time (default 5 minutes).
7. Frontend calls the reset TOTP API with that `externalActionId`. Backend checks Redis. If found, the 2FA is reset (`PlayerService.resetTotp`) and the Redis key is deleted.

---

## 5. What Does `SumsubService` do?

| Method                  | Function                                                                  | In used?                         |
| ----------------------- | ------------------------------------------------------------------------- | -------------------------------- |
| `generateAccessToken`   | Make an access token for the SDK                                          | Yes                              |
| `createApplicantAction` | Make a face-scan action                                                   | Yes                              |
| `updateApplicant`       | Change applicant email / phone / language                                 | Yes (when player changes mobile) |
| `resetApplicantStep`    | Resets player's phone verification step. Changes `kycStatus` to `pending` | Yes (when player changes mobile) |
| `createApplicant`       | Create an applicant manually                                              | No (for CMS use if needed)       |
| `getDocumentsInfo`      | List the documents of an applicant                                        | No (for CMS use if needed)       |
| `getDocumentImage`      | Download a document image                                                 | No (for CMS use if needed)       |

> The applicant is normally created by Sumsub itself when the player starts the SDK. Sumsub then sends the `applicantCreated` webhook.

### 5.1 How Requests are Signed

Every request sends 3 headers: `X-App-Token`, `X-App-Access-Ts` (time), and `X-App-Access-Sig` (signature).
The signature is `HMAC-SHA256(timestamp + method + path + body)` using `SUMSUB_API_KEY`. See `SumsubService.headers`.

---

## 6. Webhook

- **Endpoint:** `POST /player/kyc` (player auth not required, in `player.routes.ts`)
- **Security:** Sumsub sends header `x-payload-digest`. We compute HMAC-SHA512 of the **raw body** with `SUMSUB_WEBHOOK_SECRET` and compare (`verifySignature`).
- In order to get the raw body, use `express.json({ verify: (...) => {} })` middleware at the base routes
- We reply success **first**, then process (`handleKyc`). So Sumsub never waits for us.

### 6.1 What `handleKyc` Does

First it finds the player by `externalPlayerId` using `externalUserId` from Sumsub. It stops if the player is not found or the brand has `kycEnabled = false`.

| Webhook type              | Condition                                   | What we do                                                                                                                                                            |
| ------------------------- | ------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `applicantCreated`        | Player has no `kycId` yet                   | Save `kycId = applicantId`. If the player already has a `kycId`, ignore it.                                                                                           |
| `applicantReviewed`       | `completed` + **GREEN**                     | `kycStatus = approved`, `isMobileVerified = true`, `mobileCooldown` = now + 30 days, `kycApprovedAt` = now, set player's `countryCode` only for the 1st KYC approval. |
| `applicantReviewed`       | `completed` + **RED** + reject type `RETRY` | `kycStatus = pending` (player can try again).                                                                                                                         |
| `applicantReviewed`       | `completed` + **RED** + reject type `FINAL` | `kycStatus = rejected`.                                                                                                                                               |
| `applicantActionReviewed` | `completed` + **GREEN**                     | Save face-scan token marker in Redis (face scan passed).                                                                                                              |
| `applicantActionReviewed` | `completed` + **RED**                       | Only log a warning.                                                                                                                                                   |
| `applicantReset`          | Reset applicant status in Sumsub dashboard  | `kycStatus = pending`, `isMobileVerified = false`.                                                                                                                    |

After the database update, we also **delete the player cache in Redis** so the new status shows immediately.

### 6.2 KYC Status Enum

`pending` → `approved` or `rejected` (see `KycStatus`).

---

## 7. Settings (Environment Variables)

Set in the `.env` file. See `.env-sample` and `commonConfig.ts`.

| Variable                           | Meaning                                            | Required at startup? |
| ---------------------------------- | -------------------------------------------------- | -------------------- |
| `SUMSUB_API_HOST`                  | Sumsub API URL                                     | Yes                  |
| `SUMSUB_APP_TOKEN`                 | App token from Sumsub dashboard                    | Yes                  |
| `SUMSUB_API_KEY`                   | Secret key, used to sign SHA256 requests           | Yes                  |
| `SUMSUB_WEBHOOK_SECRET`            | Secret to handshake incoming webhook payload       | Yes                  |
| `SUMSUB_KYC_LEVEL_NAME`            | Level name for KYC                                 | Yes                  |
| `SUMSUB_FACIAL_SCAN_LEVEL_NAME`    | Level name for face scan                           | Yes                  |
| `SUMSUB_KYC_TTL_IN_SECONDS`        | How long the KYC token lives                       | No                   |
| `SUMSUB_KYC_ACTION_TTL_IN_SECONDS` | How long the face-scan token and Redis result live | No                   |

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

## 9. Where Sumsub is Used in the Code

| File                                         | Purpose                                                                     |
| -------------------------------------------- | --------------------------------------------------------------------------- |
| `packages/common/services/sumsubService.ts`  | All Sumsub logic                                                            |
| `packages/common/types/sumsub.types.ts`      | Types and enums                                                             |
| `packages/app/src/routes/player.routes.ts`   | `POST /player/kyc` (webhook) and `POST /player/kycAccessToken`              |
| `packages/app/src/services/playerService.ts` | `generateKycAccessToken`, `resetTotp`, and mobile change (reset phone step) |

---

## 10. Troubleshooting

| Problem                                                           | What to check                                                                                       |
| ----------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Player finished KYC but status is still `pending`                 | Check if the webhook arrived. Look for `[kyc]` logs. Check the webhook log in the Sumsub dashboard. |
| Log: `KYC not enabled for brand`                                  | Turn on `kycEnabled` for the brand.                                                                 |
| Error `kycInvalidConfig`                                          | Level name is empty in `.env`. Get the name from the Sumsub dashboard.                              |
| Face scan passed but TOTP reset fails (`kycInvalidFaceScanToken`) | Token expired (default 5 minutes), wrong `externalActionId`, or the webhook did not arrive.         |
| Player cannot get a token                                         | They need a verified email and a mobile number, and must not be `rejected`.                         |

---

## 11. Things to Know / Known Limits

- A player that is `rejected` (FINAL) cannot get a new token from our API. To allow them again, it must be handled manually (reset the applicant in the Sumsub dashboard).
- Changing the mobile number resets the Phone step in Sumsub and makes `isMobileVerified = false`. After the player passes again, a **30 day cooldown** for changing mobile starts.
- Under the endpoint: `/app/player/kyc`, we reply to the webhook **before** processing. If our processing fails, Sumsub will not know and will not retry. Check the logs and require manual intervention.
- The face-scan Redis key `kyc:face-scan:{externalPlayerId}` is used as a marker that the player has successfully passed the face-scan applicant action.
- Unused methods (`createApplicant`, `getDocumentsInfo`, `getDocumentImage`) can stay for future use in CMS or be removed.

---

## 12. Test Plan

- Make sure the API key environment variable is using the sandbox key.
- Create a webhook that connects to your development domain URL (ex. ngrok).
- In the Sumsub dashboard, select the one of the verification level:
  - Select `Verification links`, enter the player's `externalPlayerId` to run externally without going through the WebSDK.
- Modify the player's parameters in MongoCompass and delete Redis cache for testing.

![sumsub-test-plan](./images/sumsub-images/sumsub-test-plan.png)

---

## 13. Appendix

### 13.1 Links

| Resource             | URL                                                                                                                                                                                                                   |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Main Website         | [Visit Website](https://sumsub.com/)                                                                                                                                                                                  |
| API Documentation    | [View API Docs](https://docs.sumsub.com/reference/about-sumsub-api)                                                                                                                                                   |
| API Sign Requests    | [View API Sign Guide](https://docs.sumsub.com/reference/authentication#sign-requests)                                                                                                                                 |
| WebSDK Documentation | [View WebSDK Docs](https://docs.sumsub.com/docs/about-web-sdk)                                                                                                                                                        |
| SR Postman           | [View SR Postman](https://grey-rocket-454011.postman.co/workspace/StackRoll~6c046d6f-991e-4bf3-9283-9833cf4aad10/folder/34679546-10a192ac-c848-4c09-8ca0-68e052043270?action=share&source=copy-link&creator=36650628) |

---

### 13.2 Dashboard

1. Applicant List ![sumsub-applicant-list](./images/sumsub-images/sumsub-applicant-list.png)
2. To Reset Applicant KYC Status ![sumsub-reset-applicant](./images/sumsub-images/sumsub-reset-applicant.png)
3. Verification Levels ![sumsub-applicant-verification-level](./images/sumsub-images/sumsub-verification-levels.png)
4. Webhook ![sumsub-webhook](./images/sumsub-images/sumsub-webhook.png)
5. Webhook Resend ![sumsub-webhook-resend](./images/sumsub-images/sumsub-webhook-resend.png)
6. App Token ![sumsub-apptoken](./images/sumsub-images/sumsub-apptoken.png)

---

### 13.3 Webhook Payload

```json
// Applicant Created
{
  "applicantId": "6abc830c872e9e034b11667e",
  "inspectionId": "6abc830c872e9e034b11667e",
  "applicantType": "individual",
  "correlationId": "3c5efbbe67d41707ccc64b28d3aa9aec",
  "levelName": "quick-test",
  "sandboxMode": true,
  "externalUserId": "SR00000a",
  "type": "applicantCreated",
  "reviewStatus": "init",
  "createdAt": "2026-09-30 03:33:32+0000",
  "createdAtMs": "2026-09-30 03:33:32.885",
  "clientId": "pixent.net"
}
```

```json
// Approved Applicant
{
  "applicantId": "6abc830c872e9e034b11667e",
  "inspectionId": "6abc830c872e9e034b11667e",
  "applicantType": "individual",
  "correlationId": "c7ef848ae15063e5261dbd453944b39f",
  "levelName": "quick-test",
  "sandboxMode": true,
  "externalUserId": "SR00000a",
  "type": "applicantReviewed",
  "reviewResult": {
    "reviewAnswer": "GREEN"
  },
  "reviewStatus": "completed",
  "createdAt": "2026-09-30 03:35:03+0000",
  "createdAtMs": "2026-09-30 03:35:03.098",
  "clientId": "pixent.net"
}
```

```json
// High Risk Applicant
{
  "applicantId": "6abb8998e1488fb309c1e014",
  "inspectionId": "6abb8998e1488fb309c1e014",
  "applicantType": "individual",
  "correlationId": "8b10d1810f36db12de3dc753cbc01071",
  "levelName": "Test Level",
  "sandboxMode": true,
  "externalUserId": "SR00000A",
  "type": "applicantReviewed",
  "reviewResult": {
    "moderationComment": "We couldn’t verify your profile. If you have any questions, please contact the support email of the company you are verifying for",
    "clientComment": "High risk signals were identified on the profile. Based on the overall risk assessment, the applicant cannot be accepted.",
    "reviewAnswer": "RED",
    "rejectLabels": ["HIGH_RISK"],
    "reviewRejectType": "FINAL",
    "buttonIds": ["highRiskLevel_highRisk", "highRiskLevel"]
  },
  "reviewStatus": "completed",
  "createdAt": "2026-09-30 03:39:11+0000",
  "createdAtMs": "2026-09-30 03:39:11.439",
  "clientId": "pixent.net"
}
```

```json
// Applicant Reset
{
  "applicantId": "6abb8998e1488fb309c1e014",
  "inspectionId": "6abb8998e1488fb309c1e014",
  "applicantType": "individual",
  "correlationId": "9cc0e05d770c06c85f69eeb7ea651b02",
  "levelName": "Test Level",
  "sandboxMode": true,
  "externalUserId": "SR00000A",
  "type": "applicantReset",
  "reviewStatus": "init",
  "createdAt": "2026-09-30 03:31:14+0000",
  "createdAtMs": "2026-09-30 03:31:14.958",
  "clientId": "pixent.net"
}
```