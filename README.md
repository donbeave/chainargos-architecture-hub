# ChainArgos Architecture & Optimization Sync Hub

> **Public Single Source of Truth (Markdown + Offline-Checked TaskRock v2 Plan)**
> Synchronizes architecture design (**Thread 1**), continuous CI/CD & velocity optimization (**Thread 2**), and local multi-agent orchestration (**Antigravity Neon Orchestrator**).
>
> **Security Policy:** Zero secrets, zero API keys, zero `op://` references, zero personal emails, zero internal network coordinates/ports, and zero customer/label data belong in this repository. All additions must pass `gitleaks` before push.

---

## Navigation

### Synchronized Specs, Prompts & State
- [`SYNC_PROTOCOL.md`](SYNC_PROTOCOL.md) — How Thread 1, Thread 2, and the local Neon orchestrator exchange decisions without context drift or security leaks.
- [`prompts/THREAD1_ARCHITECTURE.md`](prompts/THREAD1_ARCHITECTURE.md) & [`prompts/THREAD2_OPTIMIZATION.md`](prompts/THREAD2_OPTIMIZATION.md) — Canonical thread renames & continuation prompts for both Gemini Pro threads.
- [`docs/sync/CURRENT_STATE_2026_12_31.md`](docs/sync/CURRENT_STATE_2026_12_31.md) — Current reconciled milestone status, verified baseline metrics, and open gates.
- [`docs/sync/DECISIONS.md`](docs/sync/DECISIONS.md) — Shared Architectural & Optimization Decision Register (including open Policy Rulings).

### Thread 1 — Clean-Slate Architecture & Product Design
- [`docs/architecture/MASTER_ARCHITECTURE_V15.md`](docs/architecture/MASTER_ARCHITECTURE_V15.md) — Finalized target architecture (`v15.0`): `5+1` blockchain scope, CAIP-19 `StablecoinRegistry`, 3-layer Wallet Screening v5 (`crates/screening-core`), OLTP/OLAP/CDC/IVM stack, self-proving SCITT/Rekor v2 receipts, firewalled `sentinel-ml-svc`, workstation `56 px` UX, and Tier-A invariants.

### Thread 2 — Velocity, CI/CD & Ecosystem Optimization
- [`docs/optimization/CI_VERIFICATION_AND_AGENT_SPEED.md`](docs/optimization/CI_VERIFICATION_AND_AGENT_SPEED.md) — ROI Priority Matrix, 4-Layer Verification Pyramid, Stage 0 `<10s` pre-flight, Zero-Build Reviewer Contract, Test-Suite Shrinking Plan, Rust/Frontend/EPYC build overhaul, and Top 8 Hard Trade-offs.
- [`docs/optimization/POST_AGENTIC_FLEET_AND_X_PRACTICE.md`](docs/optimization/POST_AGENTIC_FLEET_AND_X_PRACTICE.md) — Post-Agentic Phase A–C execution roadmap, Dec 2026 AI-native industry practices (Adopt/Adapt/Skip), and Polyrepo -> Monorepo cutover design.

### TaskRock v2 Offline-Verified Program Plan
- [`plan/PLAN.md`](plan/PLAN.md) — Machine-checkable program plan (`taskrock check plan/`) covering Priority #1 Consolidation, Priority #2 Wallet Screening v5, Phase B EPYC/CI Overhaul, and Phase C Monorepo + Speculative Merge Queue.
- [`plan/items/`](plan/items/) — Structured `Project`, `Epic`, `Milestone`, and `Task` Markdown files with `blocked_by` DAGs and `Done when` verification commands.
