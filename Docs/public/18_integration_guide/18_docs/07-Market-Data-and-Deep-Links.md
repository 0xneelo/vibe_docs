# Section 7: Market Data and Deep Links

All calls in this section are public. They need no sign-in.

## 7.1 The Catalog

```
GET /v2/market/search?limit=100&offset=0
```

```json
{
  "total": 375,
  "limit": 100,
  "offset": 0,
  "items": [
    {
      "contract_address": "0x937a1cFAF0A3d9f5Dc4D0927F72ee5e3e5F82a00",
      "chain_id": 8453,
      "symbol_id": 269,
      "token_ticker": "Cocoro",
      "token_name": "Cocoro",
      "max_leverage": 20,
      "market_cap": "800143000000000000000000",
      "vol24h": "0",
      "liquidity": "7999067762931613746155",
      "tvl": "3999533881465806873077",
      "open_interest": "0",
      "available_to_long": "4025668170482052318120331",
      "available_to_short": "4025668170482052318120331",
      "listing_time": 1796814587,
      "market_status": "listed",
      "is_locked": false
    }
  ]
}
```

Money values are integer strings scaled by `1e18`. `listing_time` is a Unix time in seconds.

| Parameter | Meaning |
|-----------|---------|
| `query` | Text search on name, ticker or address |
| `chain_ids` | Filter by deposit chain |
| `market_status` | Filter by status, for example `listed` |
| `is_locked` | Filter by lock state |
| `limit`, `offset` | Paging. `limit` is 1 to 100. |
| `sort_by`, `order_by` | Sort field, and `asc` or `desc` |
| `<field>__ge`, `<field>__le` | Range filter, for example `tvl__ge` |

Sort and range fields include `liquidity`, `tvl`, `market_cap`, `vol24h`, `open_interest`, `reward_24h`, `apr`, and `listing_time`.

## 7.2 Find One Market

To find the market for one token, match on **chain id and contract address**. Compare EVM addresses without case. Compare Solana addresses with case.

```ts
async function findMarket(chainId: number, address: string) {
  const q = new URLSearchParams({ query: address, limit: "100", offset: "0" });
  const res = await fetch(`https://listing85.enigma.bz/v2/market/search?${q}`);
  if (!res.ok) return null;
  const { items = [] } = await res.json();
  const same = (a: string, b: string) =>
    a.startsWith("0x") ? a.toLowerCase() === b.toLowerCase() : a === b;
  return items.find((m: any) => m.chain_id === chainId && same(m.contract_address, address)) ?? null;
}
```

Never match on the ticker. Tickers are not unique, and anyone can list a token with a known ticker.

Cache the result for about 60 seconds. Cache a miss too. Do not scan the full catalog on each page view. Fast repeated scans are refused with a `403`.

## 7.3 One Market in Detail

```
GET /v2/market?token_contract_address=0x...&deposit_chain=8453
```

The response adds pool data to the catalog fields:

| Field group | Fields |
|-------------|--------|
| Identity | `symbol_id`, `token_name`, `token_ticker`, `token_decimal`, `main_pool`, `market_status`, `listing_time` |
| Settings | `max_leverage`, `buyback_ratio` |
| Pool | `tvl`, `active_lps`, `total_usdc_in_pool`, `total_token_in_pool` |
| Rewards | `reward_1h`, `reward_24h`, `reward_30d`, `reward_lifetime`, `maintenance_fees` |
| Yield | `apy_1h`, `apy_24h`, `apy_30d`, `apy_lifetime`, and the TVL-driven and price-driven parts |
| Positions | long and short amount, value, average open price and unrealized profit |
| Locks | `is_locked`, `lock_reasons`, `delist_reason` |

`GET /v2/pools` returns market cap and APR for a list of addresses in one call. Use it for a table of many tokens.

## 7.4 The Trade Link

```
https://app.vibe.trading/vibecaps/{symbol_id}
```

Build the link from the `symbol_id` of a market with status `listed`. A market that is not listed has no `symbol_id` and no trade page.

| Market state | What to show |
|--------------|--------------|
| `listed` | "Trade on Vibe" with the link, plus `max_leverage` |
| `waiting_for_deposit`, `under_review` | "Perp market pending" |
| No market | "List a perp market", if you offer the listing flow |
| `delisted` | Nothing, or "Market removed" |
| `is_locked` is `true` | "Trading paused" |

The trader needs a Vibe account and USDC to trade. Vibe handles account creation and deposits on its own site. See the user documentation at [docs.vibe.trading](https://docs.vibe.trading).

## 7.5 Referral Codes

Vibe runs a referral program with codes. See [Chapter 17](../../17_referral_program/17_docs/00-Abstract.md) for the design, and the [Vibe user documentation](https://docs.vibe.trading/getting-started/referral-codes) for current rules.

Ask the Vibe team for the link format that carries a referral code. Do not guess a query parameter.

## 7.6 Prices

The catalog gives market data, not a live mark price.

- For a link-only integration, show your own spot price for the token. The user sees the perp price on Vibe.
- For live perp prices, use the price functions of the SYMMIO Trading SDK. See [Section 9](./09-Embedded-Trading.md).

`POST /v2/market/token-price` returns the price that the listing service calculates for a token. It needs sign-in. It is limited to 10 requests per minute per wallet. Use it to convert the minimum deposit into a token amount. Do not use it as a price feed.

## 7.7 Token Logo and Links

The listing service reads name, ticker and decimals from the token contract. The logo and social links on a Vibe market page come from a separate "Add Token Info" request. It is paid and a person reviews it. See the [Vibe user documentation](https://docs.vibe.trading/more-info/add-token-info).
