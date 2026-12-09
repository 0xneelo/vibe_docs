# Section 6: Status, Retry and Refund

## 6.1 The States

```
waiting_for_deposit --deposit--> under_review --pass--> listed --removed--> delisted
                                      |
                                      '--fail--> rejected --refund--> (closed)
                                                     |
                                                     '--retry--> under_review
```

| `market_status` | Meaning | Label in the Vibe app |
|-----------------|---------|-----------------------|
| `waiting_for_deposit` | The request exists. No accepted deposit yet. | Waiting |
| `under_review` | Automatic validation is running | Review |
| `listed` | The market trades | Live |
| `rejected` | Validation failed | Expired or Rejected |
| `delisted` | The market was live and was removed | Delisted |

The Vibe app shows two labels for a failed listing. "Expired" means the automatic attempts ended without a result, and a retry is possible. "Rejected" means no retry is left. Read `retry_count` and `retry_limit` to tell them apart.

## 6.2 The Status Response

```
GET /v2/market/listing-status?token_contract_address=0x...&deposit_chain=8453
```

```json
{
  "market_status": "under_review",
  "current_step": "price",
  "steps": ["swap", "swap_fee", "notify_swap_deposit", "actual_swap",
            "platform_fee_transfer", "price", "inventory", "symmio"],
  "error_code": null,
  "error_detail": null,
  "retry_count": 0,
  "retry_limit": 200
}
```

`steps` is the ordered list of validation steps. `current_step` is the step that runs now. It is `null` when the listing is complete.

Show progress as "step 6 of 8". Take both numbers from the response. Do not hard-code the step names. They can change.

| Step group | What the service does |
|------------|-----------------------|
| `swap` to `platform_fee_transfer` | Swaps the listing fee out of the deposit and moves it |
| `price` | Finds a reliable price source for the token |
| `inventory` | Registers the pool liquidity with the solver |
| `symmio` | Registers the market for trading. The `symbol_id` exists after this step. |

## 6.3 Why a Listing Fails

A listing fails when a step cannot finish. The common causes:

- **No price source.** The token has no liquidity pool that the service can price. A token that still sits on a bonding curve often fails here.
- **No token data.** The service cannot find the token's metadata. This happens with a token that was created seconds ago.
- **No swap route.** The service cannot swap the listing fee out of the token.
- **Transfer tax.** The token takes a fee on transfer and the request did not declare it.

`error_code` and `error_detail` carry the reason. Show `error_detail` to the user. See [Section 12](./12-Errors-and-Limits.md) for known codes.

A new token passes these checks only when a price source exists. Wait until the token has an on-chain pool with liquidity before you offer the listing step. A listing request for an address that is not deployed is refused.

## 6.4 Retry

```
GET  /v2/market/retry-listing-info?token_contract_address=0x...&deposit_chain=8453
POST /v2/market/retry-listing
     { "token_contract_address": "0x...", "deposit_chain": 8453 }
```

Both need a bearer token.

```json
{ "retry_limit": 3, "remaining_retries": 2, "remaining_cooldown_seconds": 540 }
```

Read the info first. Enable the retry control only when `remaining_retries` is above zero and the cooldown is over. A retry keeps the deposit and runs validation again.

## 6.5 Refund

```
POST /v2/market/refund
Authorization: Bearer <accessToken>
{ "market_address": "0x...", "deposit_chain": 8453, "recipient_address": "0x..." }
```

`market_address` is the token contract address. The response contains the `tx_hash` of the refund.

- A refund is possible only for a failed listing.
- The refund returns the deposit minus the listing fee.
- A refund closes this listing for good. Confirm with the user before you send it.

## 6.6 What to Show

| Status | Message | Controls |
|--------|---------|----------|
| `waiting_for_deposit` | "Send at least X USD of TICKER to finish" | Deposit, copy address |
| `under_review` | "Validation in progress, step N of M" | None. The user can leave the page. |
| `listed` | "Your market is live" | Trade link, pool page |
| `rejected`, retries left | "Validation did not finish" plus the reason | Retry, refund |
| `rejected`, no retries left | "Listing rejected" plus the reason | Refund, support link |
| `delisted` | "This market was removed" | Withdraw, claim |

If a listing stays in `under_review` for more than one hour and the step does not change, send the user to Vibe support.

## 6.7 Store the State

Key all listing state by the pair (deposit chain, token address). Store the pair when the listing request succeeds. Then a user who closes the page can return and continue. The status endpoint is public, so a return visit needs no sign-in until the user acts.
