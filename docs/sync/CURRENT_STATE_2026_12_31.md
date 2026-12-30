# Reconciled Program State (2026-12-31)

> Sanitized public snapshot synchronized by Antigravity Neon Orchestrator from live GitHub CI state and verified architecture audits.

---

## 1. Execution Scoreboard

| Workstream | Status | Verified Highlights | Active Bottlenecks / Next Gate |
|---|---|---|---|
| **Priority #1 — 36-Repo Consolidation** | `In Progress (Bypass Active)` | `cluster-service`, `goal-runner`, and `platform-demo-api` cleared first wave in `cpu-free` burst; `platform-gateway` PRs `#712`/`#713` CI-green (`4,712` nextest passed); `investigation-service#218` clean | Complete remaining `cpu-free` defect fixes + independent reviews (`platform-gateway`, `infrastructure`, `investigation-service`, `panoptes-service`, `platform-proto`); decompose `platform-web` (`#1782/#1783/#1784`) into atomic workers |
| **Priority #2 — Wallet Screening v5 (`WS-01..WS-10`)** | `Near Ready (Owner + Integration Gates)` | `WS-01`, `WS-02`, `WS-02b` (`ui-design-system#259` `19/19` CI green), `WS-03` (`platform-proto#227` `12/12` green), `WS-04` (`screening-core` `152` native / `188` wasm @ `PROPTEST=10000`, `94/94` mutants), `WS-05` (PG19 + CH26.12 SQL), `WS-07` (`240/240` golden parity), `WS-09` (`74/74` demo QA + `@axe-core` `0` violations) approved | `platform-gateway#715` live PG19 + 6-path `#574` vertical slice + undraft (`WS-06`); `ui-design-system` `@0.9.22` publish + backward-compatible style aliases with `0` `/login` diff (`WS-08`); `A-00` 4 policy rulings + post-freeze operational checks (`WS-10`) |
| **Phase A Fleet Bypass (`Bypass 1`)** | `Active` | `run-36-repos-rex-fleet.ts` split into `--class=cpu-free` (up to `15` concurrent LLM tabs, immune to host loadavg) vs `--class=cpu-heavy`; per-worktree chaining DCO hook active; Mac `vm.loadavg` dropped from `44–97` to `~2.9` | Drain Boundless `Mega Unlimited` (`0% -> 60–90%` band) on `CPU_FREE` tasks until remote EPYC nodes come online |
| **Phase B EPYC Readiness (`B-01..B-03`)** | `Ready for Owner GO` | Read-only hardware audit confirmed `3× 96c EPYC 9454` (`288` threads / `375 GiB` RAM total, XFS `reflink=1`); provisioning scripts & systemd/ARC manifests generated and validated locally | Execute bare-metal EPYC provisioning (`Two-Layer XFS CoW` read-only PR seed + `crates-mirror` CA + pre-baked Chromium `1.64.1` + `chainargos-verifyd` + Mode-2 webhook daemon) ahead of rented-runner shutdowns |

---

## 2. Measured Baseline Metrics vs. Overhaul Targets

| Metric | Observed Baseline (Dec 28–30) | Phase B Target (EPYC Mode-2) | Phase C Target (Monorepo + Queue) |
|---|---|---|---|
| **Codebase Scale** | `3.54M LOC` (`1.73M` Rust / `3,673` files; `1.81M` TS/TSX / `11,753` files), `27` core repos + `6` infra/control repos | Same polyrepo, EPYC offloaded | `1` core monorepo (`1 Cargo.lock`, `1 bun.lock`, `workspace:*`) |
| **`platform-gateway` PR CI** | `38.6–48.4 min` (`133` bins, `31.3 GiB` RSS, `231–487s` ZIP open) | `2.5–4.5 min` (GHA) / `45–90s` (Layer 1) | `25–70s` Layer 1 · `2–4 min` Layer 2 |
| **`platform-web` PR CI** | `26.4–40.9 min` (`790s` Static Checks w/ `23,071` unit tests, `12 × 35s` Chromium install) | `4–6 min` full / `60–90s` affected | `15–45s` Layer 1 · `2–3 min` Layer 2 |
| **Verification Passes / Patch** | `4×` (`local + CI + clean-room reviewer + rework`; `17 CHANGES_REQUIRED` vs `3 APPROVED`) | `1.2×` (EPYC Layer 0+1 + diff-only review) | `1.0×` (signed Layer 1 -> batched Layer 2) |
| **Boundless Flash Concurrency** | `2.85–4.62` mean tabs (`0%` jar used under laptop loadavg pause) | `15–25` `CPU_FREE` tabs (`60–85%` jar) | `20–30+` short `15–30m` DAG nodes (`70–90%` jar) |
