# Known Issues

Last verified: 2026-08-01, against `gh issue list --state open` on
`michaeljfazio/dugite`.

## Current status: zero open issues

The issue tracker has **no open issues** right now. Nine issues were closed
across the v2.4.3 work: six serialization/CLI correctness issues from the
Haskell-alignment sweep (2026-07-31), and three found the next day while
cross-checking the documentation against the code (2026-08-01). They're
summarized below for context; treat this page as "nothing known to be broken
today," not as a guarantee of no bugs. If you find one, please open an issue.

## Recently resolved (v2.4.3, closed 2026-07-31)

Six issues, all `serialization`/`cli` scope, found in the same audit pass:

- **#938** — array/list/set CBOR encoders now follow `cardano-ledger-binary`'s
  `variableListLenEncoding` (definite length for <=23 items, indefinite above)
  — previously definite everywhere. This is the same rule the #930/#932 fixes
  applied to CBOR maps, extended to the array/set half of the encoder.
- **#939** — Conway witness-set keys 0/1/2/3/6/7 now carry the CBOR tag-258
  set marker (`encodeWithSetTag`, PV>=9), confirmed against a real Conway
  block.
- **#940** — Conway certificates and `proposal_procedures` are an OSet, not a
  Set: dugite was **sorting** certificates, which reorders them — and
  certificate order is semantically load-bearing in the Haskell encoding, so
  the sort was a correctness bug, not a normalization. Proposals now also
  carry the tag-258 marker.
- **#937** — nested indefinite-length metadatum now decodes (Haskell's
  decoder is liberal and accepts both definite and indefinite forms; dugite's
  peek-based gate was rejecting one of them).
- **#936** — Dijkstra's (the experimental, unreleased next era)
  `sub_transactions` field is an OMap encoded as a bare value array in
  `cardano-ledger` master, not the keyed map dugite was emitting.
- **#935** — cardano-cli surface-parity backlog: flag aliases, output
  formats, era-prefix strictness, and CBOR-envelope-unwrap siblings of the
  #934 fix.

Full detail on any of these: `gh issue view <n>`.

## Also resolved (v2.4.3, closed 2026-08-01)

Three defects found by cross-checking the docs against the code — all the same
shape: something that looks wired up and is not.

- **#941** — the effective metrics port was resolved by two different pieces of
  code that disagreed. `--help` advertised 12798, the binary used 12796, and
  `config.rs`'s test module carried its own mirror of the rule that both
  defaulted to 12798 *and* omitted the `TurnOnLogMetrics=false` branch — so the
  tests passed while validating a rule the binary does not implement. There is
  now one `resolve_metrics_port`, and the default is **12796** (deliberately
  off cardano-node's 12798, since the two are routinely co-located).
- **#942** — `--log-retention-days` parsed, appeared in `--help`, and deleted
  nothing: `cleanup_old_logs` was `#[cfg(test)]` (absent from release builds
  entirely) and the `start_log_cleanup_task` its docs referenced did not exist.
  A long-running node with `--log-output file` grew its log directory without
  bound. Now wired up, with tests that drive the spawned task end-to-end.
- **#943** — `BlockFetchLogicTask` was spawned in production but no peer was
  ever registered with it, so it ticked over an empty set forever. It was the
  implementation that *looked* like the Haskell-parity design, which is how the
  architecture docs came to describe a multi-peer fetch pool dugite does not
  have. Deleted; the live path is
  `ConnectionLifecycleManager::make_blockfetch_task` (single contested fetcher,
  matching Haskell's `bfcMaxConcurrencyBulkSync = 1`).

## Known limitations (working as intended)

These are architectural constraints or open-ended measurement gaps, not
bugs — kept here because they shape what to expect, not because they're
tracked as defects.

### Sustained block-production statistical confidence

Dugite forges blocks on preview and preprod as Sandstone Pool `[SAND]`
(pool IDs: preview `6954ec11cf7097a693721104139b96c54e7f3e2a8f9e7577630f7856`,
preprod `pool1uju7fuqzv...nh0ch`). A dugite-forged block was accepted
on-chain by a cardano-node relay as early as 2026-05-04, and the pipeline
(VRF leader check, KES signing, opcert, forge, announce) has been
end-to-end functional since. Sandstone's stake share on these test networks
is small, so building high statistical confidence that block production
stays correct over many epochs — as opposed to having been observed correct
for a handful of blocks — requires a long observation window. Soak testing
is ongoing; this is a confidence-building activity, not a known defect.

### Dependency advisories

All Dependabot alerts against this repository are currently `fixed` or
`dismissed` — none are open. Two `curve25519-dalek` timing-variability
advisories were dismissed (issue #901, closed 2026-07-28): the fix would
require moving off a wire-pinned VRF/KES crypto stack, so the residual risk
was accepted rather than left open indefinitely. If you're auditing
dependencies, re-run `gh api repos/:owner/:repo/dependabot/alerts` rather
than trusting this snapshot, since new advisories land continuously.

### UPLC conformance corpus coverage

The upstream Plutus conformance suite (999 cases, tracked in
`crates/dugite-uplc/tests/conformance_skip.txt`) passes 100% with an empty
skip list. The corpus itself is generated against a single semantics variant
(PlutusV3 / "van Rossem", no per-protocol-version parameterization), so a
100% pass rate demonstrates CEK-machine and builtin correctness but cannot,
by construction, catch a protocol-version gating bug or a flat-encoding
wire-ID bug specific to an older language version. See
[Protocol Compliance](Protocol-Compliance) for how this is covered elsewhere.
