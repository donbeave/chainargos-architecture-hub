# Architecture & Optimization Decision Register

---

## 1. Open Owner Policy Decisions (`A-00` Gate)

| ID | Topic | Question Requiring Owner Ruling | Current Safe Default Pending Ruling |
|---|---|---|---|
| **A00-1** | `WS-04` Supernode Exchange | How should `screening-core` classify a sanctioned counterparty address routed behind an unsanctioned exchange in the Supernode Firewall? | Conservative boundary quarantine (never silent clean pass) |
| **A00-2** | `WS-04` Coverage Gaps | Should one-sided vs. both-sides read gaps share one gap presentation or distinguish directional partial coverage? | Block `NOTHING_FOUND_IN_WHAT_WAS_CHECKED` whenever any gap exists |
| **A00-3** | `WS-04` `CRITICAL` Tier Trigger | Select Option A (`R0` `OwnOfac` -> `CRITICAL`), Option B (`OwnOfac` + active `OwnFreeze` -> `CRITICAL`), or Option C (`ReservedStatutoryOverride` in `rules_v5.matrix.json`) | Keep `CRITICAL` in the 4-tier enum (`CRITICAL \| HIGH \| MEDIUM \| NOT_ENOUGH_DATA`), zero active `LOW` |
| **A00-4** | `WS-04` Dust Badge vs Wire Gap | Should outbound dust below threshold emit a display badge only or a typed wire gap flag across all 7 surfaces? | Preserve exact value fields cleanly; exclude dust noise cleanly per contract |
| **A00-5** | Release & Merge Train | Authorize merging `ui-design-system#257 -> #259` + publishing `@chainargos/*@0.9.22`, plus merging `platform-proto`, `platform-demo-api`, and `infrastructure` persisted ops (`621` ops) | PR branch prep only; zero `main` merges or publishes until `GO` |
| **A00-6** | Bare-Metal EPYC Rollout | Authorize executing validated provisioning scripts on the `3× 96c` EPYC build pool ahead of rented CI host shutdowns | Read-only hardware audit & IaC/systemd prep complete; zero host mutations until `GO` |
| **A00-7** | `WS-04` Causal Ordering Tuple | Enforce strict intra-chain `(block_number, tx_index, position)` ordering (Bitcoin `(height, tx_index, vout_or_vin)`) vs cross-chain `(src_block_time, dst_block_time)` (+60 s skew + message/vault proof) | Standardized `(block_number, tx_index, position)` on EVM/TRON/BTC; cross-chain bridges use bounded `block_time` |

---

## 2. Locked Decisions Summary

- **DEC-ARCH-01 (`5+1` Chain Scope):** Hard-locked to Ethereum (`eip155:1`), TRON (`tron:728126428`), Bitcoin (`bitcoin:mainnet`), BNB Smart Chain (`eip155:56`), Kaia (`eip155:8217`), plus frozen historical BNB Beacon Chain archive (`cosmos:Binance-Chain-Tigris`).
- **DEC-ARCH-02 (`StablecoinRegistry`):** Keyed strictly by **CAIP-19** (never ticker symbol); enforces `is_rebasing` guard, BSC Binance-Peg BSC-USD wrapper distinction, isolated `R_ASSET`, atomic `SwapEdge` taint continuity, and `IssuerGovernanceWatcher`.
- **DEC-ARCH-03 (Financial Exactness & No Numeric Score):** Zero `Float`/JS `number` for monetary, gas, credit, or 64-bit ID values; `#![forbid(unsafe_code)]` and `#![deny(clippy::float_arithmetic)]`; strict 4-tier risk model (`No score`, zero `LOW`).
- **DEC-ARCH-04 (`#574` Zero-Leak Compliance):** 4-way `LabelLookupResult`, sealed `CompleteProofToken = (DirectionProofToken<Inbound>, DirectionProofToken<Outbound>)` (`withheld_count == 0`, shared gaps fail both closed), and licence `export_allowed` enforced across all 6 read paths + `0`-survivor mutation coverage on evidence/label/total modules.
- **DEC-INFRA-01 (No Blood Runner Rewrite / No `jj` / No `forge`/`carnage`):** Keep CI engine (`velnor-new`) in Rust and evolve via Mode 3 Hybrid Strangler (Mode-2 Direct Checks persistent warm EPYC daemon + thin GHA for releases/OIDC/forks); use `git-coworktree` + `mbx` + `mold`/`wild` (both `0xtlt/forge` and `carnage` benchmarked `NO-GO`).
- **DEC-INFRA-02 (Zero-Build Reviewer Contract):** When signed EPYC/CI tree receipts exist for `HEAD^{tree}`, independent reviewers audit `git diff` + receipt only, running local `<60s` checks strictly on Tier-A math/security/ACL/SQL paths.
- **DEC-INFRA-03 (`CPU_FREE` vs `CPU_HEAVY` Fleet Separation):** Never throttle zero-CPU Boundless Flash LLM tabs behind host CPU loadavg; isolate heavy builds onto EPYC (`288` threads, node-local Two-Layer XFS `reflink=1` CoW caches over `1 GbE`).

