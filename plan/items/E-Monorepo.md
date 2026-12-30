+++
key = "E-Monorepo"
type = "Epic"
title = "Phase C: Zero-Loss 27-Repo Monorepo & Speculative Merge Queue"
parent = "P-ChainArgos"
repo = "donbeave/chainargos-architecture-hub"
status = "planned"
confidence = "goal-unproven"
deadline = "2027-01-12T18:00:00+07:00"
+++
## Outcome
Consolidate the 27 core product repositories into a single monorepo (`1 Cargo.lock`, `1 bun.lock`, `workspace:*` UI packages, checked-in proto codegen, `refs/legacy/*` history vault) backed by a sole-writer speculative merge queue.

## Done when
- [ ] `cargo nextest run --workspace && bun test` passes green on `main` in the consolidated monorepo with 0 GitHub Packages internal publishes required.
