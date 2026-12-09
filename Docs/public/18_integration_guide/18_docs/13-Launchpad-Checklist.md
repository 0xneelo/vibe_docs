# Section 13: Launchpad Checklist

This section is a build order for a launchpad that wants a perp market for the tokens it launches.

## 13.1 The Target Flow

```
user launches token --> token has a pool --> user lists the perp --> market is live --> link to trade
```

The user signs one free message and sends one token transfer. Your launchpad shows the status and the trade link.

## 13.2 Decisions Before You Build

| Decision | Options | Effect |
|----------|---------|--------|
| **Who signs the listing** | The user's wallet, or your launchpad's wallet | The signer owns the pool position and earns the LP rewards |
| **When the listing happens** | At launch, or after graduation | Depends on when the token has a pool that can be priced. See [Section 11](./11-Chains-and-Token-Rules.md). |
| **Who pays the deposit** | The user, or the launch itself from a part of the supply | A deposit from the supply needs a clear rule in your launch terms |
| **Default settings** | Your defaults for buyback and leverage | The Vibe app defaults to 50% buyback and the maximum leverage |
| **How you earn** | An LP position, an affiliate, or nothing | See [Section 10](./10-Affiliate-and-Fees.md) |

## 13.3 Build Order

**Stage 1. Link (one day).**

- [ ] Look up each token in the catalog by chain id and address.
- [ ] Show "Trade on Vibe" with the trade link when the market is `listed`.
- [ ] Cache hits and misses for 60 seconds.

**Stage 2. List after launch (one to two weeks).**

- [ ] Read `/v2/configs` and `/v2/market/weekly-listing-limit` when the form opens.
- [ ] Hide the listing step when the token's chain is not in `supported_deposit_chains`.
- [ ] Hide the listing step until the token has a pool that can be priced.
- [ ] Sign in with the user's wallet. Say that the signature is free.
- [ ] Validate buyback and leverage against the live bounds.
- [ ] Check `listing-status` before the listing request.
- [ ] Send `list-market`. Lock the control while the call runs.
- [ ] Show the deposit step with the live minimum in "USD of TICKER".
- [ ] Send the transfer from the user's wallet. Offer the manual path too.
- [ ] Call `check-deposit` with the transaction hash.
- [ ] Poll the status every 15 seconds. Show "step N of M".
- [ ] Store the pair (chain, token) so the user can return.
- [ ] Handle `rejected`: show the reason, offer retry and refund.
- [ ] On `listed`: show the trade link and record the `symbol_id`.

**Stage 3. Pool page (one week).**

- [ ] Show the user's share, rewards and pool data.
- [ ] Offer more deposits, setting votes, claims and withdrawals. See [Section 8](./08-Pool-Operations.md).
- [ ] Explain that rewards go to a Vibe sub-account and that withdrawals take about 14 days.

**Stage 4. Embedded trading (optional, several weeks).**

- [ ] Build the trade flow with the SDK. See [Section 9](./09-Embedded-Trading.md).
- [ ] Register an affiliate and wait for `ACTIVE` before you set it.

## 13.4 Interface Rules

- Keep the two wallet actions apart. "Sign in: free, no transaction." "Deposit: a token transfer, you pay gas."
- State the deposit in the token, with a USD value. Never show a bare "USDC" amount.
- Show the weekly limit when it is low, and the reset time when it is zero.
- Show both the user's vote and the active pool value for buyback and leverage.
- Tell the user that the market trades on Vibe, on Arbitrum, in USDC, whatever chain the token is on.
- Let the user skip the listing step and return later.

## 13.5 Tests Before Go-Live

Run each case against the live service with a real token of low value:

| Case | Expected result |
|------|-----------------|
| Token on a supported chain with a pool | `listed` in minutes |
| Token that is already listed | Your form offers the trade link, and sends no request |
| Address that is not deployed | `400` with code `33`. No weekly slot used. |
| Deposit below the minimum | `check-deposit` returns `insufficient_amount` |
| Double press on submit | One request |
| Network error during the listing request | Your code reads the status before a second request |
| Page reload during `under_review` | The status view returns |
| Bearer token expired | One new sign-in, then the call succeeds |
| Weekly limit at zero | The form is blocked and shows the reset time |
| Config response without a money field | "Unavailable", no zero amounts |
| Wallet on another chain | Chain switch, then transfer. No transfer on the wrong chain. |

Test with fixtures too. Record the live responses once and replay them in unit tests, with a status sequence that steps on each call.

## 13.6 What to Ask Vibe

Send these questions to the Vibe team early. The answers are not in a public document.

1. Is our chain in the deposit chain list, and if not, what is needed?
2. Can our bonding curve be a price source before graduation?
3. What is the current rule for tax tokens?
4. What link format carries a referral code?
5. What is the lifetime of the sign-in token?
6. Are there request limits we should plan for at our volume?
7. Is there a staging environment we can use for release tests?
8. Who is our contact for a stuck or rejected listing?

## 13.7 Security Notes for Your Side

- Do not hold user keys. The user's wallet signs.
- If your backend signs, keep that key in a key service, and give it only the token it needs.
- Do not put a bearer token in a URL or a log.
- Take the deposit wallet only from the listing service response over HTTPS. Never from a query parameter or a stored page value that a user can change.
- Take the trade link only from a `symbol_id` that you read from the catalog.
