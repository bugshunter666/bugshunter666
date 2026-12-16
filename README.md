# Ahmed Ayman

I work on smart contract security and the code around it. Most of what I do is find a way a
contract can lose money, then prove it with a test instead of a paragraph.

Solidity and Foundry first. I also write the off chain half, usually Node or Python, because a
lot of real bugs live where the two meet: signatures, nonces, limits, and the assumptions each
side makes about the other.

## Repositories

- [eip712-voucher-redemption](https://github.com/bugshunter666/eip712-voucher-redemption): signed
  reward vouchers for an off chain game economy, with replay protection across chains and across
  contracts. Solidity vault plus a Node signing service, 20 tests.
- [agentguard](https://github.com/bugshunter666/agentguard): a Safe module that gives an
  autonomous agent a spending mandate it cannot exceed.
- [orbit-guard](https://github.com/bugshunter666/orbit-guard): the same idea for a Stellar
  account. The agent can spend, but only inside limits it cannot change.
- [solguard](https://github.com/bugshunter666/solguard): read only risk audit for Solana
  wallets, covering mint and freeze authorities, Token-2022 extensions and real sell routes.
- [bytex](https://github.com/bugshunter666/bytex): event driven trading engine for .NET, where
  one strategy runs unchanged in backtest, paper and live.
- [TRON-Security-Notes](https://github.com/bugshunter666/TRON-Security-Notes): notes on TRON and
  EVM contract vulnerabilities.
- [bug-bounty-methodology](https://github.com/bugshunter666/bug-bounty-methodology): how I
  scope, read and test a target.

## How I work

Read the code and the deployment, not just the repository. Write the invariant down before
looking for the bug. Turn every candidate into a failing test on a fork, and when the economics
do not hold, say so and drop the lead instead of writing it up.

I take fixed scope work: one contract, one commit hash, a report with the exploit path, the loss
it causes and the fix.
