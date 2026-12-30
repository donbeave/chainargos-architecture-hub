# CI, Verification & Agent-Speed Overhaul Plan

> **Sanitized Public Engineering Reference (Thread 2 Domain)**
> Ranked by **Wall-Hours Saved per Engineering Hour Invested**, eliminating `80–90%` of PR wall time and the `4×` verification tax while **increasing** defect capture on every Sacred Tier-A invariant.

---

## 1. Core Diagnosis — Five Pre-Agentic Bottlenecks

ChainArgos (`3.54M LOC`) already runs native late-2026 toolchains (`rustc 1.100.1`, Vite `8.3.5`, TypeScript `7.0.2`, Oxlint `1.90.0`, Oxfmt `0.75.0`, Bun `1.4.4/1.5.0`, `mbx`, `cargo-nextest`, XFS `reflink=1`), yet lost `2,285` blocked agent-hours and `9,948.8` parked job-hours across Dec 19–27 due to:
1. **CPU-Free Concurrency Starvation (`0%` jar utilization):** `CPU_FREE` LLM planning/review/accounting tabs were gated behind workstation CPU `loadavg` (`cap=0` at `load >= 27`).
2. **Laptop-Bound Builds vs. Idle `3× 96c` EPYC Pool (`288` threads / `375 GiB` XFS `reflink=1`):** Workstation builds spiked `loadavg` to `59–97` and `mbx` evicted `14.5 TiB / 8d` while EPYC nodes waited unprovisioned ahead of rented-runner shutdowns.
3. **`4×` Duplicate Verification Tax:** Worker local build -> cold remote CI (`38–48m`) -> independent reviewer clean-room rebuild (`+30m`) -> Rounds 2–4 (`17 CHANGES_REQUIRED` vs `3 APPROVED`; `74.7%` `docs` bookkeeping commits).
4. **Late Fail-Fast & Test Bloat:** `396` separate Rust integration test binaries (`133` gateway, `86` eth, `68` tron, `60` proc-shared, `49` identity), `143` `testcontainers` (`10` global-state + `14` TLS OLAP), `627s` literal `sleep()`s, `opt-level=3` on processor unit tests, `647 MB` uncompressed ZIP source seals (`231–487s` open), `velnor-ci inputs audit` failing in `2s` *after* `1,286s` of passing tests, `23,071` web unit tests (`714s`) embedded inside `Static checks`, `12 × 35s` Chromium downloads per PR, and `81` noisy pre-existing baseline failures masking regressions.
5. **Polyrepo Pin Drift (`28 Cargo.lock`s / `12` proto refs) & 4–6h Monolithic Tabs:** Triggered 7-repo lockstep cascades and context compaction (`69–91%`).

---

## 2. ROI Priority Matrix

| Rank | Intervention | Effort | Wall-Time ROI |
|---:|---|---:|---|
| **1** | **Stage 0 `<10s` Fail-Fast Pre-Flight** (`inputs audit`, metadata, `fmt`, per-worktree DCO hook, `oxlint`, `tsrs --noEmit`, `codegen`, registry check before any compile) | `2–3h` | Kills `15–48m` wasted runs (`gateway` `48.4m`, `84m` DCO requeues) on Day 1 |
| **2** | **Decouple `CPU_FREE` LLM Tabs + Zero-Build Reviewer Contract** | `3–4h` | Unlocks `15+` Boundless floor (`-13.6h` per 36-repo wave) + cuts `30–60%` of `4×` review tax |
| **3** | **Split `platform-web` `ci:checks` (`790s -> ~90s`) + Pre-Bake Chromium `1.64.1`** | `3–4h` | Cuts web PR CI `26.4–40.9m -> ~5–6m` (moves `23,071` unit tests off static job; kills `12 × 35s` downloads) |
| **4** | **Provision `3× 96c` EPYC + Two-Layer Node-Local XFS CoW `mbx` + `crates-mirror` CA** | `6–8h` | Absorbs `remote-heavy` / `remote-web` shutdowns; kills Mac load `59–97` & `231–487s` ZIP opens |
| **5** | **Finish Rust Binary Consolidation (`396 -> 14`) + Fix `RUSTFLAGS` Override + `bitcoin` `[profile.fast-release]`** | `1–2d` | Cuts `gateway` links `606s -> 42s`, replicates across `eth`/`tron`/`proc-shared`/`identity`, restores `mold` & `opt=0` |
| **6** | **Test-Suite Shrinking & Tiering** (`tmpfs`/`bloodgres`, virtual clocks, `--in-diff` mutants, `PROPTEST` tiering, `quarantine.toml`) | `2–3d` | Cuts Rust `Test` steps `10–18m -> 1–3m`, restores `100%` red-means-regression trust |
| **7** | **UI Design System Release Now -> `27`-Repo Monorepo Post-MVP** | `1h` / `3–5d` | Unblocks web screening PR; monorepo deletes `velnor-ci` sealing, `28 Cargo.lock`s, and `7`-repo cascades |

