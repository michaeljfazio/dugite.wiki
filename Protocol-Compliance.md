# Protocol Compliance

Current compliance status of Torsten against the Cardano protocol specification and cardano-node behavior. This table reflects the state as of the latest development on `main`.

## Consensus

| Feature | Status | Notes |
|---------|--------|-------|
| Ouroboros Praos | :white_check_mark: | Full implementation with VRF leader check |
| Chain selection (max-valid-header) | :white_check_mark: | Longest chain rule with tie-breaking |
| VRF leader election | :white_check_mark: | 34-digit fixed-point arithmetic matching Haskell FixedPoint E34 |
| TPraos (Shelley-Alonzo, proto < 7) | :white_check_mark: | Raw 64-byte VRF output, certNatMax=2^512 |
| Praos (Babbage+, proto >= 7) | :white_check_mark: | Blake2b-256 VRF hash, certNatMax=2^256 |
| KES signing/verification (Sum6Kes) | :white_check_mark: | Period evolution, non-fatal during sync |
| Opcert counter tracking | :white_check_mark: | Replay protection for operational certificates |
| Epoch transitions (mark/set/go) | :white_check_mark: | Deferred RUPD matching Haskell timing |
| Byron/EBB support | :warning: | Byron EBB handling broken on mainnet (see [Known Issues](Known-Issues)) |

## Ledger

| Feature | Status | Notes |
|---------|--------|-------|
| UTxO-HD (LSM-backed UTxO store) | :white_check_mark: | Custom torsten-lsm with WAL |
| Phase-1 transaction validation | :white_check_mark: | All Shelley-Conway era rules |
| Phase-2 Plutus validation | :white_check_mark: | PlutusV1/V2/V3 via uplc |
| Multi-asset support | :white_check_mark: | Native tokens, minting policies |
| Staking certificates | :white_check_mark: | Registration, delegation, deregistration |
| Pool registration/retirement | :white_check_mark: | Full lifecycle |
| Reward calculation | :white_check_mark: | Cross-reduced i128 rational arithmetic |
| Withdrawals | :white_check_mark: | Reward account withdrawals |
| Inline datums (CIP-32) | :white_check_mark: | Up to 16KB |
| Reference inputs (CIP-31) | :white_check_mark: | |
| Reference scripts (CIP-33) | :white_check_mark: | Tiered fee calculation (CIP-0112) |
| Collateral handling | :white_check_mark: | Collateral consumed on Phase-2 failure |
| Invalid tx processing | :white_check_mark: | `is_valid: false` skips regular inputs/outputs |

## Governance (CIP-1694 / Conway)

| Feature | Status | Notes |
|---------|--------|-------|
| DRep registration/voting | :white_check_mark: | Activity tracking with `drep_activity` epochs |
| SPO voting | :white_check_mark: | 5 threshold categories |
| Constitutional Committee | :white_check_mark: | No-confidence state tracking |
| Governance proposals | :white_check_mark: | Parameter changes, hard forks, treasury, committee updates |
| Ratification thresholds | :white_check_mark: | Exact rational arithmetic (u128 cross-multiplication) |
| Constitution query | :white_check_mark: | Anchor + optional guardrail script |

## Network

| Feature | Status | Notes |
|---------|--------|-------|
| N2N Handshake | :white_check_mark: | V14/V15 protocol versions |
| N2N ChainSync | :white_check_mark: | Pipelined, depth 150 (configurable) |
| N2N BlockFetch | :white_check_mark: | 4 concurrent fetchers |
| N2N TxSubmission2 | :white_check_mark: | |
| N2N KeepAlive | :white_check_mark: | |
| N2N Block serving | :white_check_mark: | Via BlockProvider trait |
| N2N Block announcement | :white_check_mark: | Broadcast to downstream peers |
| N2C LocalChainSync | :white_check_mark: | Per-client cursor |
| N2C LocalStateQuery | :white_check_mark: | Tags 0-38 fully implemented |
| N2C LocalTxSubmission | :white_check_mark: | Phase-1/Phase-2 validation |
| N2C LocalTxMonitor | :white_check_mark: | |
| N2C Protocol versions | :white_check_mark: | V16-V22, bit-15 encoding |
| Ledger peer discovery | :white_check_mark: | SPO relays from pool_params |
| Peer reputation/scoring | :white_check_mark: | EWMA latency, failure decay |
| Mithril snapshot import | :white_check_mark: | Digest verification, resume support |

## CLI

| Feature | Status | Notes |
|---------|--------|-------|
| cardano-cli compatibility | :white_check_mark: | 33+ subcommands |
| Key generation (Ed25519) | :white_check_mark: | |
| Address construction | :white_check_mark: | |
| Transaction building | :white_check_mark: | |
| Query commands | :white_check_mark: | tip, utxo, protocol-parameters, stake-pools, constitution |
| Text envelope format | :white_check_mark: | Compatible with cardano-cli key files |

## Metrics and Observability

| Feature | Status | Notes |
|---------|--------|-------|
| Prometheus endpoint | :white_check_mark: | Port 12798 |
| Block/slot/epoch counters | :white_check_mark: | |
| Sync progress | :white_check_mark: | Percentage-based |
| Mempool metrics | :white_check_mark: | tx count, bytes |
| UTxO/delegation counts | :white_check_mark: | |
| Treasury balance | :white_check_mark: | |
