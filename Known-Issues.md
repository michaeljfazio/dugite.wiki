# Known Issues

Current known issues in Torsten, with status and workarounds where available.

## Active Issues

### Byron EBB Handling Broken (Mainnet)

**Severity:** High
**Affects:** Mainnet sync
**Status:** Fix in progress

Mainnet sync stalls at Byron epoch boundaries due to incorrect handling of Byron Epoch Boundary Blocks (EBBs). EBBs are a legacy artifact of the Byron era that do not exist on newer testnets (preview, preprod) but are present on mainnet.

**Workaround:** Use preview or preprod testnet for development and testing. Mainnet sync from genesis is blocked until this is resolved. Mithril snapshot import can bypass the Byron era for mainnet.

---

### uplc v1.1.21 Marginal CPU Budget Divergence

**Severity:** Low
**Affects:** A small number of historical transactions with complex PlutusV2 scripts
**Status:** Mitigated with tolerance

The `uplc` evaluator (v1.1.21) produces CPU budget results that diverge by approximately 0.04% from the Haskell Plutus evaluator for certain complex PlutusV2 scripts. This causes `ValidationTagMismatch` errors during chain sync for a handful of historical blocks.

**Mitigation:** Torsten applies a tolerance mode during chain sync that trusts the on-chain consensus decision for marginal budget differences. This tolerance does **not** apply to mempool validation or block production, where strict evaluation is enforced. See [ADR-003](Architecture-Decision-Records#adr-003-plutus-validationtagmismatch-tolerance) for the full rationale.

**Root cause:** Minor differences in integer arithmetic and CEK machine step counting between the Rust `uplc` crate and the Haskell `plutus-core` reference implementation.

---

### Dependabot: 1 Low-Severity Vulnerability

**Severity:** Low
**Status:** Tracked

There is 1 low-severity dependency vulnerability flagged by Dependabot. It does not affect runtime security of the node.

---

## Resolved Issues

_No resolved issues documented yet. Issues will be moved here as they are fixed._
