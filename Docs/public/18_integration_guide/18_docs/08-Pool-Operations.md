# Section 8: Pool Operations

A wallet that deposits into a pool is a liquidity provider (LP). The lister is the first LP. This section covers what an LP can do after the listing.

All calls need a bearer token unless marked public.

## 8.1 What an LP Earns

Traders pay fees on each market. The fees become pool revenue.

1. The protocol takes `protocol_reward_share_percent` of market revenue. Read it from `/v2/configs`.
2. The rest goes to LPs as rewards in USDC, in proportion to their share of the pool.
3. Of pool profit, `buyback_ratio` percent buys the token back into the pool.

See [Chapter 13](../../13_framework_value_permissionless_perps/13_docs/03-LP-Value-Proposition.md) for the economic reasoning.

## 8.2 Deposit More

```
POST /v2/market/deposit-address
{ "token_contract_address": "0x...", "deposit_chain": 8453 }
```

The response contains `wallet_public_key`. It is the deposit wallet for this user and this market. The service returns the existing wallet, or creates one.

Transfer the token to that wallet, then report the transaction with `POST /v2/market/check-deposit`, as in [Section 5](./05-Listing-a-Market.md).

Any wallet can deposit into a listed pool. The depositor does not have to be the lister.

## 8.3 Vote on Pool Settings

```
GET  /v2/market/config?token_contract_address=0x...&deposit_chain=8453
POST /v2/market/config
     { "token_contract_address": "0x...", "deposit_chain": 8453,
       "max_leverage": 10, "buyback_ratio": 25 }
```

```json
{
  "token_contract_address": "0x...",
  "deposit_chain": 8453,
  "user_max_leverage": 10,
  "user_buyback_ratio": 25,
  "max_leverage": 14,
  "buyback_ratio": 40
}
```

`user_*` is this LP's vote. The fields without the prefix are the active values of the pool, which are the deposit-weighted average of all votes.

An LP can change a vote 5 times in 24 hours for one market. The sixth change returns `429`.

Show both numbers. An LP who sets 10x and sees 14x on the market needs to know why.

## 8.4 Read Positions and Rewards

| Call | Returns |
|------|---------|
| `GET /v2/market/search-user` | The user's pools, with deposit, share and revenue. Paged. |
| `GET /v2/market/user-shares/{token_contract_address}` | The user's share of one pool |
| `GET /v2/profit/{token_contract_address}` | Claimable and claimed reward, LP amount, pending withdrawal, balances |
| `POST /v2/profit/search` | The same for several markets in one call |
| `GET /v2/market/user-transactions/{start}/{size}` | The user's deposits, withdrawals and claims |
| `GET /v2/market/total-reward` (public) | Total reward of one market |
| `GET /v2/market/chart/rewards` (public) | Reward history of one market |

## 8.5 Claim Rewards

```
POST /v2/claim
{ "token_contract_address": "0x...", "deposit_chain": 8453,
  "account_address": "0x...", "amount": "1000000000000000000" }
```

- `amount` is USDC scaled by `1e18`.
- `account_address` is a Vibe trading sub-account. Rewards are paid into the sub-account. They are not paid to the wallet.
- The call returns `202` with a `claim_request_id` and status `processing`. The payout is asynchronous.

Poll `GET /v2/claim/{claim_request_id}` for the result. A second claim for the same user and market while one is active returns `409`. An LP can claim 5 times per day for one market.

The user needs a sub-account before the first claim. A user who has never traded on Vibe does not have one. Send that user to Vibe to create an account, or create the sub-account with the SDK. See [Section 9](./09-Embedded-Trading.md).

## 8.6 Withdraw

```
POST   /v2/market/withdraw
       { "market_address": "0x...", "withdraw_address": "0x...", "amount": "..." }
DELETE /v2/market/withdraw/{withdraw_id}
```

- A withdrawal is queued. It settles after a cooldown of about 14 days.
- The user can cancel a queued withdrawal before it settles.
- A delisted pool allows a full withdrawal only.

Show the cooldown before the user confirms. Users expect a withdrawal to be instant.

## 8.7 With the SDK

`@symmio/trading-core` has typed functions for these calls, for example `getUserListingMarkets`, `getUserProfit`, `claimProfit`, `withdrawLp`, `cancelWithdraw` and `updateListingMarketConfig`. `@symmio/trading-react` has a hook for each.
