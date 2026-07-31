# Protocol Compliance

This page catalogues dugite's compatibility with the Cardano protocol at the level of features and capabilities. It complements two other surfaces:

- The mdBook [Conformance Test Suite](https://michaeljfazio.github.io/dugite/reference/conformance.html) page describes the upstream test corpus that verifies wire-format and evaluation fidelity.
- The wiki [Known Issues](Known-Issues) page tracks open gaps and follow-ups.

The features below are implemented and covered by the workspace test suite; the strength of evidence varies per claim, noted inline where it matters. Target is byte-exact compatibility with cardano-node 11.0.1 on preview (PV11) and preprod.

## Overview

Dugite targets feature-level parity with `cardano-node` at the current network protocol version (PV11 on preview as of this writing), backed by byte-exact wire-format compatibility via an in-house multi-era CBOR decoder. Parity is demonstrated by three distinct kinds of evidence, which don't all carry the same weight:

- **Upstream conformance corpus** — replays real IntersectMBO fixtures (see the mdBook conformance page) offline, no live network involved. Strongest evidence for wire-format and evaluation fidelity, weakest for end-to-end behavior.
- **Release QA (`devnet-validate`)** — a local, isolated 3-node devnet (dugite-bp + dugite-relay + a real cardano-node relay), run before every release. This is where round-trip block production, tx-zoo transaction coverage, and cardano-cli/dugite-cli LSQ parity get exercised. It is **not** the public network — see the per-release reports in `reports/devnet-validate/` (e.g. `v2.4.2.json`, 558 canonical blocks across 3 rounds) for what was actually covered on a given release.
- **Public testnet soak** — separately, dugite runs as Sandstone Pool `[SAND]` on the public preview and preprod testnets, including live block production. This is ongoing and ad hoc, not a per-release gate; see [Known Issues](Known-Issues) for its current confidence caveats.

Per-epoch ledger-state cross-validation against `cardano-cli debug log-epoch-state` from a synced cardano-node is used when investigating a specific reward/pot divergence, not as a standing regression gate.

## Supported protocol versions

| PV | Era | Status |
|---|---|---|
| 1 | Byron | full |
| 2 | Shelley | full |
| 3 | Allegra | full |
| 4 | Mary | full |
| 5 | Alonzo | full |
| 6 | Alonzo (intra-era) | full |
| 7 | Babbage | full |
| 8 | Babbage (intra-era) | full |
| 9 | Conway | full |
| 10 | Conway (intra-era) | full |
| 11 | Conway (preview) | full |
| 12 | Dijkstra | experimental, unreleased |

Preview is at PV11 today and requires cardano-node 11.0.1+ peers.

Dijkstra (PV12) support exists in the codebase — the `Era` enum and
serialization paths handle it — but it is gated behind the
`experimental_hard_forks_enabled` config flag (default `false`) because no
public Cardano network has activated it yet. It should be treated as
in-progress, not a compliance claim: `cardano-ledger`'s own Dijkstra CDDL is
still moving (see issue #936's history for a wire-shape change caught this
way), so dugite tracks it rather than commits to byte-exactness on it.

## Eras

| Era | Status | Notes |
|---|---|---|
| Byron | full | EBB chain continuity preserved across the Byron → Shelley boundary |
| Shelley | full | — |
| Allegra | full | — |
| Mary | full | Multi-asset support |
| Alonzo | full | Plutus V1, collateral, ex-units |
| Babbage | full | Plutus V2, inline datums, reference scripts, reference inputs |
| Conway | full | Plutus V3, CIP-1694 governance, DRep delegation, CIP-381 builtins |

## Cryptography

- Ed25519 and Ed25519-Extended (key derivation, transaction witnesses)
- VRF — Praos v03 batch-compatible. The `cardano-base` upstream VRF test vectors pass byte-for-byte.
- KES — Sum6Kes (operational-key signatures over block headers)
- Blake2b-224 and Blake2b-256 (hashes)
- BLS12-381 — pairing, G1/G2 add/scal-mul/compress, used by Plutus V3 CIP-381 builtins
- Schnorr Secp256k1 — BIP-340 `verify_raw` semantics, used by the Plutus `verifySchnorrSecp256k1Signature` builtin
- Plutus builtin crypto coverage: `verifyEd25519Signature`, `verifyEcdsaSecp256k1Signature`, `verifySchnorrSecp256k1Signature`, all `bls12_381_*` builtins, `keccak_256`, `ripemd_160`

## Plutus script evaluation

In-house UPLC CEK machine (`dugite-uplc`). Supports script languages V1, V2, and V3. The 999-case upstream evaluation suite passes 100% with an empty skip list (see the mdBook [Conformance Test Suite](https://michaeljfazio.github.io/dugite/reference/conformance.html) page for the suite-by-suite breakdown).

The CEK machine wires per-language and per-machine cost models, applies CIP-122 bit ordering, handles BLS little-endian scalar encoding with null augmentation, and implements `case`-on-`Const`. The PlutusV2 cost-model fallback uses the pre-Babbage default to remain consistent with cardano-node on pre-ParameterChange chains.

## Serialization

In-house multi-era CBOR decoder (`dugite-serialization`). Strict by default:

- Defensive size-bound checks on every wire-level decode field, run before any crypto verification. Header decode invokes `check_header_field_sizes` at five sites where a malformed frame would otherwise bypass VRF leader, VRF binding, or opcert verification.
- Byron-era block-header decode hardening (issue #613-class).
- Pre-Conway PPUP decoder applies update proposals carried in tx body key 6 for Shelley, Allegra, Mary, Alonzo, and Babbage.
- All hash-typed fields are length-checked at decode; 28-byte hashes are not silently widened to 32 bytes.

## Consensus

- Ouroboros Praos leader election (VRF + active-slot coefficient)
- KES signature validation (Sum6Kes)
- Epoch nonce computation (per-block, cross-epoch batches, candidate windowing)
- Chain selection — longest chain with Conway `RestrictedVRFTiebreaker`
- Epoch transitions — mark / set / go snapshot model, reward distribution from the go snapshot
- Hard-fork combinator (HFC) era transitions with explicit protocol-version bumps: Byron→Shelley, Shelley→Allegra, Allegra→Mary, Mary→Alonzo, Alonzo→Babbage, Babbage→Conway
- RUPD (deferred reward) timing — consumes `prevPParams`, byte-exact reward calculation
- `isOverlaySlot` canonical check (replaces the older `d_value` shortcut)
- Byron EBB chain continuity
- Limit of Eagerness (LoE) enforcement
- GSM (Genesis State Machine) tip-age tracking
- CSJ (Chain-Sync Jumping) Phase A genesis sync mode (gated via `--consensus-mode genesis`)
- Fork recovery — 3-peer threshold before Origin reset

## Ledger

- Phase-1 transaction validation across all eras
- Phase-2 Plutus V1 / V2 / V3 evaluation with per-redeemer Unit check
- Block-level ExUnits budget enforcement
- Reference script size limit enforcement
- CIP-0112 tiered reference-script fees
- Vote and Propose redeemer validation
- Datum witness validation; inline datums; reference inputs
- Treasury withdrawal Phase-1 validation
- Script-data-hash enforcement (reference scripts included)
- Native script evaluation (timelock, all/any/m-of-n)
- Fee calculation with the `is_valid` byte excluded from the hash
- Byron UTxO validation
- Certificate processing — all Conway certificate types
- Credential type discrimination (key vs script)
- Mempool — input-conflict checking, TTL sweep, epoch-boundary revalidation
- Invalid transactions (`is_valid: false`) consume collateral, add `collateral_return`, skip regular inputs and outputs

## Governance (CIP-1694)

- DRep registration, voting, and delegation
- Constitutional committee membership and voting
- All seven governance action types
- Ratification thresholds — DRep / SPO / CC, varying by action type
- Proposal lifecycle with deposit refunds on enactment, expiry, or removal
- Constitution tracking

## Networking

- Ouroboros mini-protocols — ChainSync, BlockFetch, TxSubmission2, KeepAlive
- N2N protocol versions V14 / V15
- N2C protocol versions V16 through V23
- All 40 LocalStateQuery query tags (tags 0-39, verified against
  `handle_shelley_query` in `crates/dugite-node/src/node/n2c_query/mod.rs`
  — includes tag 39, `GetDRepDelegations`, added for V23)
- Full-duplex N2N connections (`DuplexPeerConnection`)
- TxSubmission2 responder on every N2N connection
- Pipelined ChainSync — default depth 300, configurable via `DUGITE_PIPELINE_DEPTH`
- Multi-peer BlockFetch — four concurrent fetchers
- Peer sharing — outbound-only by default
- Ledger-based peer discovery — SPO relay addresses extracted from `pool_params` past `useLedgerAfterSlot`
- DNS SRV peer discovery
- Inbound per-IP rate limiting on the listener accept loop
- Block relay to downstream peers — ConnectionId tuple keying, Overwritten simultaneous-open semantics, SO_REUSEPORT listener
- Peer rollback isolation — `MsgRollBackward` does not regress the global ledger
- Fork switch to immutable-tip anchor
- Governor — concurrency cap, dedup, circuit breaker
- N2C server support for the third-party `cncli` tool: dugite-node exposes
  the specific LocalStateQuery responses `cncli` depends on (for example
  `DebugNewEpochState`, tag 12, for `cncli snapshot`'s per-credential mark
  snapshot). This is a node-side wire-compatibility property, not a
  `dugite-cli` subcommand — `cncli` is a separate external binary that talks
  N2C directly to whichever node it's pointed at.

## CLI

- 38+ cardano-cli compatible subcommands
- Transaction build with auto-balance and Plutus script-witness support
- Leadership-schedule computation
- `stake-pool metadata-hash`
- `transaction calculate-min-fee` — reference scripts and ExUnits supported
- `transaction calculate-min-required-utxo`
- `query slot-number`
- `query kes-period-info`

## Block production

- VRF proof generation
- KES signing with operational-certificate counter tracking
- Block forging pipeline (`pipeline_depth` guard removed)
- Block announcement on every connected peer
- Live block production verified on preview as Sandstone Pool [SAND]

## Tooling

- `dugite-monitor` — ratatui terminal dashboard, real-time metrics polled from Prometheus
- `dugite-config` — interactive TUI configuration editor with tree navigation, inline editing, type validation, and diff view
- Prometheus metrics — 110+ metrics (114 distinct `dugite_*` series
  registered in `crates/dugite-node/src/metrics.rs` at time of writing),
  default port 12798
- Grafana dashboard (`config/grafana-dashboard.json`)
- Koios cross-validation

## Defensive controls

Every external input — N2N frames, N2C frames, CBOR payloads, blocks, and transactions — is treated as adversarial. Parse-boundary rejection over silent skip. Defensive bounds checks run before any cryptographic verification. Body-hash algorithm parity and mempool/apply parity are enforced. Defence-in-depth applies at every layer; a single malformed message cannot bypass downstream validation.

## Verification

- [Conformance Test Suite](https://michaeljfazio.github.io/dugite/reference/conformance.html) — the upstream replay corpus.
- [Benchmarks](https://michaeljfazio.github.io/dugite/reference/benchmarks.html) — performance evidence.
- [Known Issues](Known-Issues) — open gaps and follow-ups.
