# E2E Test Cases — Privacy-Preserving Secure Aggregation

---

## Test Environment Assumptions

- API running at `http://localhost:5149` (or staging base URL)
- Three partners configured: `partnerA`, `partnerB`, `partnerC`
- Client credentials available per `appsettings.json`
- All tests use OAuth 2.0 Client Credentials flow to obtain Bearer tokens
- Test country: `USA`, test month: `2026-05-01`

---

## 1. Authentication

### TC-AUTH-01 — Successful token acquisition
**Given** valid `client_id` and `client_secret` for partnerA  
**When** `POST /auth/token` is called with `grant_type=client_credentials`  
**Then** response is `200 OK` with a JSON body containing `access_token`, `token_type: bearer`, and `expires_in`

### TC-AUTH-02 — Invalid client secret rejected
**Given** valid `client_id` but incorrect `client_secret`  
**When** `POST /auth/token` is called  
**Then** response is `401 Unauthorized`

### TC-AUTH-03 — Unknown client rejected
**Given** a `client_id` that does not exist in configuration  
**When** `POST /auth/token` is called  
**Then** response is `401 Unauthorized`

### TC-AUTH-04 — Missing grant type rejected
**Given** valid credentials but no `grant_type` field  
**When** `POST /auth/token` is called  
**Then** response is `400 Bad Request`

### TC-AUTH-05 — Expired token rejected
**Given** a previously valid token that has passed its `expires_in` window (60 min)  
**When** any protected `/api/` endpoint is called with the expired token  
**Then** response is `401 Unauthorized`

### TC-AUTH-06 — Missing Bearer token rejected
**Given** no `Authorization` header  
**When** any protected `/api/` endpoint is called  
**Then** response is `401 Unauthorized`

### TC-AUTH-07 — Malformed Bearer token rejected
**Given** an `Authorization: Bearer <garbage_string>` header  
**When** any protected `/api/` endpoint is called  
**Then** response is `401 Unauthorized`

---

## 2. Phase 1 — ML-KEM Key Registration

### TC-KEY-01 — Successful key registration
**Given** a valid Bearer token for partnerA and a freshly generated ML-KEM-768 encapsulation key (1184 bytes, base64-encoded)  
**When** `POST /api/keyexchange/register` is called with `{ "producerId": "partnerA", "publicKeyBase64": "<key>" }`  
**Then** response is `200 OK` or `201 Created`

### TC-KEY-02 — All three partners register keys
**Given** valid tokens for partnerA, partnerB, and partnerC  
**When** each partner registers their encapsulation key in sequence  
**Then** `GET /api/keyexchange/status` returns all three partners as registered

### TC-KEY-03 — Retrieve all encapsulation keys
**Given** all three partners have registered keys and a valid Bearer token  
**When** `GET /api/keyexchange/keys` is called  
**Then** response contains three entries, each with a valid 1184-byte base64 encapsulation key

### TC-KEY-04 — Retrieve a specific partner's key
**Given** partnerA has registered their key  
**When** `GET /api/keyexchange/keys/partnerA` is called  
**Then** response contains exactly partnerA's encapsulation key

### TC-KEY-05 — Unknown partner key returns 404
**When** `GET /api/keyexchange/keys/partnerX` is called for a non-existent partner  
**Then** response is `404 Not Found`

### TC-KEY-06 — Registration without token rejected
**When** `POST /api/keyexchange/register` is called without a Bearer token  
**Then** response is `401 Unauthorized`

### TC-KEY-07 — Invalid key size rejected
**Given** a base64 payload that does not decode to exactly 1184 bytes  
**When** `POST /api/keyexchange/register` is called  
**Then** response is `400 Bad Request`

---

## 3. Phase 2 — Ciphertext Relay (Encapsulation)

### TC-CT-01 — PartnerB posts ciphertext for partnerA
**Given** partnerB has fetched partnerA's encapsulation key and run `Encapsulate(pk_A)` locally, producing a 1088-byte ciphertext  
**When** `POST /api/ciphertext` is called with `{ "senderId": "partnerB", "recipientId": "partnerA", "ciphertextBase64": "<ct>" }`  
**Then** response is `200 OK` or `201 Created`

