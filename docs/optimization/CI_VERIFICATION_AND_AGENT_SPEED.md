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
| **5** | **Finish Rust Binary Consolidation (`396 -> 14`) + Fix `RUSTFLAGS` Override + `bitcoin` `perf-test`** | `1–2d` | Cuts `gateway` links `606s -> 42s`, replicates across `eth`/`tron`/`proc-shared`/`identity`, restores `mold` & `opt=0` |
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
  - Remove `RUSTFLAGS='-C debuginfo=0'` env overrides across `13 mise.toml` files (move `debug = 0` or `debug = "line-tables-only"` inside `Cargo.toml` profiles so `.cargo/config.toml` `mold` flags take effect while shrinking `target/`).
  - Add `[profile.fast-release]` (`inherits = "release"`, `opt-level = 2`, `codegen-units = 256`, `lto = false`, `incremental = true`) for local/PR release-mode iteration while keeping `[profile.release]` strictly for shipping artifacts.
  - Use native `cargo + mold` on Linux PR CI (`cargo zigbuild` only for cross-releases).
  - Enable `sha2 = { version = "0.10", features = ["asm"] }` under `[target.'cfg(all(target_os="macos", target_arch="aarch64"))'.dependencies]` for hashing-heavy tools (`velnor-ci`, `velnor-gen`, `taskrock`), eliminate subprocess `git` spawns in hot batch loops, and sort raw byte slices before building large `BTreeSet`s. Watch experimental `ra-jit`/Blaze & function-level incremental compilation longer-term without waiting on them.
- **Zero-Build Reviewer Contract:** Signed `HEAD^{tree}` EPYC CI receipt eliminates clean-room reviewer rebuilds (reviewers run `<60s` checks strictly on Tier-A math/`#574`/ACL/SQL paths); one-shot rubric (`BLOCKER_CORRECTNESS` | `BLOCKER_SECURITY` | `POLICY_OWNER_RULING`).
- **Explicitly Rejected / Superseded:** `0xtlt/forge 0.3.0` (keep `DEFER / NO-GO` on macOS after `SP-03` `price-service` benchmark: `mbx` restores fresh targets `3.1×` faster [`7.3s` vs `22.7s`] and matches/beats incremental edits [`Cargo 4.5s`, `mbx 5.4s`, `Forge 6.5s`, `0%` delta on `platform-gateway` profile]; revisit ONLY on cold Linux EPYC `E1` cache-miss bench with `FORGE_LINKER=wild`, never Tier-2), `carnage 0.4.4` (`NO-GO` in `SP-03`), `indexable-inc/blaze v0.20261222.2` (not workspace-ready: fails `cmake`/`perl` build scripts like `aws-lc-sys`/`openssl-sys`/`pg_query`, explicitly ignores `#![forbid(unsafe_code)]`/`unused_variables`/`unused_must_use`, unreleased `main`-only test skipping; watch or run optional Tier-1 experiment on pure leaf `crates/screening-core` only while keeping `mbx`/Clippy as the gate), rewriting `velnor-runner` in Blood, custom Mode-1 scalesets, `jj 0.48.0`, Lightpanda & Obscura, Blood Browser on unbundled Vite dev servers or auth pages, `TSRS_FAST=1` replacing `tsrs --noEmit`, cross-node CAS/Buck2 over `1 GbE`.

---

## 4. Top 8 Hard Trade-Offs (Tier-A Guaranteed via Merge Queue & `<15m` Auto-Revert)

1. **Zero clean-room reviewer rebuilds** on non-Tier-A PRs (consume signed EPYC `HEAD^{tree}` receipt; `<60s` Tier-A check when Tier-A touched; post-merge QA auto-reverts `<15m`).
2. **Move `23,071` web unit tests (`714s`) to Merge Queue** (affected tests + `636` screening / `1,380` ACL stay blocking per PR).
3. **`bloodgres v0.5.0` / `tmpfs` PG 19 (`fsync=off`) on PRs** for `92` Postgres-only files (`10` global-state + `14` TLS CH fenced; real PG 19 mandatory on every `merge_group`).
4. **`PROPTEST_CASES=128` + `--in-diff` mutants on PRs** (seed corpus of prior counterexamples runs on PR; `10,000` + full-crate weekly sweep).
5. **Virtual clocks (`tokio::time::pause()`) + `stateright` on PRs** (`[profile.perf-test]` `opt-level=3` + real broker chaos runs `merge_group`/nightly).
6. **Route-to-spec Playwright selection (+ Blood Browser `--network=none` dev loop)** (`12`-shard pre-baked Chromium + `WS-09` `74/74` gates every Merge Queue batch).
7. **Move `Docs`, `Bulk-10k`, `Bulk provision`, and `Release perf` off PRs** (Merge Queue runs `Docs` + `Bulk provision`; staging QA auto-reverts regressions).
8. **Explicit `quarantine.toml` for `81` known baseline failures (`61` gateway + `20` `velnor`)** (never Tier-A tests; hard-fails on any `1` new failure; ratchets to zero).
