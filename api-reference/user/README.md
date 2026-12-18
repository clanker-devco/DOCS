# User API

These endpoints require user authentication via Farcaster JWT or Privy token in the `Authorization` header.

**Base URL:** `https://www.clanker.world`

## Endpoints

### Deployment

- `POST /api/tokens/save-deployed-token/from-ui` — Saves a UI-deployed token and enqueues it for indexing. Auth is optional — unauthenticated requests still trigger indexing but skip the database save. Only a Clanker launch transaction (mined, or sent and not mined yet) is enqueued.
- `POST /api/ipfs/upload` — Pins a token image to IPFS for the deploy form and the token metadata editor.
- `POST /api/x-wallet` — The Clanker wallet of an X account, for a reward or creator role on a site form: the wallet Clanker made for the account, or else the wallet the person linked themselves (the wallet a bot launch for that handle pays), made now when the account has none.
