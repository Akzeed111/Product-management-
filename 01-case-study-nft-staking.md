# Product Case Study: NFT Staking Rewards

**Type:** Personal project · **Role:** Solo builder (product + engineering) · **Stack:** Solidity, Hardhat, OpenZeppelin

---

## 1. The problem

NFT collections often struggle with a specific retention problem: once someone buys a piece, there's no reason for them to keep engaging with the project. They hold the NFT (or flip it) and move on. Projects that want holders to stay engaged over time need a mechanism that rewards *holding and participating*, not just buying.

Staking is the standard answer in web3: lock up an asset, earn a reward over time, keep the incentive to stay. I built a working version of this end-to-end to understand the mechanism deeply enough to make real product tradeoffs on it — not just implement a tutorial.

## 2. The user

A holder of a given NFT collection who wants their NFT to "do something" beyond sit in a wallet — specifically, someone willing to trade liquidity (their NFT is locked while staked) for a steady reward stream.

## 3. What I built

A staking contract (`NFTStaking.sol`) where a holder deposits an NFT and accrues an ERC-20 reward token linearly over time, claimable at any point, with the NFT withdrawable whenever they choose. Three contracts work together: the NFT itself, a reward token that only the staking contract can mint, and the staking logic connecting them.

## 4. Key product decisions (and the tradeoffs behind them)

**Claim separately from unstake.**
A holder can claim rewards without giving up their staked NFT. The alternative — forcing an unstake to collect rewards — would create a bad incentive loop where holders unstake purely to cash out, defeating the point of staking. Cost: slightly more contract complexity (two paths instead of one) and slightly higher total gas across a holder's lifetime if they claim often.

**Rewards are pulled, not pushed.**
Nothing is minted until a holder actively claims. This keeps `stake`/`unstake` cheap and predictable, and avoids minting tokens nobody has asked for yet (which would need to sit somewhere and be accounted for). Cost: the contract itself doesn't show a "total rewards owed" balance sheet — that has to be computed off-chain or via a view function.

**Reward token has exactly one minter.**
The reward token can only be minted by the staking contract, set once. This was a deliberate constraint to make token supply fully auditable — anyone can verify that reward tokens only exist because of real staking activity, not because the owner minted extra. Cost: this makes the reward token *inflexible* — there's no way to do a promotional airdrop of the reward token later without either changing the minter or adding a separate mechanism.

**What I'd cut in a real v1:** the linear, uncapped reward rate. In a live product this invites reward-farming with wallets that split NFTs across many addresses. A real version would need either a cap per wallet, a decaying rate, or a minimum stake duration before rewards start accruing — I scoped that out here to keep the core mechanism clear and testable first.

## 5. How I'd measure success

If this were shipped for a real collection:
- **% of collection staked** — the core retention signal. A project where most NFTs sit unstaked means the reward isn't compelling enough.
- **Average stake duration** — tells you whether people are staking-and-immediately-unstaking (a sign the reward rate or lockup terms are wrong) or genuinely holding.
- **Reward token velocity** — how quickly claimed rewards get sold/transferred vs. held. High immediate sell-off usually means the reward isn't seen as valuable beyond its cash value, which is a signal the broader product (not just staking) needs work.

## 6. What I'd build next

- A per-wallet stake cap to blunt farming.
- A view/dashboard layer so a holder can see pending rewards without needing to read a contract directly (the current version only exposes this via a raw contract call).
- A tiered rate — longer uninterrupted stakes earn a bonus multiplier — to reward genuine long-term holders over rapid stake/unstake cycles.

---
*Full contract, tests, and code-level design notes: see the project README in the `nft-staking-project` repository.*
