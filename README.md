# Ahmed Ayman

Smart contract security researcher in Alexandria, Egypt. I read the code that is actually deployed,
write down what must always be true about the money, and try to break it. Then I publish the work:
the reviews, the findings with a reproduction that runs, and the tools I used to get there.

**For a review:** open an issue on [permit2-review](https://github.com/bugshunter666/permit2-review/issues/new)
with the address, the chain and what worries you, or write to ahmedayman1234dsa@gmail.com. One
contract or one deployment at a time.

## Tools you can install now

21 command-line tools on PyPI, each installed by name. One line each on the problem it solves.

- **[envwhere](https://github.com/bugshunter666/envwhere)**: where an environment variable actually comes from, in the order your shell applies it. `pipx install envwhere`
- **[sshwhy](https://github.com/bugshunter666/sshwhy)**: why an SSH login failed, as one cause and one fix. `pipx install sshwhy`
- **[tlsdoctor](https://github.com/bugshunter666/tlsdoctor)**: why a TLS connection fails, from the chain the server actually sent. `pipx install tlsdoctor`
- **[logrotategen](https://github.com/bugshunter666/logrotategen)**: writes a logrotate config, checks it with logrotate -d, then prints it. `pipx install logrotategen`
- **[csvref](https://github.com/bugshunter666/csvref)**: orphan rows between two CSV exports, before anyone joins them. `pipx install csvref`
- **[gitignore-why](https://github.com/bugshunter666/gitwhy)**: why a file is not showing up in git, and the command that undoes it. `pipx install gitignore-why`
- **[sigcheck](https://github.com/bugshunter666/sigcheck)**: what a Solidity signature check actually binds: nonce, deadline, chain id, verifying contract. `pipx install sigcheck`
- **[trustaudit](https://github.com/bugshunter666/trustaudit)**: which root certificates this machine trusts, and where each one came from. `pipx install trustaudit`
- **[nginxmatch](https://github.com/bugshunter666/nginxmatch)**: which server block and location block answer a request, and why. `pipx install nginxmatch`
- **[schedaudit](https://github.com/bugshunter666/schedaudit)**: dead commands, failing timers and duplicates in the machine's scheduled jobs. `pipx install schedaudit`
- **[selcheck](https://github.com/bugshunter666/selcheck)**: what a deployed contract really contains: selectors, event topics, proxy targets, from a public RPC. `pipx install selcheck`
- **[claimaudit](https://github.com/bugshunter666/claimaudit)**: checks the links, paths, addresses and tx hashes a document claims, before you publish it. `pipx install claimaudit`
- **[accessmap](https://github.com/bugshunter666/accessmap)**: who actually holds owner, admin, proxy admin and every role at an address. `pipx install accessmap`
- **[abidiff](https://github.com/bugshunter666/abidiff)**: what changed between two ABIs that breaks existing callers. `pipx install abidiff`
- **[upgradediff](https://github.com/bugshunter666/upgradediff)**: what an upgrade removes, read from the deployed bytecode. `pipx install upgradediff`
- **[solguard](https://github.com/bugshunter666/solguard)**: Solana wallet risk: mint and freeze authorities, Token-2022, real sell routes. `pipx install solguard`
- **[storagediff](https://github.com/bugshunter666/storagediff)**: which storage-layout change would corrupt an upgrade. `pipx install storagediff`
- **[deploymatch](https://github.com/bugshunter666/deploymatch)**: the code at an address is the build from a named commit, byte for byte. `pipx install deploymatch`
- **[auditlab-preflight](https://github.com/bugshunter666/auditlab-preflight)**: the free pre-flight of a review: scope, duplicates, the gate, the severity table. `pipx install auditlab-preflight`
- **[testgaps](https://github.com/bugshunter666/testgaps)**: which public functions no test ever calls. `pipx install testgaps`
- **[solmut](https://github.com/bugshunter666/solmut)**: which changes to a contract the Foundry tests would not notice. `pipx install solmut`

## The review to read first

**[Permit2: ten documented guarantees, tested against the deployed contract](https://github.com/bugshunter666/permit2-review)**
A full report on a live, heavily reviewed contract: ten documented guarantees tested against the
bytecode on chain, ten held, six observations, no vulnerabilities, every cryptographic constant
recomputed independently, and an evidence appendix a client can check line by line.

## Findings in the open

Each one has a reproduction and the project's own thread, so nothing here is a claim you have to
take on trust.

| Finding | Project | Where it is being discussed |
| --- | --- | --- |
| A signed write with no nonce, so an older signature can roll a fragment back. **Accepted**; the maintainer described the fix. | VaultKeepR | [issue #117](https://github.com/VaultKeepR/vaultkeepr-public/issues/117) · [write-up](https://github.com/bugshunter666/security-notes/blob/main/findings/2026-12-vaultkeepr-fragment-replay.md) |
| The BorrowController in the public repository is not the deployed controller. | FiRM (Inverse Finance) | [issue #159](https://github.com/InverseFinance/FiRM/issues/159) · [write-up](https://github.com/bugshunter666/security-notes/blob/main/findings/2026-12-firm-borrowcontroller-drift.md) |
| The PPO worked example in the documentation overstates borrowing capacity. | FiRM (Inverse Finance) | [issue #160](https://github.com/InverseFinance/FiRM/issues/160) · [write-up](https://github.com/bugshunter666/security-notes/blob/main/findings/2026-12-firm-ppo-docs.md) |
| Two reputation-record issues in the evaluator: one accepted for the next revision, one ruled intended behaviour. Reported to the team by email and answered the same morning, so there is no public thread. | ARL Verified Evaluator | [write-up](https://github.com/bugshunter666/security-notes/blob/main/findings/2026-12-arl-evaluator-reputation.md) |

The write-ups live in [security-notes](https://github.com/bugshunter666/security-notes), with the
method they came out of and one negative result that is written up as a negative result.

## Three tools I use in every review

- **[deploymatch](https://github.com/bugshunter666/deploymatch)**: proves the code at an address is the build from a named commit, byte for byte, instead of trusting a green check on an explorer.
- **[accessmap](https://github.com/bugshunter666/accessmap)**: who actually holds the owner, admin, proxy admin and every role at an address, and where that disagrees with the documentation.
- **[selcheck](https://github.com/bugshunter666/selcheck)**: what is deployed at an address, which functions it really contains, and what sits behind the proxy.

Each installs in one command, has tests and a release:
`pipx install git+https://github.com/bugshunter666/deploymatch`.

## The rest of the tooling

The rest of the tooling, grouped by the part of a review each one serves.

The contract line, alongside the three above: [upgradediff](https://github.com/bugshunter666/upgradediff)
(what an upgrade removes, read from both deployed bytecodes), [storagediff](https://github.com/bugshunter666/storagediff)
(which storage-layout change would corrupt an upgrade), [proxycheck](https://github.com/bugshunter666/proxycheck)
(unguarded initializers, single-key upgrades, missing gaps), [sigcheck](https://github.com/bugshunter666/sigcheck)
(what a signature check binds: nonce, deadline, chain id, contract, recipient; also a GitHub Action),
[selclash](https://github.com/bugshunter666/selclash) (selector clashes between two contracts),
[abidiff](https://github.com/bugshunter666/abidiff) (what changed between two ABIs),
[claimaudit](https://github.com/bugshunter666/claimaudit) (which documented claims the code does not
support), [solmut](https://github.com/bugshunter666/solmut) (which changes to a contract the Foundry
tests never notice), and [evm-invariant-harness](https://github.com/bugshunter666/evm-invariant-harness)
(the Foundry lab I write invariants in, with ghost accounting and Halmos proofs in CI).

The engineering line, for the off-chain half of a review: [nginxmatch](https://github.com/bugshunter666/nginxmatch),
[schedaudit](https://github.com/bugshunter666/schedaudit), [tlsdoctor](https://github.com/bugshunter666/tlsdoctor),
[trustaudit](https://github.com/bugshunter666/trustaudit), [sshwhy](https://github.com/bugshunter666/sshwhy),
[gitwhy](https://github.com/bugshunter666/gitwhy), [envwhere](https://github.com/bugshunter666/envwhere),
[logrotategen](https://github.com/bugshunter666/logrotategen), [unitgen](https://github.com/bugshunter666/unitgen),
[csvref](https://github.com/bugshunter666/csvref), [unseen](https://github.com/bugshunter666/unseen),
[repocheck](https://github.com/bugshunter666/repocheck) (what a GitHub account is missing: descriptions,
topics, licences, READMEs, CI, releases).

The six tools above install by name. The rest install from their repository: `pipx install git+https://github.com/bugshunter666/<tool>`.

## How I work

Read the deployment and the documentation, not just the repository. Write down what must always be
true about the money before looking for the bug. Turn every candidate into a failing test on a pinned
fork where I can write one, and name the exact code path where I cannot.

Solidity and Foundry first. I also write the off-chain half, usually Node or Python, because a lot of
real bugs live where the two meet: signatures, nonces, limits, and the assumptions each side makes
about the other.

The quality of my own tests is measured and published, weak numbers included, in
[mutation-proof](https://github.com/bugshunter666/mutation-proof).

## Working with me

One contract or one deployment, a commit hash, and a report with the exploit path, the loss it causes
and the fix. If I cannot reproduce it, the report says so rather than pretending otherwise.

[Open an issue](https://github.com/bugshunter666/permit2-review/issues/new) with the address, the
chain and what you want checked, or write to ahmedayman1234dsa@gmail.com. Both reach me.
