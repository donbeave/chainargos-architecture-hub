# ChainArgos Master Target Architecture (`v15.2`)

> **Sanitized Public Architecture Reference (Thread 1 Domain)**
> Zero secrets, zero internal network coordinates, zero restricted label data.

---

## 1. Non-Negotiable Tier-A Invariants

1. **Financial & Numeric Exactness:** Zero `Float` or JS `number` for monetary amounts, gas, block heights, credits, or 64-bit identifiers (`ExactDecimalStr`, `DecimalIntStr`, `ExactRatio { U256, U256 }` Stein binary GCD, 4-limb exact `U256`/`U512` sums, `FixedMicroCredits(i128)`, `BigInt`). Enforce `#![forbid(unsafe_code)]` and `#![deny(clippy::float_arithmetic)]` across all Rust domain, ledger, screening, billing, and usage crates.
2. **Wallet Screening Rules v5:** `No score` (zero numeric risk score) and zero active `LOW` tier — strictly 4 tiers (`CRITICAL | HIGH | MEDIUM | NOT_ENOUGH_DATA`, plus `At least Medium` display floor).
3. **`#574` Label Zero-Leak Compliance:** `28.3M` withheld label dictionary (`24.8M` EVM + `3.5M` TRON) enforced via 4-way `LabelLookupResult` (`present | withheld | absent | source_unknown`), sealed `CompleteProofToken` (`withheld_count == 0`), and `MD19` `export_allowed` licence gate across all 6 read paths (`Single`, `Batch`, `History`, `CSV`, Panoptes `get_address_labels`, MCP `labels_read`).
4. **ACL / Authz Hard Floor:** OAuth 2.1 / Kratos `26.2.0` (`__Host-ca_access`/`__Host-ca_oauth`, CSRF header, exact `Origin` allowlist, PKCE `S256`, DCR/CIMD, 25-mo MCP audit logs, RLS, S3 Object Lock 365d), `1,380` ACL/auth specs + `636` screening specs preserved, zero `/login` UI diff, zero `pull_request_target`, core repos private.
5. **UI & Accessibility Floor:** Locked `56 px` (`3.5rem`) collapsed left rail (`#0C2A1E` light / `#082F26` dark; dark palette `#082F26/#171C23/#202631/#252E3A`; buttons `#0C2A1E/#FFFFFF` light & `#E8F4EE/#04251A` dark), `@axe-core/playwright` `0` critical/serious, `pixelmatch 0.1`, `4.5:1` contrast, `110 KB / 150 KB / 30 KB / 0 .woff` bundle ceilings, real Chromium for PDF/a11y/visual, and full `tsrs --noEmit`.
6. **Hard Tooling & Scope Bans:** No out-of-scope blockchains (Solana/Base/Arb/Polygon/Sui), no standalone 1st-order DTMC/HMM, no LLM statistical wallet scoring.

---

## 2. Official `5+1` Blockchain Scope & Stablecoin-First Mandate

Stablecoins represent real digital fiat and are ChainArgos's #1 product priority. Chain scope is hard-locked to 5 live chains + 1 frozen historical archive:

