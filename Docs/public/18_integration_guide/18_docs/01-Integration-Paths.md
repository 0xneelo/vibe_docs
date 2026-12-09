# Section 1: Integration Paths

## 1.1 The Four Paths

| Path | What your product does | What the user does | Approval needed |
|------|------------------------|--------------------|-----------------|
| **Link** | Reads the public catalog and shows a "Trade on Vibe" link | Clicks the link | None |
| **List** | Calls the listing API to create a market for a token | Signs one message, sends one token transfer | None |
| **Provide liquidity** | Calls the listing API for deposits, settings, claims and withdrawals | Signs in, sends transfers | None |
| **Trade** | Uses the SYMMIO Trading SDK to open and close positions | Deposits USDC, signs trades | None to trade. SYMMIO approval to earn fees |

The paths build on each other. Most integrators start with Link, add List, and add Trade last.

## 1.2 How to Choose

**You run a launchpad.** Build List and Link. Your user launches a token, lists it as a perp market, then follows the link to trade. See [Section 13](./13-Launchpad-Checklist.md) for the build order.

**You run a wallet, a screener or a token page.** Build Link. One public request per token tells you if a market exists.

**You run a trading frontend or a bot.** Build Trade. Add Link first if you want a result on the first day.

**You hold a token treasury.** Build List and Provide liquidity. The lister is the first liquidity provider of the pool and earns a share of the trading fees.

## 1.3 Effort

| Path | Calls | Typical effort |
|------|-------|----------------|
| Link | 1 public read | Hours |
| List | 2 sign-in calls, 2 public reads, 1 write, 1 token transfer, 1 status poll | Days |
| Provide liquidity | List, plus about 6 authenticated calls | Days |
| Trade | SDK setup, sub-account, deposit, delegation, market data, order flow, WebSocket state | Weeks |

## 1.4 What Stays With Vibe

Some things are not part of any path:

- **Pricing.** The lowcap solver prices each market. You cannot push a price to it.
- **Validation.** The listing service checks the token and its liquidity. You cannot skip a check.
- **Settlement and risk.** Positions, margin, funding and liquidation run on the SYMMIO contracts and the solver. See [Chapter 15](../../15_funding_model/15_docs/03_core_concepts.md) for the funding model.

## 1.5 What Needs a Person

| Item | Who does it | Where it is covered |
|------|-------------|---------------------|
| Affiliate approval (fee share on trades from your frontend) | SYMMIO approver | [Section 10](./10-Affiliate-and-Fees.md) |
| A new deposit chain | Vibe and the solver team | [Section 11](./11-Chains-and-Token-Rules.md) |
| Token logo and social links on the Vibe market page | Vibe review, paid | [Section 7](./07-Market-Data-and-Deep-Links.md) |
| A listing that stays in review or is rejected | Vibe support ticket | [Section 6](./06-Status-Retry-Refund.md) |
| Negotiated market-maker terms | Vibe | Outside this guide |
