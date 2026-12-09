# Deployment

Endpoints for deploying tokens and triggering indexing.

### POST `/api/launches/prepare`

Prepare a V5 launch that the creator's own wallet signs and sends. No API key: the server uploads the image, finds the token address, simulates the launch and returns it as an unsigned call. The creator is the token admin and gets 100% of the creator rewards. There is no creator buy; buy the token after launch.

**Authentication:** Public

**Body Parameters**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `chainId` | `number` | Yes | — | Chain ID of a chain with an open V5 factory (GET /api/metadata/factories). |
| `creator` | `address` | Yes | — | The wallet that sends the launch. It becomes the token admin and the reward recipient. |
| `name` | `string` | Yes | — | Token name, at most 100 characters. |
| `symbol` | `string` | Yes | — | Token symbol without spaces, at most 30 characters. |
| `image` | `string` | No | — | Public https:// image link of at most 1 MB, which the server copies to IPFS, or an ipfs:// link, which is pinned once the launch passes its checks. Send image or imageBase64, not both; with neither the token has no image. |
| `imageBase64` | `string` | No | — | Image as a data URL (data:image/png;base64,...; png, jpeg, webp or gif), at most 1 MB decoded. |
| `description` | `string` | No | — | Token description, at most 1000 characters. |
| `website` | `string` | No | — | Optional https:// link. |
| `x` | `string` | No | — | Optional https:// X profile link. |
| `telegram` | `string` | No | — | Optional https:// link. |
| `farcaster` | `string` | No | — | Optional https:// link. |
| `pairedToken` | `address` | No | — | Quote token. Leave it out (or send the zero address) for the chain's native coin; another address must be an open V5 quote of the chain. Stock pairs are only available on clanker.world. |
| `buyFee` | `number` | No | 1 | Total buy tax in percent, including the protocol fee, within the factory bounds (taxPolicy.taxFeeBounds). |
| `sellFee` | `number` | No | 1 | Total sell tax in percent, as buyFee. |
| `burn` | `number` | No | 0 | Share of the tax after the protocol fee that is burned, 0-100. |
| `dividends` | `number` | No | 0 | Share of the tax after the protocol fee paid to holders, 0-100. burn and dividends together must not exceed 100. |
| `minimumDividendHolding` | `string` | No | 10000 | Whole tokens a holder needs for dividends. Used only when dividends is above 0. |
| `antiSnipeEnabled` | `boolean` | No | true | Turn on the sniper tax at launch. |
| `metadataEditable` | `boolean` | No | true | Let the creator change the image and metadata after launch. |
| `source` | `string` | No | — | Optional label of the calling integration (1 to 32 lowercase letters, digits or dashes), stored as the launch context platform. |

**Response:** calls is one { to, value (hex wei), data } call for an EIP-5792 wallet_sendCalls or a plain transaction on chainId. nativeLaunchFee (wei, decimal string) is the value sent; balance and hasEnoughBalance tell whether the creator can pay it now. expectedAddress is the token address; the call reverts after deadline (Unix seconds, one hour after preparing), so prepare again after that. Invalid input returns 400 with code invalid_request and issues; a closed chain, pair or tax setting returns 400 with code chain_unavailable, pair_unavailable or tax_out_of_bounds; closed launches 409 (launches_closed); an image that cannot be read or uploaded 422 (image_upload_failed); an unavailable chain read 503 (launch_unavailable).

```json
{
  "chainId": 8453,
  "creator": "0x...",
  "expectedAddress": "0x...cccc",
  "token": { "name": "Agent Token", "symbol": "AGENT", "image": "https://.../ipfs/..." },
  "pair": { "address": "0x0000000000000000000000000000000000000000", "symbol": "ETH" },
  "tax": { "buyFee": 1, "sellFee": 1, "burn": 0, "dividends": 0, "antiSnipeEnabled": true },
  "nativeSymbol": "ETH",
  "nativeLaunchFee": "0",
  "balance": "1000000000000000",
  "hasEnoughBalance": true,
  "deadline": 1765300000,
  "calls": [{ "to": "0x...", "value": "0x0", "data": "0x..." }],
  "tokenUrl": "https://www.clanker.world/clanker/0x...cccc"
}
```

> Limits: each creator wallet can prepare 20 launches per UTC day and 2 per minute, each connection 200 per UTC day, and the service 1,000 per UTC day in total. A request with a new image (an https link or imageBase64) also counts against 10 new images per wallet and 500 in total per UTC day. A refused request does not count, unless it had already stored a new image. The service answers 503 with code limits_unavailable when the counters cannot be read. Max duration: 60 s. Over a limit: 429 with `Retry-After` (seconds) and `{ "error", "code": "rate_limited", "retryAfter" }`.

---

### POST `/api/tokens/index-by-address`

Index a token by contract address. Looks up the deployment transaction on-chain. Base chain only.

**Authentication:** Public

**Body Parameters**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `address` | `address` | Yes | — | Token contract address. |
| `chainId` | `number` | No | — | Chain ID (Base only). |

**Response:** Indexing result.

```json
{
  "success": true,
  "address": "0x...",
  "message": "Token indexed successfully",
  "url": "https://clanker.world/clanker/0x..."
}
```

> Rate limited to 5 requests per minute per IP and 1 per hour per address. Over a limit: 429 with `Retry-After` (seconds) and `{ "error", "code": "rate_limited", "retryAfter" }`.

---

### POST `/api/tokens/save-deployed-token/from-ui/legacy`

> **Deprecated**: Retired: the route answers 410 and saves nothing. Use POST /api/tokens/save-deployed-token/from-ui.

Saved a token from the old v3.1 deploy form. Retired.

**Authentication:** Public

**Body Parameters**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `hash` | `string` | Yes | — | Deployment transaction hash. |

---