### TC-CT-02 — All required ciphertexts posted (3-partner set)
**Given** partnerB encapsulates for partnerA, partnerC encapsulates for partnerA and partnerB  
**When** all three ciphertexts are posted  
**Then** `GET /api/ciphertext?recipientId=partnerA` returns two ciphertexts (from B and C); `GET /api/ciphertext?recipientId=partnerB` returns one (from C)

### TC-CT-03 — Ciphertext with invalid size rejected
**Given** a base64 payload that does not decode to 1088 bytes  
**When** `POST /api/ciphertext` is called  
**Then** response is `400 Bad Request`

### TC-CT-04 — Ciphertext posted without token rejected
**When** `POST /api/ciphertext` is called without a Bearer token  
**Then** response is `401 Unauthorized`

### TC-CT-05 — PartnerA has no ciphertexts to post (smallest partner)
**Given** the alphabetical ordering convention (smaller partner never encapsulates)  
**When** `GET /api/ciphertext?recipientId=partnerB` is checked after only partnerA has acted  
**Then** no ciphertexts from partnerA are present

---

## 4. Phase 3 — Decapsulation (Local Verification)

> Decapsulation is performed locally by each partner using their private key. These tests verify that the correct ciphertexts are retrievable and that the resulting shared secrets are consistent across both sides of each pair.

### TC-DEC-01 — PartnerA retrieves ciphertexts addressed to it
**Given** ciphertexts from partnerB and partnerC have been posted  
**When** `GET /api/ciphertext?recipientId=partnerA` is called with partnerA's token  
**Then** response contains exactly two ciphertexts: one from partnerB, one from partnerC

### TC-DEC-02 — Shared secret consistency (partnerA ↔ partnerB)
**Given** partnerB ran `Encapsulate(pk_A)` → `(ct_BA, secret_AB)` and posted `ct_BA`  
**And** partnerA ran `Decapsulate(ct_BA, sk_A)` → `secret_AB_recovered`  
**Then** `secret_AB == secret_AB_recovered` (both sides independently compute the same 32-byte secret)

### TC-DEC-03 — Shared secret consistency (partnerA ↔ partnerC)
**Same as TC-DEC-02** but for the partnerC → partnerA pair

### TC-DEC-04 — Shared secret consistency (partnerB ↔ partnerC)
**Same as TC-DEC-02** but for the partnerC → partnerB pair

### TC-DEC-05 — Tampered ciphertext fails decapsulation
**Given** a valid ciphertext with one byte altered  
**When** the partner attempts `Decapsulate(tampered_ct, sk)`  
**Then** decapsulation produces a random/incorrect secret (ML-KEM IND-CCA2 property — it does not throw, but the secret will not match)  
**And** the resulting HMAC noise will be incorrect, causing the aggregate to not equal the true sum

---

## 5. Phase 4 — Masked Metric Submission

### TC-SUB-01 — Successful masked submission by partnerA
**Given** partnerA has computed its masked MAU value using the full noise protocol  
**When** `POST /api/metrics/submit` is called with `{ "producerId": "partnerA", "country": "USA", "month": "2026-05-01", "value": 1230000, "epochId": 1 }`  
**Then** response is `200 OK` or `201 Created`

### TC-SUB-02 — All three partners submit successfully
**Given** partnerA, partnerB, and partnerC each submit their masked values  
**When** all three submissions complete  
**Then** each returns a success response

### TC-SUB-03 — Submission without token rejected
**When** `POST /api/metrics/submit` is called without a Bearer token  
**Then** response is `401 Unauthorized`

### TC-SUB-04 — Duplicate submission for same partner/country/month
**Given** partnerA has already submitted for `USA / 2026-05-01`  
**When** partnerA submits again for the same country and month  
**Then** response is either `409 Conflict` or the submission is idempotently accepted (behaviour should be explicitly defined)

### TC-SUB-05 — Submission for unknown epoch rejected
**When** a submission references an `epochId` that does not exist  
**Then** response is `400 Bad Request` or `404 Not Found`

---

## 6. Aggregation

