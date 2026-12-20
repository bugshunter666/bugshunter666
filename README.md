# Ahmed Ayman

Smart contract security: reviews of deployed contracts, and the tooling to do them.

The work is the same shape every time. Read the deployment and the documentation, not just the
repository. Write down what must always be true about the money. Then try to break it, and when
it breaks, leave behind something that proves it: a failing test on a pinned fork where I can
write one, and the exact code path where I cannot.

Solidity and Foundry first. I also write the off chain half, usually Node or Python, because a
lot of real bugs live where the two meet: signatures, nonces, limits, and the assumptions each
side makes about the other.

Everything below is public and runnable: the fuzzing lab, the twelve command line tools, and the
repositories the method came out of.

## Start here

- **[evm-invariant-harness](https://github.com/bugshunter666/evm-invariant-harness)** — the
  fuzzing lab. A reusable handler library, ghost accounting, a worked example, and a proof that
  the invariants can fail. This is the repository that shows how I work rather than one result.
- **[security-notes](https://github.com/bugshunter666/security-notes)** — the method written
  down: what a review covers, how a report is written, and public write-ups.
- **[sigcheck](https://github.com/bugshunter666/sigcheck)** — what a Solidity signature check
  actually binds. Also a GitHub Action, so a replayed signature shows up in a diff.

## Tools

Twelve small command line tools, each installable from its repository with one command.

- [sigcheck](https://github.com/bugshunter666/sigcheck): what a Solidity signature check binds.
  Nonce, deadline, chain id, verifying contract, recipient. Also a GitHub Action, and `--strict`
  for CI.
- [proxycheck](https://github.com/bugshunter666/proxycheck): the same idea for upgradeable
  contracts. Unguarded initializers, implementations left initialisable, single-key upgrades and
  missing storage gaps.
- [sshwhy](https://github.com/bugshunter666/sshwhy): why an SSH login failed, one cause and one
  fix, from your own `ssh -vvv` output.
- [gitwhy](https://github.com/bugshunter666/gitwhy): what git is doing with one path, and why.
  Names the ignore file and the line that decided it.
- [trustaudit](https://github.com/bugshunter666/trustaudit): which root certificates this machine
  trusts and where each came from. `save` and `diff` make it a daily check that exits non-zero
  when a root appears.
- [unitgen](https://github.com/bugshunter666/unitgen): a systemd service and timer for a command,
  validated with `systemd-analyze verify` before it prints them. Refuses a cron line it cannot
  convert exactly rather than guessing.
- [tlsdoctor](https://github.com/bugshunter666/tlsdoctor): why a TLS connection fails, with the
  chain the server actually sent and where trust stops.
- [logrotategen](https://github.com/bugshunter666/logrotategen): a logrotate config written from
  explicit choices, checked with `logrotate -d`, printed only if logrotate accepts it.
- [envwhere](https://github.com/bugshunter666/envwhere): where an environment variable comes from,
  in the order your shell applies it, including the cases it cannot see.
- [schedaudit](https://github.com/bugshunter666/schedaudit): which cron jobs and systemd timers on
  a machine point at commands that no longer exist, are failing, or run twice.
- [csvref](https://github.com/bugshunter666/csvref): whether CSV keys exist where they should
  across files, with the record numbers, orphans, duplicate parent keys and empty keys included.
- [unseen](https://github.com/bugshunter666/unseen): invisible and lookalike characters in a file,
  zero-width, bidi, tag characters and Cyrillic stand-ins, with the line, the column and a safe
  `--fix` that re-parses the result.

Install any of them with `pipx install git+https://github.com/bugshunter666/<name>`. None of
them is on PyPI; the repository and its release are the only source.

## How I work

Read the deployment and the documentation, not just the repository. Write the invariant down
before looking for the bug. Turn every candidate into a failing test on a fork, and when the
economics do not hold, say so and drop the lead instead of writing it up.

The cheapest check I run first is comparing the deployed contract with the repository it points
at. One of the write-ups in security-notes came from exactly that gap, and another from the same
habit applied to the documentation. It is also the reason I fork at a pinned block rather than
trusting a commit.

## Repositories

Security work:

- [permit2-review](https://github.com/bugshunter666/permit2-review): a full review of the deployed
  Permit2 contract against its own documented guarantees. Ten guarantees tested, ten held, six
  observations, no vulnerabilities, and the evidence recomputed against the chain. A clean result
  with a named scope is a real result; this is what a review of mine looks like.

Accepted report: [VaultKeepR/vaultkeepr-public#117](https://github.com/VaultKeepR/vaultkeepr-public/issues/117).
A signed fragment write carried no nonce, so an older signature could roll a fragment back; the
maintainer confirmed the report in the issue and described the nonce fix they made. It is the
first report of mine a team has accepted in public, and the write-up is in
[security-notes](https://github.com/bugshunter666/security-notes).

- [security-notes](https://github.com/bugshunter666/security-notes): how I review a contract,
  what a review covers, how a report is written, plus public write-ups and a negative result.
- [findings](https://github.com/bugshunter666/findings): an archive of the vulnerabilities I have
  found, each with the smallest model that shows the flaw, the fixed version, and a test that
  fails on one and passes on the other.
- [evm-invariant-harness](https://github.com/bugshunter666/evm-invariant-harness): fork-based
  invariant testing template. Handlers with ghost accounting, an offline example that runs with
  no RPC, and a fork example that skips unless you give it a target.
- [eip712-voucher-redemption](https://github.com/bugshunter666/eip712-voucher-redemption): signed
  reward vouchers for an off chain game economy, with replay protection across chains and across
  contracts. Solidity vault plus a Node signing service, 23 tests (11 Solidity, 12 Node).
- [agentguard](https://github.com/bugshunter666/agentguard): a Safe module that gives an
  autonomous agent a spending mandate it cannot exceed.
- [solguard](https://github.com/bugshunter666/solguard): read only risk audit for Solana
  wallets, covering mint and freeze authorities, Token-2022 extensions and real sell routes.

Stellar:

- [orbit-guard](https://github.com/bugshunter666/orbit-guard): a Stellar account for an AI agent.
  It can spend, but only inside limits it cannot change.
- [soroban-escrow-template](https://github.com/bugshunter666/soroban-escrow-template): a small
  escrowed payment contract for Soroban, written to be copied. Per escrow accounting, payer only
  release, a deadline the payee can claim after, 11 tests.
- [questpot-soroban](https://github.com/ahmedayman-bounty/questpot-soroban): escrowed bounty pots
  as a Soroban contract, with per pot accounting and a live testnet deployment whose transaction
  hashes are in the repository.

Other public work:

- [questpot](https://github.com/bugshunter666/questpot): the same escrowed pot idea as a Gno.land
  realm, before the Stellar port.
- [quittance](https://github.com/bugshunter666/quittance): invoices in confidential USDC whose
  amounts stay encrypted, with a receipt anyone can check.
- [sealed-bid-launch](https://github.com/bugshunter666/sealed-bid-launch): sealed-bid launch on
  BNB testnet. Bidders commit a hidden price, reveal after the window, and every winner pays the
  same clearing price.
- [bytex](https://github.com/bugshunter666/bytex): an event-driven trading engine for .NET. One
  strategy runs unchanged in backtest, paper and live, with fixed-point money and exchange
  adapters.
- [TRON-Security-Notes](https://github.com/bugshunter666/TRON-Security-Notes): research notes on
  TRON and EVM contract vulnerabilities.
- [bug-bounty-methodology](https://github.com/bugshunter666/bug-bounty-methodology): the recon
  and triage method I follow, written down so it can be checked.
- [cut-opengame](https://github.com/bugshunter666/cut-opengame): a hot-seat party game, built for
  a game jam.

## Working with me

I take scoped work: one contract or one deployment, a commit hash, and a report with the exploit
path, the loss it causes and the fix. If I cannot reproduce it, the report says so rather than
pretending otherwise.
