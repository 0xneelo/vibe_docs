# 18 — Integration Guide

This guide shows how an outside product connects to Vibe.

It is a build document. The other chapters explain why Vibe works the way it does. This chapter tells you which calls to make.

The guide combines:
- a link-only path that needs no approval
- the permissionless listing API
- pool operations for liquidity providers
- embedded trading through the SYMMIO Trading SDK
- the facts that are only available from the Vibe team

---

## Table of Contents

| Section | File | Description |
|---------|------|-------------|
| **Abstract** | [00-Abstract.md](./00-Abstract.md) | Scope, audience and the short answer |
| **1. Integration paths** | [01-Integration-Paths.md](./01-Integration-Paths.md) | Four paths, effort for each, how to choose |
| **2. System map** | [02-System-Map.md](./02-System-Map.md) | The services and contracts you talk to |
| **3. Quickstart** | [03-Quickstart.md](./03-Quickstart.md) | List a market in one script |
| **4. Authentication** | [04-Authentication.md](./04-Authentication.md) | Wallet sign-in and the bearer token |
| **5. Listing a market** | [05-Listing-a-Market.md](./05-Listing-a-Market.md) | Config, limit, request, deposit |
| **6. Status, retry and refund** | [06-Status-Retry-Refund.md](./06-Status-Retry-Refund.md) | The listing state machine and its exits |
| **7. Market data and deep links** | [07-Market-Data-and-Deep-Links.md](./07-Market-Data-and-Deep-Links.md) | Catalog, market stats, the trade link |
| **8. Pool operations** | [08-Pool-Operations.md](./08-Pool-Operations.md) | Deposit, config vote, claim, withdraw |
| **9. Embedded trading** | [09-Embedded-Trading.md](./09-Embedded-Trading.md) | Open and close positions from your own UI |
| **10. Affiliate and fees** | [10-Affiliate-and-Fees.md](./10-Affiliate-and-Fees.md) | Who earns what, and how to register |
| **11. Chains and token rules** | [11-Chains-and-Token-Rules.md](./11-Chains-and-Token-Rules.md) | Deposit chains, trading chain, token requirements |
| **12. Errors and limits** | [12-Errors-and-Limits.md](./12-Errors-and-Limits.md) | Error body, known codes, rate limits |
| **13. Launchpad checklist** | [13-Launchpad-Checklist.md](./13-Launchpad-Checklist.md) | Build order and go-live checks for a launchpad |
| **14. API reference** | [14-API-Reference.md](./14-API-Reference.md) | Endpoint table for the listing service |

---

*One signature, one transfer, one market*

*Last verified against the live listing service: 9 December 2026*