### TC-AGG-01 — Aggregate unavailable until all partners submit
**Given** only partnerA and partnerB have submitted (partnerC has not)  
**When** `GET /api/metrics/aggregate?country=USA&month=2026-05-01` is called  
**Then** response is either `202 Accepted` (pending) or `404 Not Found` — the aggregate value must not be returned prematurely

### TC-AGG-02 — Correct aggregate after all submissions
**Given** partnerA submits `1,230,000`, partnerB submits `395,000`, partnerC submits `75,000`  
**And** all masked values are derived from the noise protocol with actual values `1,000,000 + 500,000 + 200,000 = 1,700,000`  
**When** `GET /api/metrics/aggregate?country=USA&month=2026-05-01` is called  
**Then** response contains `total: 1700000` — noise has cancelled perfectly

### TC-AGG-03 — Aggregate is exact (noise cancellation verification)
**Given** the same scenario as TC-AGG-02  
**Then** the aggregate must equal exactly `V_A + V_B + V_C` with zero residual noise — any deviation indicates a bug in noise sign assignment or HMAC derivation

### TC-AGG-128-01 — 128-bit values aggregate exactly
**Given** a new epoch (`maskBits: 128`) with three partners  
**And** each partner uploads `42535295865117307932921825928971026432` (2^125) for the same cell  
**Then** the aggregate is exactly `127605887595351923798765477786913079296`, with no int64 truncation

### TC-AGG-128-02 — Values above 2^127 − 1 are rejected
**Given** a 128-bit epoch  
**When** a CSV row has value `170141183460469231731687303715884105728` (2^127)  
**Then** the file check rejects that row as "not a whole number above 0", and `170141183460469231731687303715884105727` is accepted

### TC-AGG-128-03 — Epochs from before 128-bit values keep their totals
**Given** an epoch created before the `Int128SubmissionValues` migration  
**Then** after migrating, its `maskBits` is 64, its aggregates are unchanged, and its CSV check still caps values at `9223372036854775807`

### TC-AGG-04 — Aggregate is not retrievable by unauthenticated caller
**When** `GET /api/metrics/aggregate` is called without a Bearer token  
**Then** response is `401 Unauthorized`

### TC-AGG-05 — Aggregate for non-existent country/month returns 404
**When** `GET /api/metrics/aggregate?country=XYZ&month=2099-01-01` is called  
**Then** response is `404 Not Found`

### TC-AGG-06 — Aggregate for different country is independent
**Given** submissions exist for `USA / 2026-05-01`  
**When** `GET /api/metrics/aggregate?country=GBR&month=2026-05-01` is called  
**Then** response is `404 Not Found` or empty — data from one country does not bleed into another

---

## 7. Registry & Epoch Management

### TC-REG-01 — List active partners
**When** `GET /api/registry/producers` is called with a valid token  
**Then** response lists all registered partners for the current epoch

### TC-REG-02 — Get current epoch info
**When** `GET /api/registry/epoch` is called  
**Then** response includes the current `epochId` and the list of partner IDs in that epoch

### TC-REG-03 — Epoch enforces complete submission set
**Given** the current epoch includes partnerA, partnerB, and partnerC  
**Then** the aggregate must not be returned until all three have submitted (see TC-AGG-01)

---

## 8. Full Happy Path — End-to-End Flow

### TC-E2E-01 — Complete three-partner aggregation cycle

This test executes the full protocol in sequence and validates the final aggregate.

| Step | Action | Expected Result |
|---|---|---|
| 1 | partnerA, B, C each obtain Bearer tokens | Three valid JWTs returned |
| 2 | Each partner generates ML-KEM-768 key pair locally | Key pairs created in memory |
| 3 | Each partner registers encapsulation key | `POST /api/keyexchange/register` → 200 for all three |
| 4 | Confirm all keys registered | `GET /api/keyexchange/status` → all three present |
| 5 | B fetches pk_A; encapsulates → posts ct_BA | `POST /api/ciphertext` → 200 |
| 6 | C fetches pk_A, pk_B; encapsulates → posts ct_CA, ct_CB | `POST /api/ciphertext` → 200 for both |
| 7 | A fetches ct_BA, ct_CA; decapsulates → derives secret_AB, secret_AC locally | Secrets match those held by B and C |
| 8 | B fetches ct_CB; decapsulates → derives secret_BC locally | Secret matches C's copy |
| 9 | Each partner computes masked MAU using HMAC noise | Masked values computed locally |
| 10 | Each partner submits masked MAU | `POST /api/metrics/submit` → 200 for all three |
| 11 | Retrieve aggregate | `GET /api/metrics/aggregate` → `total = 1,700,000` |

