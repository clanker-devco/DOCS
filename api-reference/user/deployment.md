# Deployment

Endpoints for deploying tokens and triggering indexing.

### POST `/api/tokens/save-deployed-token/from-ui`

Saves a UI-deployed token and enqueues it for indexing. Auth is optional — unauthenticated requests still trigger indexing but skip the database save. Only a Clanker launch transaction (mined, or sent and not mined yet) is enqueued.

**Authentication:** User Auth (Farcaster / Privy)

**Body Parameters**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `address` | `address` | Yes | — | Token contract address. |
| `tx_hash` | `string` | Yes | — | Deployment transaction hash: 0x and 64 hex digits. |
| `chain_id` | `number` | Yes | — | Chain ID. |

**Response:** Success with token address.

```json
{
  "success": true,
  "tokenAddress": "0x..."
}
```

> Indexing is enqueued with a 6 s delay. Answers 503 with Retry-After: 5 for a hash the node does not have yet or an RPC error, 400 for a transaction that is not a Clanker launch or an unsupported chain, and 429 after 10 requests a minute from one IP address. Over a limit: 429 with `Retry-After` (seconds) and `{ "error", "code": "rate_limited", "retryAfter" }`.

---

### POST `/api/ipfs/upload`

Pins a token image to IPFS for the deploy form and the token metadata editor.

**Authentication:** User Auth (Farcaster / Privy)

**Body Parameters**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `file` | `file` | Yes | — | The image, as multipart/form-data. At most 4 MB; the web form resizes it to 500 × 500 first. |

**Response:** The gateway URL of the pinned image.

```json
{ "url": "https://.../ipfs/bafy..." }
```

> Requires Farcaster or Privy authentication. 50 uploads per person per UTC day and 30 per IP address per hour (429 over either; the daily one waits until the next UTC day). A 503 (`code` `limits_unavailable`) means the daily count could not be checked. Answers 400 for a body that is not multipart form data, no file or an unsupported image, and 413 for a file over 4 MB. Over a limit: 429 with `Retry-After` (seconds) and `{ "error", "code": "rate_limited", "retryAfter" }`.

---

### POST `/api/x-wallet`

The Clanker wallet of an X account, for a reward or creator role on a site form: the wallet Clanker made for the account, or else the wallet the person linked themselves (the wallet a bot launch for that handle pays), made now when the account has none.

**Authentication:** User Auth (Farcaster / Privy)

**Body Parameters**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `handle` | `string` | Yes | — | The X handle, with or without the @. |

**Response:** The wallet address, whether it is a wallet the person linked themselves (`isLinkedWallet`), and the X handle, name, picture, join date and follower count.

```json
{ "address": "0x...", "isLinkedWallet": false, "username": "name", "name": "Name", "pfpUrl": "https://pbs.twimg.com/...", "createdAt": "2021-03-04T05:06:07.000Z", "followers": 1200 }
```

> Requires Farcaster or Privy authentication. 15 lookups and 5 new wallets per sign-in per UTC day, 1,000 lookups and 500 new wallets per UTC day in total, and 10 requests per IP address per minute. Answers 400 for a bad handle (a bot handle is a handle like any other), 404 when X has no such account, X suspended it or does not show it, or its Clanker account has no Ethereum wallet, and 502 when X or Privy cannot be read or the wallet cannot be made. A retry is safe: it finds a wallet that an earlier request made. Each try counts against the lookup cap, except a try that X did not answer (an X rate limit does count); a make that fails or makes no wallet does not count. A 503 (`code` `limits_unavailable`) means a daily count could not be checked. Each other refusal names itself in `code`: `disabled`, `sign_in_required`, `invalid_handle`, `not_found`, `suspended`, `unavailable`, `no_wallet`, `x_unavailable`, `wallet_unavailable` or `make_failed`; the 429 of a daily cap also has `reason` `lookup_cap` or `make_cap`. Over a limit: 429 with `Retry-After` (seconds) and `{ "error", "code": "rate_limited", "retryAfter" }`.

---
