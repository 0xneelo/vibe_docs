# Section 3: Quickstart

This section lists a token as a perp market with one TypeScript script. It uses `fetch` and `viem`. It needs no SDK.

Read [Section 5](./05-Listing-a-Market.md) before you ship this flow to users. The script leaves out the checks a product needs.

## 3.1 Before You Start

- Node 20 or later, and `viem`.
- An EVM wallet. It signs one message and sends one transfer.
- The token on a supported deposit chain. This example uses Base (`8453`).
- Enough of the token to cover the minimum deposit, and ETH on Base for gas.

## 3.2 The Script

```ts
import { createWalletClient, erc20Abi, http, parseUnits } from "viem";
import { privateKeyToAccount } from "viem/accounts";
import { base } from "viem/chains";

const API = "https://listing85.enigma.bz";
const TOKEN = "0xYourToken" as `0x${string}`;
const DEPOSIT_CHAIN = 8453;

const account = privateKeyToAccount(process.env.LISTER_KEY as `0x${string}`);
const wallet = createWalletClient({ account, chain: base, transport: http() });

async function api(path: string, init?: RequestInit) {
  const res = await fetch(API + path, {
    ...init,
    headers: { accept: "application/json", "content-type": "application/json", ...init?.headers },
  });
  const body = await res.json().catch(() => ({}));
  if (!res.ok) throw new Error(`${res.status} ${body.error_code} ${body.error_message}`);
  return body;
}

// 1. Read the live rules.
const config = await api("/v2/configs");
const limit = await api("/v2/market/weekly-listing-limit");
if (limit.remaining <= 0) throw new Error("weekly listing limit reached");

// 2. Stop if the market already exists.
const query = `token_contract_address=${TOKEN}&deposit_chain=${DEPOSIT_CHAIN}`;
const existing = await api(`/v2/market/listing-status?${query}`).catch(() => null);
if (existing?.market_status === "listed") throw new Error("already listed");

// 3. Sign in. The signature is free. It sends no transaction.
const signIn = await api(
  `/v2/auth/sign-in-message?` +
    new URLSearchParams({
      address: account.address,
      domain: "app.example.com",
      uri: "https://app.example.com",
    }),
);
const signature = await wallet.signMessage({ message: signIn.message });
const { accessToken } = await api("/v2/auth/login", {
  method: "POST",
  body: JSON.stringify({ message: signIn.params, signature }),
});
const auth = { authorization: `Bearer ${accessToken}` };

// 4. Create the market request.
const market = await api("/v2/market/list-market", {
  method: "POST",
  headers: auth,
  body: JSON.stringify({
    token_contract_address: TOKEN,
    deposit_chain: DEPOSIT_CHAIN,
    buy_back_ratio: 50,
    max_leverage: config.max_leverage_bounds.maximum,
  }),
});

// 5. Send the token to the deposit wallet.
//    AMOUNT must be worth at least config.minimum_deposit_usdc.
const AMOUNT = parseUnits("1000000", market.token_decimal);
const txHash = await wallet.writeContract({
  address: TOKEN,
  abi: erc20Abi,
  functionName: "transfer",
  args: [market.wallet_public_key, AMOUNT],
});

// 6. Tell the service about the transfer, then wait.
await api("/v2/market/check-deposit", {
  method: "POST",
  headers: auth,
  body: JSON.stringify({ token_contract_address: TOKEN, deposit_chain: DEPOSIT_CHAIN, tx_hash: txHash }),
});

for (;;) {
  const s = await api(`/v2/market/listing-status?${query}`);
  console.log(s.market_status, s.current_step);
  if (["listed", "rejected", "delisted"].includes(s.market_status)) break;
  await new Promise((r) => setTimeout(r, 15_000));
}
```

## 3.3 What the Script Skips

- It does not convert the minimum deposit from USD to a token amount. You must price the token yourself, or call the token price endpoint in [Section 14](./14-API-Reference.md).
- It does not validate leverage and buyback against the live bounds.
- It does not handle an expired bearer token.
- It does not handle `rejected`. See [Section 6](./06-Status-Retry-Refund.md).
- It holds a private key in a process. A product lets the user's own wallet sign.

## 3.4 After the Market Is Listed

Find the `symbol_id` in the catalog and build the trade link. See [Section 7](./07-Market-Data-and-Deep-Links.md).

```
https://app.vibe.trading/vibecaps/{symbol_id}
```
