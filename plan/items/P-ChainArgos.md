+++
key = "P-ChainArgos"
type = "Project"
title = "ChainArgos Platform, Wallet Screening v5 & Post-Agentic Velocity"
repo = "donbeave/chainargos-architecture-hub"
repos = ["ChainArgos/platform-gateway", "ChainArgos/platform-web", "ChainArgos/platform-proto", "ChainArgos/platform-demo-api", "ChainArgos/ui-design-system", "ChainArgos/infrastructure"]
status = "in-work"
confidence = "on-schedule"
deadline = "2027-01-15T12:00:00+07:00"
+++
## Outcome
Deliver consolidated 36-repo baseline (`agg/mega-*`), customer-ready Wallet Screening v5 + Astra v2 UI, bare-metal EPYC CI offload with 4-Layer Verification Pyramid, and zero-loss 27-repo monorepo consolidation.

## Decisions already made
- `5+1` chain scope (`eip155:1`, `tron:728126428`, `bitcoin:mainnet`, `eip155:56`, `eip155:8217`, plus frozen `cosmos:Binance-Chain-Tigris`) and CAIP-19 `StablecoinRegistry`.
- `ExactRatio` Stein-GCD arithmetic, `No score`, zero active `LOW`, and `#574` zero-leak across all 6 read paths.
- Keep CI engine in Rust (`velnor-new` -> Mode-2 Direct Checks daemon), reject `0xtlt/forge`, `carnage`, `jj`, and cross-node CAS over `1 GbE`.

## Done when
- [ ] `gh pr list --state open --limit 50` confirms all 36-repo mega PRs green, Wallet Screening v5 (`WS-06` -> `WS-08` -> `WS-10`) shipped, EPYC CI online, and monorepo cutover verified.
