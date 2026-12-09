# Section 10: Affiliate and Fees

## 10.1 Three Ways to Earn

| Source | Who earns | How | Approval |
|--------|-----------|-----|----------|
| **LP rewards** | The wallet that deposits into a pool | Share of trading fees on that market, in USDC | None |
| **Affiliate fee share** | The frontend that routes a trade | Share of the trading fee on trades opened through your SDK config | SYMMIO approver |
| **Referral rakeback** | The owner of a referral code | Share of fees from referred traders | Vibe program rules |

The listing API has no field that sends a fee share to a third party. A product that lists tokens for its users earns from the perp market in one of two ways: it holds an LP position, or it routes trades as an affiliate.

## 10.2 LP Rewards

The lister is the first LP of the pool. LP rewards follow the pool share. See [Section 8](./08-Pool-Operations.md).

A launchpad can deposit a part of the launch supply into the pool from its own wallet. Then the launchpad earns LP rewards on that deposit. Tell your users who owns the deposit.

## 10.3 Affiliate Fee Share

An affiliate is the on-chain identity of a trading frontend. It rides on each quote that your users open, and it collects a share of the trading fee.

The affiliate applies only to trades that go through **your** SDK config. A user who follows your link and trades in the Vibe app trades under Vibe's affiliate, not yours.

### Register

1. Open the SYMMIO affiliate page: [trading-sdk.symm.io/affiliate](https://trading-sdk.symm.io/affiliate).
2. Connect a wallet on Arbitrum and choose an affiliate name.
3. Set the admin address and the fee split. The split must total 100%.
4. Submit the request from your wallet.
5. Save the affiliate address that the page shows.

The affiliate address is not your wallet. It is a new contract with an address derived from your wallet and the name.

### States

| State | Value | Meaning |
|-------|-------|---------|
| `NONE` | 0 | No registration |
| `PENDING` | 1 | Submitted. Waiting for SYMMIO approval. |
| `ACTIVE` | 2 | Approved. Attributes trades and collects fees. |
| `PAUSED` | 3 | Stopped by a SYMMIO approver |

Registration is a request. A SYMMIO approver moves it from `PENDING` to `ACTIVE`. Plan for a review step.

### Go Live

Ship with the zero address first. Trades work, and you earn no fee share. When the state is `ACTIVE`, put the affiliate address in your config:

```ts
[SymmioSupportedChainId.ARBITRUM]: {
  addresses: { affiliatesAddress: "0xYourAffiliate" },
},
```

Do not set a `PENDING` address. An address that is not active makes every open revert.

## 10.4 Trader Fees

The trader pays a trading fee on open and on close, and pays or receives funding while the position is open.

- Read the fee for a user and a market through the SDK. Do not hard-code a rate.
- Funding rates come from the solver. See [Chapter 15](../../15_funding_model/15_docs/03_core_concepts.md).
- Vibe's rakeback tiers lower the net fee for active traders. See [Chapter 17, rakeback](../../17_referral_program/17_docs/03-Rakeback-Design.md).

## 10.5 Listing Costs

| Cost | Amount | Paid by |
|------|--------|---------|
| Listing fee | `listing_fee_usdc` from the live config (1 USD on 9 December 2026). Swapped out of the deposit. | Lister |
| Gas for the deposit transfer | Network fee in the chain's native token | Sender |
| Sign-in | Nothing | — |
| Refund of a failed listing | The listing fee is kept | Lister |

## 10.6 Negotiated Terms

Vibe also makes custom agreements with projects, for example for market-making support. Those are outside the permissionless flow and outside this guide. Contact the Vibe team.