| # | Chain | CAIP-2 / Format | Execution & Indexing Pipeline | Critical Invariants & Traps |
|---|---|---|---|---|
| 1 | **Ethereum** | `eip155:1` (`0x` lowercase) | Reth Archive + ExEx (shared-mem + `<500 ms` mempool alerts) | Lag limit `1,800 s` |
| 2 | **TRON** | `tron:728126428` (41-hex / `T...`) | `java-tron` + mTLS gRPC | Strict `(block_number, tx_index, position)` sort; internal moves strictly `note IN ('call','create','suicide')`; lag `300 s`; `tron.resource_delegations` sidecar outside transfer totals |
| 3 | **Bitcoin** | `bitcoin:mainnet` (Base58 / `bc1...` lowercase) | Bitcoin Core (`txindex=1`) + Rust `blk*.dat` parser | `tip - 100` finality (`include_unfinalized = false`); lag `108,000 s`; Omni USDT (`SUNSET_MIGRATED` Sep 1, 2025); RGB USDT reserved-only |
| 4 | **BNB Smart Chain** | `eip155:56` | Official Rust `bnb-chain/reth-bsc` (shared Reth ExEx; `bsc-erigon` EOL) | Lag `60 s`. **Critical:** `0x55d398326f99059ff775485246999027b3197955` is 18-dec Binance-Peg BSC-USD (`ExchangePeggedWrapper`), NOT native Tether R3 |
| 5 | **BNB Beacon Chain** | `cosmos:Binance-Chain-Tigris` | Frozen historical archive (offline ETL from `1.7 TB` official node dump + Merkle proofs) | Sunset hardfork `384,544,850`, halted `385,251,927`; `557` BEP2/BEP8 tokens + BEP2↔BEP20 bridge edges; `IMMUTABLE_ARCHIVED_AT_385251927` |
| 6 | **Kaia** | `eip155:8217` | `kaiachain/kaia ken` Archive + fee-payer indexers | Bitemporal `kaia.public_key` (`AccountUpdate` key rotations); `kaia.fee_payer` outside payment totals; native 6-dec Tether USDT (`0xd077a400968890eacc75cdc901f0356c943e4fdb`, native R3 + `IssuerGovernanceWatcher`); Orbit Bridge market pricing; lag `60 s` |

### `StablecoinRegistry` (Bitemporal, Keyed Strictly by CAIP-19 — Never by Ticker)
- Covers active USD fiat, yield/RWA, crypto/synthetic freeze-escape (`USDS`/`DAI`/`USDe`/`USDD`/`USDf`/`GHO`/`crvUSD`/`LUSD`/`BOLD`), MiCA/legacy EUR, global fiat & sanctioned (`A7A5`), gold/commodity (`XAUT`/`PAXG`), sunset, and collapsed tokens.
- Enforces: `is_rebasing` guard (`A7A5`/`OUSD`/`AMPL` rebases != P2P transfers), generalized R3 (with Tether ETH outbound-only inbound-trap warning under `Send: DO NOT`), isolated `R_ASSET` (`A7A5` never contaminates `USDT`), atomic `SwapEdge` freeze-escape taint continuity, `IssuerGovernanceWatcher` (`PRE_FREEZE_PROPOSAL_PENDING`), bridge pairing (`v1 PROVEN` vs `v1.1 STRONG`, pair transfers only never refunds, `ExternalUnindexedChain`), and quarantine on 13 newer multi-chain tokens until CAIP-19 verified on our `5+1` chains.

---

## 3. Lossless 3-Layer Wallet Screening v5 (`crates/screening-core`)

1. **Layer A (`ScreeningEvidenceBundle`):** Private `CompleteProofToken = (DirectionProofToken<Inbound>, DirectionProofToken<Outbound>)` (only mintable by `coverage::prove()`; shared infrastructure/attribution gaps fail both tokens closed), `ReadProgress`, `GapReason` (`13` typed variants incl. `ListLoadOld` dual clocks `loader>48h || edition>7d`, `IssuerFreezesBehind`, `PairNotRead`, `HistoryTruncated`, `InternalTracesAbsent`, `MissingBlockTime`, `WithheldLabel`, `PolicyCellUndefined`), 3-state `ThresholdCheck`, server-computed `AssetShare`, dual-direction `AssetDirectionTotal`, chain-validated `EvidenceRef` & `AssetScope`.
2. **Layer B (`PolicyEvaluation`):** Exhaustive 10 Findings + `R_ASSET` + `PendingCell[1..=7]`; independent dual-channel `HeadlineTier` + `Receive`/`Send` lattice (`NothingFound < CannotSay < CheckFirst < DoNot`); `NOTHING_FOUND_IN_WHAT_WAS_CHECKED` compile-enforced illegal under any gap, truncation, initial load, tip lag, or withheld label.
3. **Layer C (`ProjectedScreening`):** Single pure IR driving all 7 surfaces; non-nullable `CompactVerdict` carrying `12` lossless `GapFlags` + `3`-variant `DirectionSlot` (`Evaluated | NotApplicable | AbsentInSavedVersion`) + immutable `evaluated_at_ms != saved_at_ms`; compiles to `screening-core.wasm` (~`60–100 KB`).