---

## 3. Verification Pyramid & Locked Tooling Matrix

- **Stage 0 (`<10–15s` Pre-Flight):** Collapses 5 meta jobs; runs `velnor-ci inputs audit`, `contract.lock.json` 16-file SHA-256, `fmt`, `oxfmt`, `oxlint` (including precision math & anti-test-bloat rules), full `tsrs --noEmit`, `buf lint`, `check:vocabulary`, `0` `/login` diff, and per-worktree chaining `prepare-commit-msg` DCO hook **before** any heavy build allocates.
- **Layer 1 (EPYC Warm PR Gate, `60–150s`):** Touched crate tests (`3` consolidated bins, `opt-level=0`, `tmpfs` PG 19 / `bloodgres v0.5.0` on 92 Postgres-only files; `10` global-state + `14` TLS OLAP fenced), `<30s` `screening-core` `--features wasm` + `wasm32-unknown-unknown` build + `17/17` parity, `PROPTEST_CASES=128`, `--in-diff` `cargo-mutants` (plus `122+58` `#574` scopes when touched), affected web unit + sacred `1,380` ACL / `636` screening + route-selected Playwright + `WS-09` `74/74` smoke.
- **Layer 2 (Hermetic Speculative Merge Queue, `2–5m`):** Hermetic LLVM `--release --locked` (zero shared PR cache), real PG 19 + ClickHouse `26.12`, `PROPTEST_CASES=10000`, `240/240` golden parity, full `23,071` web unit suite, `1`-build -> `12`-shard pre-baked Chromium `1.64.1`, `stateright` models, auto-bisect/revert.
- **Layer 3 (Nightly / Async):** Full-crate `cargo-mutants` (`74–80m`), `Documentation` (`140s`), `Bulk-10k` (`29m`), `Bulk provision`, `Release performance` (`53m`), real broker chaos soaks (`627s` sleeps), `2` brand specs, Two-Stage staging auto-revert.

### Locked vs. Rejected Benchmarks
- **Keep & Evolve:** `velnor-new` in Rust (`#![forbid(unsafe_code)]`) -> Mode 3 Hybrid Strangler (Mode-2 Direct Checks warm EPYC daemon + thin GHA for releases/OIDC/forks); `mbx 2.6.1+` + Two-Layer XFS `reflink=1` (`VELNOR_MBX_SEED_DIR:ro` for PR pods + trusted `main` write pool -> zero poisoning); `git-coworktree`; `mold 3.1.0` (`wild 0.11.0` benchmark, plus tracking `mold 3.1` macOS ARM64 beta vs `zld`); `chainargos-verifyd` + `dora mcp`.
- **Two Silent Linker Fixes + Cargo Profiles (`@rs545837` Rust Config Tactics):**
  - Remove `RUSTFLAGS='-C debuginfo=0'` env overrides across `13 mise.toml` files (move `debug = "line-tables-only"` inside `Cargo.toml` profiles so `.cargo/config.toml` `mold` flags take effect while shrinking `target/`).
  - Standardize everywhere on `[profile.fast-release]` (`inherits = "release"`, `lto = "off"`, `codegen-units = 64`, `debug = "line-tables-only"`, `incremental = false`) for `merge_group` throughput/soak checks and staging images (retiring any `[profile.perf-test]` alias), while keeping `[profile.release]` strictly for shipping artifacts (`lto = "thin"`, `codegen-units = 1`).
  - Use native `cargo + mold` on Linux PR CI (`cargo zigbuild` only for cross-releases).
  - Govern any `sha2/asm` optimization strictly via `DEC-VEL-03` (`cfg(not(target_arch = "wasm32"))` gate + Zen-4 `SHA-NI` benchmark + `#![forbid(unsafe_code)]` dependency audit), eliminate subprocess `git` spawns in hot batch loops, and sort raw byte slices before building large `BTreeSet`s. Watch experimental `ra-jit`/Blaze & function-level incremental compilation longer-term without waiting on them.
