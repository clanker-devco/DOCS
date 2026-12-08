# Clanker (Direct Contract Deployments)

The v3.1 **Clanker** contract deployed a token, created its Uniswap v3 pool and placed single-sided liquidity in one call to `deployToken()`.

Clanker v3.1 is closed to new launches. Existing v3.1 tokens keep trading and claiming fees.

## Deploying a token

Tokens were deployed through the Clanker contract's `deployToken` function:

```solidity
/**
 * Configuration settings for token creation
 */

struct RewardsConfig {
    uint256 creatorReward;
    address creatorAdmin;
    address creatorRewardRecipient;
    address interfaceAdmin;
    address interfaceRewardRecipient;
}

struct TokenConfig {
    string name;
    string symbol;
    bytes32 salt;
    string image;
    string metadata;
    string context;
    uint256 originatingChainId;
}

struct VaultConfig {
    uint8 vaultPercentage;
    uint256 vaultDuration;
}

struct PoolConfig {
    address pairedToken;
    int24 tickIfToken0IsNewToken;
}

struct InitialBuyConfig {
    uint24 pairedTokenPoolFee;
    uint256 pairedTokenSwapAmountOutMinimum;
}

struct DeploymentConfig {
    TokenConfig tokenConfig;
    VaultConfig vaultConfig;
    PoolConfig poolConfig;
    InitialBuyConfig initialBuyConfig;
    RewardsConfig rewardsConfig;
}

function deployToken(DeploymentConfig tokenConfig) external payable {...}
function deployTokenWithCustomTeamRewardRecipient(DeploymentConfig tokenConfig, address teamRewardRecipient) external payable {...}
```

## Rewards configuration

Rewards for tokens deployed through the Clanker contract are split as follows:

* 20% to Clanker.
* Up to 80% to the creator (set with the `creatorReward` parameter).
* The remainder to the interface (can be 0%).

Four addresses must be specified for token deployment:

| Parameter                  | Description                                                                                                                                                                           |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `creatorAdmin`             | Manages the creator's locked token supply, the creator's portion of the trading fee rewards and the token's metadata. Also receives the initial supply purchase (the "creator buy"). |
| `creatorRewardRecipient`   | Initially receives the creator's portion of the trading fee rewards.                                                                                                                  |
| `interfaceAdmin`           | Manages the interface's trading fee rewards.                                                                                                                                          |
| `interfaceRewardRecipient` | Initially receives the interface's portion of the trading fee rewards.                                                                                                                |

## Token configuration

These parameters are required for token creation:

| Parameter            | Description                                                                         |
| -------------------- | ----------------------------------------------------------------------------------- |
| `name`               | Token name.                                                                         |
| `symbol`             | Token symbol.                                                                       |
| `image`              | Token image.                                                                        |
| `metadata`           | Token metadata (`creatorAdmin` can update this).                                    |
| `context`            | Additional token context with information about who deployed the token (immutable). |
| `salt`               | Address salt value that allows token address customization.                         |
| `originatingChainId` | Chain ID where the token's supply is deployed.                                      |

Tokens are deployed with a fixed supply of 100,000,000,000.

## Vault configuration (optional)

You can lock a portion of the token supply in a vault with these parameters:

| Parameter         | Description                                 |
| ----------------- | ------------------------------------------- |
| `vaultDuration`   | Lock duration (minimum 30 days).            |
| `vaultPercentage` | Percentage of supply to lock (maximum 30%). |

The `creatorAdmin` address has administrative control over the locked tokens in the [ClankerVault](clankervault.md) contract.

## Pool configuration

After the token is created, a Uniswap v3 pool with a 1% fee tier is deployed. The remaining non-vaulted token supply is then added as a single-sided liquidity position. Required parameters:

| Parameter                | Description                       |
| ------------------------ | --------------------------------- |
| `tickIfToken0IsNewToken` | Initial token price in the pool.  |
| `pairedToken`            | Token to pair with the new token. |

The liquidity position's NFT is transferred to the [LpLockerv2](lplockerv2.md) contract, where each fee-receiving entity controls who receives their portion of the trading fees.

## Initial swap configuration (optional)

You can make an initial swap (a creator buy) using ETH sent via `msg.value`. For non-WETH paired tokens, the contract first swaps the ETH to the paired token internally (ETH -> pairedToken -> new token). Required parameters:

| Parameter                         | Description                                                               |
| --------------------------------- | ------------------------------------------------------------------------- |
| `msg.value`                       | ETH amount for the swap.                                                  |
| `pairedTokenSwapAmountOutMinimum` | Minimum amount of paired tokens to receive if ETH isn't the paired token. |
| `pairedTokenPoolFee`              | Pool fee for the ETH -> pairedToken swap.                                 |

The `creatorAdmin` address receives the new tokens bought with the ETH sent.
