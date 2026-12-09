# Section 9: Embedded Trading

This section is for products that let users open and close Vibe positions inside their own interface. If a link to Vibe is enough, use [Section 7](./07-Market-Data-and-Deep-Links.md) and skip this section.

## 9.1 Scope

Vibe's permissionless markets are called VibeCaps. They run on the SYMMIO protocol on Arbitrum (`42161`). The counterparty is the lowcap solver, named `enigma` in the SDK. Collateral is USDC.

You trade these markets through the public SYMMIO Trading SDK. Vibe's own app uses the same SDK.

| Package | Use it when |
|---------|-------------|
| `@symmio/trading-react` | You build a React interface. Hooks, provider, cache and WebSocket wiring are included. |
| `@symmio/trading-core` | You build a bot, a script or a non-React interface. Plain functions over `viem`. |
| `@symmio/session-key` | You want trades without a wallet prompt each time |
| `@symmio/utils` | Amount formatting and parsing |

The SDK documentation is at [doc.trading-sdk.symm.io](https://doc.trading-sdk.symm.io). This section gives the map. The SDK documentation gives each call.

## 9.2 Config

```ts
import { createConfig, SymmioSupportedChainId } from "@symmio/trading-core";
import { createPublicClient, http, zeroAddress } from "viem";
import { arbitrum } from "viem/chains";

const config = createConfig({
  getClient: () => createPublicClient({ chain: arbitrum, transport: http() }),
  getWalletClient: async () => userWalletClient,
  symmioConfig: {
    [SymmioSupportedChainId.ARBITRUM]: {
      addresses: { affiliatesAddress: zeroAddress },
    },
  },
});
```

- `affiliatesAddress` is required. The zero address is valid. Trades open, and you earn no fee share.
- A non-zero address that is not registered makes every open revert. Do not put the user's wallet there.
- The SDK ships the contract addresses and service endpoints for each chain. Pass only your affiliate. Do not copy addresses into your config. A copy goes stale.

See [Section 10](./10-Affiliate-and-Fees.md) for registration.

## 9.3 Account Model

```
wallet
  '-- sub-account            (holds USDC, belongs to the wallet)
        |-- virtual account  (market A, long)
        |-- virtual account  (market A, short)
        '-- virtual account  (market B, long)
```

- A wallet owns one or more **sub-accounts**.
- A sub-account holds the trader's USDC.
- Each open position sits in a **virtual account**. A virtual account is scoped to one market and one direction.
- Margin is isolated. A loss in one virtual account does not touch another.

The trader funds the sub-account. An open moves margin from the available balance into the virtual account. There is no separate "allocate" step for VibeCaps.

## 9.4 The Trading Flow

| Step | What happens | SDK functions (core) |
|------|--------------|----------------------|
| 1. Sub-account | List the wallet's sub-accounts. Create one if none exists. | `getUserSubAccounts`, `createSubAccounts` |
| 2. Collateral | Approve USDC and deposit it to the sub-account | `approveCollateral`, `depositForAccount` |
| 3. Delegation | Let a session key sign trades for the sub-account | `grantDelegation`, `getIsDelegationActive` |
| 4. Market data | Read markets, funding and live prices | `getMarkets`, `getFundingInfo`, `watchEnigmaPrices` |
| 5. Open | Sign and submit an instant open | `instantOpenAuto` |
| 6. Positions | Read and reconcile open positions | `reconcileQuotes`, `watchNotifications` |
| 7. Close | Sign and submit an instant close | `instantClose` |
| 8. TP/SL | Set take-profit and stop-loss | `setQuoteTpSl`, `watchTpSlNotifications` |

The React package has one hook for each function.

## 9.5 How a Trade Executes

Vibe is intent-based. The trader does not match against an order book.

1. The trader signs a request to open a position at a price limit.
2. The SDK sends the signed request to the solver.
3. The solver accepts it and writes the position on chain.
4. A WebSocket message reports the result.

A close works the same way.

See [Chapter 2, Section 5](../../02_proof_of_value/02_docs/05-Intent-Based-Architecture.md) for the model and [Section 6](../../02_proof_of_value/02_docs/06-Hybrid-Solver-Model.md) for the solver.

## 9.6 Rules That Prevent Common Errors

**The WebSocket is the truth.** A successful response to an open or close means "accepted". It does not mean "done". Drive your interface from the notification stream.

**Two decimal scales.** Deposits and withdrawals use the token scale: 6 decimals for USDC. Account balances, margin and quote values use 18 decimals. Parse a deposit input with the collateral decimals. Use the SDK's conversion functions between the two.

**The maximum trade size is not the balance.** An open reserves the fee, and a short also reserves room for slippage. Use the SDK function that returns the margin available for an open.

**Use the `symbol_id`.** Every market call takes the `symbol_id` from the catalog. It is the same id as in the trade link.

**Leverage has a per-market cap.** The cap is the pool's active `max_leverage`. LP votes can change it. Read it when the user opens the form.

**Liquidity is finite.** `available_to_long` and `available_to_short` in the catalog show the room left in each direction. Show them. An order above the room fails.

**Keep the session key.** Store it in durable storage and load it again. A new key on each page load drops every delegation.

**Grant the full selector set.** Ask the SDK for the selectors that the chain needs. Do not hard-code a list. Check the delegation before each open, each close and each TP/SL call.

## 9.7 Risk Features the User Sees

Your interface shows positions that Vibe's risk engine manages. Explain these to your users:

| Feature | Where it is described |
|---------|-----------------------|
| Funding | [Chapter 15](../../15_funding_model/15_docs/03_core_concepts.md) |
| Dynamic pricing and spread | [Chapter 15, dynamic pricing](../../15_funding_model/15_docs/07_dynamic_pricing.md) |
| Insurance and auto-deleveraging | [Chapter 15, insurance and ADL](../../15_funding_model/15_docs/09_insurance_adl.md) |
| Liquidation and account health | [Vibe user documentation](https://docs.vibe.trading/trading/account-health-and-liquidations) |

## 9.8 Majors

The Vibe app also offers major markets. Those do not run on the lowcap solver, and this guide does not cover them. Ask the Vibe team if you need them.