- **Zero-Build Reviewer Contract:** Signed `HEAD^{tree}` EPYC CI receipt eliminates clean-room reviewer rebuilds (reviewers run `<60s` checks strictly on Tier-A math/`#574`/ACL/SQL paths); one-shot rubric (`BLOCKER_CORRECTNESS` | `BLOCKER_SECURITY` | `POLICY_OWNER_RULING`).
- **Explicitly Rejected / Superseded:** `0xtlt/forge 0.3.0` (keep `DEFER / NO-GO` on macOS after `SP-03` `price-service` benchmark: `mbx` restores fresh targets `3.1×` faster [`7.3s` vs `22.7s`] and matches/beats incremental edits [`Cargo 4.5s`, `mbx 5.4s`, `Forge 6.5s`, `0%` delta on `platform-gateway` profile]; revisit ONLY on cold Linux EPYC `E1` cache-miss bench with `FORGE_LINKER=wild`, never Tier-2), `carnage 0.4.4` (`NO-GO` in `SP-03`), `indexable-inc/blaze v0.20261222.2` (not workspace-ready: fails `cmake`/`perl` build scripts like `aws-lc-sys`/`openssl-sys`/`pg_query`, explicitly ignores `#![forbid(unsafe_code)]`/`unused_variables`/`unused_must_use`, unreleased `main`-only test skipping; watch or run optional Tier-1 experiment on pure leaf `crates/screening-core` only while keeping `mbx`/Clippy as the gate), rewriting `velnor-runner` in Blood, custom Mode-1 scalesets, `jj 0.48.0`, Lightpanda & Obscura, Blood Browser on unbundled Vite dev servers or auth pages, `TSRS_FAST=1` replacing `tsrs --noEmit`, cross-node CAS/Buck2 over `1 GbE`.

---

## 4. Top 8 Hard Trade-Offs (Tier-A Guaranteed via Merge Queue & `<15m` Auto-Revert)

1. **Zero clean-room reviewer rebuilds** on non-Tier-A PRs (consume signed EPYC `HEAD^{tree}` receipt; `<60s` Tier-A check when Tier-A touched; post-merge QA auto-reverts `<15m`).
2. **Move `23,071` web unit tests (`714s`) to Merge Queue** (affected tests + `636` screening / `1,380` ACL stay blocking per PR).
3. **`bloodgres v0.5.0` / `tmpfs` PG 19 (`fsync=off`) on PRs** for `92` Postgres-only files (`10` global-state + `14` TLS CH fenced; real PG 19 mandatory on every `merge_group`).
4. **`PROPTEST_CASES=128` + `--in-diff` mutants on PRs** (seed corpus of prior counterexamples runs on PR; `10,000` + full-crate weekly sweep).
5. **Virtual clocks (`tokio::time::pause()`) + `stateright` on PRs** (`[profile.fast-release]` + real broker chaos runs `merge_group`/nightly).
6. **Route-to-spec Playwright selection (+ Blood Browser `--network=none` dev loop)** (`12`-shard pre-baked Chromium + `WS-09` `74/74` gates every Merge Queue batch).
7. **Move `Docs`, `Bulk-10k`, `Bulk provision`, and `Release perf` off PRs** (Merge Queue runs `Docs` + `Bulk provision`; staging QA auto-reverts regressions).
8. **Explicit `quarantine.toml` for `81` known baseline failures (`61` gateway + `20` `velnor`)** (never Tier-A tests; hard-fails on any `1` new failure; ratchets to zero).

---

## 5. Net-New High-ROI Optimizations & Tooling Verdicts (Thread 2 Sync, 2026-12-31)

### 5.1 Live Compiler & Ecosystem Tooling Verdicts (Dec 30–31)

