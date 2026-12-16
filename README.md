# EtherShield

> **Status: in development.** Five vulnerability classes are done; more are planned.

Hands-on smart-contract security lab in Solidity. Each vulnerability gets three things: a deliberately vulnerable contract, a Foundry test that exploits it, and a fixed contract with tests proving the exploit no longer works.

The contracts in `src/vulnerable/` are **for learning only**. Never deploy them.

## Vulnerabilities covered

| # | Vulnerability | Vulnerable contract | Exploit | Fix |
|---|---|---|---|---|
| 1 | Reentrancy | `VulnerableVault` | `ReentrancyAttacker` drains the vault by re-entering `withdraw()` | `FixedVault`: checks-effects-interactions + OpenZeppelin `ReentrancyGuard` |
| 2 | `tx.origin` authentication | `VulnerableWallet` | `PhishingAttacker` tricks the owner into calling a "reward" that empties the wallet | `FixedWallet`: authenticate with `msg.sender` |
| 3 | Missing access control | `VulnerableFeeVault` | Anyone redirects the fees or sets a fee above 100% that freezes funds | `FixedFeeVault` (owner + fee cap) and `RoleFeeVault` (OpenZeppelin `AccessControl` with separate roles) |
| 4 | Signature replay | `VulnerableSigVault` | A signed voucher is replayed until the signer is drained, and across vaults | `FixedSigVault`: OpenZeppelin `ECDSA`, per-user nonce, contract address and chain ID in the signed message |
| 5 | Front-running | `VulnerablePuzzle` | The answer is copied from the mempool and submitted first | `FixedPuzzle`: commit-reveal bound to the solver's address |

## Project layout

```
src/vulnerable/   deliberately broken contracts
src/attackers/    attacker contracts used by the exploits
src/fixed/        corrected contracts
test/<topic>/     exploit tests (test_Exploit_*) and regression tests for each fix
audit/            forge lint output
```

## Running the tests

Requires [Foundry](https://book.getfoundry.sh/getting-started/installation).

```sh
git clone --recurse-submodules https://github.com/hediipor/EtherShield.git
cd EtherShield
forge build
forge test -vvv
```

Run one topic:

```sh
forge test --match-path "test/reentrancy/*" -vvv
```

48 tests cover every exploit and every fix. GitHub Actions runs `forge fmt --check`, `forge build` and `forge test` on each push.

## Roadmap

- More vulnerability classes (for example oracle manipulation, delegatecall and unchecked external calls)
- Static analysis with Slither alongside `forge lint`
- A short write-up per vulnerability

## Tech

Solidity 0.8.24, Foundry (Forge), OpenZeppelin Contracts, GitHub Actions.

## License

MIT (see the SPDX headers in the contracts).
