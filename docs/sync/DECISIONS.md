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
| **A00-7** | `WS-04` Causal Ordering Tuple | Enforce strict intra-chain `(block_number, tx_index, position)` ordering (Bitcoin `(height, tx_index, vout_or_vin)`) vs cross-chain `(src_block_time, dst_block_time)` (+60 s skew + message/vault proof) | Standardized `(block_number, tx_index, position)` on EVM/TRON/BTC; cross-chain bridges use bounded `block_time` |

---

## 2. Locked Decisions Summary

- **DEC-ARCH-01 (`5+1` Chain Scope):** Hard-locked to Ethereum (`eip155:1`), TRON (`tron:728126428`), Bitcoin (`bitcoin:mainnet`), BNB Smart Chain (`eip155:56`), Kaia (`eip155:8217`), plus frozen historical BNB Beacon Chain archive (`cosmos:Binance-Chain-Tigris`).
- **DEC-ARCH-02 (`StablecoinRegistry`):** Keyed strictly by **CAIP-19** (never ticker symbol); enforces `is_rebasing` guard, BSC Binance-Peg BSC-USD wrapper distinction, isolated `R_ASSET`, atomic `SwapEdge` taint continuity, and `IssuerGovernanceWatcher`.
- **DEC-ARCH-03 (Financial Exactness & No Numeric Score):** Zero `Float`/JS `number` for monetary, gas, credit, or 64-bit ID values; `#![forbid(unsafe_code)]` and `#![deny(clippy::float_arithmetic)]`; strict 4-tier risk model (`No score`, zero `LOW`).
- **DEC-ARCH-04 (`#574` Zero-Leak Compliance):** 4-way `LabelLookupResult`, sealed `CompleteProofToken` (`withheld_count == 0`), and licence `export_allowed` enforced across all 6 read paths + `0`-survivor mutation coverage on evidence/label/total modules.
- **DEC-INFRA-01 (No Blood Runner Rewrite / No `jj` / No `forge`/`carnage`):** Keep CI engine (`velnor-new`) in Rust and evolve via Mode 3 Hybrid Strangler (Mode-2 Direct Checks persistent warm EPYC daemon + thin GHA for releases/OIDC/forks); use `git-coworktree` + `mbx` + `mold`/`wild` (both `0xtlt/forge` and `carnage` benchmarked `NO-GO`).
- **DEC-INFRA-02 (Zero-Build Reviewer Contract):** When signed EPYC/CI tree receipts exist for `HEAD^{tree}`, independent reviewers audit `git diff` + receipt only, running local `<60s` checks strictly on Tier-A math/security/ACL/SQL paths.
- **DEC-INFRA-03 (`CPU_FREE` vs `CPU_HEAVY` Fleet Separation):** Never throttle zero-CPU Boundless Flash LLM tabs behind host CPU loadavg; isolate heavy builds onto EPYC (`288` threads, node-local Two-Layer XFS `reflink=1` CoW caches over `1 GbE`).

---

## 3. Proposed Policy & Architecture Locks (Thread 1 Sync, 2026-12-31 — Awaiting Owner Sign-Off)

### `A00-1` — Supernode Firewall Policy (Sanctioned Address Behind Unsanctioned Exchange)
- **Status:** Proposed (awaiting owner sign-off)
- **Decision:** Enforce Two-Rule Supernode Firewall:
  1. Hop 1 direct counterparties always evaluate regardless of `cex`/`dex` tags.
  2. Hops `2..=5` through an unsanctioned supernode (`cex`, `dex`, `payment_processor`, `bridge_endpoint`) halt haircut taint propagation (`HopStopReason::SupernodeBoundary { entity_id, entity_type, hop }`) unless a deterministic pass-through proof exists (`deposit_forwarding`, verified `same_key`, or paired bridge message). Expose `SupernodeBoundary` explicitly on the wire as a transparent boundary disclosure.
- **Invariant:** Prevents pooled omnibus deposits from causing false-positive compliance blocks while guaranteeing transparent wire disclosure of stopped paths.

### `A00-2` — Directional vs. Both-Sides Coverage Gaps
- **Status:** Proposed (awaiting owner sign-off)
- **Decision:** Per-Direction Scoped `CoverageProof` (`Inbound` / `Outbound`) with fail-closed `Both` default for shared infrastructure/attribution gaps (`ListLoadOld`, `InitialLoadInFlight`, `WithheldLabel`, `IssuerFreezesBehind`, `ClusterJobStale`, `PolicyCellUndefined`). Strictly directional gaps (`HistoryTruncated(dir)`, `PairNotRead(dir)`, `InternalTracesAbsent(dir)`) degrade only the affected direction (`NOTHING_FOUND -> CANNOT_SAY`) while the unaffected direction retains its own sealed `DirectionProofToken`. Native `screening-core` and golden vectors share identical semantics.
- **Invariant:** Eliminates native-vs-vector divergence while refusing to let an inbound gap fabricate an outbound false-clean or unnecessarily blind a verified opposite direction.

### `A00-3` — `CRITICAL` Severity Tier Assignment
- **Status:** Proposed (awaiting owner sign-off)
- **Decision:** Bind Rule `R0` (`OwnOfac` — direct subject match on an authoritative statutory sanctions list: OFAC SDN, UN, EU, UK OFSI) to `CRITICAL` (`"Critical Rule Triggered"`, `Receive: DO_NOT`, `Send: DO_NOT`). Retain `OwnAuthority` (`R1`/`R2`), `OwnFreeze` (`R3`), `OrderedToListed` (`R5`), and `OrderedAfterFreeze` (`R5`) at `HIGH`. *(Fallback if owner retains `OwnOfac` at `HIGH`: explicitly mark `CRITICAL` as `ReservedStatutoryOverride` in `rules_v5.matrix.json` rather than leaving an unreachable enum variant.)* Keep `No score` and zero active `LOW`.
- **Invariant:** Gives `CRITICAL` exact, legally defensible statutory meaning while preserving `No score` and zero active `LOW`.