**Pass criteria:** The aggregate equals the sum of actual values exactly. No individual value is exposed in any API response at any step.

---

## 9. Security & Negative Cases

### TC-SEC-01 — Aggregator cannot infer individual values from stored data
**Given** the aggregator holds `pk_A, pk_B, pk_C`, `ct_BA, ct_CA, ct_CB`, and masked MAU values  
**Then** no combination of these values allows derivation of any shared secret or individual MAU (verified by design; document as a cryptographic assumption test)

### TC-SEC-02 — Partner cannot submit on behalf of another partner
**Given** partnerA's Bearer token  
**When** `POST /api/metrics/submit` is called with `"producerId": "partnerB"`  
**Then** response is `403 Forbidden` (the API should validate that the token subject matches the producerId)

### TC-SEC-03 — N−1 collusion scenario (informational)
**Given** partnerB and partnerC share their decapsulation keys and all secrets  
**Then** they can compute all noise values involving partnerA and deduce partnerA's actual value from the aggregate — this is an inherent limitation of pairwise noise, not an implementation bug; document as a known limitation

### TC-SEC-04 — Dropout scenario — partner posts ciphertext but does not submit
**Given** partnerC posts ciphertexts in Phase 2 but never submits in Phase 4  
**Then** the aggregate is never returned (all-or-nothing design) and partnerA's noise from the partnerA↔C pair does not cancel — the system should not return a partial or incorrect aggregate

### TC-SEC-05 — Replay attack — reusing a valid token from a previous session
**Given** a captured valid JWT that has not yet expired  
**When** it is replayed to submit a duplicate metric  
**Then** the system either rejects the duplicate (idempotency check) or accepts it idempotently without double-counting

---

## 10. Epoch Cancellation & Recreation

### TC-EPOCH-CANCEL-01 — Admin cancels an epoch
**When** an admin calls `POST /api/admin/epochs/{id}/cancel` with `{"reason": "Key lost"}` on an open epoch  
**Then** response is `200` with `phase: "cancelled"`, `cancelledAt` set and `cancelReason: "Key lost"`; a second call returns `409` with `code: "already-cancelled"`

### TC-EPOCH-CANCEL-02 — Writes to a cancelled epoch are refused
**Given** epoch N is cancelled  
**When** a participant registers or rotates a key, posts a ciphertext, submits Quorum Check rows or submits metrics for epoch N  
**Then** each request returns `409` with `code: "epoch-cancelled"`

### TC-EPOCH-CANCEL-03 — Partners see the cancellation
**Given** epoch N was cancelled less than 30 days ago  
**When** a participant calls `GET /api/registry/epochs`  
**Then** epoch N is listed after active epochs with `phase: "cancelled"`, its reason and `replacedByEpochId`; a non-participant does not see it; the dashboard shows a "Cancelled by admin" badge and a notice instead of the protocol steps

### TC-EPOCH-CANCEL-04 — Admin recreates an epoch
**When** an admin calls `POST /api/admin/epochs/{id}/recreate` on an open or cancelled-but-not-replaced epoch  
**Then** a new epoch is created with the same start month, months and partners, the old epoch is cancelled with `replacedByEpochId` set, and key exchange starts over; recreating it again returns `409` with `code: "already-replaced"`; a closed epoch returns `409` with `code: "epoch-closed"`; recreating a cancelled epoch while another epoch is open returns `409` with `code: "epoch-open"`

### TC-EPOCH-CANCEL-05 — Blocked key recovery points to support
**Given** the key exchange has started and the browser has no private key for the registered key  
**Then** the warning names datapartnership@worldbank.org as a mailto link

### TC-EPOCH-NEXT-01 — Epochs wait for the Quorum Check
**Given** Quorum Check period P is still answering  
**When** an admin calls `POST /api/admin/quorum-periods/{P}/next-epoch`  
**Then** response is `409` with `code: "quorum-incomplete"`; a cancelled period returns `409` with `code: "period-cancelled"`

