# v4 Deployments

Clanker v4 tokens charge an LP fee on trades, support optional extensions and use an MEV module to protect the launch. For Clanker v5, see [Token Deployments](../token-deployments.md).

{% hint style="info" %}
Clanker v4 is closed to new launches. Existing v4 tokens keep trading and claiming fees. The v4 factories are deprecated, so this page describes how v4 tokens were launched.
{% endhint %}

## How a v4 token works

<figure><img src="../../.gitbook/assets/token-deployment.png" alt=""><figcaption></figcaption></figure>

The details below describe Clanker v4.0. v4 tokens deployed from the clanker.world form before v5 used v4.1, which replaced the sniper auction with a sniper tax (see [Sniper auction](#sniper-auction)).

### Supply

* Each token is an ERC-20 with a total supply of 100 billion tokens.
* Tokens can't be minted after deployment, so the supply is fixed at 100 billion.
* Holders can burn tokens with the `burn()` function on the token contract.

### Extensions

Up to 90% of the total supply could go to Clanker extensions, which used tokens for something other than pool liquidity:

* **Vault**: lock and vest tokens for a set period (7-day minimum lockup).
* **Creator buy (dev buy)**: spend ETH to buy tokens in the deployment transaction, so the creator made the first purchase from the pool.
* **Airdrop**: send tokens to a list of recipients, who claim them after a set lockup and vesting period (1-day minimum lockup).

### Liquidity

The remaining tokens (up to 100% of the supply if no extensions are used) were split across up to 7 liquidity positions in a Uniswap v4 pool.

### Sniper auction

A v4.0 token opened with a short auction before normal trading started. The auction captured value from MEV bots (trading bots that try to profit from new launches) and sent part of it back to the token's creator.

* Normal trading started after 5 auction rounds (about 22 seconds after deployment), or right after a round with no bidders.
* Normal trading started by block *n+11* at the latest.
* For details, see [ClankerSniperAuctionV0](../../references/core-contracts/v4/mev-modules/clankersniperauctionv0.md).

v4 tokens deployed from the clanker.world form used a sniper tax instead, which fell over the first seconds of trading. See [ClankerMevDescendingFees](../../references/core-contracts/v4/mev-modules/clankermevdescendingfees.md).

## New v4 launches

The v4 factories are deprecated, so new v4 deployments revert. New launches on clanker.world, the API and the bots are v5. Existing v4 tokens keep trading and claiming fees, and are managed from their Admin page.

## Related

* [Creator Rewards & Fees](../creator-rewards-and-fees.md)
* [Managing a Token](../managing-a-token.md)
* [Deployed Contracts](../../references/deployed-contracts.md)