### `A00-4` — Dust / Poisoning Filter Wire Representation
- **Status:** Proposed (awaiting owner sign-off)
- **Decision:** Strictly separate `FilteredLeadsSummary` from `GapReason[]` both natively and on the wire. Never encode dust/poisoning suppression as a `GapReason`; expose `FilteredLeadsSummary { dust_count, poisoning_count, visible_lead_refs[], filter_active }` as a first-class sibling field on `CompactVerdict` and `ProjectedScreening`.
- **Invariant:** Preserves mathematical soundness of `CompleteProofToken` (since dust/poisoning transfers are examined, deterministic, non-escalating leads) while keeping filtering transparent across UI, CSV, Print, and Demo.

### `A00-7` — Canonical Causal Ordering Tuple *(Reassigned from draft `A00-5`; `A00-5` is Release & Merge Train)*
- **Status:** Proposed (awaiting owner sign-off)
- **Decision:** Dual-Scope Causal Order Law — intra-chain causal precedence is strictly lexicographical on `(block_number, tx_index, position)` (for Bitcoin: `(height, tx_index, vout_or_vin)`). Cross-chain bridge/intent precedence uses `(src_block_time, dst_block_time)` with a bounded `+60 s` clock-skew tolerance plus cryptographic message/vault proof.
- **Invariant:** Eliminates timestamp-ordering edge cases on Bitcoin and same-block multi-action ordering faults on TRON.

### `ARC-SCITT-01` — IETF SCITT Dual-Receipt & Detached Evidence Alignment
- **Status:** Proposed (Clean-Slate Receipt Baseline)
- **Decision:** Align `.ca-proof` self-proving receipts with ratified `IETF SCITT RFC 9943 / RFC 10103`: Dual-Receipt binding (immutable `COSE_Sign1` Layer A `ScreeningEvidenceBundle` digest <-> Layer B `PolicyEvaluation` statement stamped with `screening-core` binary digest), Detached Evidence salted Merkle selective disclosure (`SHA-256(salt_256 || RFC8785(leaf_json))` protecting `#574` withheld entries and proprietary attribution while permitting NDA/court proof verification), and Pre-Execution AI Action Authorization receipts (`mcp_action_proposals` + RFC 6902 patch + `args_sha256` before committing `canvas_versions`) over digest-only `Rekor v2` (`rekor-tiles`) + `RFC 3161` TSA + `Ed25519` / `ML-DSA-44`.

---

## 4. Proposed Velocity & CI/CD Decisions (Thread 2 Sync, 2026-12-31 — Awaiting Owner Sign-Off)

| ID | Topic | Decision | Status | Rationale & Tier-A Guard |
|---|---|---|---|---|
| **DEC-VEL-01** | Rust `[profile.fast-release]` & `debug = "line-tables-only"` | Adopt 3-tier profiles (`test` O0/deps O2 -> `fast-release` `lto = "off"`, `codegen-units = 64`, `line-tables-only` -> `release` full LLVM). Remove `RUSTFLAGS='-C debuginfo=0'` from `mise.toml` (`13` repos). | **Proposed** | Unblocks `opt-level = 0` PR tests across all chain processors without breaking throughput-ratio floors (`merge_group` runs `fast-release`) and stops `mise.toml` from silently wiping `mold` linker flags. |
| **DEC-VEL-02** | `0xtlt/forge v0.3.0` & `indexable-inc/blaze` | Keep both **OFF** Tier-2/PR critical path. `forge v0.3.0` limited to optional post-`PHASE-B` Linux EPYC benchmark (`FORGE_CGU_CACHE=verify`); `blaze` restricted to local hot-reload experiments only (blocked by Linux 6.8 `io_uring` issue + partial borrow checker). | **Proposed** | Protects Tier-A memory/type safety and avoids chasing non-LLVM backends after `SP-03` no-go; >95% of gains come from binary consolidation, CoW caching, and EPYC offload. |
| **DEC-VEL-03** | `sha2` `asm` Feature | Require target-gating (`cfg(not(target_arch = "wasm32"))`) + Zen-4 SHA-NI benchmark before enabling `sha2/asm`. | **Proposed** | Prevents breaking `screening-core --features wasm` (`wasm32-unknown-unknown`) and verifies whether `cpufeatures` SHA-NI already equals/beats external asm under `#![forbid(unsafe_code)]` dependency audit policy. |
| **DEC-VEL-04** | Two-Layer XFS `reflink=1` CoW `mbx` Store | Trusted `main` runners write node-local seed store; ephemeral PR pods mount `:ro` and `cp --reflink=always` into `$RUNNER_TEMP/mbx`. Keep strictly node-local (`1 GbE` LAN). | **Proposed** | Resolves `SP-08` cache-poisoning findings (R5/R6) while cutting cold CI compiles and respecting the `~110 MB/s` inter-node network ceiling. |
| **DEC-VEL-05** | Stage-0 `TREE_SHA` Skip-Cache & Anti-Bloat Lints | Short-circuit Stage 1 on verified `HEAD^{tree}` + toolchain digest receipts; enforce `<2s` Stage-0 lints on test-binary count, `>=5s` sleeps, `RUSTFLAGS` clobbering, and CSS-regex Playwright specs. | **Proposed** | Eliminates redundant `15–48m` runs on DCO/metadata/docs rebases and stops agents from regrowing test bloat. |
