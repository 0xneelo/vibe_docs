# Abstract

Vibe lists a perpetual futures market for any supported token without a listing committee. A wallet signs in, sends a small amount of the token, and the market goes live after automatic validation.

That flow is open to other products. A launchpad can give each new token a perp market. A wallet or dashboard can show the market and link to it. A frontend can let its users trade the market directly.

This guide describes four integration paths:

1. **Link.** Find the market and send the user to Vibe. No sign-in and no approval.
2. **List.** Create a market for a token through the listing API. One wallet signature and one token transfer.
3. **Provide liquidity.** Deposit, vote on pool settings, claim rewards and withdraw through the same API.
4. **Trade.** Open and close positions from your own interface through the SYMMIO Trading SDK.

Paths 1 to 3 are permissionless. Path 4 is also permissionless for trading. It needs one approval only if you want a share of the trading fees.

## Who this is for

- Launchpads that want a perp market for each token they launch.
- Wallets, screeners and token pages that want to show a Vibe market.
- Trading frontends and bots that want to route orders to Vibe markets.

## What you need

- An EVM wallet that can sign a message.
- For listing: the token on a supported deposit chain, and native gas for one transfer.
- For trading: USDC on Arbitrum.

There is no API key and no partner account for the public listing flow.

## How to read the numbers

The listing service publishes its own limits. This guide quotes the values that were live on 9 December 2026. Read the live values in your code. Do not copy the numbers from this page.
