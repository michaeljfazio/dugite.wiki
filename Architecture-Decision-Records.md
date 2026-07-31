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
| [ADR-013](#adr-013-on-disk-durability-and-database-directory-locking) | On-disk durability and database directory locking | Accepted |
| [ADR-014](#adr-014-cbor-encoder-framing-must-match-cardano-ledger-binary-exactly) | CBOR encoder framing must match cardano-ledger-binary exactly | Accepted |
| [ADR-015](#adr-015-hashes-are-computed-over-original-captured-bytes-never-re-encoded) | Hashes are computed over original captured bytes, never re-encoded | Accepted |
| [ADR-016](#adr-016-pipelined-chainsync-with-single-peer-bulk-blockfetch) | Pipelined ChainSync with single-peer bulk BlockFetch | Accepted |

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

**[WRONG, fixed]** This ADR previously claimed `dugite-lsm` itself has an
optional `io-uring` feature for async I/O on Linux. It does not —
`crates/dugite-lsm/Cargo.toml` defines only a `large-tests` feature. The
`io-uring` feature (`dep:io-uring`, gated `cfg(target_os = "linux")`) belongs
to **`dugite-storage`**, where it accelerates `ImmutableDB` chunk-file reads
(see `crates/dugite-storage/Cargo.toml` and `chunk_reader.rs`) — an unrelated
part of the storage stack from the UTxO-HD LSM tree. See ADR-013 for the
`dugite-storage` durability work this feature sits alongside.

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

**[VAGUE, clarified]** The mechanism is broader than "Plutus" alone. Current
code (`crates/dugite-ledger/src/validation/mod.rs`,
`crates/dugite-ledger/src/state/apply.rs`) distinguishes:
- **On confirmed blocks (chain-following only)**: both Phase-2 divergence
  polarities (`is_valid=true` + uplc-says-fail, and `is_valid=false` +
  uplc-says-pass) are logged at WARN and the on-chain flag is trusted — the
  tx was already applied per the on-chain `is_valid` tag in Step 8b, so
  ledger state stays byte-exact regardless. A parallel carve-out also
  tolerates Phase-1 divergences that are UTxO-gap-only
  (`InputNotFound`/`CollateralNotFound`/value-not-conserved class) on
  confirmed blocks.
- **At admission (mempool/forging)**: `phase2_admission_error` enforces the
  mismatch strictly and unconditionally — a tx that declares
  `is_valid=false` but whose scripts actually pass is always rejected
  (`IsValidTagMismatch`, the collateral-theft DoS vector), matching Haskell
  `applyTx`.
- **CollectErrors always reject** the block regardless of the `is_valid` tag
  (mirrors Haskell — script collection happens before evaluation), independent
  of this tolerance.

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

- `dugite-cli` implements 90+ leaf subcommands (11 top-level command groups —
  `address`, `byron`, `key`, `transaction`, `query`, `stake-address`,
  `stake-pool`, `governance`, `node`, `genesis`, `text-view` — each with its
  own subcommand enum, e.g. `query` alone has 22) matching cardano-cli's
  interface. **[STALE, fixed]** this ADR previously said "38+"; the surface
  has more than doubled since it was written. `TopCommand` additionally
  provides era-prefix aliases (`conway`, `babbage`, `alonzo`, `mary`,
  `allegra`, `shelley`, `latest`) that all route to the same flat handlers —
  dugite is deliberately era-agnostic at the CLI surface and, per
  `crates/dugite-cli/src/main.rs`, accepts both the era-prefixed and bare
  forms as a strict superset of what cardano-cli 11 accepts (cardano-cli 11
  requires the era prefix; dugite's leniency can never break a
  cardano-cli-compatible script).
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

**Profiles** (values below verified against `crates/dugite-storage/src/config.rs::StorageProfile::to_config()` — **[WRONG, fixed]** the Block Cache and Approx. RSS columns in this ADR had drifted from the shipped values, and "Target System" is more precisely "target **free** RAM", not total physical RAM, per that module's doc comment):

| Profile | Target Free RAM | Memtable | Block Cache | Approx. LSM RSS | Approx. Total RSS | Recommended Use |
|---------|--------------|----------|-------------|-------------|------|-----------------|
| `ultra-memory` | ~32GB | 2GB | 16GB | ~18GB | ~24GB | Maximum performance, block producers |
| `high-memory` | ~16GB (DEFAULT) | 1GB | 8GB | ~9GB | ~14GB | Balanced performance/cost |
| `low-memory` | ~8GB | 512MB | 4GB | ~4.5GB | ~7GB | Relay nodes on modest hardware |
| `minimal` | ~4GB | 256MB | 1.5GB | ~1.8GB | ~3GB | Minimum viable, testnets |

The `StorageProfile` enum and its `to_config()` tier table live in
`dugite-storage` (not `dugite-lsm`, which only owns the SSTable engine
itself — see ADR-001/ADR-004); `dugite-node`'s `--storage-profile` flag
(a plain `String`, parsed via `StorageProfile::from_str`) is the CLI
surface over it. Each tier halves the previous tier's budget, leaving
headroom for ledger state, OS page cache (which competes with the
ImmutableDB mmap), and process overhead.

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
- Implemented as `dugite_storage::StorageProfile` (4 tiers), exposed via dugite-node's `--storage-profile` CLI flag.

---

## ADR-007: Prometheus Health/Status Endpoint for Operational Monitoring

**Date:** 2026

**Status:** Accepted

### Context

SPOs need to monitor node health for alerting (PagerDuty, Grafana, Nagios). Cardano-node exposes Prometheus metrics on a configurable port. We need the same for operational parity.

### Decision

Expose a Prometheus-compatible metrics endpoint on port 12798 (configurable via `--metrics-port`) serving metrics covering blocks, sync progress, UTxOs, peers, mempool, governance, resources, and timing.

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
- **[STALE, fixed]** This ADR originally said "28+ metrics"; `crates/dugite-node/src/metrics.rs`
  (`NodeMetrics::to_prometheus`) currently emits 114 distinct `dugite_*` series
  (132 fields on `NodeMetrics`, some internal/non-exported) — categories have grown to include
  forge-race/forge-slot-battle counters, header-validation counters, per-band peer RTT
  gauges, and BlockFetch fetcher-utilization counters (`dugite_blockfetch_busy_us_total`,
  `dugite_blockfetch_send_blocked_us_total`) alongside the original chain/sync/UTxO/peer/mempool/governance set.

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
- **[WRONG, fixed]** This ADR previously claimed the peer panel shows
  out/in/total connection counts "replacing" Uni/Bi/Duplex labels. Current
  code does the opposite: the dedicated **Connections** panel explicitly
  surfaces P2P state including inbound/outbound and cold/warm/hot *and*
  uni/bi/duplex counts (see `crates/dugite-monitor/src/main.rs` module doc
  and `ui.rs`'s `"Connections"` panel), while a separate **Peers** panel
  shows RTT bands (0-50/50-100/100-200/200+ ms) and min/avg/max RTT. The
  "misleading Uni/Bi/Duplex" framing was a point-in-time fix note, not a
  permanent design decision — the labels are back by design because they
  are the correct N2N terminology once the underlying directionality bug
  (see ADR-012) was fixed.

### Architecture

Polls `http://localhost:12798/metrics` every 1-2 seconds (configurable).
Parses Prometheus text exposition format. **[STALE, fixed]** renders a
5-panel layout via ratatui (up from the original 4): **Node** (role,
network, version, era, uptime), **Chain** (epoch progress, block/slot/tip,
density, forks, tx counts), **Connections** (P2P state, uni/bi/duplex),
**Resources** (CPU/memory/RSS), **Peers** (RTT bands) — plus a
**Governance** panel (DReps, pools, proposals, treasury, delegations) shown
in the wide-mode layout. See `crates/dugite-monitor/src/main.rs` module doc
and `layout.rs` for the current panel set.

### Trade-offs

- Polling-based rather than push-based (acceptable for 2s refresh rate).
- Terminal rendering may not work well in all terminal emulators (mitigated by crossterm's broad compatibility).

### Consequences

- SPOs can monitor node health instantly over SSH without any external tooling.
- Implemented as `crates/dugite-monitor/` — **[STALE, fixed]** now 218 tests (was 12 at ADR time).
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

- **[STALE, fixed]** The TUI now totals ~7,900 lines in `crates/dugite-config/src/` (up from the ~3,981 lines at ADR time, with 143 tests).
- Maintaining field documentation inside dugite-config creates a second source of truth alongside the mdBook docs. Mitigated by generating tuning hints from a shared data structure used by both the TUI and the docs generator.
- The interactive editor only supports the Dugite configuration format, not arbitrary Cardano node configs (different key casing, different field set).

### Consequences

- SPOs can create, edit, and validate configuration files without consulting external documentation.
- `dugite-config validate` can be added to deployment pipelines and startup scripts as a pre-flight check.
- The `dugite-config edit` diff view reduces the chance of accidental misconfiguration during live edits.
- Implemented as `crates/dugite-config/` with subcommands: `init`, `edit`, `validate`, `get`, `set`. `edit` now also supports invocation with no path — it auto-discovers running `dugite-node` processes on the local machine (via `sysinfo`/process scan) and either auto-attaches or presents a selector, using the discovered PID for Ctrl+R live-reload without a separate PID file.

---

## ADR-010: Full-Duplex N2N Connections with TxSubmission2 Responder

**Date:** 2026

**Status:** Accepted

### Context

Cardano's N2N protocol is full-duplex: each peer in a connection simultaneously acts as both a client (requesting blocks and headers) and a server (accepting transactions submitted by the remote peer). Earlier versions of Dugite's network layer only ran mini-protocols in one direction per connection, which prevented downstream peers from submitting transactions to Dugite.

### Decision

Run both the outbound mini-protocol stack (ChainSync client, BlockFetch client, TxSubmission2 client, KeepAlive client) and the inbound mini-protocol stack (ChainSync server, BlockFetch server, TxSubmission2 responder, KeepAlive server, PeerSharing responder) on every established N2N connection.

**[STALE, fixed]** This ADR originally named a `DuplexPeerConnection` type as
the implementing mechanism; no such type exists in the current codebase.
The actual implementation is `PeerConnection`
(`crates/dugite-node/src/node/peer_connection.rs`), which owns separate
client/server mini-protocol channels and spawns the client tasks
(`start_client_protocols`, protocol 2/3/4/8) and server tasks
(`start_server_protocols`, protocol 2/3/4/8 responders + PeerSharing) as
needed. Full-duplex connection state itself is tracked by a Haskell-aligned
`ConnectionState` enum (`crates/dugite-network/src/connection/state.rs`)
with a `DuplexConn` variant (doc comment: "Haskell: `DuplexState`") plus
`OutboundDup`/`OutboundIdle`/`InboundIdle`/`InboundState`/`TerminatingConn`/`Closed`,
mirroring `Ouroboros.Network`'s connection-manager state machine much more
closely than a single "DuplexPeerConnection" struct name would suggest.

### Rationale

- Cardano-node expects both sides of a connection to be active — a node that does not respond to TxSubmission2 requests will eventually be dropped by its peers.
- TxSubmission2 is a pull-based protocol: the remote peer sends `MsgRequestTxIds`, and we respond with transaction IDs from our mempool. This is low-overhead.
- Full-duplex operation is required for Dugite to function as a proper relay (accepting and forwarding transactions as well as blocks).

### Consequences

- Every established N2N connection now runs the full mini-protocol suite in both directions.
- Transactions submitted by connected peers are admitted to the local mempool after Phase-1 validation.
- The network layer is more complex but now interoperates correctly with cardano-node (**[STALE, fixed]** target is now cardano-node 11.0.1+, not the 10.x this ADR originally referenced — see `CLAUDE.md` current focus).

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

**Verified current:** `ConnectionId { local, remote }` (with an `Ord` that
sorts remote-first matching Haskell's `ConnectionId`) and the `Overwritten`
simultaneous-open handling both still live exactly as described, in
`crates/dugite-node/src/node/connection_lifecycle.rs` (not in
`dugite-network` — the connection table is a node-level orchestration
concern, keyed to `PeerConnection` lifecycle). `SO_REUSEPORT` is set in
`crates/dugite-network/src/bearer/tcp.rs`.

---

## ADR-013: On-disk durability and database directory locking

**Date:** 2026-07-30

**Status:** Accepted

**[MISSING, added]** No prior ADR covered ChainDB durability guarantees or
inter-process locking, despite this being one of the largest defect chains
found in the project's history (#926-#929, triggered by a real preprod
incident: a 38k-slot indexed hole plus a permanent all-peer sync wedge after
a hard stop).

### Context

`ImmutableDB`'s active chunk's secondary index (block offsets within the
chunk file) was memory-only until an explicit shutdown-time flush, so a hard
stop (`SIGKILL`, power loss, OOM-kill) silently lost every index entry
written since boot. Worse, `open()` silently *skipped* index-less chunks
instead of rebuilding or erroring, and `tip.meta` could disagree with the
actually-indexed chain with no reconciliation. Because ChainSync's
`build_known_points` offered the (stale) ledger tip to peers first, and a
now-fixed guard (#699) treated that offered point's mandatory initial
rollback as suspicious, the combination could wedge every peer connection
simultaneously — the node reported "connected" to peers while making zero
sync progress. There was also no advisory lock on the DB directory: two
`dugite-node` processes could open the same DB concurrently.

### Decision

1. **Per-append secondary index writes.** Index entries are written as each
   block is appended (Haskell-style), not batched until shutdown.
2. **Open-time reconciliation in BOTH open paths** (`crates/dugite-storage/src/immutable_db.rs`).
   Previously only the read-only `open()` validated; `open_for_writing` (the
   path the node actually uses) did not. Now both: the tail chunk gets full
   CRC verification with truncate-to-verified-prefix on damage (recovering
   the true end via a CRC scan over `0x82`-envelope candidates); an
   index-less non-empty tail is quarantined as `.chunk.orphaned` rather than
   silently skipped; damage found *below* the tail is a hard
   `InconsistentChunk` error, never silently dropped.
3. **`tip.meta` is trusted only when it agrees** with the (slot, hash) of the
   last indexed entry; otherwise it is clamped to the indexed chain (with
   `block_no` recovered by decoding the tip block) and rewritten (see
   `immutable_db.rs` around the `#928` comment).
4. **An `immutable/clean` marker file** (`CLEAN_MARKER = "clean"`), written
   only on a clean shutdown flush and removed at `open_for_writing`, gates
   whether the mmap `hash_index` can be reused on the next start — an
   unclean stop forces a rebuild rather than trusting a possibly-stale index.
5. **Exclusive advisory `flock` on `<db>/lock`** (`DbDirLock`,
   `crates/dugite-storage/src/db_lock.rs`) taken in `ChainDB::open` —
   equivalent to cardano-node's `withLockDB`. A second process opening the
   same DB directory fails fast, naming the holder's pid, instead of
   silently corrupting shared state.

### Consequences

- The DB is crash-safe against `SIGKILL`/power-loss: at worst, damage
  self-quarantines (`.chunk.orphaned`) rather than being silently served or
  silently discarded.
- Tests that open one DB directory twice in the same process must
  explicitly drop the first `ChainDB`/`DbDirLock` handle first.
- Two new files appear in the DB directory: `lock` and `immutable/clean`.
  `SNAPSHOT_VERSION` is unaffected — these are structural DB files, not
  ledger snapshot format.
- Startup now warns when ledger tip < immutable tip, surfacing exactly the
  divergence class that caused the original incident.

---

## ADR-014: CBOR encoder framing must match cardano-ledger-binary exactly

**Date:** 2026-07-31

**Status:** Accepted

**[MISSING, added]** New this release (v2.4.3); the underlying fixes
(#930/#932/#938) span three releases and no ADR tied them together as one
architectural rule.

### Context

Dugite's CBOR encoders were written ad hoc per call site. This produced the
same class of bug three separate times: #930 found `encode_multi_asset` /
`encode_mint` always emitted definite-length map headers, disagreeing with
Haskell's `cardano-ledger-binary` `encodeMap` above 23 entries and causing a
1-byte-too-small false `OutputValueTooLarge` rejection on a real preprod
multi-asset transaction (324-entry asset map). #932 found the *same* bug
independently reintroduced across withdrawals, the PV>=9 redeemers map form,
voting-procedures (both levels), treasury-withdrawals, committee, MIR
credentials, metadata maps, and the block aux-data segment — plus an
unrelated but adjacent bug the audit caught: `encode_voter` emitted a
32-byte StakePool credential where the CDDL wants `bstr(28)`, making
synthetic SPO votes self-undecodable. #938 found `compute_body_size`
(dugite-node's forge sizing), `encode_block`, and `compute_block_body_hash`
each independently reimplementing block-body-segment framing, so a byte
miscount in one wasn't caught by the other two agreeing.

### Decision

- Encode maps and arrays/lists/sets using cardano-ledger-binary's
  `lengthThreshold = 23` rule: a definite-length header for `len <= 23`
  items, an indefinite-length header (`0xbf…0xff` for maps, `0x9f…0xff` for
  arrays/sets) above. Implemented **once** as shared
  `encode_map_open`/`encode_map_close`/`encode_array_open` helpers in
  `crates/dugite-serialization/src/cbor.rs`
  (`ENCODE_MAP_DEFINITE_MAX` / `ENCODE_ARRAY_DEFINITE_MAX = 23`); every
  encoder call site routes through them rather than hand-rolling a header.
- **Pinned exception, do not "align":** `PlutusData::Map` and nested
  `Metadatum::Map` are always definite-length in Haskell too — routing them
  through the variable-length helpers would itself be the bug.
- Each block-body segment (tx bodies, witness sets, invalid-tx indices,
  aux-data) has exactly **one** shared encoder function
  (`encode_tx_bodies_segment`, `encode_witness_sets_segment`,
  `encode_invalid_indices_segment`, `encode_aux_data_segment` in
  `crates/dugite-serialization/src/encode/block.rs`), used by
  `encode_block`, `compute_block_body_hash`, *and* dugite-node's forge-time
  `compute_body_size` — one source of truth instead of three independent
  reimplementations.

### Consequences

- Eliminates an entire class of framing-only divergence (false Phase-1
  rejects on large maps, self-undecodable synthetic votes, off-by-N forged
  body-size declarations) by construction — a new call site literally cannot
  reintroduce the bug because it must call the shared encoder.
- Residual risk: any encoder not yet routed through the shared helpers can
  still drift; #932's audit trail is the place to check before adding a new
  Map/Array encoder site.

---

## ADR-015: Hashes are computed over original captured bytes, never re-encoded

**Date:** 2026 (retroactive; the discipline predates this write-up)

**Status:** Accepted

**[MISSING, added]** This has been an implicit, load-bearing convention
since early in the project (ADR-003 alludes to it in one line about UTxO
output CBOR) but was never stated as its own decision, despite being the
root cause of multiple historical hash-mismatch bugs.

### Context

Cardano's hashes that cover CBOR-encoded structures — `Transaction.hash`,
datum hashes, script hashes, block-body-segment hashes — are defined over
the **exact bytes as they appeared on the wire**, not over a semantic
re-encoding of the decoded Rust value. A decoder that parses bytes into a
struct and then re-serializes that struct to compute a hash will silently
produce the wrong hash whenever the original bytes used a non-canonical (but
still valid) CBOR form: indefinite- vs definite-length collections,
differing map key order from older or foreign encoders, etc. Multiple past
dugite bugs (datum/script hash mismatches, `ScriptDataHash` mismatches)
traced back to exactly this: hashing a re-encoded value instead of the
original span.

### Decision

Capture the original byte span at decode time via `KeepRaw::parse_with`
(`crates/dugite-serialization/src/decode/`) and hash those captured bytes
directly — never re-derive them by re-encoding the parsed value.
`Transaction.hash = blake2b_256(raw_body_cbor)` is set during
deserialization from the `KeepRaw`-captured span, not recomputed from the
decoded `TransactionBody`. The same discipline applies to datum hashes and
script hashes, both hashed over their original `MemoBytes` span. The single
sanctioned exception is UTxO output CBOR when no raw bytes exist (e.g.
synthetically constructed outputs with no wire origin) — those must be
re-encoded, and that re-encoding must exactly reproduce Haskell's canonical
form (indefinite-length inline datum, legacy vs. post-Alonzo output shape
detection) since there is no original span to fall back on.

### Consequences

- Hash computation is a decode-time side channel, not a re-derivation — this
  is the only way to stay byte-exact against Haskell across encoder
  differences (older/foreign wallets, non-canonical-but-valid wire bytes
  Haskell still accepts).
- This is why ADR-014's shared block-body-segment encoders matter beyond
  wire correctness: `compute_block_body_hash` and the wire-encoding path
  share the *same* segment-encoder function, so the hash and the bytes it
  claims to cover can never diverge by construction.
- Load-bearing in: mempool tx-hash dedup/identity, ChainSync/BlockFetch
  block identity, Alonzo+ script/datum witnessing, block body hash.

---

## ADR-016: Pipelined ChainSync with single-peer bulk BlockFetch

**Date:** 2026 (retroactive; validated across multiple sync-performance investigations)

**Status:** Accepted

**[MISSING, added]** No prior ADR covered ChainSync pipelining or
BlockFetch peer-fan-out strategy, and the single-peer bulk-fetch decision in
particular has previously only lived as an internal finding ("multi-peer
fetch is a validated negative"), at risk of being reintroduced as a
"performance improvement" by someone who hasn't seen that measurement.

### Context

Two related but separate throughput questions come up in any sync-pipeline
design: (1) how many ChainSync header requests should be in flight at once,
and (2) should BlockFetch pull blocks from multiple peers concurrently
during bulk sync to parallelize the download. Naive intuition says
multi-peer fetch should be strictly faster. It was implemented and measured,
and found to be the opposite: ~40% *slower* than single-peer — a validated
negative, not an unfinished TODO.

### Decision

- **ChainSync** runs an in-house pipelined state machine
  (`crates/dugite-node/src/node/sync.rs`), bursting up to
  `DUGITE_PIPELINE_DEPTH` (default 300, env-overridable) `MsgRequestNext`
  frames before waiting, refilling at ~67% (`low_mark = high_mark * 2 / 3`).
  Depth is bounded by both the configured `high_mark` AND the currently-known
  block gap to the peer's tip (`pipeline_target_depth`, #910), so depth
  collapses to 1 at the tip — matching Haskell's `pipelineDecisionLowHighMark`
  exactly, which is what makes drain-before-`MsgDone` on demotion complete
  in milliseconds instead of stalling indefinitely.
- **Bulk BlockFetch is deliberately single-peer.** Only one active fetch
  slot pulls blocks during bulk sync
  (`bfcMaxConcurrencyBulkSync=1`, matching Haskell's own default — see the
  comment in `crates/dugite-network/src/bearer/tcp.rs`). Multi-peer
  concurrent block fetch was built and measured; it was slower, not faster.
  Once ledger-apply throughput is no longer the bottleneck, the real ceiling
  is single-TCP-stream bandwidth-delay-product (public relays sit at
  250-500ms RTT; the OS default receive window caps one stream at roughly
  1-3 MB/s) — addressed by tuning `SO_RCVBUF`/`SO_SNDBUF` toward the OS hard
  cap (`DUGITE_TCP_BUFFER_BYTES`), not by adding concurrent peers. The peer
  governor explicitly excludes the active fetcher from demotion
  (`crates/dugite-network/src/peer/governor.rs`,
  `crates/dugite-network/src/peer/selection.rs`) so the single fetch slot is
  never yanked out from under an in-progress bulk sync.

### Consequences

- Sync throughput is governed by header-pipeline depth and TCP window
  tuning, not by peer fan-out; reintroducing multi-peer concurrent block
  fetch as a "speedup" should not happen without repeating the measurement
  that falsified it the first time.
- "4 concurrent block fetchers", used informally elsewhere, refers to
  independent range-fetch slots within a *single* active peer's sliding
  window, not 4 concurrent peers — do not conflate the two.
- References: `crates/dugite-node/src/node/sync.rs` (pipeline),
  `crates/dugite-network/src/bearer/tcp.rs` (TCP buffer tuning + the
  single-fetcher rationale comment), `crates/dugite-network/src/peer/governor.rs` /
  `peer/selection.rs` (active-fetcher exclusion from demotion).