### Exact Taint Math & Dual-Backend Read Path
- `1–5` hop causal Stein-GCD `ExactRatio` bracketed `[taint_min, taint_max]` Haircut; BTC own-change subtraction; Supernode Firewall (`cex`/`dex`/`payment_processor`/`bridge_endpoint`); exclusive highest-tier dirty-bar partitioning (`sum(bps_tier) <= 10_000`); `Priced`-only vs `$10` `NominalStablecoinPeg` fallback (`depegged = false <= 0.5%`).
- **MVP Read Path (PG 19 via `LedgerReadSource`):** Two index-friendly `UNION ALL` branches (avoiding `OR` scan on multi-billion-row tables) + `SUM(COUNT(*)) OVER () AS total_rows_fetched` (`> limit` detects truncation) + `MissingAssetDecimals` when `a.decimals IS NULL`.
- **Target OLAP Path (ClickHouse `26.12.11.7`):** `FINAL` banned; overflow-safe widened `UInt128` 4-limb sums carry-propagated in Rust to `U256`/`U512`; `implicit_merge_of_aggregate_function_states = 0`; 4-gate shadow parity before flipping `APP__LEDGER_READ_SOURCE`.

---

## 4. Target Platform Stack, Receipts, Firewalled ML & Workstation UX

- **Storage & Backup:** PostgreSQL `19.0` -> `WAL-G 3.0.10` → `WAL-RUS 0.8.0` unified S3 (`RustFS 1.1.0`) PITR daemon (`libsodium + zstd`, `data_checksums=on`; flip after 30 green cross-restore drills).
- **OLAP, CDC & Real-Time IVM:** ClickHouse `26.12.11.7` + one-way `WalShadow` (product/legacy DBs only) + Apache Iggy `0.10.0` (custom `io_uring` seccomp under `containerd 2.4`) + RisingWave `3.1.2`/`3.2.0` (`rw_int256`, `MATCH_RECOGNIZE`, Hummock on RustFS, native Iggy) + embedded `dbsp` crate inside `cluster-service`.
- **Cluster & Edge:** `kubeadm 1.38.0` (omit `cgroupDriver`, track CVE-2026-124275), `containerd 2.4`, `youki 0.8.0`, Cilium `1.20.6` WireGuard, SPIFFE/SPIRE, OpenBao, Spegel, Valkey `9.2.2` SECURITY, OpenShell `0.1.12` (avoid `0.1.13`), `rmcp 3.17.1` (`default-features = false`), `agentgateway 1.8.1`, `@tanstack/router-cli@1.168.4` / `react-start@1.170.3` / `router-core@1.173.1`.
- **Self-Proving Receipts:** IETF SCITT (RFC 9943/10103) `COSE_Sign1`/DSSE + RFC 8785 + digest-only Sigstore Rekor v2 (`rekor-tiles`) + decoupled RFC 3161 TSA + `Ed25519` + `ML-DSA-44` + Salted Merkle Selective Disclosure + offline open-source `chainargos-verify`.
- **Firewalled Predictive Pre-Freeze ML (`sentinel-ml-svc`):** Strictly isolated from `screening-core` (`LeadOnlyMarker`, zero `R1–R5` mutation, zero score); point-in-time `T_freeze - Δt` slicing on `21k+` ETH/TRON `issuer_action` events; 4 archetype heads; Absorbing HSMM + Competing-Risk CTMC + Multivariate Hawkes + Absorbing-Markov PPR; Tier-1 GBDT + TreeSHAP `<5 ms`; DeepSeek Flash strictly as grounded narrator.
- **Workstation UX (`56 px` Rail):** Flagship `/prototype/report` synthesis (Hero + Receive/Send + right-column Coverage `X of 9 checks` + radial ring + proportional bars + dual-direction contacts with `▸ Source rows` + Payment Scope + Watch/Actions footer); forbidden copy lint; `NewlyIndeterminate` on R3→R5 drop; URL-carried `← Return to <Surface>` pill; Atlas Storyboard + WebGPU Macro-Graph + Memory64 WASM sim + AG-UI `1.0` Ghost-Diff (`mcp_action_proposals` + RFC 6902 + `args_sha256`).

