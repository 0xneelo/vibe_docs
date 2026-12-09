# Section 5: Listing a Market

## 5.1 The Flow

```
read config ----> read weekly limit ----> check status ----> sign in
                                                                |
listed <---- poll status <---- report deposit <---- transfer <-- list-market
```

1. Read the live rules.
2. Read the weekly limit.
3. Check if the market exists.
4. Sign in.
5. Send the listing request.
6. Transfer the token to the deposit wallet.
7. Report the transfer.
8. Poll the status.

## 5.2 Read the Live Rules

```
GET /v2/configs
```

```json
{
  "recommended_deposit_usdc": "5000000000000000000",
  "minimum_deposit_usdc": "3750000000000000000.00",
  "listing_fee_usdc": "1000000000000000000",
  "supported_deposit_chains": [
    { "chain_id": 8453, "chain_name": "base",
      "usd_token": { "address": "0x833589fcd6edb6e08f4c7c32d4f71b54bda02913", "decimals": 6 } }
  ],
  "rate_limits": { "market_config_updates_per_day": 5, "profit_claims_per_day": 5 },
  "max_leverage_bounds": { "minimum": 5, "maximum": 20 },
  "protocol_reward_share_percent": 25
}
```

| Field | Meaning | Value on 9 December 2026 |
|-------|---------|--------------------------|
| `minimum_deposit_usdc` | Smallest first deposit, in USD value of the token | 3.75 USD |
| `recommended_deposit_usdc` | Deposit that Vibe recommends | 5 USD |
| `listing_fee_usdc` | Part of the deposit that is swapped to pay for the listing | 1 USD |
| `supported_deposit_chains` | Chains that accept a deposit | See [Section 11](./11-Chains-and-Token-Rules.md) |
| `max_leverage_bounds` | Allowed range for `max_leverage` | 5 to 20 |
| `protocol_reward_share_percent` | Share of market revenue that goes to the protocol | 25 |

Rules for your code:

- Treat every money field as required. If one is missing, stop. Do not show "0 USD".
- Build the chain picker from `supported_deposit_chains`. Do not hard-code the list.
- Build the leverage control from `max_leverage_bounds`.

## 5.3 Read the Weekly Limit

```
GET /v2/market/weekly-listing-limit
```

```json
{ "limit": 60, "remaining": 57, "reset_at": 1797206400 }
```

The limit is for the whole protocol, not for one user. `reset_at` is a Unix time in seconds.

Block the form when `remaining` is `0` and show the reset time. A request that the service rejects with an error does not use a slot.

## 5.4 Check If the Market Exists

```
GET /v2/market/listing-status?token_contract_address=0x...&deposit_chain=8453
```

A token with no listing request returns `404` with error code `21`, "Market not found". That is the normal answer for a new token.

A pool is unique for one token on one chain. If a market exists, offer a deposit into the pool or the trade link. Do not create a second request.

The listing request has no idempotency key. This check is your protection against a double submit. Run it again after any network error on the listing request, before you send the request again.

## 5.5 Send the Listing Request

```
POST /v2/market/list-market
Authorization: Bearer <accessToken>
```

```json
{
  "token_contract_address": "0x...",
  "deposit_chain": 8453,
  "buy_back_ratio": 50,
  "max_leverage": 20
}
```

| Field | Required | Meaning |
|-------|----------|---------|
| `token_contract_address` | yes | EVM address or Solana mint |
| `deposit_chain` | yes | Chain id from the live config. Solana is `0`. |
| `buy_back_ratio` | yes | Whole percent, 0 to 100. Share of pool profit that buys the token back into the pool. |
| `max_leverage` | yes | Whole number inside the live bounds |
| `is_tax` | no | `true` if the token takes a fee on transfer |
| `user_whitelist_tax` | no | `true` if the deposit wallet is exempt from that fee |
| `pool_address` | no | The token's main liquidity pool, when you know it |
| `additional_chains` | no | Other chain ids where the token exists |
| `cex_list` | no | Centralized exchanges that list the token, by name |