---

## 3. Proposed Policy & Architecture Locks (Thread 1 Sync, 2026-12-31 — Awaiting Owner Sign-Off)

### `A00-1` — Supernode Firewall Policy (Sanctioned Address Behind Unsanctioned Exchange)
- **Status:** Proposed (awaiting owner sign-off)
- **Decision:** Enforce Two-Rule Supernode Firewall:
  1. Hop 1 direct counterparties always evaluate regardless of `cex`/`dex` tags.
  2. Hops `2..=5` through an unsanctioned supernode (`cex`, `dex`, `payment_processor`, `bridge_endpoint`) halt haircut taint propagation (`HopStopReason::SupernodeBoundary { entity_id, entity_type, hop }`) unless a deterministic pass-through proof exists (`deposit_forwarding`, verified `same_key`, or paired bridge message). Any supernode that is itself directly sanctioned or listed (e.g., OFAC-designated exchange) is NOT an unsanctioned boundary and evaluates directly without halting traversal. Expose `SupernodeBoundary` explicitly on the wire as a transparent boundary disclosure.
- **Invariant:** Prevents pooled omnibus deposits from causing false-positive compliance blocks while guaranteeing transparent wire disclosure of stopped paths.

### `A00-2` — Directional vs. Both-Sides Coverage Gaps *(Reconciled with `DEC-ARCH-04`)*
- **Status:** Proposed (awaiting owner sign-off)
- **Decision:** Define `CompleteProofToken = (DirectionProofToken<Inbound>, DirectionProofToken<Outbound>)`. Shared infrastructure/attribution gaps (`ListLoadOld`, `InitialLoadInFlight`, `WithheldLabel`, `IssuerFreezesBehind`, `ClusterJobStale`, `PolicyCellUndefined`) fail both tokens closed. Strictly directional gaps (`HistoryTruncated(dir)`, `PairNotRead(dir)`, `InternalTracesAbsent(dir)`) invalidate only `DirectionProofToken<dir>` (`NOTHING_FOUND_IN_WHAT_WAS_CHECKED -> CANNOT_SAY`) while the unaffected direction retains its own sealed token. Whole-report `VerifiedComplete` and Watch `ClearedWithCompleteProof` require full `CompleteProofToken`. Native `screening-core` and golden vectors share identical semantics.
- **Invariant:** Eliminates native-vs-vector divergence while refusing to let an inbound gap fabricate an outbound false-clean or unnecessarily blind a verified opposite direction.

### `A00-3` — `CRITICAL` Severity Tier Assignment *(Owner Choice Matrix)*
- **Status:** Proposed (awaiting owner sign-off)
- **Select One Option to Ratify:**
  - **Option A (Recommended):** Bind Rule `R0` (`OwnOfac` — direct subject match on an authoritative statutory sanctions list: OFAC SDN, UN, EU, UK OFSI) -> `CRITICAL` (`"Critical Rule Triggered"`, `Receive: DO_NOT`, `Send: DO_NOT`); retain `OwnAuthority` (`R1`/`R2`), `OwnFreeze` (`R3`), `OrderedToListed` (`R5`), and `OrderedAfterFreeze` (`R5`) at `HIGH`.
  - **Option B:** Promote both `OwnOfac` (`R0`) and active `OwnFreeze` (`R3`) -> `CRITICAL`.
  - **Option C:** Keep `CRITICAL` explicitly marked `ReservedStatutoryOverride` in `rules_v5.matrix.json` (zero active `CRITICAL` triggers in v5.0).
- **Invariant:** Gives `CRITICAL` exact legal/contract semantics while preserving `No score` and zero active `LOW` under all three options.

### `A00-4` — Inbound Dust/Poisoning vs. Non-Suppressible Outbound Dust
- **Status:** Proposed (awaiting owner sign-off)
- **Decision:** Enforce strict directional asymmetry natively and on the wire:
  1. **Inbound unsolicited dust / address poisoning (`Received from`):** Examined, non-escalating leads placed into sibling struct `FilteredLeadsSummary { inbound_dust_count, inbound_poisoning_count, visible_lead_refs[], filter_active, sub_threshold_outbound_count }` — never encoded as `GapReason` and never invalidating `DirectionProofToken<Inbound>`.
  2. **Outbound transfers (`Sent to` a listed/frozen party):** Subject-signed transactions are **never suppressed** by the dust/poisoning toggle and remain active `R5` evidence (`sub_threshold_outbound_count` is display metadata only).
