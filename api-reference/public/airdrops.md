# Airdrops

Endpoints for managing and claiming airdrops.

### POST `/api/tax-airdrops/lists`

Sends the wallet list of a V5 creator airdrop. Before the create transaction confirms, the server queues the list and saves it once the chain holds the airdrop. After the create, the server saves it at once. A list is saved only when the chain holds a creator airdrop with the same ID, token and Merkle root. A repeated send of the same list succeeds. Limits: 30 sends per IP address per hour (429), and 1,000,000 wallets a day for the whole site for saved lists and for queued lists. The saved lists of one funding wallet can use at most 100,000 of those wallets a day. Past the queued cap the answer is `not_queued` and the list is not queued; past a saved cap the list is queued for the next UTC day.

**Authentication:** Public

**Body Parameters**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `chainId` | `number` | Yes | — | Chain ID. Only Base and Robinhood Chain have an airdrop contract. |
| `airdropContract` | `address` | No | — | Configured TaxAirdrop address. The server derives it when absent. |
| `tokenAddress` | `address` | Yes | — | Token address. |
| `airdropId` | `string` | Yes | — | 32-byte airdrop ID. |
| `merkleRoot` | `string` | Yes | — | 32-byte Merkle root. |
| `values` | `array` | Yes | — | At most 20,000 [wallet, amount] pairs. The server builds the Merkle tree and checks it against merkleRoot. |

**Response:** status is saved when the list is saved. queued (HTTP 202): the server saves the list when the airdrop is on the chain, or on the next UTC day when the day's saved-wallet cap is full. The queue stops after its last try, so keep the list and send it again after the create. not_queued (HTTP 202): the airdrop is not on the chain, and the day's queued-wallet cap is full or the queue failed, so send the list again after the create. A list of fewer than 100 wallets counts as 100 toward that cap. Amounts are strings in token base units. Responses are not cached.

```json
{ "status": "saved" }
```

> 400: invalid input, or a list that does not build merkleRoot. 404: unavailable chain. 409: a different contract, or an airdrop on the chain with another token or root, or not by the creator, or a list total above the airdrop amount. 429: rate limit. 500: database failure. 502: chain read failure, or a queue failure after the create. POST requests allow 30 requests per IP per hour. Over a limit: 429 with `Retry-After` (seconds) and `{ "error", "code": "rate_limited", "retryAfter" }`.

---

### GET `/api/tax-airdrops/allocations`

Returns the saved wallet list of a V5 creator airdrop. The server saves a list only after the chain holds its root, so the list never changes. Clients build the claim proof from it and must check its root against the chain.

**Authentication:** Public

**Query Parameters**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `chainId` | `number` | Yes | — | Chain ID. Only Base and Robinhood Chain have an airdrop contract. |
| `tokenAddress` | `address` | Yes | — | Token address, in lowercase. |
| `airdropContract` | `address` | Yes | — | Configured TaxAirdrop address, in lowercase. |
| `airdropId` | `string` | Yes | — | 32-byte airdrop ID, in lowercase. |
| `summary` | `string` | No | — | Use 1 for the root, wallet count and list total only. |

**Response:** Amounts use decimal strings in base units. values holds [wallet, amount] pairs in list order. The CDN caches a 200 response for 1 hour. Errors are not cached.

```json
{ "merkleRoot": "0x...", "walletCount": 1, "totalAmount": "1000000000000000000", "values": [["0x...", "1000000000000000000"]] }
```

> 400: invalid input, an unknown parameter, a value that is not lowercase, or a query that does not send each parameter once, unencoded, in the order listed here. 404: unavailable chain or no saved list. 409: contract conflict. 500: database failure.

---

### GET `/api/tax-airdrops/wallet`

Returns the saved V5 creator airdrop lists of one token that hold one wallet, newest first, at most 100.

**Authentication:** Public

**Query Parameters**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `chainId` | `number` | Yes | — | Chain ID. Only Base and Robinhood Chain have an airdrop contract. |
| `tokenAddress` | `address` | Yes | — | Token address, in lowercase. |
| `airdropContract` | `address` | Yes | — | Configured TaxAirdrop address, in lowercase. |
| `wallet` | `address` | Yes | — | Wallet address, in lowercase. |

**Response:** amount is the allocation of the wallet as a decimal string in base units. proof is the Merkle proof of the wallet and amount, leaf first, for the claim function; check it against the root on the chain before a claim. The CDN can cache a 200 response for 60 seconds. Errors are not cached.

```json
{ "airdrops": [{ "airdropId": "0x...", "amount": "1000000000000000000", "proof": ["0x..."] }] }
```

> 400: invalid input, an unknown parameter, a value that is not lowercase, or a query that does not send each parameter once, unencoded, in the order listed here. 404: unavailable chain. 409: contract conflict. 500: database failure.

---

### GET `/api/airdrops`

Returns airdrop claim amounts for a claimer on a given token.

**Authentication:** Public

**Query Parameters**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `tokenAddress` | `address` | Yes | — | Token contract address. |
| `claimerAddress` | `address` | Yes | — | Claimer wallet address. |

**Response:** Array of claimable amounts in wei.

```json
{
  "claims": ["1000000000000000000"]
}
```

---

### POST `/api/airdrops`

Saves an airdrop Merkle tree for a token. The tree must hash to merkleRoot, and merkleRoot must equal the token's airdrop root.

**Authentication:** Public

**Body Parameters**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `tokenAddress` | `address` | Yes | — | Token contract address. |
| `merkleRoot` | `string` | Yes | — | Hex-encoded Merkle root. |
| `tree` | `object` | Yes | — | MerkleTreeDump object. |
| `enqueue` | `boolean` | No | false | If true, save is enqueued asynchronously. A tree that does not match merkleRoot, or an indexed token without this airdrop root, gets a 400. |
| `delaySeconds` | `number` | No | 10 | Delay before enqueued save executes. |

**Response:** Success confirmation.

```json
{ "success": true }
```

> Rate limited to 30 saves an hour per IP. Over a limit: 429 with `Retry-After` (seconds) and `{ "error", "code": "rate_limited", "retryAfter" }`.

---

### GET `/api/airdrops/allocations`

Returns all allocations for an airdrop.

**Authentication:** Public

**Query Parameters**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `tokenAddress` | `address` | Yes | — | Token contract address. |

**Response:** List of account/amount pairs.

```json
{
  "allocations": [
    { "account": "0x...", "amount": "1000000000000000000" }
  ]
}
```

> Found allocations are cached for 1 hour at the edge (stale for up to a day while it refreshes); an airdrop is saved once and never changes. A 404 (the airdrop is not saved yet, e.g. right after launch) is not cached.

---

### GET `/api/airdrops/claim`

Returns Merkle proofs needed to claim airdrop allocations.

**Authentication:** Public

**Query Parameters**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `tokenAddress` | `address` | Yes | — | Token contract address. |
| `claimerAddress` | `address` | Yes | — | Claimer wallet address. |

**Response:** Array of proofs with their allocation entries.

```json
{
  "proofs": [
    {
      "proof": ["0x..."],
      "entry": { "account": "0x...", "amount": "1000000000000000000" }
    }
  ]
}
```

---
