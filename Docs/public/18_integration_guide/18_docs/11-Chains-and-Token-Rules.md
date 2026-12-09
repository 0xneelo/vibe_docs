# Section 11: Chains and Token Rules

## 11.1 Deposit Chains

The live list is in `supported_deposit_chains` of `GET /v2/configs`. On 9 December 2026 it was:

| Chain | `chain_id` | `chain_name` | Address format |
|-------|-----------|--------------|----------------|
| Solana | `0` | `solana` | Base58 mint |
| BNB Smart Chain | `56` | `bsc` | EVM |
| Sonic | `146` | `sonic` | EVM |
| Robinhood | `4663` | `robinhood` | EVM |
| Arc | `5042` | `arc` | EVM |
| Base | `8453` | `base` | EVM |
| Arbitrum One | `42161` | `arbitrum_one` | EVM |

Solana has no EVM chain id. The service uses `0` for it.

The live config is the only authority. A chain can appear in an SDK type and not be live. A chain can be live and not be in an SDK type yet. Build from the config.

## 11.2 Trading Chain

VibeCaps positions settle on Arbitrum One (`42161`) with USDC:

```
USDC on Arbitrum: 0xaf88d065e77c8cC2239327C5EDb3A432268e5831 (6 decimals)
```

The deposit chain of a token does not change this. See [Section 2](./02-System-Map.md).

## 11.3 A New Chain

Support for a deposit chain has several parts on the Vibe side: a deposit wallet service, a swap route for the listing fee, and a price source. A chain is listed in the config when all parts work.

If your tokens live on a chain that is not in the config, contact the Vibe team. You cannot add a chain from your side.

Some wallet libraries do not ship every chain. If your library lacks a chain, define it yourself with the chain id, the name and the native currency. The user's wallet supplies the RPC connection.

## 11.4 Token Requirements

A token can be listed when the service can do four things with it:

| Requirement | What it means for the token |
|-------------|-----------------------------|
| **Read it** | The contract is deployed on the deposit chain and exposes name, symbol and decimals |
| **Find its data** | The token is indexed. A token created seconds ago may not be. |
| **Price it** | The token has an on-chain liquidity pool that gives a reliable price |
| **Swap it** | A swap route exists for the listing fee |

## 11.5 Tokens on a Bonding Curve

A token that trades only on a launchpad's bonding curve usually has no pool that the service can price. A listing for such a token fails at the price step.

Rules for a launchpad:

1. Offer the listing step when the token has a real pool. On most launchpads that is after graduation.
2. If the token starts in a real pool from the first block, the listing can happen right after launch. Pass the pool in `pool_address`.
3. Do not send a listing request for an address that is not deployed. The service refuses it.
4. Do not bundle the listing deposit into the launch transaction. The listing request must come first, and it needs a deployed token.

If your launchpad wants a perp market before graduation, talk to the Vibe team about a price source for your curve. This is a joint project, not a config change.

## 11.6 Tokens With a Transfer Tax

A tax token takes a fee on each transfer. The amount that arrives is smaller than the amount sent.

- Declare it. Set `is_tax` to `true` in the listing request.
- If the deposit wallet is exempt from the tax, also set `user_whitelist_tax` to `true`.
- The service credits the amount that arrives, not the amount sent. Send enough to stay above the minimum after the tax.

An undeclared tax token is rejected during validation. Support for tax tokens has changed over time. Confirm the current rule with the Vibe team before you offer the listing step for a tax token.

## 11.7 Low Liquidity

A token with a high market cap and a thin pool is easy to move. The Vibe app warns the lister in that case.

Show the same warning. Read `market_cap` and `liquidity` for the token and compare them. A perp market on a token that one wallet can move is a risk for the LPs of that pool.

See [Chapter 10](../../10_vibe_pillars/10_docs/02-Pillar-One-Exploit-Resistance.md) for how Vibe treats manipulation risk.
