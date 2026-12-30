# Post-Agentic Fleet Execution, X-Practice Synthesis & Monorepo Plan

> **Sanitized Public Engineering Reference (Thread 2 Domain)**

---

## 1. AI-Native Practices (Late-2025 – Dec 31, 2026) — Adopt / Adapt / Skip

1. **Unblocking Parallel Flash-Model Fleets (`15–50` Concurrent Workers):**
   - **Adopt:** Decouple Boundless Flash orchestration/review/accounting tabs (`CPU_FREE`, `15+` concurrency) from workstation CPU `loadavg`; route Rust/`nextest`/Playwright compiles to dedicated bare-metal EPYC build nodes with isolated git worktrees; replace `4–6h` monolithic tabs with short **`15–30 min` fresh-context atomic DAG tasks** (scripted kill-and-restart from artifact handoffs).
   - **Adapt:** Keep visible interactive terminal sessions for observability without throttling LLM calls on CPU load.
   - **Skip:** Self-managing `100+` agent swarms prior to landing monorepo + merge queue + green Stage 0 gates.
2. **Post-Agentic Test Shrinking ("Kill the Pre-Agentic Test Suite"):**
   - **Adopt:** Prune `396` Rust test bins (`-> 14`) and `771` Playwright (`37` CSS-regex -> ARIA roles; dedupe `481` DOM / `342` mock pools -> `~15–20` canonical journeys), drop `opt-level=3` on PR unit tests, add **anti-test-bloat lint & gardening rules** preventing re-introduction of deleted mock/CSS-regex anti-patterns.
   - **Adapt:** Lock sacred Tier-A floors (`ExactRatio`, `#574` zero-leak, `1,380` ACL + `636` screening specs, `240/240` golden parity, targeted `proptest`/mutants).
   - **Skip:** Wholesale deletion of domain/invariance tests ("agent reads the code" is insufficient for exact arithmetic and withheld-label compliance).
3. **Eliminating PR / Review / CI Ceremony:**
   - **Adopt:** Consolidate `27 core_product` repos into `chainargos-monorepo`, run affected-only Stage 0 + Layer 1 PR CI + webhook wake (`gh-guard event listen` `<2s`), enforce one-shot batched reviews + Zero-Build Reviewer Contract, and enable risk-tiered auto-merge for low-risk mechanical/docs changes inside the speculative merge queue.
   - **Adapt:** Keep independent cross-vendor strong-model gates on Tier-A screening math, `#574` label paths, and ACL/authz changes.
4. **Dedicated Remote Infrastructure & Rust/TS Inner Loops:**
   - **Adopt:** Node-local XFS `reflink=1` `mbx` seed stores (`VELNOR_MBX_SEED_DIR:ro`), `crates-mirror` CA bake, `mold 3.1.0`/`wild 0.11.0`, pre-baked Chromium `1.64.1`, `tsr generate` (`0.59s`), `16 GB` JSC heap, `chainargos-verifyd` + `dora mcp`.
   - **Skip:** Waiting on unverified alternative Rust compilers (`0xtlt/forge 0.3.0` and `carnage 0.4.4` both benchmarked `NO-GO`).

---

## 2. Three-Phase Execution Blueprint

- **Phase A (24–72h Bypass — Active):**
  - `A-01`: Split `CPU_FREE` vs `CPU_HEAVY` concurrency + per-worktree chaining `prepare-commit-msg` DCO hooks + freeze non-critical local builds.
  - `A-02` & `A-03`: Close the 2 `FAIL` independent reviews + 4 `pro` defects + 5 missing independent audits via `CPU_FREE` burst.
  - `A-04`: Add backward-compatible token aliases in `@chainargos/styles` (resolving `auth-layout.tsx` build with `0` `/login` diff), then release `@0.9.22` + merge train on Owner `GO`.
  - `A-05`: Decompose `platform-web` consolidation/CI fixes into 4 atomic 15–20m workers (`W1–W4`) and regenerate live-verified `GLOBAL_VERIFICATION.json`.
  - `A-06` -> `A-07` -> `A-08`: Complete `platform-gateway#715` live PG19 + 6-path `#574` vertical slice + undraft + diff-only redteam review -> unblock `platform-web#1785` -> execute post-freeze operational checks.
- **Phase B (EPYC Offload Before Rented-Host Shutdowns):**
  - `B-01..B-03`: Provision `3× 96c` EPYC pool (node-local XFS `reflink=1`, `VELNOR_MBX_SEED_DIR:ro`, `crates-mirror` CA, pre-baked Chromium `1.64.1`, `8–16 CPU` runner requests, `velnor-image-sync` DaemonSet), deploy `chainargos-verifyd` + Mode-2 Direct Checks TLS webhook daemon.
  - `B-04..B-05`: SQLite/PG micro-DAG queue (`15–30m` fresh-context cap) + `0600` credential cache + 4-Layer Verification Pyramid + `396 -> 14` bins + `RUSTFLAGS` cleanup + `quarantine.toml` + anti-test-bloat lints.
- **Phase C (Zero-Loss Monorepo Cutover & Speculative Merge Queue):**
  - `C-01..C-03`: Archive all `27 core_product` repos via `git bundle --all` + `save-commits.ts` (`241` workspaces) + hidden `refs/legacy/<repo>/<branch>` -> `git-filter-repo` stitched merge into `chainargos-monorepo` (`1 Cargo.lock`, `1 bun.lock`, `workspace:*`, checked-in `.proto` codegen) -> sole-writer Speculative Merge Queue (Layer 2 + auto-bisect/revert) + Two-Stage QA staging auto-revert.