- **`0xtlt/forge v0.3.0` (`NO-GO` for PR/Release Critical Path):** Even with default-on zero-LLVM native codegen across 9 languages, prebuilt Rust `1.101.0`/`1.100.1`/`1.99.1` plugins, `forge-std`, and `forge test --fast`, keep `forge v0.3.0` out of `PHASE-B` EPYC rollout. At most run a time-boxed Linux x86_64 EPYC sanity check (`CARGO_TARGET_DIR=target-forge`, `FORGE_TURBO=1`, `FORGE_CGU_CACHE=verify`) *after* `396 -> 14` binary consolidation and `mbx` CoW seeding are live; never permit non-LLVM binaries on Tier-2 (`merge_group` / release).
- **`indexable-inc/blaze` (`NO-GO` for PR / Merge Queue):** Two hard blockers from release notes & docs (`v0.20261202.1` / `v0.20261127.1`): (1) daemon fails to start on Linux `6.8` (`io_uring PBUF_RING`, `EINVAL`), risking bare-metal CI stability; (2) incomplete borrow checker catches only ~two-thirds of `rustc` borrow errors, allowing invalid Rust to compile and run locally. Restrict strictly to isolated local developer hot-reload experiments followed by authoritative `rustc` verification in Stage 0 / CI.
- **`sha2` `asm` Feature (`Tier-A Caveat`):** Must be strictly target-gated (`[target.'cfg(not(target_arch = "wasm32"))'.dependencies]`) so `screening-core --features wasm` (`wasm32-unknown-unknown`) stays 100% green, benchmarked against AMD EPYC Zen 4 (`SHA-NI` + `AVX-512` `cpufeatures`) and Apple Silicon hardware intrinsics first, and checked against `#![forbid(unsafe_code)]` / dependency-audit policy.
- **Backup Radar Candidates:** Track `kunobi-ninja/kache` (zero-copy content-addressed reflink cache for Rust & C/C++ across parallel AI worktrees) as backup insurance if the `20.89%` (`184,433`) unconsulted-compilation rate persists after `mbx 2.6.1+` + `MBX_CARGO_SHIM_MODE=1`; track `astral-experiments/ohm` (parallel `rustc` fork preserving real borrow checking) for Q1 2027 once Linux x86_64 stabilizes.

### 5.2 Immovable `PHASE-B` EPYC Sequencing Lock

