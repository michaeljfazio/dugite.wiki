# Protocol Compliance

Current status of Cardano protocol compliance across all feature areas. Last updated: 2026-05-23.

Wire format: in-house multi-era CBOR (dugite-serialization + dugite-uplc). Note that 28-byte hashes (DRep keys, pool voter keys, required signers) must be padded to 32 bytes via `Hash28::to_hash32_padded()` — `Hash<32>::from()` must not be called directly on a 28-byte hash.

## Validation Status

### Preview Testnet
- **4,111,000+ blocks** synced to tip with 0 validation errors
- **2,939,000+ UTxOs** correct
- Running as **Sandstone Pool [SAND]** (pool ID: `6954ec11cf7097a693721104139b96c54e7f3e2a8f9e7577630f7856`)

### Mainnet Full Sync (v0.3.0-alpha)
- **13,159,707 blocks** processed across all 7 eras
- **99.98% blocks applied** (2 skipped pre-fix, 0 post-fix)
- All era transitions clean: Byron→Shelley→Allegra→Mary→Alonzo→Babbage→Conway
- **11,164,054 UTxOs** at mainnet tip

## Consensus

| Feature | Status |
|---------|--------|
| Ouroboros Praos leader election (VRF) | Yes |
| KES signature validation (Sum6Kes) | Yes |
| Epoch nonce computation (per-block, cross-epoch batches) | Yes |
| Chain selection (longest chain) | Yes |
| Epoch transitions (mark/set/go) | Yes |
| RUPD deferred reward timing | Yes |
| Byron EBB chain continuity | Yes |
| LoE enforcement | Yes |
| GSM state machine (tip age tracking) | Yes |
| Fork recovery (3-peer threshold before Origin reset) | Yes |

## Ledger

| Feature | Status |
|---------|--------|
| Phase-1 transaction validation | Yes |
| Phase-2 Plutus V1/V2/V3 evaluation | Yes |
| Plutus V1/V2 success criteria (Haskell-compatible) | Yes |
| Vote/Propose redeemer validation | Yes |
| Datum witness validation | Yes |
| Treasury withdrawal Phase-1 validation | Yes |
| Script data hash enforcement | Yes |
| Block-level ExUnits budget enforcement | Yes |
| Reference script size limit enforcement | Yes |
| Plutus V3 Unit check (per-redeemer, not transaction-wide) | Yes |
| Native script evaluation | Yes |
| Fee calculation (is_valid byte excluded) | Yes |
| CIP-0112 tiered reference script fees | Yes |
| Script data hash (reference scripts included) | Yes |
| Byron UTxO validation | Yes |
| Certificate processing (all Conway types) | Yes |
| Credential type discrimination (key vs script) | Yes |
| Mempool input-conflict checking | Yes |
| Mempool TTL sweep | Yes |
| Mempool epoch boundary revalidation | Yes |
| Phase-1 validation: always insert outputs on confirmed blocks | Yes |

## Governance (CIP-1694)

| Feature | Status |
|---------|--------|
| DRep registration/voting/delegation | Yes |
| Constitutional committee | Yes |
| All 7 governance action types | Yes |
| Ratification thresholds | Yes |
| Proposal lifecycle + deposit refunds | Yes |
| Constitution tracking | Yes |

## Networking

| Feature | Status |
|---------|--------|
| N2N V14/V15 | Yes |
| N2C V16-V22 | Yes |
| Full-duplex N2N connections (DuplexPeerConnection) | Yes |
| TxSubmission2 responder on all N2N connections | Yes |
| All 39 LocalStateQuery tags | Yes |
| Pipelined ChainSync (depth 300, configurable) | Yes |
| Multi-peer BlockFetch (4 fetchers) | Yes |
| Peer sharing (outbound-only) | Yes |
| Block relay to downstream peers (ConnectionId tuple keying, simultaneous-open Overwritten, SO_REUSEPORT) | Yes — verified loopback BP+relay 2026-04-29 |
| Peer rollback isolation (MsgRollBackward does not regress global ledger) | Yes — fixed 2026-04-21 |
| Fork switch to immutable-tip anchor | Yes — fixed 2026-04-22 |
| Governor Connect: concurrency cap, dedup, circuit breaker | Yes |
| cncli compatibility (all 8 commands) | Yes |

## CLI

| Feature | Status |
|---------|--------|
| 38+ cardano-cli compatible subcommands | Yes |
| Transaction build with auto-balance | Yes |
| Plutus script witness support | Yes |
| Leadership schedule computation | Yes |
| `stake-pool metadata-hash` | Yes |
| `transaction calculate-min-fee` (enhanced: ref scripts, ExUnits) | Yes |
| `transaction calculate-min-required-utxo` | Yes |
| `query slot-number` | Yes |
| `query kes-period-info` | Yes |

## Block Production

| Feature | Status |
|---------|--------|
| VRF proof generation | Yes |
| KES signing | Yes |
| Opcert counter tracking | Yes |
| Block forging pipeline | Yes |
| Forge ticker (pipeline_depth guard removed) | Yes |
| Block announcement | Yes |
| Live block forged on testnet | Yes — verified on-chain 2026-05-04 (accepted by cardano-node 10.6.2 relay, orphaned by slot-battle) |
| Sustained multi-block production | Soak testing — Sandstone σ ≈ 0.0000247, ~0.1 blocks/epoch |

## Tooling

| Feature | Status |
|---------|--------|
| dugite-monitor terminal dashboard | Yes |
| dugite-config interactive TUI editor | Yes |
| Prometheus metrics (28+ metrics, port 12798) | Yes |
| Grafana dashboard (config/grafana-dashboard.json) | Yes |
| Soak test script (scripts/soak-test.sh) | Yes |
| Koios cross-validation | Yes |
