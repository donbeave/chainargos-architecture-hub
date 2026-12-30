+++
key = "E-InfraSpeed"
type = "Epic"
title = "Phase B: Bare-Metal EPYC Offload & 4-Layer Verification Overhaul"
parent = "P-ChainArgos"
repo = "ChainArgos/infrastructure"
status = "in-work"
confidence = "on-schedule"
deadline = "2027-01-03T18:00:00+07:00"
+++
## Outcome
Provision the 3x 96-core EPYC build pool, deploy Two-Layer XFS `reflink=1` CoW `mbx` seed stores, Stage 0 `<10s` pre-flight, Zero-Build Reviewer Contract, and Mode-2 Direct Checks webhook daemon ahead of rented-runner shutdowns.

## Done when
- [ ] `velnor-ci` Stage 0 `<10s`, gateway Layer 1 `<90s`, and web Layer 1 `<90s` are verified green on EPYC runners with zero Mac build load.
