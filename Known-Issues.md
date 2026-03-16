# Known Issues

Current known issues in Torsten, with status and workarounds where available.

## Active Issues

### #83 — Extract Tests from state/mod.rs

**Severity:** Low (code quality)
**Status:** Open

`state/mod.rs` contains ~7,840 lines of inline tests. Should be extracted to a separate `tests.rs` file for navigation and compile time improvements.

### #76 — Evaluate blake2b_simd Performance on x86_64

**Severity:** Low (performance investigation)
**Status:** Open

Performance evaluation of blake2b_simd vs current blake2b implementation on x86_64 hardware.

### Dependabot: 2 Low-Severity Vulnerabilities

**Severity:** Low
**Status:** Tracked

Two low-severity dependency vulnerabilities flagged by Dependabot. They do not affect runtime security.

---

## Resolved Issues

### #80 — Plutus Budget Swap (Fixed in v0.3.0-alpha)

`eval_phase_two_raw` was called with `(mem, steps)` instead of `(steps, mem)`, giving scripts a 714× CPU undercount (14M instead of 10B). Root cause: argument field order mismatch.

### #81 — FeeTooSmall Off-by-One (Fixed in v0.3.0-alpha)

Haskell's `toCBORForSizeComputation` uses a 3-element array (omitting `is_valid`), but we used the full 4-element CBOR size. The 1-byte difference = 44 lovelace overcounting.

### #82 — ScriptDataHash Reference Scripts (Fixed in v0.3.0-alpha)

Reference script language scan was gated behind an all-or-nothing guard that only fired when NO languages were detected. Mixed V1 witness + V2 reference script transactions failed.

### Plutus V1/V2 Success Criteria (Fixed post v0.3.0-alpha)

uplc's `failed()` required `Bool(true)` or `Unit` for all versions. Haskell accepts ANY non-error result for V1/V2. Scripts returning `Data` values were incorrectly rejected. Upstream PR: https://github.com/aiken-lang/aiken/pull/1283

### Byron EBB Handling (Fixed in v0.2.0-alpha)

Epoch Boundary Blocks silently discarded by ChainSync. Fixed with three-layer EBB hash tracking.

### PageOverflow for Large UTxO Values (Fixed in v0.2.0-alpha)

SSTable pages couldn't handle entries >4088 bytes. Fixed with jumbo pages and 64KB default page size.

### Stale Peer Detection on Mainnet (Fixed in v0.2.0-alpha)

`current_wall_clock_slot()` didn't account for Byron era 20-second slots.

### Architecture Review Issues #84-#93 (All Fixed)

10 of 11 findings from the 2026-03-16 architectural review resolved: tempfile gating, mutex poisoning, BigInt overflow, module visibility, SAFETY comments, doc comments, dead code, serde_json deps, SPO voting fallback warning.
