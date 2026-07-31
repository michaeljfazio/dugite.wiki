# Performance Baselines

## How to read this page

Every number below is tied to the hardware and date it was measured on. If
you see a number without both, treat it as unverified and check
`benches/` or `reports/devnet-validate/` in the repo directly before relying
on it — numbers here can drift out of date faster than the code does.

Two independent sources feed this page:

- **Nightly Criterion micro-benchmarks** — `cargo bench` across all nine
  benchmarked crates, run automatically on every push to `main`
  (`.github/workflows/benchmarks.yml`) on a **GitHub Actions `ubuntu-latest`
  shared runner** — not a fixed/dedicated spec, so treat absolute numbers as
  directional and prefer relative comparisons across dated runs on the same
  runner class. Full history: `benches/YYYY-MM-DD-nightly.md` in the repo,
  and the interactive trend site at
  [michaeljfazio.github.io/dugite/benchmarks](https://michaeljfazio.github.io/dugite/benchmarks/).
- **`devnet-validate` release QA** — functional correctness on a local 3-node
  devnet before each release (`reports/devnet-validate/*.json`). This
  measures pass/fail and tip-age, not throughput; it's cited here only where
  a timing figure is part of the pass criteria.

The historical "full mainnet/preview sync" numbers previously on this page
(from `v0.2.0-alpha` through `v0.4.5-alpha`) have been retired: they carried
no disclosed hardware, and those releases predate the current crate layout
(`dugite-lsm`, `dugite-mempool`, and others split out since) closely enough
that they're not a meaningful comparison point for the current build. If you
need a full-chain sync baseline, run one and record the hardware — there
isn't a current one to cite.

## Current microbenchmarks (2026-07-31, commit `a5d7cce`, GitHub Actions `ubuntu-latest`)

All figures below are the Criterion mean from `benches/2026-07-31-nightly.md`.
Each is a single benchmark group's raw result — read the "what it measures"
column before comparing across rows; these are not a coherent end-to-end
pipeline number.

| Component | Benchmark | Result | What it measures |
|---|---|---|---|
| ChainDB | `chaindb/sequential_insert/10k_20kb` | 214.5 ms / 10,000 blocks (~20 KB each) → ~46,600 blocks/s | Raw append to ImmutableDB + VolatileDB indexing, no ledger apply |
| ChainDB | `chaindb/flush_to_immutable/k_2160_blocks_20kb` | 5.97 ms for 2,160 blocks (one `k`-window) | VolatileDB → ImmutableDB flush at the security-parameter boundary |
| UTxO store (LSM) | `utxo_store/insert/default/1000000` | 2.674 s / 1,000,000 UTXOs → ~374,000 inserts/s | Raw `dugite-lsm` insert throughput, no CBOR/validation overhead |
| UTxO store (LSM) | `utxo_store/lookup/hit/1000000` | 575 µs / lookup batch (1M-entry store) | Point lookup against a 1M-UTXO LSM tree |
| UTxO store (LSM) | `utxo_store/apply_tx/block_50tx_3in_2out` | 322.2 ms | Full per-block UTxO apply (input removal + output insertion), 50 txs × 3-in/2-out |
| Consensus | `consensus/vrf_leader_check/single` | ~40.6 µs | One VRF leader-check evaluation (fixed-point arithmetic, dashu-int) |
| Consensus | `consensus/vrf_leader_check/batch/21600` | 880.3 ms / 21,600 checks → ~24,540 checks/s | One epoch's worth of slot leader checks, batched |
| Consensus | `consensus/validate_header/replay_mode` | 11.3 ns | Header validation during replay (validation already trusted upstream) |
| Crypto | `ed25519_verify/single` | 35.1 µs | Single Ed25519 signature verification |
| Crypto | `vrf_verify/single_proof` | 151.4 µs | Single VRF proof verification (ECVRF-ED25519-SHA512-Elligator2) |
| Crypto | `keyhash_from_vkey/single` | 167 ns | Blake2b-224 key hash derivation |
| LSM (raw) | `lsm/insert/random_keys/10000` | 3.29 ms / 10,000 keys → ~3.04 M elem/s | `dugite-lsm` tree insert, random key order, no UTxO-specific overhead |
| Mempool | `mempool/add/txs/1000` | 776 µs / 1,000 txs | Input-conflict-checked mempool admission |

For the full set (storage, ledger, network, LSM, mempool, crypto,
primitives, serialization — ~9 benchmark groups, 100+ individual cases),
see `benches/2026-07-31-nightly.md` or the linked interactive report.

## Architectural finding: bulk BlockFetch is single-peer by design

This is a validated design decision, not a benchmark line item — recorded
here because it explains why dugite doesn't parallelize block fetch across
peers even though it could.

Investigation in June 2026 (multi-peer BlockFetch scaffolding, wired and
devnet-tested, then measured against the existing single-fetcher path)
found multi-peer bulk fetch runs **~40% slower** than single-peer, matching
why cardano-node's own `blockFetchLogic` keeps
`bfcMaxConcurrencyBulkSync = 1`. Splitting a contiguous range across peers
adds coordination and reassembly overhead that isn't recovered by the
extra concurrency once a single peer's link isn't the bottleneck. The fix
that ships (`perf(network): GSV bandwidth-aware fetch-peer selection`,
commit `e03f1e2ba8`) keeps the single-fetcher slot and prioritizes it onto
whichever peer has the best measured GSV (latency × bandwidth) instead —
matching cardano-node's `prioritisePeerChains` behavior — rather than
adding concurrency.

Practically: the throughput lever for sync speed is **GSV-based peer
selection plus ledger-apply throughput**, not fetch parallelism. Observed
ceiling in soak testing is roughly **80-100 blocks/sec** sustained, bounded
by ledger apply (UTxO store writes + Phase-1/Phase-2 validation), not by
network fetch. This has not been re-measured with disclosed hardware since
the original investigation — treat the 80-100 blk/s figure as an
order-of-magnitude ceiling from internal soak testing, not a reproducible
benchmark artifact; the microbenchmarks above (e.g. raw ChainDB insert at
~46,600 blocks/s) show the storage layer alone is nowhere near this
bottleneck.

## Storage profiles

The `--storage-profile` flag selects a preset tuning configuration for the
`dugite-lsm` UTxO store. Values below are read directly from
`crates/dugite-storage/src/config.rs` (`StorageProfile::to_config`) —
previous versions of this table understated the block-cache size at every
tier.

| Profile | Target free RAM | Memtable | Block cache | Expected LSM RSS | Total RSS |
|---------|-----------------|----------|-------------|-------------------|-----------|
| `ultra-memory` | ~32 GB | 2 GB | 16 GB | ~18 GB | ~24 GB |
| `high-memory` (default) | ~16 GB | 1 GB | 8 GB | ~9 GB | ~14 GB |
| `low-memory` | ~8 GB | 512 MB | 4 GB | ~4.5 GB | ~7 GB |
| `minimal` | ~4 GB | 256 MB | 1.5 GB | ~1.8 GB | ~3 GB |

Bloom filter is 10 bits/key at every profile (≈1% false-positive rate).
Tiers target **free RAM**, not total physical RAM — the top tier assumes
~32 GB free and leaves headroom for ledger state, OS page cache (which
competes with the ImmutableDB mmap), networking, and process overhead.

## Release QA timing signal

`devnet-validate` isn't a throughput benchmark, but its tip-age predicate
(p5) is a timing figure worth citing: on the v2.4.2 release run
(2026-07-31, local 3-node devnet: dugite-bp + dugite-relay + cardano-node
11.0.1 relay), tip-age stayed at max 4-6s / last-sample 1-3s across all
observers in both the baseline and epoch-boundary rounds — i.e. dugite
kept pace with block production in real time on that devnet, not just
eventually caught up. Source: `reports/devnet-validate/v2.4.2.json` /
`v2.4.2.md`.

## Further reading

- [Benchmarks](https://michaeljfazio.github.io/dugite/reference/benchmarks.html) — full interactive Criterion reports, updated nightly (mirrors the latest `benches/*-nightly.md`).
- [Protocol Compliance](Protocol-Compliance) — what's covered by which evidence source.
- [Known Issues](Known-Issues) — current limitations, including block-production statistical confidence.
- `benches/YYYY-MM-DD-nightly.md` in the repository — one dated report per nightly CI run (`.github/workflows/benchmarks.yml`), each with the commit SHA it was captured from. This replaces the previously-referenced `benches/results/`, which does not exist in the current repo layout.
