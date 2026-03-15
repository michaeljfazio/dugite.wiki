# Known Issues

Current known issues in Torsten, with status and workarounds where available.

## Active Issues

### uplc Plutus CPU Budget Divergence (#80)

**Severity:** Medium
**Affects:** Complex PlutusV2 scripts near budget limits on preview/mainnet
**Status:** Investigating upstream fix ([aiken-lang/aiken#b1b92f5](https://github.com/aiken-lang/aiken/commit/b1b92f5dd140f2014057b4ca0fe80b9d9829c1e7))

The `uplc` evaluator produces CPU budget results that diverge from the Haskell Plutus evaluator for certain complex PlutusV2 scripts (Liqwid Oracle, Agora-pro). Overages range from 1,434 to 568,594 CPU steps.

**Mitigation:** Torsten trusts the on-chain consensus for marginal budget differences during chain sync. Strict evaluation is enforced for mempool admission and block production.

**Upstream:** Aiken commit b1b92f5 fixes `Data::integer` conversion for large negative bigints — may resolve the divergence. Torsten now depends on uplc from git main (includes this fix). Monitoring for confirmation.

---

### Mainnet Byron→Shelley Transition Not Yet Validated

**Severity:** Medium
**Affects:** Full mainnet sync
**Status:** Testing in progress

The Byron→Shelley hard fork at mainnet epoch 208 (slot 4,492,800) has not yet been validated. Byron-era sync works correctly (115K blocks, 5 epoch boundaries confirmed), but the era transition itself is untested.

**Workaround:** Use Mithril snapshot import for mainnet (skips Byron era entirely).

---

### Dependabot: 2 Low-Severity Vulnerabilities

**Severity:** Low
**Status:** Tracked

Two low-severity dependency vulnerabilities flagged by Dependabot. They do not affect runtime security.

---

## Resolved Issues

### Byron EBB Handling (Fixed in v0.2.0-alpha)

Byron Epoch Boundary Blocks were silently discarded by ChainSync, causing mainnet sync to stall at every Byron epoch boundary. Fixed with three-layer approach: network EBB hash extraction, ledger EBB-aware tip advancement, node sync loop EBB bridging. Validated on mainnet: 115K blocks, 5 epoch transitions, 0 errors.

### PageOverflow for Large UTxO Values (Fixed in v0.2.0-alpha)

SSTable page format could not handle entries >4088 bytes, silently dropping Cardano UTxOs with large inline datums (~13KB). Fixed with u32 data_end, jumbo pages, and 64KB default page size.

### Stale Peer Detection on Mainnet (Fixed in v0.2.0-alpha)

`current_wall_clock_slot()` didn't account for Byron era 20-second slots, causing all mainnet peers to be rejected as stale. Fixed by computing Byron duration separately.
