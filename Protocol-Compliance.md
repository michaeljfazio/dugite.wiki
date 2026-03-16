# Protocol Compliance

Current status of Cardano protocol compliance across all feature areas.

## Validation Status

### Mainnet Full Sync
- **13,159,707 blocks** processed across all 7 eras
- **99.98% blocks applied** (2 skipped pre-fix, 0 post-fix)
- All era transitions clean: Byron→Shelley→Allegra→Mary→Alonzo→Babbage→Conway
- **11,164,054 UTxOs** at mainnet tip

### Preview Testnet
- **4,111,000+ blocks** synced to tip
- **0 validation errors** (post all fixes)
- **2,939,000+ UTxOs** correct

## Consensus

| Feature | Status |
|---------|--------|
| Ouroboros Praos leader election (VRF) | :white_check_mark: |
| KES signature validation (Sum6Kes) | :white_check_mark: |
| Epoch nonce computation | :white_check_mark: |
| Chain selection (longest chain) | :white_check_mark: |
| Epoch transitions (mark/set/go) | :white_check_mark: |
| RUPD deferred reward timing | :white_check_mark: |
| Byron EBB chain continuity | :white_check_mark: |
| LoE enforcement | :white_check_mark: |
| GSM state machine (tip age tracking) | :white_check_mark: |

## Ledger

| Feature | Status |
|---------|--------|
| Phase-1 transaction validation | :white_check_mark: |
| Phase-2 Plutus V1/V2/V3 evaluation | :white_check_mark: |
| Plutus V1/V2 success criteria (Haskell-compatible) | :white_check_mark: |
| Native script evaluation | :white_check_mark: |
| Fee calculation (is_valid byte excluded) | :white_check_mark: |
| CIP-0112 tiered reference script fees | :white_check_mark: |
| Script data hash (reference scripts included) | :white_check_mark: |
| Byron UTxO validation | :white_check_mark: |
| Certificate processing (all Conway types) | :white_check_mark: |
| Credential type discrimination (key vs script) | :white_check_mark: |
| Mempool epoch boundary revalidation | :white_check_mark: |

## Governance (CIP-1694)

| Feature | Status |
|---------|--------|
| DRep registration/voting/delegation | :white_check_mark: |
| Constitutional committee | :white_check_mark: |
| All 7 governance action types | :white_check_mark: |
| Ratification thresholds | :white_check_mark: |
| Proposal lifecycle + deposit refunds | :white_check_mark: |
| Constitution tracking | :white_check_mark: |

## Networking

| Feature | Status |
|---------|--------|
| N2N V14/V15/V16 | :white_check_mark: |
| N2C V16-V22 | :white_check_mark: |
| All 39 LocalStateQuery tags | :white_check_mark: |
| Pipelined ChainSync (depth 150) | :white_check_mark: |
| Multi-peer BlockFetch (4 fetchers) | :white_check_mark: |
| Peer sharing (outbound-only) | :white_check_mark: |
| Block relay to downstream peers | :white_check_mark: |
| cncli compatibility (all 8 commands) | :white_check_mark: |

## CLI

| Feature | Status |
|---------|--------|
| 33+ cardano-cli compatible subcommands | :white_check_mark: |
| Transaction build with auto-balance | :white_check_mark: |
| Plutus script witness support | :white_check_mark: |
| Leadership schedule computation | :white_check_mark: |

## Block Production

| Feature | Status |
|---------|--------|
| VRF proof generation | :white_check_mark: |
| KES signing | :white_check_mark: |
| Opcert counter tracking | :white_check_mark: |
| Block forging pipeline | :white_check_mark: |
| Block announcement | :white_check_mark: |
| Live block forged on testnet | :construction: Pending (next epoch) |
