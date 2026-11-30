# CheapCoin protocol records

The CHEAP launchpad uses the existing Solana CHEAP mint and Meteora's deployed Dynamic Bonding Curve program. The public role of this repository is to identify the reviewed configuration and its economics. This checkout contains no approved mainnet CHEAP launchpad config.

## Launchpad release record

Publish the Solana cluster, original quote mint and token program, DBC program and config addresses, finalized creation signature and slot, account bytes digest, curve and graduation terms, creator/platform fee and LP shares, fee recipients and DAMM v2 migration settings. Review using a second decoder before the site enables creation. A config change requires a new release record and identification of pools on earlier configs. [Meteora DBC](https://github.com/MeteoraAg/dynamic-bonding-curve)

## Historical code

The lock program, Pump launch manifests, fee-sharing rehearsal, campaign math, EVM artifacts and their validators belong to previous designs. Their commands and fixture addresses have no launchpad activation role. The checked-in components remain independently reproducible. Use `pnpm check` for the historical TypeScript and manifest checks. See [security reporting](SECURITY.md) and the [previous protocol baseline](https://github.com/Cheap-Coin/protocol/tree/cc4d58d1a0bd26835b6f82abb5738ad10a7c0009).