- **Invariant:** Preserves mathematical soundness of `CompleteProofToken` while preventing outbound probe/test dust to listed/frozen addresses from being hidden.

### `A00-7` — Canonical Causal Ordering Tuple *(Reassigned from draft `A00-5`; `A00-5` is Release & Merge Train)*
- **Status:** Proposed (awaiting owner sign-off)
- **Decision:** Dual-Scope Causal Order Law — intra-chain causal precedence is strictly lexicographical on `(block_number, tx_index, position)` (for Bitcoin: `(height, tx_index, vout_or_vin)`). Cross-chain bridge/intent precedence uses `(src_block_time, dst_block_time)` with a bounded `+60 s` clock-skew tolerance plus cryptographic message/vault proof.
- **Invariant:** Eliminates timestamp-ordering edge cases on Bitcoin and same-block multi-action ordering faults on TRON.

### `ARC-SCITT-01` — IETF SCITT Dual-Receipt & Detached Evidence Alignment
- **Status:** Proposed (Clean-Slate Receipt Baseline)
- **Decision:** Align `.ca-proof` self-proving receipts with ratified `IETF SCITT RFC 9943 / RFC 10103`: Dual-Receipt binding (immutable `COSE_Sign1` Layer A `ScreeningEvidenceBundle` digest <-> Layer B `PolicyEvaluation` statement stamped with `screening-core` binary digest), Detached Evidence salted Merkle selective disclosure (`SHA-256(salt_256 || RFC8785(leaf_json))` protecting `#574` withheld entries and proprietary attribution while permitting NDA/court proof verification), and Pre-Execution AI Action Authorization receipts (`mcp_action_proposals` + RFC 6902 patch + `args_sha256` before committing `canvas_versions`) over digest-only `Rekor v2` (`rekor-tiles`) + `RFC 3161` TSA + `Ed25519` / `ML-DSA-44`.

### `ARC-EXEX-01` — Canonical Arrow IPC Ingestion & Coordination Sidecars
- **Status:** Proposed (Clean-Slate Track 3 Baseline)
- **Decision:** Standardize chain ingestion across `5+1` networks onto four Arrow IPC schemas (`AssetFlowBatch` with raw `FixedSizeBinary(32)` big-endian `U256` amounts, mandatory non-null `decimals`, `is_rebasing_delta`, and signed `reorg_weight`; `CoordinationEdgeBatch` for `tron.resource_delegations` & `kaia.fee_payer`; `KeyRotationBatch` for bitemporal `kaia.public_key`; `IntentAndDrainerBatch` for ERC-7683/ERC-7930/Permit2 Witness/ERC-7821).

### `ARC-CORE-01` — Single-Pass `O(n log k)` `BTreeMap` Core & 6-Path `#574` Redaction Wall
- **Status:** Proposed (Clean-Slate Screening Core v2 Baseline)
- **Decision:** Eliminate `O(n^2)` exposure/totals paths via single-pass `BTreeMap<EvidenceRef, CanonicalEdge>` aggregation (zero `HashMap`/`RandomState` non-determinism) and route all 6 read paths (including `Hop.supernode`, attribution, CSV, Panoptes, and MCP) through `RedactedAttribution::from_lookup(LabelLookupResult)` prior to serialization.

### `ARC-IVM-01` — RisingWave vs. Embedded `dbsp` Boundary & Proof Watermark Law
- **Status:** Proposed (Clean-Slate Streaming IVM Baseline)
- **Decision:** Split `RealTimeViewStore` (RisingWave `3.1.2/3.2` for bounded rolling 90d denominators, `1..=3` hop cascading MVs, `R3 -> R5` watch diffs, `MATCH_RECOGNIZE`) from `ClusterGraphEngine` (embedded `dbsp` MIT inside `cluster-service` for unbounded recursive clustering with negative-weight reorg/assertion retractions). RisingWave `1 s` checkpoints drive speculative previews only and NEVER mint `DirectionProofToken` / `CompleteProofToken`.

### `ARC-UX-01` — Progressive SSE State Machine & Panoptes `ClaimRef` Grounding Compiler
- **Status:** Proposed (Clean-Slate Workstation UX Baseline)
- **Decision:** Lock the monotone SSE `3..=5` hop state machine, the 5-state `WatchTransition` contract (`NewlyIndeterminate` on uncertainty drop, `CompleteProofToken` required for `ClearedWithCompleteProof`), and mandatory JSON-Pointer `ClaimRef` grounding on all Panoptes numeric/tier/bound claims.