- Rented compute shutdowns (**Jan 1** heavy `240 h/day` queue, **Jan 4** web `82–206m` p90 queue) require `3× 96c EPYC` provisioning (`288` threads / `375 GiB` RAM, XFS `reflink=1`) to run **in parallel** with Rank 1–3 fixes rather than serially behind them.
- **Baked Runner Image (zero runtime installs):** Rust `1.101.0`, `mbx 2.6.1+`, `mold 3.1.0`, `cargo-nextest 0.9.154`, Bun `1.5.0`, Chromium `1.64.1` (kills `12 × 28–35s` downloads/PR), and internal `crates-mirror` CA bundle (unblocking `SP-08`'s gated `03-crates-mirror` layer).
- **`1 GbE` LAN Ceiling (`~110 MB/s`):** Keep `mbx` seed stores (`800 GiB` janitor cap), `crates-mirror` pods, and XFS workspaces strictly **node-local** with sticky repository pod affinity (zero cross-node CAS/RBE).

### 5.3 Four Net-New High-ROI Optimizations

1. **Stage-0 `TREE_SHA` Skip-Cache, Path Filters & Speculative Merge Queue Batching (`4–6h`):**
   - Compute `CACHE_KEY = sha256(HEAD^{tree} | toolchain_lock | workflow_hash | external_contract_refs_sha)` in Stage 0 (`<10s`, including external `@chainargos/*` / `infrastructure` persisted-ops contract digests so mutable external dependencies cannot emit false greens); if a signed green Check Run receipt already exists for `CACHE_KEY` (e.g., DCO trailer edits, commit-message rewrites, branch renames, identical-tree rebases), short-circuit Stage 1 cleanly.
   - Add explicit `on.paths` / `paths-ignore` to all `64/77` unfiltered workflows (zero Rust/Playwright runners on `*.md` / `docs/**`).
   - Enable GitHub Merge Queue batching (`max_entries_to_build = 4`, auto-bisect on failure) to amortize Tier-2 heavy suites `4×`.
2. **Two-Layer Node-Local XFS `FICLONE` & `tmpfs` DB Template Pool (`6–8h` bundled in `PHASE-B`):**
   - Trusted `main` push lane writes node-local `/var/cache/ci/mbx-seed` (XFS `reflink=1`) + bare git mirror + pre-migrated `tmpfs` PG 19 template DB; ephemeral PR pods mount `mbx-seed` strictly `:ro`, execute `cp --reflink=always` (`<5 ms`) into `$RUNNER_TEMP/mbx`, and clone test DBs via `CREATE DATABASE ... TEMPLATE` (`<50 ms`) with sticky node affinity. Preserves `SP-08` PR/fork isolation (R5/R6).
3. **`<2s` Stage-0 Anti-Test-Bloat & Profile-Hygiene Lints (`2–3h`):**
   - Hard-fail on *new* violations (ratchet grandfathered entries down): `<= 3` top-level `tests/*.rs` binaries per consolidated Rust crate; ban `sleep(Duration::from_secs(>=5))` in tests without `#[ignore = "nightly-soak"]`; ban `RUSTFLAGS=` overrides in `mise.toml` / workflows that clobber `.cargo/config.toml` `mold` flags (`13` repos currently affected); ban `HashMap`/`HashSet` (`disallowed_types` / `no_random_state`) inside `crates/screening-core` (`ARC-CORE-01` determinism); ban CSS-class regex assertions in new Playwright `.spec.ts` specs in favor of ARIA role/label locators.
4. **3-Tier Rust Compilation (`[profile.fast-release]` + `debug = "line-tables-only"`, `1–2h`):**
   - `[profile.test]`: `opt-level = 0`, `debug = "line-tables-only"`, `incremental = false` (`[profile.test.package."*"] opt-level = 2`).
   - `[profile.fast-release]`: `inherits = "release"`, `debug = "line-tables-only"`, `lto = "off"`, `codegen-units = 64`, `incremental = false` for `merge_group` throughput-ratio / soak gates (`bulk_is_faster_than_incremental`, `bulk_speed`, `speed_check`) and staging images (retiring `[profile.perf-test]`) — unblocking `opt-level = 0` PR tests across chain processors without breaking perf floors or poisoning `mbx` lookup rates.
   - `[profile.release]`: `lto = "thin"`, `codegen-units = 1` reserved for tagged production releases; use native `cargo` + `mold 3.1.0 --compact-debug` on Linux x86_64 PR CI (`cargo zigbuild` reserved for cross-compiled release artifacts).

### 5.4 Next-Wave Optimizations (`T-B08`, `T-B09`, `T-C03`)

1. **Build-Once `cargo nextest archive` + `--partition slice:m/n` & `cargo rail surface --fix` (`T-B08`):** Compile Layer-2 test binaries once (`cargo nextest archive --archive-file ...tar.zst`) and fan out 4–6 node-local EPYC workers via `--partition slice:m/n` over XFS `reflink=1` (zero `1 GbE` cross-node transfer), cutting `629s` gateway / `550s` processor-shared suites to `<90s`; run `cargo rail surface --fix` to narrow over-broad `pub` items to `pub(crate)` and shrink `.rmeta` invalidations.
2. **`v15.1` `Reth 2.10+` ExEx & Pure-Rust `ML-DSA-44` Build/Cache Isolation (`T-B09`):** Isolate `Reth 2.10+` Storage V2 (`RocksDB` + `Arrow`) into a dedicated Cargo workspace with its own sticky EPYC cache budget (protecting `>=90%` `platform-gateway` `mbx` hit rate); lock pure-Rust `#![forbid(unsafe_code)]` RustCrypto `ml-dsa` (FIPS 204) for `ARC-SCITT-01` so `screening-core` and `chainargos-verify` stay `wasm32`-clean.
3. **Post-Monorepo Micro-Crate Split, `cargo rail unify --check` & Mode-2 `.rmeta` Early Cutoff (`T-C03`):** Split `platform-gateway` (`360k LOC`) and `processor-shared` (`177k LOC`) into `5–15k LOC` leaf crates behind `*-types`/`*-api` interfaces, enforce Stage-0 `cargo rail unify --check`, and enable `.rmeta` early-cutoff hashing in Mode-2 Direct Checks so private-body edits skip downstream recompilation.
