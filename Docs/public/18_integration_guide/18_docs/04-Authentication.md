# Section 4: Authentication

## 4.1 Model

The listing service uses wallet sign-in (EIP-4361, "Sign-In with Ethereum"). There is no API key and no partner account.

- Public reads need no sign-in.
- Writes and user data need a bearer token.
- The token identifies one wallet address. All deposits, pools and claims belong to that address.

## 4.2 The Three Steps

**Step 1. Get the message.**

```
GET /v2/auth/sign-in-message?address=0x...&domain=app.example.com&uri=https://app.example.com
```

| Parameter | Required | Meaning |
|-----------|----------|---------|
| `address` | yes | The wallet that signs in |
| `domain` | yes | Your site's host name |
| `uri` | yes | Your site's URL |
| `statement` | no | One line of text shown to the user. No line breaks. |
| `version` | no | Message version. Default `1`. |

Response:

```json
{
  "message": "app.example.com wants you to sign in with your Ethereum account:\n0x...\n\nSign in with Ethereum.\n\nURI: https://app.example.com\nVersion: 1\nChain ID: 8453\nNonce: 0xccb3...\nIssued At: 2026-12-09T15:35:53Z",
  "params": {
    "domain": "app.example.com",
    "address": "0x...",
    "uri": "https://app.example.com",
    "version": "1",
    "chainId": 8453,
    "issuedAt": "2026-12-09T15:35:53Z",
    "nonce": "0xccb3...",
    "statement": "Sign in with Ethereum."
  }
}
```

The service sets the nonce, the time and the chain id. You do not request a nonce in a separate call.

**Step 2. Sign the message.**

Sign the `message` string as a personal message (`personal_sign`). Do not change the string.

This signature sends no transaction and costs no gas. Say so in your interface. Users confuse this step with the token transfer.

**Step 3. Log in.**

```
POST /v2/auth/login
{ "message": <the params object from step 1>, "signature": "0x..." }
```

Response:

```json
{ "accessToken": "...", "tokenType": "bearer" }
```

Send the token on each authenticated call:

```
Authorization: Bearer <accessToken>
```

## 4.3 Token Lifetime

The lifetime of the token is not published.

- Treat a `401` as "sign in again".
- Keep the token in memory. Do not put it in a URL.
- Do not share one token between users.

`GET /v2/auth/me` returns the signed-in address. Use it to check a stored token.

## 4.4 Who Signs

Let the user's wallet sign. Then the user owns the pool, earns the rewards and can withdraw.

Your backend can sign with its own wallet when your product lists on behalf of users. Then your wallet owns the pool position. You hold a key, and you must run the claim and withdrawal steps for that wallet. Decide this before you build. It changes who earns the liquidity rewards.

## 4.5 With the SDK

`@symmio/trading-core` wraps the three steps:

```ts
import { authenticateListing } from "@symmio/trading-core";

const { accessToken } = await authenticateListing(config, {
  domain: "app.example.com",
  uri: "https://app.example.com",
});
```

The SDK takes the wallet from the `getWalletClient` resolver in your config. See [Section 9](./09-Embedded-Trading.md) for the config.

## 4.6 Solana Tokens

A Solana token uses deposit chain `0`. The sign-in in this section uses an EVM wallet. The deposit transfer comes from a Solana wallet.

Confirm the Solana sign-in options with the Vibe team if your users hold only a Solana wallet.
