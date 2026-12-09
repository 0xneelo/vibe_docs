# Section 12: Errors and Limits

## 12.1 The Error Body

The listing service returns application errors in one shape:

```json
{ "error_code": 33, "error_message": "Invalid token address", "error_detail": null }
```

- `error_code` is a number.
- `error_message` is text for a person.
- `error_detail` is extra data, or `null`.

Show `error_message` to the user. A generic "request failed" hides the one fact the user needs.

## 12.2 HTTP Status Codes

| Status | Meaning | Your action |
|--------|---------|-------------|
| `400` | The request is refused. The body has the reason. | Show `error_message`. Do not retry the same request. |
| `401` | No token, or the token expired | Sign in again, then repeat the call once |
| `403` | Refused. Often too many requests from one client. | Slow down. Add a cache. |
| `404` | No such market, claim or resource | Treat as "not found" |
| `409` | Conflict with existing state, for example an active claim or an existing market | Read the current state and continue from it |
| `422` | The request body or query is malformed | Fix the request. This is a bug in your code. |
| `429` | Rate limit reached | Wait. Show the limit to the user. |
| `5xx` | Service error | Retry with a delay. Check the state before you repeat a write. |

## 12.3 Known Error Codes

This table lists codes that integrators have seen. It is not complete. `GET /openapi.json` and the response body are the reference.

| Code | Message | Where | Cause |
|------|---------|-------|-------|
| `21` | Market not found | Status and market reads | No listing request exists for this token and chain |
| `33` | Invalid token address | Listing request | No contract at that address on that chain |
| `44` | — | Listing validation | No price source for the token |
| `45` | Token data not found | Listing request | The token is not indexed yet, or the mint does not exist |
| `52` | Claim in progress | Claim | Another claim for this user and market is active |
| `1002` | Tax token detected | Listing validation | The token takes a transfer fee that was not declared |

Do not branch on a code that is not in this table without a test. Show the message for all others.

## 12.4 Rate Limits

| Limit | Value | Scope |
|-------|-------|-------|
| New listings | `limit` from `/v2/market/weekly-listing-limit` (60 on 9 December 2026) | Whole protocol, per week |
| Pool setting changes | 5 per 24 hours | Per user and market |
| Reward claims | 5 per day | Per user and market |
| Token price calls | 10 per minute per wallet, 30 per minute in total | `/v2/market/token-price` |
| Listing retries | `retry_limit` and cooldown from `/v2/market/retry-listing-info` | Per user and market |

General request limits are not published. Stay well below one request per second per user, and cache public reads.

## 12.5 Safe Retries

Reads are safe to repeat. Writes are not all safe.

| Call | Safe to repeat | Rule |
|------|----------------|------|
| `sign-in-message`, `login` | Yes | A new message has a new nonce |
| `list-market` | No | After an unclear failure, read `listing-status` first. Send again only if no request exists. |
| Token transfer | No | Never send a second transfer because a status call failed. Look for the first transaction on chain. |
| `check-deposit` | Yes | The service accepts each transaction once |
| `retry-listing` | No | Each call uses one retry |
| `refund` | No | Final. Read the status first. |
| `claim` | No | A second call while one is active returns `409` |
| `withdraw` | No | Read the pending withdrawals first |

In the interface, lock the submit control from the first press until the call returns.

## 12.6 Fail Closed

These rules protect user funds:

- If the config is incomplete, show "unavailable". Do not show zero amounts.
- If there is no deposit wallet, do not show the deposit step.
- If the wallet reports another chain after a chain switch, do not send.
- If the token data in the response does not match your token, stop.

## 12.7 Timeouts and Outages

- Set a timeout on each request. Ten to fifteen seconds is enough.
- When the listing service is down, the link path still works from a cache. Keep the last good catalog result.
- A listing in `under_review` continues on the server when your page is closed.

## 12.8 Support

For a listing that does not move, a rejected listing that should pass, or a paused deposit, open a support ticket with Vibe. Send the token address, the deposit chain, the deposit transaction hash and the last status response.

Official links are in the [Vibe user documentation](https://docs.vibe.trading/more-info/official-links).
