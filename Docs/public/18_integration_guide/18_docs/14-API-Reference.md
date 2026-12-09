# Section 14: API Reference

Listing service, version 2. Base URL: `https://listing85.enigma.bz`.

The service publishes its full description at `/openapi.json`. That file is the reference. This table is a map of the calls an integrator uses.

"Auth" means the call needs `Authorization: Bearer <accessToken>`. See [Section 4](./04-Authentication.md).

## 14.1 Sign-In

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| `GET` | `/v2/auth/sign-in-message` | no | Get the message to sign |
| `POST` | `/v2/auth/login` | no | Exchange message and signature for a token |
| `GET` | `/v2/auth/me` | yes | Return the signed-in address |

## 14.2 Configuration

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| `GET` | `/v2/configs` | no | Deposit minimums, fee, chains, leverage bounds, rate limits |
| `GET` | `/v2/market/weekly-listing-limit` | no | Listings left this week |

## 14.3 Listing

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| `GET` | `/v2/market/token-support` | yes | Check if a token can be listed. Query: `contract_address`, `chain`. |
| `GET` | `/v2/market/token-meta-data` | yes | Token data as the service sees it |
| `POST` | `/v2/market/token-price` | yes | Price of a token, listed or not. Body: `chain` (name, for example `BASE`), `token_address`. |
| `POST` | `/v2/market/list-market` | yes | Create or relist a market |
| `POST` | `/v2/market/deposit-address` | yes | Get the deposit wallet for this user and market |
| `POST` | `/v2/market/check-deposit` | yes | Verify a deposit transaction |
| `GET` | `/v2/market/listing-status` | no | Status and step of a listing |
| `GET` | `/v2/market/retry-listing-info` | yes | Retries left and cooldown |
| `POST` | `/v2/market/retry-listing` | yes | Run validation again |
| `POST` | `/v2/market/refund` | yes | Return the deposit of a failed listing |
| `GET` | `/v2/market/creator` | yes | The wallet that created a market |

## 14.4 Market Data

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| `GET` | `/v2/market/search` | no | Catalog with filters, sort and paging |
| `GET` | `/v2/market` | no | One market with pool data |
| `GET` | `/v2/pools` | no | Market cap and APR for a list of addresses |
| `GET` | `/v2/market/metrics` | no | Aggregated metrics of one market |
| `GET` | `/v2/market/total-reward` | no | Total reward of one market |
| `GET` | `/v2/market/chart/rewards` | no | Reward history of one market |
| `GET` | `/v2/market/maintenance-fees` | no | Maintenance fees by market |
| `GET` | `/v2/market/transaction-history/{start}/{size}` | no | Transactions across markets |

## 14.5 Liquidity Provider

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| `GET` | `/v2/market/search-user` | yes | The user's pools |
| `GET` | `/v2/market/user-shares/{token_contract_address}` | yes | The user's share of one pool |
| `GET` | `/v2/market/user-transactions/{start}/{size}` | yes | The user's transactions |
| `GET` | `/v2/market/config` | yes | The user's vote and the active pool settings |
| `POST` | `/v2/market/config` | yes | Change the user's vote |
| `GET` | `/v2/profit/{token_contract_address}` | yes | The user's profit data for one market |
| `POST` | `/v2/profit/search` | yes | The user's profit data for several markets |
| `GET` | `/v2/profit/chart/rewards` | yes | The user's reward history |
| `POST` | `/v2/claim` | yes | Request a reward claim |
| `GET` | `/v2/claim/{claim_request_id}` | yes | Status of a claim |
| `GET` | `/v2/claim/search/{start}/{size}` | yes | The user's claims |
| `POST` | `/v2/market/withdraw` | yes | Queue a withdrawal |
| `DELETE` | `/v2/market/withdraw/{withdraw_id}` | yes | Cancel a queued withdrawal |

## 14.6 Enumerations

| Name | Values |
|------|--------|
| Market status | `waiting_for_deposit`, `under_review`, `rejected`, `listed`, `delisted` |
| Deposit chain | `0`, `56`, `146`, `4663`, `5042`, `8453`, `42161`. Read the live list. |
| Deposit check status | `accepted`, `already_accepted`, `not_confirmed`, `invalid_transaction`, `insufficient_amount`, `not_found`, `reconciliation_required`, `retry_later`, `paused`, `market_not_found`, `wallet_not_found`, `deposit_in_progress` |
| Token price chain | `BASE`, `SOLANA`, `BSC`, `ARBITRUM_ONE`, `SONIC`, `ROBINHOOD`, `ARC` |

## 14.7 Conventions

- USD values are integer strings scaled by `1e18`.
- Times are Unix seconds.
- EVM addresses are not case-sensitive. Solana addresses are.
- Errors use `{ error_code, error_message, error_detail }`. See [Section 12](./12-Errors-and-Limits.md).
- Paging uses `limit` and `offset`, or `{start}/{size}` in the path.

## 14.8 Related Documentation

| Topic | Where |
|-------|-------|
| Vibe user documentation | [docs.vibe.trading](https://docs.vibe.trading) |
| Listing a token in the Vibe app | [docs.vibe.trading, listing your token](https://docs.vibe.trading/pools/listing-your-token) |
| Pool statuses in the Vibe app | [docs.vibe.trading, pool statuses](https://docs.vibe.trading/pools/pool-statuses-and-troubleshooting) |
| SYMMIO Trading SDK | [doc.trading-sdk.symm.io](https://doc.trading-sdk.symm.io) |
| SDK pools functions | [doc.trading-sdk.symm.io, pools](https://doc.trading-sdk.symm.io/core/pools/) |
| Affiliate registration | [doc.trading-sdk.symm.io, affiliate](https://doc.trading-sdk.symm.io/guides/affiliate-registration) |

---

*Last verified against the live listing service: 9 December 2026*
