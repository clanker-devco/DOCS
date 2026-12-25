# Airdrops

The creator of a Clanker v5 token can airdrop the token to a list of wallets after launch. The creator deposits the tokens, and each wallet on the list claims its amount on the token page. Claims can start at a later date, and the tokens can unlock over time.

Airdrops are available for v5 tokens on Base and Robinhood Chain.

## Create an airdrop

Open the token's Admin page and connect the current creator's wallet (see [Managing a Token](managing-a-token.md)). The **Create airdrop** card asks for a CSV file and two numbers:

* The CSV file: one `wallet,amount` row for each wallet. Amounts are in whole tokens, and decimals are allowed. Do not use commas or exponents in an amount. A header row is optional. Rows for the same wallet are added together. A list can have up to 20,000 wallets.
* **Lockup days**: the time until claims start. The default is 1 day. Use 0 to let wallets claim at once, or use 0.01 days or more. The maximum is 3,650 days.
* **Vesting days**: the time over which the tokens unlock after claims start. The default is 0, which unlocks all tokens when claims start. The maximum is 3,650 days.

```csv
wallet,amount
0x1111111111111111111111111111111111111111,1000
0x2222222222222222222222222222222222222222,250.5
```

The card shows the number of wallets, the total, the total as a percent of the supply, and the dates. The deposit is the list total, and your wallet must hold all of it. After the airdrop, anyone can see the wallets and amounts of the list on the token page.

Select **Create airdrop**. Your wallet asks you to approve the tokens if needed, and then to confirm the airdrop. When the airdrop is on chain, the site saves the wallet list, and the wallets can claim on the token page.

Keep the original CSV file until the wallets can claim:

