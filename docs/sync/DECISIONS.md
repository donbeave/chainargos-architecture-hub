# Architecture & Optimization Decision Register

---

## 1. Open Owner Policy Decisions (`A-00` Gate)

| ID | Topic | Question Requiring Owner Ruling | Current Safe Default Pending Ruling |
|---|---|---|---|
| **A00-1** | `WS-04` Supernode Exchange | How should `screening-core` classify a sanctioned counterparty address routed behind an unsanctioned exchange in the Supernode Firewall? | Conservative boundary quarantine (never silent clean pass) |
| **A00-2** | `WS-04` Coverage Gaps | Should one-sided vs. both-sides read gaps share one gap presentation or distinguish directional partial coverage? | Block `NOTHING_FOUND_IN_WHAT_WAS_CHECKED` whenever any gap exists |
| **A00-3** | `WS-04` `CRITICAL` Tier Trigger | Confirm whether any Rules v5 rule currently emits `CRITICAL` (none currently triggers `CRITICAL`), or keep `CRITICAL` reserved for direct issuer freeze / confirmed Tier-1 trigger | Keep `CRITICAL` in the 4-tier enum (`CRITICAL \| HIGH \| MEDIUM \| NOT_ENOUGH_DATA`), zero active `LOW` |
| **A00-4** | `WS-04` Dust Badge vs Wire Gap | Should outbound dust below threshold emit a display badge only or a typed wire gap flag across all 7 surfaces? | Preserve exact value fields cleanly; exclude dust noise cleanly per contract |
| **A00-5** | Release & Merge Train | Authorize merging `ui-design-system#257 -> #259` + publishing `@chainargos/*@0.9.22`, plus merging `platform-proto`, `platform-demo-api`, and `infrastructure` persisted ops (`621` ops) | PR branch prep only; zero `main` merges or publishes until `GO` |
| **A00-6** | Bare-Metal EPYC Rollout | Authorize executing validated provisioning scripts on the `3× 96c` EPYC build pool ahead of rented CI host shutdowns | Read-only hardware audit & IaC/systemd prep complete; zero host mutations until `GO` |

---

## 2. Locked Decisions Summary

- **DEC-ARCH-01 (`5+1` Chain Scope):** Hard-locked to Ethereum (`eip155:1`), TRON (`tron:728126428`), Bitcoin (`bitcoin:mainnet`), BNB Smart Chain (`eip155:56`), Kaia (`eip155:8217`), plus frozen historical BNB Beacon Chain archive (`cosmos:Binance-Chain-Tigris`).
- **DEC-ARCH-02 (`StablecoinRegistry`):** Keyed strictly by **CAIP-19** (never ticker symbol); enforces `is_rebasing` guard, BSC Binance-Peg BSC-USD wrapper distinction, isolated `R_ASSET`, atomic `SwapEdge` taint continuity, and `IssuerGovernanceWatcher`.
- **DEC-ARCH-03 (Financial Exactness & No Numeric Score):** Zero `Float`/JS `number` for monetary, gas, credit, or 64-bit ID values; `#![forbid(unsafe_code)]` and `#![deny(clippy::float_arithmetic)]`; strict 4-tier risk model (`No score`, zero `LOW`).
- **DEC-ARCH-04 (`#574` Zero-Leak Compliance):** 4-way `LabelLookupResult`, sealed `CompleteProofToken` (`withheld_count == 0`), and licence `export_allowed` enforced across all 6 read paths + `0`-survivor mutation coverage on evidence/label/total modules.
- **DEC-INFRA-01 (No Blood Runner Rewrite / No `jj` / No `forge`/`carnage`):** Keep CI engine (`velnor-new`) in Rust and evolve via Mode 3 Hybrid Strangler (Mode-2 Direct Checks persistent warm EPYC daemon + thin GHA for releases/OIDC/forks); use `git-coworktree` + `mbx` + `mold`/`wild` (both `0xtlt/forge` and `carnage` benchmarked `NO-GO`).
- **DEC-INFRA-02 (Zero-Build Reviewer Contract):** When signed EPYC/CI tree receipts exist for `HEAD^{tree}`, independent reviewers audit `git diff` + receipt only, running local `<60s` checks strictly on Tier-A math/security/ACL/SQL paths.
- **DEC-INFRA-03 (`CPU_FREE` vs `CPU_HEAVY` Fleet Separation):** Never throttle zero-CPU Boundless Flash LLM tabs behind host CPU loadavg; isolate heavy builds onto EPYC (`288` threads, node-local Two-Layer XFS `reflink=1` CoW caches over `1 GbE`).
