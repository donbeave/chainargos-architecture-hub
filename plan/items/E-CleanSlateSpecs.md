+++
key = "E-CleanSlateSpecs"
type = "Epic"
title = "Phase D: Clean-Slate Architecture Formal Contracts (ExEx, Core v2, IVM, SCITT)"
parent = "P-ChainArgos"
repo = "donbeave/chainargos-architecture-hub"
status = "planned"
confidence = "on-schedule"
deadline = "2027-01-15T12:00:00+07:00"
+++
## Outcome
Publish frozen, implementation-ready clean-slate specifications for canonical Arrow ExEx ingestion, `screening-core` v2 single-pass `BTreeMap` aggregation, RisingWave/embedded `dbsp` IVM boundaries, and `RFC 9943 / 10103` SCITT receipts.

## Done when
- [ ] `test -f docs/architecture/EXEX_ARROW_AND_IVM_SPEC.md && test -f docs/architecture/SCREENING_CORE_V2_FORMAL_SPEC.md && test -f docs/architecture/SCITT_RECEIPT_AND_UX_SPEC.md` exits 0 and `taskrock check plan --json` reports `"complete": true`.
