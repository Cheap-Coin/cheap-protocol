# Protocol verification

From the repository root, run the same dependency and application checks as CI.

```sh
pnpm install --frozen-lockfile
pnpm security:deps
pnpm check
```

The TypeScript job checks types, tests, builds the client, loads it at runtime, and validates the historical deployment manifests. Repository Security audits the locked dependency graph and runs Trivy for vulnerabilities, secrets, and configuration issues.

## Historical lock program

The pinned source revision includes the Rust tests, LiteSVM harness, Anchor and Solana toolchain pins, artifact verification, and the original build instructions. Its dependency graph has known advisories for `crypto-bigint` and `curve25519-dalek`. Use this revision to reproduce historical evidence. [Archived security tooling and evidence](https://github.com/Cheap-Coin/protocol/blob/cc4d58d1a0bd26835b6f82abb5738ad10a7c0009/docs/SECURITY-TOOLING.md)
