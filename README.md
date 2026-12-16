# CAIN-42 Governed Shared-Memory & Frontier RSI Docket

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

👉 Live site: https://cainstudio.github.io/cain-42-rsi-governed-memory-docket/

- **KSR-28P** (`OMEGA-000001661`, `PERSISTENT_GOVERNED_MEMORY_RSI_PARTIAL`): Persistent Ed25519 hash-chained governed memory across 4 missions (76 paired worlds): PERSIST_SG_CAP64 0.3998 vs AMNESIA 0.0634 (+0.3364); H5 verified-vs-trust +0.0445 published as underpowered miss; 89/89 clean-copy verifier; 12/12 tamper rejected.
- **FRD-1** (`OMEGA-000001260`, `CONSOLIDATION_PLATEAU`): Signed consolidation of CSP-1/2/3, PPS-1, XLT-1, RSI-KIT-3. Explicitly states the plateau: no capability gain measured since CSP-2; 11/11 verifier; 7/7 tamper.
- **RSI-KIT-3** (`OMEGA-000001256`, `CLEAN_COPY_4_OF_4`): Single stdlib command re-verifies CSP-1, CSP-2, CSP-3, PPS-1 from clean copies (19/19 checks; record-level reproduction, external verification of this repository: open).
- **SIA-20M** (`SOUNDNESS_CLOSED`, `DEFECT_FOUND_AND_CLOSED`): Mutation audit of Keystone fix-safety gate (keystone/guard.py) discovered & closed a false-safe soundness bug where pathlib write_text/write_bytes/unlink/mkdir bypassed AST file-write detection.

## External verification of CAIN-42
[Amanda](https://github.com/cainstudio/cain-42-external-review-ledger) signed a paid offline review of 100 public repositories (165 checks, 8 December 2026). [Darla Brown](https://zenodo.org/records/25246277) signed a reproduction of the frozen KSR-81R engine (15 December 2026; raw output not public yet). Neither covered this repository.
