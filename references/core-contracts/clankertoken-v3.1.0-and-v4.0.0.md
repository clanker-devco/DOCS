# ClankerToken v3.1.0 and v4.0.0

Tokens deployed by the Clanker v3.1 and v4 factories are ERC20s with ERC20Permit, ERC20Votes and ERC20Burnable support.

Each token is deployed with an admin key. The admin can verify the contract, update the image and update the metadata.

## Admin functions

```solidity
// only callable by token's admin
function updateImage(string memory image_) external;

// only callable by token's admin
function updateMetadata(string memory metadata_) external;

// only callable by token's admin
function verify() external;
```

## Superchain compatibility

Clanker tokens are `SuperchainERC20` compatible. A token deployed on one chain can be redeployed on other compatible Superchain chains at the same token address.

The `originatingChainId` parameter decides whether the initial supply is minted. If `originatingChainId` is not the current chain, zero supply is minted and users bridge their tokens over with the Superchain bridge. Tokens can only be minted with supply on the originating chain, and cannot be minted with zero supply on the originating chain.

The factory contract (Clanker) is deployed with Foundry's `CREATE2` support so it has the same address on each chain. This gives the same token addresses on each chain.

See the [Superchain documentation](https://docs.optimism.io/stack/interop/superchain-erc20) for more.

{% hint style="warning" %}
To bridge a token between Superchain-compatible chains, both chains must be in the same Superchain cluster. Before you bridge, check that the Clanker contract is set up on the target chain and that the target chain is in the same cluster.
{% endhint %}

`deployTokenZeroSupply()` deployed a token with zero supply on a chain you wanted to bridge it to. It is no longer available for new launches, because the v3.1 and v4 factories are closed:

```solidity
// Use the same tokenConfig that was used to deploy the token on the
// originating chain, with the `creatorAdmin` as the `tokenAdmin`
function deployTokenZeroSupply(_version_specific_parameters_) external returns (address tokenAddress) {...}
```
