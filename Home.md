# Dugite Developer Wiki

Welcome to the Dugite developer wiki — a knowledge base for developers and stake pool operators.

**Dugite** is a Cardano node implementation in Rust, aiming for 100% compatibility with [cardano-node](https://github.com/IntersectMBO/cardano-node).

| Resource | Link |
|----------|------|
| Repository | [github.com/michaeljfazio/dugite](https://github.com/michaeljfazio/dugite) |
| Documentation | [michaeljfazio.github.io/dugite](https://michaeljfazio.github.io/dugite/) |
| Discussions | [GitHub Discussions](https://github.com/michaeljfazio/dugite/discussions) |
| Issues | [GitHub Issues](https://github.com/michaeljfazio/dugite/issues) |
| Releases | [GitHub Releases](https://github.com/michaeljfazio/dugite/releases) |

> **Dugite is in early development and is not recommended for production use.** Ledger validation is still being hardened, and storage formats may change between releases. Use on testnets only. See the repository [README](https://github.com/michaeljfazio/dugite#readme) for the full notice.

## Current Status (v2.4.3, August 2026)

- **Version** — `2.4.3`, set once in `[workspace.package]` of the root `Cargo.toml` and inherited by every crate. The Helm chart `charts/dugite-node` is at chart version `0.9.3` / appVersion `2.4.3`.
- **Workspace** — 16 crates under `crates/`, plus `xtask` and two test-suite crates under `tests/` (`tests/conformance` = `dugite-conformance`, `tests/golden` = `dugite-golden-tests`). Four shipped binaries: `dugite-node`, `dugite-cli`, `dugite-monitor`, `dugite-config`.
- **Wire format** — in-house multi-era CBOR encoder/decoder (`dugite-serialization`) and an in-house UPLC CEK machine (`dugite-uplc`), 100% conformant against the 999-case IntersectMBO plutus corpus.
- **N2N/N2C** — full-duplex connections; node-to-node versions 14–15, node-to-client versions 16–23, and all 39 Shelley LocalStateQuery tags (0–38) served by the N2C query handler.
- **UTxO RPC** — native gRPC server (`dugite-rpc`) built from the vendored [utxorpc](https://github.com/utxorpc/spec) protos. Disabled by default; enable with `--rpc-port` or the `Rpc` block in the node config.
- **Storage** — ChainDB = ImmutableDB (append-only chunk files, per-append secondary index, open-time reconciliation, exclusive `lock` file) + VolatileDB. The on-disk UTxO set (UTxO-HD) is backed by `dugite-lsm`, a pure-Rust LSM tree. Chunk reads use memmap by default, or Linux `io_uring` via the optional `io-uring` feature on `dugite-storage` / `dugite-node`.
- **CLI** — `dugite-cli` mirrors cardano-cli across 11 command groups (`address`, `key`, `transaction`, `query`, `stake-address`, `stake-pool`, `governance`, `node`, `genesis`, `byron`, `text-view`) totalling ~92 leaf subcommands, plus cardano-cli's era-prefix aliases (`conway`, `babbage`, `alonzo`, `mary`, `allegra`, `shelley`, `latest`).
- **Release QA** — every release runs `devnet-validate`: dugite-bp + dugite-relay against a cardano-node 11.0.1 block producer on a loopback devnet, with a transaction zoo, bidirectional N2C parity, and adversarial N2N cases. Reports are committed under `reports/devnet-validate/`. Most recent recorded run: v2.4.2 — 3/3 rounds pass, 558 canonical blocks, 0 invalid forges.
- **Upstream conformance** — seven fixture areas (ouroboros-consensus, cardano-ledger, cardano-node, plutus, ledger-rules, cardano-base, mithril) replayed from a corpus pinned in `tests/conformance/upstream/manifest.toml`. Run with `just test-conformance`.
- **Soak testing** — Sandstone Pool [SAND] block producers on preview and preprod (preview pool ID `6954ec11cf7097a693721104139b96c54e7f3e2a8f9e7577630f7856`). Orchestrated soaks via `just soak-6h` and `just soak-bare-bp`; see `scripts/soak/`.

### Networks

| Network | Magic | Config directory |
|---------|-------|------------------|
| Mainnet | `764824073` | `config/mainnet/` |
| Preview | `2` | `config/preview/` |
| Preprod | `1` | `config/preprod/` |

Each directory is self-contained: `config.json`, `topology.json`, and the Byron, Shelley, Alonzo, and Conway genesis files.

### Milestones

- **2026-05-04** — first dugite-forged block accepted on-chain by a cardano-node 10.6.2 relay, with no header errors. It was orphaned by a slot battle, not by any defect on dugite's side.
- **Mainnet full sync** (measured at v0.3.0-alpha) — 13,159,707 blocks replayed across all 7 eras to 11,164,054 UTxOs, 0 panics. See [Performance Baselines](Performance-Baselines) for the full table.
- **Preview sync to tip** (measured at v0.4.5-alpha) — 4,109,330 blocks, 1,237 epoch transitions, 0 validation errors.

## Wiki Pages

| Page | Description |
|------|-------------|
| [Architecture Decision Records](Architecture-Decision-Records) | ADRs documenting key design decisions |
| [Protocol Compliance](Protocol-Compliance) | Feature-by-feature compliance status |
| [Known Issues](Known-Issues) | Active and resolved issues |
| [Performance Baselines](Performance-Baselines) | Mainnet and testnet benchmarks |
| [Getting Started for Developers](Getting-Started-for-Developers) | Build, test, and contribute |

## Elsewhere

- [Published documentation](https://michaeljfazio.github.io/dugite/) — mdBook: installation, running a node, block-producer setup, CLI reference, architecture.
- [`CLAUDE.md`](https://github.com/michaeljfazio/dugite/blob/main/CLAUDE.md) — in-repo architecture and workflow notes, kept current with each release.
- [`CONTRIBUTING.md`](https://github.com/michaeljfazio/dugite/blob/main/CONTRIBUTING.md) — contribution workflow.
