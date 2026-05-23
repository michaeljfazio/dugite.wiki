# Architecture Decision Records

This page documents significant architectural decisions made during Dugite's development. Each ADR captures the context, decision, and rationale for choices that have lasting impact on the codebase.

## Index

| ADR | Title | Status |
|-----|-------|--------|
| [ADR-001](#adr-001-adopt-dugite-lsm-for-the-on-disk-utxo-store) | Adopt dugite-lsm for the on-disk UTxO store | Accepted |
| [ADR-002](#adr-002-deferred-rupd-timing) | Deferred RUPD timing (rewards applied 1 epoch later matching Haskell) | Accepted |
| [ADR-003](#adr-003-plutus-validationtagmismatch-tolerance) | Plutus ValidationTagMismatch tolerance | Accepted |
| [ADR-004](#adr-004-64kb-page-size-for-sstable) | 64KB page size for SSTable | Accepted |
| [ADR-005](#adr-005-cli-tool-mirrors-haskell-cardano-cli-interface) | CLI Tool Mirrors Haskell cardano-cli Interface | Accepted |
| [ADR-006](#adr-006-configurable-storage-profiles-based-on-system-resource-breakpoints) | Configurable Storage Profiles Based on System Resource Breakpoints | Accepted |
| [ADR-007](#adr-007-prometheus-healthstatus-endpoint-for-operational-monitoring) | Prometheus Health/Status Endpoint for Operational Monitoring | Accepted |
| [ADR-008](#adr-008-terminal-monitoring-dashboard-dugite-monitor) | Terminal Monitoring Dashboard (dugite-monitor) | Accepted |
| [ADR-009](#adr-009-interactive-tui-configuration-editor-dugite-config) | Interactive TUI Configuration Editor (dugite-config) | Accepted |
| [ADR-010](#adr-010-full-duplex-n2n-connections-with-txsubmission2-responder) | Full-Duplex N2N Connections with TxSubmission2 Responder | Accepted |
| [ADR-011](#adr-011-mempool-input-conflict-checking-and-ttl-sweep) | Mempool Input-Conflict Checking and TTL Sweep | Accepted |
| [ADR-012](#adr-012-connection-keying-and-listener-strategy-for-block-diffusion) | Connection keying and listener strategy for block diffusion | Accepted |

---

## ADR-001: Adopt dugite-lsm for the on-disk UTxO store

**Date:** 2025

**Status:** Accepted

### Context

Dugite needs a persistent UTxO store with predictable point-lookup latency (every transaction validation hits the store), high write throughput during sync, and crash-safe semantics. Cardano's UTxO-HD design was originally specified against an LSM-tree backend.

### Decision

Use `dugite-lsm` as the on-disk UTxO store. It is a pure-Rust LSM-tree engine with no system dependencies that supports an optional `io-uring` feature for async I/O on Linux.

### Consequences

- Pure-Rust storage layer — no system library dependencies, simplifying packaging.
- LSM characteristics (write-optimized, bloom-filtered point lookups) match Cardano's access patterns.
- `io-uring` opt-in keeps the default build portable while letting Linux operators tune for throughput.

---

## ADR-002: Deferred RUPD Timing

**Date:** 2025

**Status:** Accepted

### Context

Cardano's reward update (RUPD) mechanism in the Haskell node applies reward calculations with a 1-epoch delay. Specifically, rewards computed at the epoch boundary for epoch `e` are not available for withdrawal until epoch `e+1`. This is the "mark/set/go" snapshot model:

- **Mark**: snapshot taken at the current epoch boundary
- **Set**: the previous epoch's mark becomes the set
- **Go**: the set from the prior round — this is what's used for reward distribution

An initial implementation attempted to apply rewards immediately at the epoch boundary, which caused divergence from the Haskell ledger state.

### Decision

Match the Haskell node's deferred RUPD timing exactly. Rewards are computed using the "go" snapshot (two boundaries old) and applied one epoch after calculation. This ensures:

- Identical reward distribution amounts and timing vs. cardano-node.
- Identical stake snapshots used for leader election.
- No divergence in UTxO set state after epoch transitions.

### Consequences

- Reward availability is delayed by 1 epoch, matching user expectations from the Haskell node.
- The ledger must maintain three snapshots simultaneously (mark, set, go), increasing memory usage.
- Epoch transition logic is more complex but provably matches the Haskell reference.

---

## ADR-003: Plutus ValidationTagMismatch Tolerance

**Date:** 2025

**Status:** Accepted

### Context

During mainnet/testnet sync, a small number of historical blocks contain transactions where Dugite's Plutus script evaluation produces marginally different ExUnit budgets compared to the Haskell node for complex PlutusV2 scripts.

These transactions were accepted by the Haskell node and are part of the immutable chain. Rejecting them would halt sync. Note: `dugite-uplc` (the in-house UPLC CEK machine) is now 100% conformant on the standard test vectors; the residual tolerance is retained for rare historical blocks that fall outside the test corpus.

### Decision

Introduce a `ValidationTagMismatch` tolerance mode for blocks that are already part of the accepted chain (i.e., during sync, not for new block validation). When a block's `is_valid` tag indicates the transaction was accepted by consensus, Dugite trusts the on-chain consensus decision for marginal budget differences rather than rejecting the block.

Key constraints:

- Tolerance applies **only** during chain sync of historical blocks, not for mempool validation or block production.
- The mismatch is logged at WARN level for monitoring.
- The UTxO output CBOR is re-encoded when missing to ensure consistent `ScriptDataHash` computation.

### Consequences

- Dugite can sync the full chain without stalling on marginal evaluator differences.
- New transactions submitted to the mempool are still validated strictly.
- The root cause (uplc evaluator divergence) remains tracked for eventual resolution.

---

## ADR-004: 64KB Page Size for SSTable

**Date:** 2025

**Status:** Accepted

### Context

Cardano transactions can include inline datums up to 16KB (per the max-tx-size protocol parameter). The UTxO store serializes full transaction outputs including their datums. The SSTable page size must be large enough to hold individual entries without splitting.

Standard LSM-tree implementations often use 4KB or 8KB pages, which would require multi-page entries for large Cardano UTxOs — adding complexity and degrading read performance.

### Decision

Use a 64KB page size for SSTables in `dugite-lsm`. This provides:

- **Headroom** for the largest possible UTxO entries (16KB datum + address + value + script ref overhead fits comfortably).
- **Efficient sequential I/O** — larger pages align well with modern SSD characteristics and OS readahead.
- **Simpler implementation** — every entry fits in a single page, avoiding cross-page entry handling.

### Consequences

- Higher memory usage per cached page (64KB vs. typical 4KB).
- Slight write amplification for small entries that don't fill a page.
- Read amplification is acceptable because Cardano's UTxO lookups are predominantly point queries (resolved by bloom filters before page reads).
- Page size matches well with Linux's transparent huge page (THP) support on 64KB-granularity architectures.

---

## ADR-005: CLI Tool Mirrors Haskell cardano-cli Interface

**Date:** 2026

**Status:** Accepted

### Context

Dugite needs a CLI for key generation, transaction building, queries, and governance. We could design our own CLI interface optimized for Rust idioms, or mirror cardano-cli exactly.

### Decision

Mirror cardano-cli's subcommand structure, argument names, and output formats as closely as possible.

### Rationale

- SPO tooling ecosystem (Guild Operators CNTools, cncli, custom scripts) already targets cardano-cli.
- Documentation and tutorials across the Cardano ecosystem reference cardano-cli commands.
- Drop-in replacement reduces adoption friction to near zero.
- Any deviation from the cardano-cli interface requires every downstream tool to add Dugite-specific logic.
- The cost of mirroring is low (same subcommand dispatch, same argument names via clap).
- Output format compatibility (JSON structure, field names) is critical for script parsing.

### Trade-offs

- Some cardano-cli arguments are vestigial or poorly named — we inherit those quirks.
- Rust CLI best practices (e.g., positional args) are sacrificed for compatibility.
- `--shelley-*` prefix convention is historical but we maintain it for compatibility.

### Consequences

- `dugite-cli` implements 38+ subcommands matching cardano-cli's interface.
- Downstream SPO tools and scripts work without modification.
- Future cardano-cli changes must be tracked and mirrored to maintain compatibility.

---

## ADR-006: Configurable Storage Profiles Based on System Resource Breakpoints

**Date:** 2026

**Status:** Accepted

### Context

Dugite's LSM-tree UTxO store (dugite-lsm) has three primary tuning knobs that dramatically affect memory usage and performance: memtable size, block cache size, and bloom filter bits per key. SPOs run nodes on diverse hardware — from 4GB VPS instances to 32GB+ dedicated servers. Requiring manual tuning of these parameters creates a steep operational barrier.

### Decision

Ship predefined storage profiles (`--storage-profile`) mapped to common hardware tiers, with individual parameter overrides available.

**Profiles:**

| Profile | Target System | Memtable | Block Cache | Approx. RSS | Recommended Use |
|---------|--------------|----------|-------------|-------------|-----------------|
| `ultra-memory` | 32GB+ | 2GB | 24GB | ~27GB | Maximum performance, block producers |
| `high-memory` | 16GB (DEFAULT) | 1GB | 12GB | ~14GB | Balanced performance/cost |
| `low-memory` | 8GB | 512MB | 5GB | ~6.5GB | Relay nodes on modest hardware |
| `minimal` | 4GB | 256MB | 2GB | ~3GB | Minimum viable, testnets |

### Rationale

- Common SPO hardware tiers cluster around 4GB, 8GB, 16GB, 32GB RAM breakpoints.
- LSM write amplification is directly proportional to memtable size (larger = fewer flushes = less I/O).
- Block cache hit rate determines read performance for UTxO lookups during tx validation.
- Bloom filter false positive rate (1% at 10 bits/key) is constant across all profiles.
- Individual overrides (`--utxo-memtable-size-mb`, `--utxo-block-cache-size-mb`) allow fine-tuning without leaving the profile system.
- Default profile (high-memory) targets the most common SPO VPS configuration (16GB).

### Trade-offs

- Profiles are an abstraction that may not perfectly match all hardware configurations.
- Default profile assumes 16GB total RAM — too aggressive for 8GB systems, wastes potential on 32GB+.
- Profile names imply system requirements that may mislead (e.g., "low-memory" still needs 8GB total).

### Alternatives Considered

- **Auto-detection based on available system memory** — rejected because available != allocatable (other processes, OS cache).
- **Single default with manual tuning only** — rejected because most SPOs copy config files without tuning.
- **Dynamic memory management (grow/shrink cache at runtime)** — deferred to future work.

### Consequences

- SPOs select a profile matching their hardware tier via a single CLI flag.
- Sensible defaults eliminate the need for manual LSM tuning in the common case.
- Individual parameter overrides remain available for operators who need fine-grained control.
- Implemented in dugite-node via `--storage-profile` CLI flag with 4 tiers.

---

## ADR-007: Prometheus Health/Status Endpoint for Operational Monitoring

**Date:** 2026

**Status:** Accepted

### Context

SPOs need to monitor node health for alerting (PagerDuty, Grafana, Nagios). Cardano-node exposes Prometheus metrics on a configurable port. We need the same for operational parity.

### Decision

Expose a Prometheus-compatible metrics endpoint on port 12798 (configurable via `--metrics-port`) serving 28+ metrics covering blocks, sync progress, UTxOs, peers, mempool, governance, resources, and timing.

### Rationale

- Prometheus is the de facto standard for infrastructure monitoring in the SPO community.
- Existing Grafana dashboards for cardano-node can be adapted with minimal changes.
- The `/metrics` endpoint doubles as a health check (HTTP 200 = node is responsive).
- Metric names use `dugite_` prefix to avoid collision with cardano-node metrics when running both.
- Tip age metric (`dugite_tip_age_seconds`) is the primary health signal: >120s suggests the node is falling behind.

### Metrics Categories

- **Chain position:** slot number, block number, epoch number
- **Sync progress:** sync progress percentage
- **UTxO/delegation:** UTxO count, delegation count
- **Peer connectivity:** hot, warm, and cold peer counts
- **Mempool state:** transaction count, mempool bytes
- **Governance:** treasury lovelace, DRep count, proposal count, pool count
- **Resource usage:** memory, disk
- **Transaction processing:** transactions received, validated, rejected
- **Timing:** tip age, chainsync idle duration, uptime

### Consequences

- SPOs can plug Dugite into existing Prometheus/Grafana monitoring infrastructure with minimal effort.
- The `dugite_` prefix means Dugite and cardano-node can run side-by-side without metric name conflicts.
- 28+ metrics are served on port 12798 by default.

---

## ADR-008: Terminal Monitoring Dashboard (dugite-monitor)

**Date:** 2026

**Status:** Accepted

### Context

While Prometheus+Grafana is the standard for production monitoring, many SPOs want a quick at-a-glance view of node status without setting up external infrastructure. SSH into a server and seeing the node's health immediately is valuable during bootstrap, debugging, and routine checks.

### Decision

Ship a standalone `dugite-monitor` binary that renders a real-time dashboard in the terminal by polling the node's Prometheus endpoint. The crate was originally named `dugite-tui` and was renamed to `dugite-monitor` to better reflect its purpose and to distinguish it from `dugite-config`, which is also TUI-based.

### Rationale

- Zero infrastructure overhead — no Grafana, no Prometheus server, no browser needed.
- Works over SSH sessions including low-bandwidth connections.
- Immediate feedback during Mithril import and initial sync (progress bar, block rate).
- Color-coded health indicators (green/yellow/red) for sync status, tip age, memory.
- Block rate sparkline shows sync performance trend at a glance.
- Keyboard-driven navigation (vim-style j/k, Tab, q) suits terminal operators.
- Read-only — never modifies node state, safe to run on block producers.
- Peer panel shows out/in/total connection counts, replacing the earlier misleading Uni/Bi/Duplex labels that were corrected to accurately reflect N2N connection directionality.

### Architecture

Polls `http://localhost:12798/metrics` every 2 seconds (configurable). Parses Prometheus text exposition format. Renders 4-panel layout via ratatui: Chain Status, Peers, Performance, Governance.

### Trade-offs

- Polling-based rather than push-based (acceptable for 2s refresh rate).
- Terminal rendering may not work well in all terminal emulators (mitigated by crossterm's broad compatibility).

### Consequences

- SPOs can monitor node health instantly over SSH without any external tooling.
- Implemented as `crates/dugite-monitor/` with 12 tests.
- Minimal dependency footprint (ratatui + crossterm).

---

## ADR-009: Interactive TUI Configuration Editor (dugite-config)

**Date:** 2026

**Status:** Accepted

### Context

Dugite's JSON configuration file has ~30 fields across four groups (network, genesis files, P2P parameters, tracing). SPOs often misconfigure these fields — using wrong types, out-of-range values, or incorrect genesis file paths. The `configuration.md` documentation helps, but there is no tooling to validate a file interactively before starting the node.

Additionally, SPOs running Dugite for the first time must read documentation to construct an initial config file from scratch.

### Decision

Ship a `dugite-config` binary providing both non-interactive subcommands (`init`, `validate`, `get`, `set`) and a full-screen interactive editor (`edit`). The interactive editor uses ratatui for the terminal UI.

### Rationale

- The `validate` subcommand catches errors before the node starts, eliminating a class of startup failures.
- The `init` wizard reduces the time-to-first-working-node for new SPOs.
- The `edit` TUI provides contextual hints alongside each field, surfacing documentation that would otherwise require consulting separate pages.
- The `get`/`set` subcommands are scriptable, enabling automated configuration management in deployment scripts.
- Using ratatui (already a workspace dependency via dugite-monitor) keeps the added dependency footprint minimal.

### Trade-offs

- The TUI adds ~3,981 lines to the workspace.
- Maintaining field documentation inside dugite-config creates a second source of truth alongside the mdBook docs. Mitigated by generating tuning hints from a shared data structure used by both the TUI and the docs generator.
- The interactive editor only supports the Dugite configuration format, not arbitrary Cardano node configs (different key casing, different field set).

### Consequences

- SPOs can create, edit, and validate configuration files without consulting external documentation.
- `dugite-config validate` can be added to deployment pipelines and startup scripts as a pre-flight check.
- The `dugite-config edit` diff view reduces the chance of accidental misconfiguration during live edits.
- Implemented as `crates/dugite-config/` with subcommands: `init`, `edit`, `validate`, `get`, `set`.

---

## ADR-010: Full-Duplex N2N Connections with TxSubmission2 Responder

**Date:** 2026

**Status:** Accepted

### Context

Cardano's N2N protocol is full-duplex: each peer in a connection simultaneously acts as both a client (requesting blocks and headers) and a server (accepting transactions submitted by the remote peer). Earlier versions of Dugite's network layer only ran mini-protocols in one direction per connection, which prevented downstream peers from submitting transactions to Dugite.

### Decision

Implement `DuplexPeerConnection`, which runs both the outbound mini-protocol stack (ChainSync client, BlockFetch client, KeepAlive client) and the inbound mini-protocol stack (ChainSync server, BlockFetch server, TxSubmission2 responder) on every established N2N connection.

### Rationale

- Cardano-node expects both sides of a connection to be active — a node that does not respond to TxSubmission2 requests will eventually be dropped by its peers.
- TxSubmission2 is a pull-based protocol: the remote peer sends `MsgRequestTxIds`, and we respond with transaction IDs from our mempool. This is low-overhead.
- Full-duplex operation is required for Dugite to function as a proper relay (accepting and forwarding transactions as well as blocks).

### Consequences

- Every established N2N connection now runs the full mini-protocol suite in both directions.
- Transactions submitted by connected peers are admitted to the local mempool after Phase-1 validation.
- The network layer is more complex but now interoperates correctly with cardano-node 10.x.

---

## ADR-011: Mempool Input-Conflict Checking and TTL Sweep

**Date:** 2026

**Status:** Accepted

### Context

The mempool admitted transactions without checking whether their inputs were already spent by a transaction already in the mempool. This allowed two transactions spending the same UTxO to coexist in the mempool, which would cause one of them to be rejected during block construction. Additionally, transactions with expired TTLs were never removed until the mempool was cleared at epoch boundaries.

### Decision

Add two mechanisms to `dugite-mempool`:

1. **Input-conflict checking** at admission time: before inserting a transaction, check that none of its inputs are already consumed by a transaction currently in the mempool. Reject with `InputConflict` if a conflict is found.

2. **TTL sweep** (`sweep_expired()`): periodically called by the node with the current slot number, removes all transactions whose TTL (validity interval upper bound) has passed.

### Rationale

- Input-conflict checking is a correctness requirement: the Haskell node performs this check at admission.
- Without conflict checking, a transaction can only be rejected during block forging (when the duplicate spend is detected), wasting mempool space and forging time.
- TTL sweep prevents the mempool from accumulating stale transactions after periods of low activity or chain rollbacks.
- The implementation uses a secondary index (`HashSet<TxInput>`) tracking all inputs currently consumed by mempool transactions, keeping the admission check O(inputs_per_tx) rather than O(mempool_size).

### Consequences

- The mempool now rejects conflicting inputs at submission time with a clear error.
- Expired transactions are removed proactively, keeping the mempool clean.
- The secondary input index adds ~40 bytes per mempool transaction in additional memory usage.

---

## ADR-012: Connection keying and listener strategy for block diffusion

**Date:** 2026-04-29

**Status:** Accepted

### Context

Block diffusion between a block producer (BP) and its relay was failing on co-located / loopback topologies. The root cause was a combination of three issues in the network layer:

1. **Single-PeerId connection keying** collided when two peers established connections in both directions simultaneously. The N2N protocol explicitly permits simultaneous open; the `Ouroboros` connection-manager spec dictates that one of the two TCP connections must be selected as the "winner" and the other gracefully shed.
2. There was no handling for the simultaneous-open `Overwritten` outcome from the connection-manager state machine, so racing connections clobbered each other in the connection table without informing higher layers.
3. The listener socket did not set `SO_REUSEPORT`, meaning a BP and relay running on the same host could not both bind to the canonical Cardano port for inbound traffic.

The combined effect was that block announcements emitted by the BP were dropped before reaching the relay's BlockFetch server, even though both nodes reported "connected" peer state.

### Decision

- Key the connection table on the full `ConnectionId` tuple (local addr, remote addr, role) rather than on `PeerId` alone. This naturally distinguishes the two connections of a simultaneous-open pair.
- Implement the `Overwritten` outcome path in the connection-manager state machine: when the duplicate connection is shed, propagate a state change to the duplex peer-connection task so that the surviving direction continues serving mini-protocols without dropping the peer.
- Set `SO_REUSEPORT` on the listening socket, allowing co-located BP+relay topologies (and standard restart-without-drain operations) to bind without `EADDRINUSE`.

### Rationale

- Cardano's N2N protocol explicitly requires simultaneous-open semantics; dropping either connection silently is non-conformant and breaks block diffusion under realistic operational conditions (BP+relay pairs, restart races).
- `ConnectionId` tuple keying matches the way the Haskell `network-mux` library distinguishes connections internally.
- `SO_REUSEPORT` is the standard portable mechanism for the bind-during-restart and co-located-peer cases SPOs actually run.

### Consequences

- Block announcements diffuse correctly from BP to relay on loopback and across restart races. Verified end-to-end on a loopback BP+relay pair on 2026-04-29 (`PromotedToHotRemote` + `InboundIdleSt Duplex`).
- The connection table is slightly larger (each simultaneous-open pair occupies two entries until one is shed), but the lifetime is bounded by the shed.
- Restart-without-drain operations work without `EADDRINUSE` failures.