`buy_back_ratio` and `max_leverage` are votes, not orders. The active value of a pool is the average of all depositors' votes, weighted by deposit. The first depositor sets the value alone.

`POST /v2/market/add-market` is the older form of this call. It is deprecated. Use `list-market`.

Response:

```json
{
  "token_contract_address": "0x...",
  "user_address": "0x...",
  "token_name": "Example",
  "token_ticker": "EXM",
  "token_decimal": 18,
  "buy_back_ratio": 50,
  "max_leverage": 20,
  "deposit_chain": 8453,
  "wallet_public_key": "0x...",
  "main_pool": null,
  "market_status": "waiting_for_deposit"
}
```

`wallet_public_key` is the deposit wallet. The service creates it for this user and this market. Never show the deposit step without it.

The service reads name, ticker and decimals from the token contract. Compare them with your own data. A mismatch means a wrong address or a wrong chain.

A `409` means the request conflicts with a market that exists. Read the status and continue from there.

## 5.6 Transfer the Token

Send the token itself to `wallet_public_key` on the deposit chain. Do not send USDC.

- The amount must be worth at least `minimum_deposit_usdc`. Aim for `recommended_deposit_usdc`.
- The service swaps `listing_fee_usdc` worth of the token to pay for the listing.
- The sender pays gas in the chain's native token.

On an EVM chain this is an ERC-20 `transfer`. On Solana it is a `transferChecked` to the associated token account of the deposit wallet. Create that account in the same transaction if it does not exist.

Fail closed. Do not send if any of these is true:

- there is no deposit wallet in the response
- the address fails its checksum
- the wallet is on a chain that is not the deposit chain
- the amount is zero or below the minimum

Show the amount as "at least 3.75 USD of EXM", with the live number. Users read "USDC" in a field name and send USDC.

## 5.7 Report the Transfer

```
POST /v2/market/check-deposit
Authorization: Bearer <accessToken>
{ "token_contract_address": "0x...", "deposit_chain": 8453, "tx_hash": "0x..." }
```

The service verifies the transaction and accepts the deposit once.

| `status` | Meaning | Your action |
|----------|---------|-------------|
| `accepted` | Deposit credited | Poll the listing status |
| `already_accepted` | This transaction was credited before | Poll the listing status |
| `not_confirmed` | Not final on chain yet | Wait, then call again |
| `retry_later`, `deposit_in_progress` | The service is busy with this market | Wait, then call again |
| `insufficient_amount` | Below the minimum | Ask the user to send more |
| `invalid_transaction`, `not_found` | Wrong hash, wrong token or wrong chain | Check the hash and the chain |
| `market_not_found`, `wallet_not_found` | No listing request for this user and token | Send the listing request first |
| `paused`, `reconciliation_required` | The service holds this deposit | Contact Vibe support |

The service also watches the deposit wallet on its own. This call makes the result faster and gives you a clear answer.

## 5.8 Poll the Status

Poll `GET /v2/market/listing-status` every 15 seconds until the status is `listed`, `rejected` or `delisted`. [Section 6](./06-Status-Retry-Refund.md) describes each state.

Most listings finish in minutes. There is no published time limit and no webhook.

## 5.9 A Deposit Without a Signer

Some users hold the token in a wallet that your site cannot reach, for example a hardware wallet or an exchange withdrawal.

Offer a manual path:

1. Show the deposit wallet address and the chain, with a copy button.
2. Show the minimum amount with the live number.
3. Let the user paste the transaction hash, or press "I sent it".
4. Call `check-deposit` with the hash, or poll the status.

## 5.10 With the SDK

`@symmio/trading-core` has typed functions for this flow: `getListingConfig`, `getWeeklyListingLimit`, `addMarket`, `getListingStatus`. Use version 4.6.0 or later. Earlier versions read the config with wrong field names and do not know every deposit chain.

Check the live response against the SDK types when you upgrade. The listing service changes faster than the SDK.
