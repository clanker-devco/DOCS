# ClankerAirdrop

The **ClankerAirdrop** extension lets a deployer airdrop a portion of the token supply to recipients listed in a merkle root.

**Historical:** Clanker v4 is closed to new launches. Existing v4 tokens keep trading and claiming fees. Recipients of existing airdrops can still claim.

## How it works

To claim tokens, the recipient must have a leaf in the merkle root. The tokens can be configured with an initial `lockupDuration` and a follow-up `vestingDuration`. The tokens are inaccessible until the `lockupDuration` passes, then vest linearly. The airdrop has a minimum lockup duration of 1 day and no required vesting duration.

Anyone can call the `claim()` function to transfer tokens from the airdrop to the recipient's address.

For example, if a deployer wants to lock the airdropped tokens for 30 days and have all tokens available 60 days after deployment, they would set the `lockupDuration` to 30 days and the `vestingDuration` to 30 days. At 45 days after deployment, half of the airdropped supply would be accessible.

## Extension data

The **ClankerAirdrop** extension data has this form:

```solidity
struct AirdropExtensionData {
    bytes32 merkleRoot; // the merkle root of the airdrop
    uint256 lockupDuration; // the duration of the lockup period
    uint256 vestingDuration; // the duration of the vesting period
}
```

The airdrop expects leaves in the ABI-encoded format `(address recipient, uint256 amount)`. The **OpenZeppelin** MerkleProof library verifies proofs against the merkle root, and a JavaScript package is available on [GitHub](https://github.com/OpenZeppelin/merkle-tree).

{% hint style="warning" %}
This extension doesn't verify on-chain that the merkle root's leaves add up to the total supply of the token. The deployer is responsible for making sure the merkle root is valid. If a recipient is granted tokens in multiple leaves, they can claim the maximum of the granted amounts.
{% endhint %}

## User-facing functions

```solidity
// callable by anyone, transfers the available tokens to the recipient
function claim(address token, address recipient, uint256 allocatedAmount, bytes32[] calldata proof) external;

// helper function to surface the amount available to claim for a user,
// assumes that there exists a proof for the allocated amount
function amountAvailableToClaim(address token, address recipient, uint256 allocatedAmount) external view returns (uint256);
```