### TC-EPOCH-NEXT-02 — Quarters are created in order
**Given** period P starting 2027-01 is complete and has no epochs  
**When** the admin creates its next epoch four times, each after the previous one closed  
**Then** the epochs start 2027-01, 2027-04, 2027-07 and 2027-10, each with `monthCount: 3` and P's partners; a fifth call returns `409` with `code: "period-full"`

### TC-EPOCH-NEXT-03 — Only one epoch is open at a time
**Given** an epoch of any usage type is neither closed nor cancelled  
**When** the admin creates the next epoch of any period  
**Then** response is `409` with `code: "epoch-open"` and its `epochId`; after cancelling it, the call succeeds and the cancelled quarter is skipped (redo it with recreate)

### TC-EPOCH-NEXT-04 — 4-month epochs keep their months
**Given** an epoch created before the `QuarterlyEpochs` migration  
**Then** after migrating, its `monthCount` is 4, it still needs 200 rows, and its aggregates are unchanged

## 11. Quorum Check CSV Validation

### TC-QUORUM-CSV-01 — Invalid value is not also reported as missing
**Given** a complete Quorum Check CSV where one row has value `2`  
**Then** only the row error ("value must be 1 … or 0") is shown; no "Missing cells" section and no "required cell(s) not covered" count for that row

### TC-QUORUM-CSV-02 — Single invalid row
**Given** a CSV with only one data row for month M, with value `5`  
**Then** the row error is shown, month M is not reported under "Missing month(s)", and that row's cell is not listed as missing

## 12. Data Upload After the Quorum Check

### TC-QUORUM-SUB-01 — Declined row is rejected
**Given** a partner answered `0` for metric M in the Quorum Check and M met the quorum  
**When** their data CSV contains a row for M  
**Then** that row shows "you declined this metric in the Quorum Check; remove this row (0 is submitted for it automatically)" and the file is not valid

### TC-QUORUM-SUB-02 — Below-quorum row is rejected
**Given** metric M has fewer than 3 participants (e.g. three partners and one leaves M unticked)  
**When** a partner's data CSV contains a row for M  
**Then** the file check shows "N rows are for metrics below the quorum" with the fix "Delete these rows" and the file is not valid

### TC-QUORUM-SUB-03 — CSV without below-quorum cells validates
**Given** a partner's CSV has exactly one row for each cell of the metrics that met the quorum, and no rows for below-quorum metrics  
**Then** the file is valid, the "Valid file" count equals that number of rows, and no below-quorum cells are listed as missing; a missing row is reported as "Found: X of (200 − ignored) combinations"

### TC-QUORUM-SUB-03a — Sample leaves out below-quorum cells
**Given** the Quorum Check is complete and metric M is below the quorum  
**When** the partner clicks "Download sample.csv" on the epoch page  
**Then** the file has no rows for M, has 200 − ignored rows, and passes the file check unchanged

### TC-QUORUM-SUB-04 — Declined cells get automatic zeros
**Given** a valid CSV from a partner who declined metrics that met the quorum  
**When** they click Submit CSV  
**Then** the batch contains the masked CSV rows plus a masked `0` for every declined metric that met the quorum, and no rows for below-quorum metrics

### TC-QUORUM-SUB-05 — API rejects below-quorum cells
**When** a partner calls `POST /api/metrics/submit` or `submit-batch` with a below-quorum cell  
**Then** the response is `400` with `error: "Metric fell below the quorum; do not submit data for it"` and the cell's country, month, indicator and segment

### TC-QUORUM-SUB-06 — Epoch closes without below-quorum cells
**Given** every partner has submitted every cell that met the quorum  
**Then** the epoch closes, and the Admin Panel shows aggregates for those cells only

### TC-QUORUM-SUB-07 — Admin Panel does not list below-quorum cells as missing
**Given** a partner has not finished submitting  
**Then** their missing cells in the Admin Panel exclude below-quorum cells, and the count reads "N of (200 − ignored) missing"

## 13. Single Active Quorum Check

