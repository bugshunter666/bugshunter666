# Ahmed Ayman

I review smart contracts before they hold money, and I publish the tooling I use to do the reviewing.

**[Read a full review: Permit2, the deployed contract →](https://github.com/bugshunter666/permit2-review)**
Ten documented guarantees tested against the bytecode on chain, ten held, six observations, no
vulnerabilities, and every cryptographic constant recomputed independently.

**Want your contract reviewed?** [Open an issue on any repository below](https://github.com/bugshunter666/permit2-review/issues/new) with the address and what worries you, or write to ahmedayman1234dsaa@gmail.com. I take one contract or one deployment at a time.

## What a review gives you

- A **scope in writing**: which contract, which address, which commit, and what was not looked at.
- **Every safety claim traced to the line that enforces it**, and to a path that reaches the same state without it.
- **Evidence recomputed, not quoted**: bytecode size, domain separators, typehashes, storage layouts, all checked against the chain or the compiler output.
- **A finding or a clean result, either stated plainly.** When the answer is "this holds", the report says that and shows the work, rather than padding a list to look busy.

## The proof it is real

- **[permit2-review](https://github.com/bugshunter666/permit2-review)**: the sample above. A full report on a live, heavily reviewed contract, with the evidence appendix a client can check line by line.
- **[findings](https://github.com/bugshunter666/findings)**: vulnerabilities I have found, each with the smallest model that shows the flaw, the fixed version, and a test that fails on one and passes on the other. Includes the report accepted by a team in public: [VaultKeepR/vaultkeepr-public#117](https://github.com/VaultKeepR/vaultkeepr-public/issues/117), a signed write with no nonce, so an older signature could roll a fragment back.
- **[security-notes](https://github.com/bugshunter666/security-notes)**: how I review, what a report covers, and the write-ups the method came out of.
- **[mutation-proof](https://github.com/bugshunter666/mutation-proof)**: the quality of my own tests, measured and published, project by project. The weak numbers are there too, and so is what I did about them.

## The tooling

I write the tools I need during a review, then publish them so the next review is faster and so
anyone can check the method instead of taking my word for it. Every one is installable in one
command, tested, and has a release.

- **[deploymatch](https://github.com/bugshunter666/deploymatch)**: does the code at an address match this commit's build, byte for byte, instead of trusting a green check on an explorer.
- **[accessmap](https://github.com/bugshunter666/accessmap)**: who actually holds the owner, admin, proxy admin and role holders at an address, and where that disagrees with the documentation.
- **[upgradediff](https://github.com/bugshunter666/upgradediff)**: which functions an upgrade removes, and whether the proxy actually points at the new code, read from the deployed bytecode on both sides.
- **[evm-invariant-harness](https://github.com/bugshunter666/evm-invariant-harness)**: a Foundry lab for invariant testing. Handlers with ghost accounting, an offline example, a test that proves the invariants can fail, and Halmos proofs of the handler arithmetic that run in CI.
- **[sigcheck](https://github.com/bugshunter666/sigcheck)**: what a Solidity signature check actually binds: nonce, deadline, chain id, verifying contract, recipient. Also a GitHub Action.
- **[selcheck](https://github.com/bugshunter666/selcheck)**: what is actually deployed at an address, whether it contains the function you care about, and what is behind the proxy.
- **[storagediff](https://github.com/bugshunter666/storagediff)**: compare two compiled storage layouts and see which change would corrupt an upgrade.
- **[proxycheck](https://github.com/bugshunter666/proxycheck)**: unguarded initializers, implementations left initialisable, single-key upgrades, missing storage gaps.
- **[unseen](https://github.com/bugshunter666/unseen)**: invisible and lookalike characters in a file, with the line, the column and a safe fix.
- **[solmut](https://github.com/bugshunter666/solmut)**: mutation testing for Solidity. Changes a contract one line at a time and reports which changes the Foundry tests never notice, because a test that passes is not the same as a test that would fail.

Twelve more, for git, TLS, SSH, cron, systemd, CSV, log rotation, storage layouts and ABIs, are in
[the repositories](https://github.com/bugshunter666?tab=repositories). Install any of them with
`pipx install git+https://github.com/bugshunter666/<name>`.

## How I work

Read the deployment and the documentation, not just the repository. Write down what must always
be true about the money before looking for the bug. Turn every candidate into a failing test on a
pinned fork where I can write one, and name the exact code path where I cannot.

Solidity and Foundry first. I also write the off chain half, usually Node or Python, because a
lot of real bugs live where the two meet: signatures, nonces, limits, and the assumptions each
side makes about the other.

## Working with me

One contract or one deployment, a commit hash, and a report with the exploit path, the loss it
causes and the fix. If I cannot reproduce it, the report says so rather than pretending otherwise.

[Open an issue](https://github.com/bugshunter666/permit2-review/issues/new) with the address, the chain, and what you want checked, or write to ahmedayman1234dsaa@gmail.com. Both reach me.
