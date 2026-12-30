+++
key = "E-ScreeningV5"
type = "Epic"
title = "Priority 2: Wallet Screening v5 & Astra v2 Delivery"
parent = "P-ChainArgos"
repo = "ChainArgos/platform-gateway"
status = "in-work"
confidence = "at-risk"
deadline = "2027-01-01T12:00:00+07:00"
+++
## Outcome
Ship end-to-end 3-layer Wallet Screening v5 across `screening-core`, `platform-proto`, `platform-demo-api`, `platform-gateway`, `ui-design-system`, `infrastructure`, and `platform-web` with zero `/login` diff and full post-freeze verification.

## Done when
- [ ] `gh pr checks 715 -R ChainArgos/platform-gateway && gh pr checks 1785 -R ChainArgos/platform-web` pass 100% including Playwright and `@axe-core`.
