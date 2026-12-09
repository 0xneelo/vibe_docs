# Section 2: System Map

## 2.1 The Parts

```
your product
   |
   |-- HTTPS ------------> listing service        (catalog, listing, pools)
   |
   |-- token transfer ---> deposit wallet         (on the token's own chain)
   |
   |-- SDK --------------> SYMMIO contracts       (accounts, collateral, quotes)
   |                       lowcap solver          (prices, fills, hedging)
   |
   '-- link -------------> app.vibe.trading       (the Vibe trading app)
```

| Part | Role | How you reach it |
|------|------|------------------|
| **Listing service** | Holds the market catalog and the pool data. Runs the listing flow. | REST, `https://listing85.enigma.bz` |
| **Deposit wallet** | An address the listing service gives you for one user and one market. Token deposits go there. | A normal token transfer |
| **SYMMIO contracts** | Hold trader accounts, collateral and positions. | `@symmio/trading-core` or `@symmio/trading-react` |
| **Lowcap solver** | Prices lowcap markets and takes the other side of trades. | Through the SDK |
| **Vibe app** | The trading interface. | `https://app.vibe.trading` |

## 2.2 Two Kinds of Chain

A Vibe market touches two chains. Keep them apart in your code.

- The **deposit chain** is where the token lives. The lister sends the token there. Several chains are supported. See [Section 11](./11-Chains-and-Token-Rules.md).
- The **trading chain** is where positions settle. Lowcap markets settle on Arbitrum (chain id `42161`) with USDC as collateral.

A token on Base or Solana still trades on Arbitrum. The trader never needs the token. The trader needs USDC.

## 2.3 Pools and Markets

Each permissionless market has one pool behind it. The pool is the token liquidity that listers and other depositors supply.

- A pool is unique for one token on one deposit chain.
- The same token on another chain is another pool.
- A market gets a `symbol_id` when it is listed. The `symbol_id` identifies the market in the catalog, in the trade link and in the SDK.

Use the `symbol_id`, not the ticker. Tickers are not unique.

## 2.4 Money Format

The listing service returns USD values as integer strings scaled by `1e18`.

```
"5000000000000000000"  ->  5.00 USD
```

One field has arrived with a decimal suffix: `minimum_deposit_usdc` as `"3750000000000000000.00"`. Remove any fraction before you parse the value as an integer.

Token amounts in transfers use the token's own decimals. The trading SDK has its own two scales. See [Section 9](./09-Embedded-Trading.md).

## 2.5 Base URL

```
https://listing85.enigma.bz
```

All paths in this guide start with `/v2`. The service publishes a machine-readable description at `/openapi.json`.

This is the production service. A listing there is real and uses a weekly slot. Ask the Vibe team for a test environment before you run automated release tests.
