# Public API

These endpoints are publicly accessible and require no authentication.

**Base URL:** `https://www.clanker.world`

## Endpoints

### Tokens

- `GET /api/tokens` — Search and list Clanker tokens with filters, sorting, and cursor-based pagination. The list by launch date (the default order, and `sortBy=deployed-at`) and a text search leave out the tokens of a bulk launch wallet until such a token has $100 of 24-hour volume (a Champagne token is never left out): a wallet that sent 10 or more launches for one admin within 24 hours in the last 7 days. A search by token address, pool or wallet, an `@username` search, and the `fid`, `fids` and `msgSender` filters still return these tokens. `total` and `tokensDeployed` are the estimated count of the listed tokens. The sitemap, `/api/tokens/search/for-goplus` and the bot data views do not use this rule. The list also has tokens of partner launchpads: their `type` is "external" and `launchpad` gives the `id` and `name` of the launchpad. They are not Clanker contracts, so the fee, claim and liquidity routes answer for them as for an unknown token.
- `GET /api/tokens/trending` — Returns the Trending list (the homepage Trending tab), ranked every minute from clanker.world market data. Cached for 15 seconds. The list also has tokens of partner launchpads: their `type` is "external" and `launchpad` gives the `id` and `name` of the launchpad. They are not Clanker contracts, so the fee, claim and liquidity routes answer for them as for an unknown token.
- `GET /api/tokens/ohlcv` — USD OHLCV candles for one token in a pool. The response is this app’s chart contract, read from Codex pool bars.
- `GET /api/tokens/chart-marks` — Buy and sell marks for the token chart. Dev wallets are resolved on the server. The response is this app’s chart contract, not the upstream Codex payload.
- `GET /api/tokens/{address}/market` — A token's market numbers and holder count from its pool_market_data row, mapped as the token lists map them. With the price-now switch on, a token with no trade since its pair token moved shows its last trade price and cap times that move, when its last trade is over an hour old, the market-data job has a price base for the pool, and a pair token price from the last 15 minutes; else the stored values. The token page header polls it every 60 seconds.
- `GET /api/tokens/{address}/trades` — A page of a Clanker token's newest buys and sells in its top pool, newest first, from Codex. The token page's Trades tab reads it.
- `GET /api/tokens/{address}/holders` — A Clanker token's 50 largest wallets from Codex, largest first, with each one's share of the supply. The token page's Holders tab reads it.
- `GET /api/tokens/{address}/comp` — The leaderboard of a partner's trading competition on its token, read from Clanker Analytics (`/api/v1/traders/volume`): the round to show (the live one, else the last one that ended, else the next one) and its top 50 wallets by the USD value of their buys and sells in the token's Clanker pool, with the partner's own wallets left out. A transaction counts for the address whose token balance changes most in it, after the pool's infrastructure (PoolManager, hooks, fee escrow, zero and burn addresses) is removed, so a trade through a router or a smart wallet counts for the wallet itself. The token page's Trading comp tab reads it.
- `GET /api/tokens/{address}/top-traders` — A Clanker token's top 50 wallets over a day, a week or a month, by USD volume, realized profit or realized loss, from Codex, with what each one bought, sold and realized. The token page's Top traders tab reads it.
- `GET /api/tokens/fetch-deployed-by-fid` — Returns tokens deployed by a Farcaster FID.
- `GET /api/tokens/fetch-deployed-by-address` — Returns the tokens a wallet deployed through the v2, v3 and v3.1 factories on Base (read on chain), and the tokens it is the admin of.
- `GET /api/tokens/fetch-by-pool-address` — Returns token data for a single pool address.
- `POST /api/tokens/fetch-by-pool-addresses` — Returns token data for multiple pool addresses (max 100).
- `POST /api/tokens/fetch-by-addresses` — Returns clanker tokens for up to 100 (token address, chain) pairs, e.g. the tokens a wallet holds.
- `GET /api/tokens/search` — Search tokens by query or FIDs. As on `/api/tokens`, a search with no FIDs leaves out the tokens of a bulk launch wallet until such a token has $100 of 24-hour volume. *(deprecated)*
- `GET /api/tokens/estimate-rewards-by-pool-address` — Estimate uncollected rewards for a pool. *(deprecated)*
- `GET /api/tokens/{address}/announcements` — The creator announcements of a V5 token, newest first, from the V5 announcement registry (the factory's `announcementRegistry()`). Other token types return an empty list.

### Fees

- `GET /api/tokens/{address}/fees` — The fees of a token: the fee configuration, each swap with its fees (up to 200) and the totals (for a V4 token, the newest fee payments of its pool), and the claimed and unclaimed amounts of each fee recipient.
- `GET /api/legacy-fees/proof` — The Merkle proof that lets the original creator of one legacy (v0–v3.1) token initialize fee ownership. The proof comes from the fixed creator snapshot.
- `GET /api/get-estimated-uncollected-fees/{address}` — Estimate uncollected fees for a position. *(deprecated)*

### Users

- `GET /api/get-user-by-fid` — Returns a Farcaster profile by FID, read from the public Farcaster node.
- `GET /api/get-multiple-users-by-fid` — Returns Farcaster profiles for up to 25 FIDs, read from the public Farcaster node.
- `GET /api/wallet/{address}/balances` — A page of a wallet's non-zero ERC-20 balances across one or more chains, for the portfolio and send widget.
- `GET /api/wallet/{address}/trades` — A page of a wallet's newest buys and sells of Clanker tokens on every chain the site lists, newest first, from Codex. The creator page's Activity tab reads it.
- `GET /api/wallet/{address}/stats` — Profile numbers for a wallet: the count of tokens that it manages. This is the size of the Managed tab of its creator page in the Verified view: the tokens where the wallet is the admin and the wallet or a launch service (for example the bot) sent the launch, or its V5 creator rights moved to the wallet. A token that another wallet launched with this wallet as admin does not count.
- `GET /api/wallet/{address}/name` — A wallet's primary name: its Basename (primary name on Base) first, then its Ethereum ENS primary name. A name is returned only when its forward record points back at the wallet and it passes ENS normalization.
- `GET /api/wallet/names` — The primary names of up to 50 wallets in one request, by the same rules as /api/wallet/{address}/name.
- `GET /api/wallet/{address}/creator-fees` — Lifetime fees that a wallet earned and claimed as a fee recipient, in USD, from clanker-analytics through the bot's fee lookup, so both give the same figures: v4 fee locker shares and sniper auction payouts, V5 tax shares, v3.1 claims, and refunds from the team Safes, each at the price of its own day. Hidden chains and the tokens that clanker.world hides are left out. Not counted: v0 to v3 creator shares (their claims name no wallet) and fees still inside an older-version pool that nobody collected.
- `GET /api/wallet/{address}/unclaimed-rewards` — Every token that pays a wallet as a fee recipient and still owes it fees, V4 (fee locker) and V5 (fee escrow) together, with the amount waiting in each currency (WETH, USDC or the token itself). From the per-token rows of the clanker-analytics creator fees, the same rows as the bot fee lookup; hidden chains, testnets and the tokens that clanker.world hides are left out. The amounts are worked out from fee events, so they can differ a little from what a claim pays; the token admin page reads the fee contracts and claims.
- `GET /api/wallet/{address}/dividends` — The dividend positions of a wallet: each V5 token that it holds and that pays holder dividends, with the claimable, earned and claimed amounts from the dividend contract. On a chain without a Codex wallet index (Elysium), the first page reads the wallet balance of the 200 newest V5 tokens on the chain. `isIncomplete` is true when a chain read failed or a chain has more V5 tokens than that read covers.

### Creators

- `GET /api/search-creator` — Search creators by exact Farcaster username or FID, Twitter handle, or wallet address. Returns matching tokens with trust status.
- `GET /api/creator-earnings/{tokenAddress}` — Returns creator fee earnings for a token.
- `GET /api/get-clankers-deployed/by-following` — Returns tokens deployed by accounts that a given FID follows.

### Presales

- `GET /api/presales` — Search and list presales with filters and pagination.
- `GET /api/presales/allowlists` — Returns the allowlist for a presale.
- `POST /api/presales/allowlists` — Saved a presale allowlist Merkle tree. Closed. *(deprecated)*
- `GET /api/presales/allowlists/proof` — Returns a Merkle proof for a buyer in a presale allowlist.
- `GET /api/presales/refresh` — Enqueues a presale for re-indexing by transaction hash.

### Airdrops

- `POST /api/tax-airdrops/lists` — Sends the wallet list of a V5 creator airdrop. Before the create transaction confirms, the server queues the list and saves it once the chain holds the airdrop. After the create, the server saves it at once. A list is saved only when the chain holds a creator airdrop with the same ID, token and Merkle root. A repeated send of the same list succeeds. Limits: 30 sends per IP address per hour (429), and 1,000,000 wallets a day for the whole site for saved lists and for queued lists. The saved lists of one funding wallet can use at most 100,000 of those wallets a day. Past the queued cap the answer is `not_queued` and the list is not queued; past a saved cap the list is queued for the next UTC day.
- `GET /api/tax-airdrops/allocations` — Returns the saved wallet list of a V5 creator airdrop. The server saves a list only after the chain holds its root, so the list never changes. Clients build the claim proof from it and must check its root against the chain.
- `GET /api/tax-airdrops/wallet` — Returns the saved V5 creator airdrop lists of one token that hold one wallet, newest first, at most 100.
- `GET /api/airdrops` — Returns airdrop claim amounts for a claimer on a given token.
- `POST /api/airdrops` — Saves an airdrop Merkle tree for a token. The tree must hash to merkleRoot, and merkleRoot must equal the token's airdrop root.
- `GET /api/airdrops/allocations` — Returns all allocations for an airdrop.
- `GET /api/airdrops/claim` — Returns Merkle proofs needed to claim airdrop allocations.

### Market Data

- `GET /api/marketcap` — Returns the market cap for a token calculated from its Uniswap V3 pool.
- `GET /api/quotes` — Returns a swap quote via the spanDEX aggregator. Aggregators do not route Clanker V5 pools, so for a V5 token the route quotes the V5 pool with the Uniswap v4 Quoter and returns a SwapX transaction. A V5 trade pays or receives the native coin (Arc: its USDC token), a stable payment token where a SwapX route exists (Base USDC, BNB Chain USDC and USDT, Monad USDC, Robinhood USDG, X Layer USDC and USDG), or the pool pair when it is not the native coin. Another currency gets 400. When SwapX has no quote, a V5 token falls back to the aggregators with a default slippage of 5%. The route accepts an aggregator quote only when its minimum output is not less than the minimum of the V5 pool route (Uniswap v4 Quoter). Without a V5 pool quote, a V5 token gets 404. On Base a creator buy for a stock-paired V5 token may route through Aero MetaDEX pools as well as the older Aerodrome pools, because the attached creator-buy adapter accepts both.
- `GET /api/metadata/factories` — Returns Clanker factory contract addresses, their chain id (`chainId`) and event selectors. The row of a V5 factory has `events.launched` (the Launched event) instead of `events.tokenCreated`, and `taxPolicy`, the current V5 policy of the factory.

### Deployment

- `POST /api/launches/prepare` — Prepare a V5 launch that the creator's own wallet signs and sends. No API key: the server uploads the image, finds the token address, simulates the launch and returns it as an unsigned call. The creator is the token admin and gets 100% of the creator rewards. There is no creator buy; buy the token after launch.
- `POST /api/tokens/index-by-address` — Index a token by contract address. Looks up the deployment transaction on-chain. Base chain only.
- `POST /api/tokens/save-deployed-token/from-ui/legacy` — Saved a token from the old v3.1 deploy form. Retired. *(deprecated)*

### Market data

- `GET /api/prices` — Current ETH, BTC, BNB, MON, OKB, USDC, USDG and USDT prices in USD from Codex. Charts, the LP simulator, presale market caps and the swap box share this response.
- `GET /api/tax/quote-prices` — The reference prices of the stock price check for V5 trades and creator buys on a Base stock quote: the price of each requested stock (TickDB price times the token multiplier) and the ETH price from Codex. The route reads the snapshot of a cron and never calls TickDB.
- `GET /api/tax/quote-market` — The pair picker data of each V5 catalog quote on a chain: the USD price (Codex for ETH and the crypto quotes, the cron snapshot of the TickDB price times the token multiplier for the stocks), the Codex liquidity, and the on-chain total supply of each stock. The stock price check of a trade does not use this route. The query must be `?chainId=<decimal>`; another parameter or another spelling of the chain ID (for example `0x2105` or `08453`) gets 400 with `Cache-Control: no-store`.
