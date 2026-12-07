# 20. Adding your own tokens (SPL & ERC-20)

*Part IV · Settings, safety & reference*

{% hint style="info" %}
**At a glance**

- Adding SPL and ERC-20 tokens through the JSON block
- Which fields are required
- Why built-in tokens always win
- How to avoid look-alike tokens
{% endhint %}

There is no “add token” button: tokens are added in the Export / Import JSON, inside `additional_spl_tokens` (Solana) or `additional_evm_tokens` (EVM). This keeps the feature small and makes your token list part of your backup.

## The details

There's no separate "add token" button — this is done entirely through the Export/Import JSON from §19, inside an `additional_spl_tokens` block. The mint address is the key, and each entry needs only three fields:

- `name` — the display name
- `symbol` — the short ticker shown in lists
- `decimals` — the token's decimal places (an on-chain property of the mint)

Other fields (`logo`, `isVerified`, `marketCap`, or anything else) are optional and simply carried along if you include them. A minimal example:

```
"additional_spl_tokens": {
  "ETCNVK5ugnmXhzRuLZDAy5yveXijciv6P7GRWPQRLRzu": {
    "name": "Example Coin",
    "symbol": "EXC",
    "decimals": 6
  }
}
```

The mint address is the token's identity. A mint that matches one of the app's built-in tokens can never be added or overridden this way — the built-in entry always wins, and any duplicate is simply dropped, both when you import it and if it's ever exported again. Exporting also only ever includes tokens you've added — the built-in list itself is never part of the export.

**EVM (ERC-20).** The same way, with an `additional_evm_tokens` block keyed by chain id; each entry needs the contract `address`, a `symbol` and the token's `decimals`:

```
"additional_evm_tokens": {
  "8453": [
    { "address": "0x0000000000000000000000000000000000000001", "symbol": "XYZ", "decimals": 18 }
  ]
}
```

Check the contract address on the network's explorer before adding it — a lookalike token with the same symbol is a common scam.

---

## Worked examples

{% hint style="info" %}
**Example: A Solana token**

*Made-up mint.* In *Settings → ⬇️ IMPORT* paste:

```
{
  "additional_spl_tokens": {
    "ETCNVK5ugnmXhzRuLZDAy5yveXijciv6P7GRWPQRLRzu": {
      "name": "Example Coin", "symbol": "EXC", "decimals": 6
    }
  }
}
```

then **SAVE & RELOAD**. The mint address is the token’s identity; `decimals` is an on-chain property of that mint (look it up on a Solana explorer; a wrong value shows wrong balances).
{% endhint %}

{% hint style="info" %}
**Example: An ERC-20 on Base (chain id 8453)**

```
{
  "additional_evm_tokens": {
    "8453": [
      { "address": "0x0000000000000000000000000000000000000001", "symbol": "XYZ", "decimals": 18 }
    ]
  }
}
```
{% endhint %}

| Field | Needed | Notes |
| --- | --- | --- |
| name (SPL) | yes | display name |
| symbol | yes | the ticker in lists |
| decimals | yes | the token’s decimal places |
| address (EVM) | yes | the contract address; check it on the explorer |
| logo, isVerified, marketCap … | no | carried along if present |

{% hint style="warning" %}
**Warning: Look-alikes**

A mint or contract that matches a built-in token can never be added or overridden: the built-in entry wins and any duplicate is dropped, on import and on a later export. Always verify the address on the explorer before adding.
{% endhint %}
