# Invoice download fails from Subscription Detail but works from Transaction history

Mobile app, Android and iOS. Reported by one member.

## Summary

For the same member, downloading an invoice works from **Profile → My Subscription → Transaction history**, but fails from **Profile → My Subscription → (a community) → Download Invoice**, with the error:

> Unexpected response from the server.

Both screens end up calling the **same endpoint**, `GET /api/v1/payments/receipts/{id}/download`. The only difference is **where the `{id}` comes from**:

| Screen | Where the id comes from | Works? |
|---|---|---|
| Transaction history | the `invoice.downloadPath` of `GET /api/v1/mobile/transactions` | yes |
| Community Subscription Detail | the `invoice.id` of the community row in `GET /api/v1/auth/mobile/me` | no, for this member |

The app sends nothing else different: same host, same session cookie, same URL shape, same `GET`. So the request that fails is the one built from the `invoice.id` returned by `/me`.

**What is confirmed:** the app calls the same endpoint in both flows. **What is not confirmed:** the root cause. We could not read the failing response body. The most likely causes are listed below for the backend to check.

## What the app does, step by step

### A. Subscription Detail (fails)

1. `GET /api/v1/auth/mobile/me`. Each community row has an `invoice` object (or `null`):

   ```json
   {
     "invoice": {
       "id": "…",
       "number": "FS/2026-27/0184",
       "issuedAt": "2026-10-04T09:30:00.000Z",
       "amount": 1178.82,
       "currency": "INR",
       "downloadUrl": "https://… (signed, short-lived)",
       "fileName": "FS-2026-27-0184.pdf"
     }
   }
   ```

2. On the Download tap the app does **not** use `downloadUrl` (it expires after about 5 minutes). It calls:

   ```
   GET /api/v1/payments/receipts/{invoice.id}/download
   ```

3. It expects `{ "success": true, "data": { "url": "https://…", "fileName": "….pdf" } }`, then downloads the PDF from `url`.

### B. Transaction history (works)

1. `GET /api/v1/mobile/transactions?page=1&pageSize=20`. A paid row has:

   ```json
   "invoice": { "number": "FS/2026-27/0184", "downloadPath": "/api/v1/payments/receipts/a127…/download" }
   ```

2. On the Download tap the app calls `GET {downloadPath}` exactly as returned, then downloads the PDF from `data.url`.

## Why the message is "Unexpected response from the server."

The app shows that text only when the response body is **not a JSON object**, for example an HTML error page, plain text, or an empty body. Every other failure it shows is the `message` field from the backend's JSON envelope, shown word for word.

So for this member, `GET /api/v1/payments/receipts/{invoice.id}/download` is most likely answering with a non-JSON body (for example an HTML 404 or 500 page, or an empty response).

## Please check

1. **Does `invoice.id` from `/auth/mobile/me` equal the receipt id that `/payments/receipts/{id}/download` accepts?** In the transactions API the id inside `downloadPath` is a *receipt* id. If `/me` returns a different identifier (an invoice id, a payment id, or a different record) the receipts route will not find it.
   - Compare, for the affected member, the `invoice.id` in `/auth/mobile/me` with the id inside `downloadPath` in `/mobile/transactions` for the same purchase.
2. **Which purchase does each endpoint describe?** `/me` returns the invoice for the member's **latest purchase**. Check that the receipt record for that purchase exists and belongs to this member.
3. **What does the receipts endpoint return when the id is not found, not allowed, or the file is missing?** It should return the normal JSON envelope (see below), never an HTML page or an empty body.
4. **Server logs** for `GET /api/v1/payments/receipts/*/download` for the affected member around the time of the failure. We can supply the member and the exact time.

## What the app expects from the receipts endpoint

Always the standard envelope, for success **and** for failure:

Success (`200`):

```json
{ "success": true, "data": { "url": "https://…", "fileName": "FS-2026-27-0184.pdf" } }
```

Failure (`404`, `403` or `500`):

```json
{ "success": false, "message": "Invoice not found.", "code": "RECEIPT_NOT_FOUND" }
```

The app shows `message` to the member word for word, so it should be a sentence a member can read. This applies to a non-existent id, a receipt that belongs to someone else, and a receipt whose PDF could not be generated.

## Suggested fix (backend)

- Make the `invoice.id` returned by `GET /api/v1/auth/mobile/me` the same id that `GET /api/v1/payments/receipts/{id}/download` accepts. Alternatively, add a `downloadPath` to the `/me` invoice object, in the same form as the transactions API, and the app will call it as returned.
- Make the receipts endpoint always return the JSON envelope on every failure.

Either change fixes this with no app release. A `downloadPath` in `/me` would need a small app change to use it.

## Reproduce

Replace `<session>` with the member's `mobile_session_id` cookie.

```bash
# 1. the invoice id the Subscription Detail screen uses
curl -s -H "Cookie: mobile_session_id=<session>" \
  https://community.finskool21.in/api/v1/auth/mobile/me

# 2. the path the Transaction history screen uses
curl -s -H "Cookie: mobile_session_id=<session>" \
  "https://community.finskool21.in/api/v1/mobile/transactions?page=1&pageSize=20"

# 3. call the receipts endpoint with each id and compare the responses
curl -i -H "Cookie: mobile_session_id=<session>" \
  https://community.finskool21.in/api/v1/payments/receipts/<invoice.id from /me>/download

curl -i -H "Cookie: mobile_session_id=<session>" \
  https://community.finskool21.in/api/v1/payments/receipts/<id from downloadPath>/download
```

If step 3 returns JSON for the second call and a non-JSON body or an error for the first, the cause is the id mismatch described above.

## Endpoints involved

| Method and path | Role |
|---|---|
| `GET /api/v1/auth/mobile/me` | Community rows with `invoice.id`, `number`, `downloadUrl`, `fileName` |
| `GET /api/v1/mobile/transactions` | Payment rows with `invoice.number` and `invoice.downloadPath` |
| `GET /api/v1/payments/receipts/{id}/download` | Returns `{ url, fileName }`, a signed PDF link that expires after a few minutes |

Base URL: `https://community.finskool21.in`
