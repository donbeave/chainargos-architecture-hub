# Cross-Thread Synchronization Protocol

This repository connects three independent reasoning contexts:

| Role | Workspace / Context | Owns | Reads First |
|---|---|---|---|
| **Thread 1 — Clean-Slate Architecture & Product Design** | Gemini Pro (`Architecture`) | Target system design, data models, `5+1` chain semantics, `StablecoinRegistry`, `screening-core` formal/domain invariants, UX contracts, clean-slate redesigns | [`MASTER_ARCHITECTURE_V15.md`](docs/architecture/MASTER_ARCHITECTURE_V15.md), [`DECISIONS.md`](docs/sync/DECISIONS.md), [`plan/PLAN.md`](plan/PLAN.md) |
| **Thread 2 — Velocity, CI/CD & Ecosystem Optimization** | Gemini Pro (`Velocity & CI/CD`) | Build/link/test shrinking, CI/CD pipelines, compiler & caching topology, fleet scheduling, monorepo & merge-queue ergonomics | [`CI_VERIFICATION_AND_AGENT_SPEED.md`](docs/optimization/CI_VERIFICATION_AND_AGENT_SPEED.md), [`POST_AGENTIC_FLEET_AND_X_PRACTICE.md`](docs/optimization/POST_AGENTIC_FLEET_AND_X_PRACTICE.md), [`CURRENT_STATE_2026_12_31.md`](docs/sync/CURRENT_STATE_2026_12_31.md) |
| **Antigravity Neon Orchestrator** | Local Execution & Orchestration | Dispatches workers, runs verification gates, enforces safety/freeze locks, syncs verified outcomes and benchmarks back to `docs/sync/` and `plan/` | All files + live repo/CI state |

---

## Rules of Engagement Between Thread 1 & Thread 2

1. **Strict Separation of Concerns:**
   - **Thread 1** must NOT get bogged down redesigning CI runners, build caching, or fleet bash scripts unless an execution constraint invalidates a clean-slate architectural boundary.
   - **Thread 2** must NEVER propose "optimizations" that weaken any Sacred Tier-A invariant defined by Thread 1 (`ExactRatio` arithmetic, label zero-leak, ACL/auth specs, visual/a11y ceilings, OLTP/OLAP consistency guarantees).

2. **Structured Handoff Blocks (How Threads Talk Through This Repo):**
   - When Thread 1 changes an architectural contract that affects build/test/deploy topology, it emits a concise delta block targeting `docs/architecture/MASTER_ARCHITECTURE_V15.md`, `docs/sync/DECISIONS.md`, and affected `plan/items/*.md` tasks.
   - When Thread 2 discovers a verification speedup, compiler trade-off, or test-shrinking rule, it emits a concise delta block targeting `docs/optimization/*.md` and `plan/items/*.md`, explicitly listing which Tier-A invariants protect the trade-off.
   - The local Neon Orchestrator verifies benchmarks against real code/CI runs before committing updates back to `docs/sync/CURRENT_STATE_2026_12_31.md`.

3. **TaskRock Markdown v2 Plan Hygiene:**
   - Every actionable initiative must map cleanly into [`plan/items/`](plan/items/) using valid TOML (`+++`) frontmatter, explicit `blocked_by` DAG links, and concrete `Done when` verification criteria.
   - Validate all plan edits offline with `taskrock check plan --json` (must report `"complete": true` and `0` errors).

4. **Strict Zero-Secret Hygiene (Public Repository):**
   - NEVER write API tokens, credentials, secret vault URIs, internal IPs, SSH hostnames, internal database ports, personal emails, local filesystem paths, or restricted compliance labels/customer records.
