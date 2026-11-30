# CheapCoin protocol records

The CHEAP launchpad uses the existing Solana CHEAP mint and Meteora's deployed Dynamic Bonding Curve program. The public role of this repository is to identify the reviewed configuration and its economics. This checkout contains no approved mainnet CHEAP launchpad config.

## Launchpad release record

Publish the Solana cluster, original quote mint and token program, DBC program and config addresses, finalized creation signature and slot, account bytes digest, curve and graduation terms, creator/platform fee and LP shares, fee recipients and DAMM v2 migration settings. Review using a second decoder before the site enables creation. A config change requires a new release record and identification of pools on earlier configs. [Meteora DBC](https://github.com/MeteoraAg/dynamic-bonding-curve)

## Historical code

The retired `cheap-lock` program is preserved with its Rust source, tests, dependency lockfile, and build workflow at commit `cc4d58d1`. To inspect or reproduce it in a separate checkout, run `git worktree add --detach ../cheap-lock-history cc4d58d1a0bd26835b6f82abb5738ad10a7c0009`. [Archived lock program](https://github.com/Cheap-Coin/protocol/tree/cc4d58d1a0bd26835b6f82abb5738ad10a7c0009/programs/cheap-lock)

The historical TypeScript client, Pump manifests, and campaign calculations remain available for verifying earlier records. Run `pnpm check` to validate them. [Verification instructions](docs/SECURITY-TOOLING.md) · [Security reporting](SECURITY.md)
