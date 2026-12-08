# ClankerSniperAuctionV2

**ClankerSniperAuctionV2** is a MEV module that combines the sniper auction of [**ClankerSniperAuctionV0**](clankersniperauctionv0.md) with fee behavior similar to [**ClankerMevDescendingFees**](clankermevdescendingfees.md).

**Historical:** Clanker v4 is closed to new launches. Existing v4 tokens keep trading and claiming fees.

## How it works

Deployers specify a starting LP fee (up to 80%), an ending fee and a time to descend (up to 2 minutes). Clanker's original recommended configuration starts effective fees at 80% and descends to 5% over 30 seconds, after which the pool's normal fee behavior starts. The clanker.world form's default is 80% to 5% over 15 seconds. For the reasoning behind these choices, see the Clanker [v4 sniper activity writeup](https://paragraph.com/@clankerworld/clanker-v4_1-sniper-tech).

All auctioned swaps pay the applied LP fee from `FeeConfig.startingFee`, and the fee descent starts in the block the auction concludes in.

## Initialization

Unlike V0, **ClankerSniperAuctionV2** requires configuration data. The setup matches the **ClankerMevDescendingFees** module:

```solidity
address clankerSniperAuctionV2; // address of the deployed mev module
IClanker.DeploymentConfig memory deploymentConfig;

// setup the mev module data
IClankerMevDescendingFees.FeeConfig memory feeConfig = IClankerMevDescendingFees.FeeConfig({
    startingFee: 666777, // 66%, 80% applied fee
    endingFee: 50000, // 5%
    secondsToDecay: 30 // 30 seconds
});

deploymentConfig.mevModuleConfig.mevModule = address(clankerSniperAuctionV2);
deploymentConfig.mevModuleConfig.mevModuleData = abi.encode(feeConfig);
```

## Sniper interactions

The interface for passing in swap data changed between **ClankerHook** and **ClankerHookV2**. For a swap's `hookData` to reach the MEV module, it must be encoded in the `PoolSwapData` struct:

```solidity
struct PoolSwapData {
    bytes mevModuleSwapData;
    bytes poolExtensionSwapData;
}
```

The new **ClankerSniperUtilV2** example implementation does the expected encoding and works with both versions of the sniper auction.

## Approving `ClankerSniperAuctionV2` to spend WETH

{% hint style="danger" %}
Clanker does not recommend approving `ClankerSniperAuctionV2` to spend WETH unless an auxiliary contract handles the approval and reverts if the bid doesn't win. For example, if an EOA approves the auction contract to spend WETH, anyone can spend that EOA's WETH by passing the EOA's address as the `auctionData` parameter to `ClankerSniperAuctionV0::beforeSwap`. The `ClankerSniperUtilV2` contract shows how to handle this safely.
{% endhint %}