---

## Clean-Slate Refinements (v15.1 — Thread 1 Sync, 2026-12-31)

1. **Indexing:** Pin Reth `2.10+` Storage V2 (`~2.31 TB` ETH archive, MDBX + append-only static files + RocksDB history indices) alongside `bnb-chain/reth-bsc` sharing one Rust `ExEx` crate emitting Arrow `RecordBatch`es in raw `U256` base units (never display-unit floats, never default missing decimals to `18`); extend cross-chain and drainer decoders with **ERC-7683 / ERC-7930**, **Permit2 Witness**, and **ERC-7821** batch-executor recognition (`HopStopReason::ExternalUnindexedChain`, pair transfer rows only).
2. **`crates/screening-core`:** Mandate single-pass `O(n log k)` `BTreeMap`-indexed exposure/totals accumulators (eliminating `O(n^2)` paths and `HashMap` non-determinism), per-direction `DirectionProofToken`, wire-exposed `SupernodeBoundary`, dedicated `FilteredLeadsSummary` outside `GapReason[]`, and canonical `(block_number, tx_index, position)` intra-chain causality.
3. **SCITT Receipts:** Adopt `IETF SCITT RFC 9943 / RFC 10103` Dual-Receipt (Layer A Evidence <-> Layer B Policy), Detached Evidence (salted Merkle `#574` / IP protection), and Pre-Execution AI Authorization profiles on top of digest-only `Rekor v2` (`rekor-tiles` / C2SP `tlog-tiles`) + independent `RFC 3161` TSA + `Ed25519` / `ML-DSA-44` dual signatures.

---

## Clean-Slate Formal Contracts (`v15.2` — Thread 1 Sync, 2026-12-31)

1. **Proof Algebra & Dust Asymmetry:** `CompleteProofToken = (DirectionProofToken<Inbound>, DirectionProofToken<Outbound>)` with shared gaps failing both tokens closed; `FilteredLeadsSummary` suppresses unsolicited **inbound** dust/poisoning only while **outbound** subject-signed transfers remain active `R5` evidence.
2. **Pre-Serialization `#574` Redaction Wall & `O(n log k)` Core:** Single-pass `BTreeMap<EvidenceRef, CanonicalEdge>` aggregation replaces `O(n^2)` exposure/totals loops; `RedactedAttribution` strips all entity/category/supernode metadata on `LabelLookupResult::Withheld` across all 6 read paths prior to serialization.
3. **Canonical Arrow Ingestion (`ARC-EXEX-01`):** Standardize `AssetFlowBatch` (`FixedSizeBinary(32)` raw `U256`, `reorg_weight`, `is_rebasing_delta`), `CoordinationEdgeBatch`, `KeyRotationBatch`, and `IntentAndDrainerBatch` across all `5+1` chains.
4. **IVM & Watermark Boundary (`ARC-IVM-01`):** RisingWave owns bounded SQL IVM (`RealTimeViewStore`); embedded `dbsp` owns recursive clustering (`ClusterGraphEngine`); proof tokens mint strictly against finalized aligned block-pin watermarks, never `1 s` streaming checkpoints.
5. **SCITT Wire & Grounded AI (`ARC-SCITT-01`, `ARC-UX-01`):** Formalize `chainargos.scitt.bundle.v1` (Layer A <-> Layer B dual `COSE_Sign1`, salted Merkle selective disclosure, digest-only Rekor v2 + RFC 3161 TSA + `Ed25519`/`ML-DSA-44`, pre-execution `AiActionAuthStatement`) and Panoptes `ClaimRef` JSON-Pointer grounding.