### TC-QUORUM-ACTIVE-01 — Second period is refused while one is answering
**Given** a Quorum Check period of either usage type that is neither cancelled nor complete  
**When** an admin opens another period, of any usage type  
**Then** the API returns 409 with code `period-active`, and the Admin Panel's "Open period" button is disabled with the reason

### TC-QUORUM-ACTIVE-02 — Cancel, then open a new period
**Given** an unfinished period  
**When** the admin cancels it and opens a new one  
**Then** the new period is created, and within one poll (about 5 s) its partners see it on the Quorum page with empty answers and a "A new Quorum Check was opened" notice

### TC-QUORUM-ACTIVE-04 — Cancelling a period cancels its open epoch
**Given** a period whose Quorum Check is complete and whose latest epoch is open  
**When** an admin clicks "Cancel period" on its Step 2 card, enters a reason and confirms (or calls `POST /api/admin/quorum-periods/{id}/cancel` with `{"reason": "..."}`)  
**Then** the period and the open epoch are both cancelled with that reason, closed epochs of the period are unchanged, and creating an epoch in another period is no longer refused with `epoch-open`

### TC-QUORUM-ACTIVE-05 — Cancel controls on the Admin page
**Given** an open epoch in a period  
**When** the admin clicks "Cancel" on its quarter row in Step 2 or in the History epochs table  
**Then** an on-page confirmation with an optional reason appears (no browser dialog); confirming cancels the epoch and its status changes to Cancelled without reloading the page

### TC-QUORUM-ACTIVE-03 — Partners are kept on the Quorum page
**Given** a partner in the active period, before or after submitting their answers  
**When** they open `/`, `/epochs`, `/api` or `/chat`  
**Then** they are redirected to `/quorum`, and the nav shows only "Quorum Check"

### TC-QUORUM-ACTIVE-04 — Everyone is released when the last partner answers
**Given** partners waiting on the Quorum page  
**When** the last partner submits  
**Then** within one poll every partner is taken to Home, the full nav returns, and the admin can open the next period

## 14. Offline Submission (Computer Without Internet)

### TC-OFFLINE-01 — Key file export
**Given** a partner whose key exchange is done and whose Quorum Check is complete, on the epoch page  
**When** they enter a passphrase of at least 12 characters twice and choose "Export key file"  
**Then** `airt-epoch-<id>-key.json` downloads, holding only the epoch id, label and creation time in clear text, plus AES-GCM ciphertext. A shorter or mismatched passphrase keeps the button disabled

### TC-OFFLINE-02 — Offline tool makes no network requests
**Given** `offline-masker.html` downloaded with "Download offline tool"  
**When** it is opened from disk (`file://`) on a computer without network access  
**Then** it loads fully, its Content-Security-Policy blocks all connections, and the browser makes no request other than the file itself

### TC-OFFLINE-03 — Wrong passphrase
**When** the key file is opened in the offline tool with a wrong passphrase  
**Then** "The passphrase is wrong, or the key file is damaged" is shown and no data step opens

### TC-OFFLINE-04 — Same CSV checks as online
**Given** an open key file  
**When** a CSV with errors, or a CSV with rows for metrics below the quorum, is uploaded  
**Then** the tool shows the same file check as the epoch page, and "Save masked file" stays disabled. "Download template.csv" gives every expected row, with 0 filled in for unticked metrics

### TC-OFFLINE-05 — Masked file equals online masking
**Given** a valid CSV in the offline tool  
**When** the partner saves the masked file and submits it on the epoch page  
**Then** every submitted value equals what the epoch page would have sent for the same CSV, `Signature` is `web-ui-offline`, and the aggregate is exact (TC-AGG-03)

### TC-OFFLINE-06 — Masked file is checked before submit
**When** the epoch page gets a masked file for another epoch, another user, another mask width, or a key that is not this browser's current key, or with missing, extra, repeated or out-of-range values  
**Then** "This masked file can't be submitted" lists the reasons, and nothing is sent

### TC-OFFLINE-07 — Failed submit of a masked file
**Given** a valid masked file whose submit fails  
**When** the partner chooses "Submit again"  
**Then** only cells the server does not hold are sent, and the page shows the contribution as submitted

---

*This document was generated by mAI.*