* If the site cannot save the list at once, it tries again later, and again when you open the Admin page.
* The site saves a limited number of wallets each UTC day. Above the limit, a list can wait for a later day.
* Until the site saves the list, no wallet can claim on clanker.world. Anyone with the original file can upload it on the token page (see [Claim an airdrop](#claim-an-airdrop)).

If you leave the page before the airdrop is on chain, the card shows the **Unfinished airdrop** when you come back with the same wallet in the same browser. Select **Continue** to finish it. The card does not start a new airdrop until the list of the previous one is saved.

### Rows that the card refuses

The card names each row that it cannot pay, for example an invalid address, an amount of zero, an amount with more decimals than the token has, or the token's own address. Fix or remove these rows and upload the file again.

When you select **Create airdrop**, the card also checks the list for other addresses that cannot receive an airdrop, such as the vault of another airdrop. It refuses a list that has one.

{% hint style="warning" %}
A list made from a holder export can include the Uniswap pool manager and other launch contracts of the token. Remove those rows. Tokens sent to them do not reach a holder.
{% endhint %}

## Dates

| Date         | When                                               |
| ------------ | -------------------------------------------------- |
| Claims start | When the lockup ends. With a lockup of 0, at once. |
| Fully vested | The vesting days after claims start.               |
| Claims end   | 90 days after the tokens are fully vested.         |

The tokens unlock at a constant rate during the vesting. For example, halfway through the vesting, each wallet can claim half of its amount.

## Example

A creator airdrops 1,000 tokens to a wallet with a lockup of 7 days and a vesting of 30 days.

| Day    | What the wallet can claim in total            |
| ------ | --------------------------------------------- |
| 0 to 7 | Nothing. The lockup has not ended.            |
| 22     | 500 tokens: 15 of the 30 vesting days passed. |
| 37     | 1,000 tokens: fully vested.                   |
| 127    | Nothing more. Claims end.                     |

## Claim an airdrop

The token page shows an **Airdrops** card when the token's creator made an airdrop. Connect your wallet:

* **Yours** shows your amount and what you can claim now, or the date when your tokens unlock.
* **Claim** claims all your open airdrops of the token, up to 20 in one transaction. Claim again for the rest.

The card also lists each airdrop of the token with its dates and its **Wallet list**.

Claim before the claim end. After it, a wallet cannot claim its unclaimed tokens.

A wallet can claim on clanker.world only after the site saves the wallet list. If an airdrop has no saved list, anyone with the original CSV file can upload it in the **Airdrops** card. The site accepts only the file that matches the airdrop on chain.

## Cancel an airdrop or return unclaimed tokens

* **Cancel airdrop**: the wallet that funded the airdrop can cancel it until claims start. A cancel ends the whole airdrop and returns the full deposit to that wallet. After a cancel, no wallet can claim. An airdrop with a lockup of 0 cannot be cancelled.
* **Return unclaimed tokens**: after claims end, any wallet can send the unclaimed tokens back to the wallet that funded the airdrop.

The wallet that funded the airdrop is the creator at the time of the airdrop. If the creator rights move to another wallet later, the cancel and the returned tokens stay with the wallet that funded the airdrop.

If the token pays [holder dividends](holder-dividends.md), the tokens in an airdrop's vault earn dividends under the same rules as a holder's tokens. The wallet that funded the airdrop collects them with **Collect dividends** in the **Airdrops** card.

{% hint style="warning" %}
Do not send tokens directly to an airdrop's vault. Only **Create airdrop** deposits tokens that the airdrop can pay. Tokens sent to a vault in a different way stay there permanently: no claim, cancel or return moves them.
{% endhint %}

## For developers

Base and Robinhood Chain each have one Airdrop contract, which holds the airdrops of all v5 tokens on that chain:

* Base (8453): `0x6389A2a5FdC852045eE3eeb1Bf58077F09DCA674`
* Robinhood Chain (4663): `0xc25FfE6374EdcCb5bFCcA3b9684046a426AbCE6A`

Use each address only on its own chain. On Base, `0xc25FfE6374EdcCb5bFCcA3b9684046a426AbCE6A` is a different contract.

Each airdrop has its own vault, which holds its deposit. Neither contract has an owner or admin functions.

* **Any wallet can create an airdrop** for a token that the v5 factory on the same chain launched. The caller must first approve `amount` for the Airdrop contract. The contract marks an airdrop as a creator airdrop when the token's current creator funds it. clanker.world shows only creator airdrops.
* **The wallet list is a Merkle tree** in the OpenZeppelin `StandardMerkleTree` format, with `(address, uint256)` values. Amounts are in the token's base units.
* **A claim pays the listed wallet.** Any wallet can send a claim, and the tokens always go to the listed wallet. A claim to the zero address, the token, the Airdrop contract or an airdrop vault fails, so nobody can claim an amount listed for one of them.
* **The deposit limits the claims.** The contract does not compare the list total with the deposit. If the list total is more than the deposit, the first claims can use all of it, and later wallets get less or nothing. clanker.world deposits exactly the list total.
* **Schedule limits**:
  * A `startTime` of 0 starts claims at the create block. A start in the past fails, and a start can be at most 3,650 days ahead.
  * The vesting is at most 3,650 days.
  * A `cancelUntil` of 0 means no cancel. Any other value must be in the future and not after the start.
  * A `claimEnd` must be from 30 to 3,650 days after the vesting end. A `claimEnd` of 0 means that claims never end. Then `refund` always fails, and unclaimed tokens stay in the vault permanently.

| Function                                                                                            | Who can call it                          | What it does                                                                                |
| --------------------------------------------------------------------------------------------------- | ---------------------------------------- | ------------------------------------------------------------------------------------------- |
| `createAirdrop(token, salt, merkleRoot, amount, startTime, vestingDuration, cancelUntil, claimEnd)` | Any wallet                               | Moves `amount` tokens from the caller to a new vault. Returns the airdrop ID and the vault. |
| `claim(id, recipient, allocatedAmount, proof)`                                                      | Any wallet                               | Sends the unlocked, unclaimed part of the recipient's amount to the recipient.              |
| `cancel(id)`                                                                                        | The funding wallet, before `cancelUntil` | Ends the airdrop and returns the deposit to the funding wallet.                             |
| `refund(id)`                                                                                        | Any wallet, after `claimEnd`             | Ends the airdrop and returns the unclaimed tokens to the funding wallet.                    |
| `claimDividends(id)`                                                                                | Any wallet                               | Sends the vault's dividends to the funding wallet.                                          |

Read functions: `getAirdrop(id)`, `amountAvailableToClaim(id, recipient, allocatedAmount)`, `amountClaimed(id, account)`, `airdropId(token, funder, salt)`, `predictVault(id)`, `isVault(account)`, `airdropCount(token)`, `airdropIdsOf(token, offset, limit)`, `creatorAirdropCount(token)` and `creatorAirdropIdsOf(token, offset, limit)`. A page of IDs has at most 100 entries.

## Related

* [Managing a Token](managing-a-token.md) for the other cards on the Admin page.
* [Holder Dividends](holder-dividends.md) for dividends on the airdropped tokens.
* [v5 contracts](../references/core-contracts/v5.md) and [Deployed Contracts](../references/deployed-contracts.md) for contract details and addresses.
