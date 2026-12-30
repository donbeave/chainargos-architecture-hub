+++
key = "E-Consolidation"
type = "Epic"
title = "Priority 1: 36-Repo Branch Consolidation & Independent Reviews"
parent = "P-ChainArgos"
repo = "ChainArgos/platform-web"
status = "in-work"
confidence = "on-schedule"
deadline = "2026-12-31T18:00:00+07:00"
+++
## Outcome
Audit every unmerged branch and local worktree across all active ChainArgos repositories into 1–3 green, review-verified `agg/mega-*` PRs per repository with zero lost work.

## Done when
- [ ] `bun scripts/verify-all-36-repos-green.ts` reports 36/36 repos GREEN with `globalPass: true`.