---

## 4. Proposed Velocity & CI/CD Decisions (Thread 2 Sync, 2026-12-31 — Awaiting Owner Sign-Off)

| ID | Topic | Decision | Status | Rationale & Tier-A Guard |
|---|---|---|---|---|
| **DEC-VEL-01** | Rust `[profile.fast-release]` & `debug = "line-tables-only"` | Adopt 3-tier profiles (`test` O0/deps O2 -> `fast-release` `lto = "off"`, `codegen-units = 64`, `debug = "line-tables-only"`, `incremental = false` -> `release` full LLVM); retire `[profile.perf-test]`. Remove `RUSTFLAGS='-C debuginfo=0'` from `mise.toml` (`13` repos). | **Proposed** | Unblocks `opt-level = 0` PR tests across all chain processors without breaking throughput-ratio floors (`merge_group` runs `fast-release`) or poisoning `mbx` lookup rates, and stops `mise.toml` from silently wiping `mold` linker flags. |
| **DEC-VEL-02** | `0xtlt/forge v0.3.0` & `indexable-inc/blaze` | Keep both **OFF** Tier-2/PR critical path. `forge v0.3.0` limited to optional post-`PHASE-B` Linux EPYC benchmark (`FORGE_CGU_CACHE=verify`); `blaze` restricted to local hot-reload experiments only (blocked by Linux 6.8 `io_uring` issue + partial borrow checker). | **Proposed** | Protects Tier-A memory/type safety and avoids chasing non-LLVM backends after `SP-03` no-go; >95% of gains come from binary consolidation, CoW caching, and EPYC offload. |
| **DEC-VEL-03** | `sha2` `asm` Feature | Require target-gating (`cfg(not(target_arch = "wasm32"))`) + Zen-4 SHA-NI benchmark before enabling `sha2/asm`. | **Proposed** | Prevents breaking `screening-core --features wasm` (`wasm32-unknown-unknown`) and verifies whether `cpufeatures` SHA-NI already equals/beats external asm under `#![forbid(unsafe_code)]` dependency audit policy. |
| **DEC-VEL-04** | Two-Layer XFS `reflink=1` CoW `mbx` Store | Trusted `main` runners write node-local seed store; ephemeral PR pods mount `:ro` and `cp --reflink=always` into `$RUNNER_TEMP/mbx`. Keep strictly node-local (`1 GbE` LAN). | **Proposed** | Resolves `SP-08` cache-poisoning findings (R5/R6) while cutting cold CI compiles and respecting the `~110 MB/s` inter-node network ceiling. |
| **DEC-VEL-05** | Stage-0 `TREE_SHA` Skip-Cache & Anti-Bloat Lints | Short-circuit Stage 1 on verified `sha256(HEAD^{tree} \| toolchain_lock \| workflow_hash \| external_contract_refs_sha)` receipts; enforce `<2s` Stage-0 lints on test-binary count, `>=5s` sleeps, `RUSTFLAGS` clobbering, `HashMap`/`HashSet` inside `crates/screening-core`, and CSS-regex Playwright specs. | **Proposed** | Eliminates redundant `15–48m` runs on DCO/metadata/docs rebases without false greens from drifted external packages/ops, enforces `ARC-CORE-01` determinism mechanically, and stops agents from regrowing test bloat. |
| **DEC-VEL-06** | `cargo-nextest` Archive + Slice Partitioning & `cargo-rail surface` | Use `cargo nextest archive` (build once) + `--partition slice:m/n` across node-local EPYC worker slots for Layer-2 Rust suites; run `cargo rail surface --fix` to tighten unused `pub` surfaces to `pub(crate)`. | **Proposed** | Cuts full Layer-2 Rust test wall time `3×–6×` with zero `1 GbE` cross-node artifact transfer while shrinking `.rmeta` invalidation surfaces. |
| **DEC-VEL-07** | `v15.1` `Reth 2.10+` ExEx & `ML-DSA-44` Build Isolation | Keep `Reth 2.10+` ExEx (`RocksDB`/`Arrow`) in an excluded/dedicated Cargo workspace with its own sticky EPYC cache cap; require pure-Rust `#![forbid(unsafe_code)]` RustCrypto `ml-dsa` (FIPS 204) for `ARC-SCITT-01` (zero C-binding PQ crates). | **Proposed** | Prevents `Reth`/`RocksDB` C++ builds from breaking Layer-1 `<90s` PR budgets or evicting core `mbx` seeds, and keeps `ARC-SCITT-01` receipts `wasm32`-compatible. |
