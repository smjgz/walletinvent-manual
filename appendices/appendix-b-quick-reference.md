# Appendix B. Quick reference

## B1. The loop in one picture

![Figure 23. The loop every action follows.](../images/loop.png)

*Figure 23. The loop every action follows.*

## B2. Per-chain cheat sheet

|  | Solana | EVM | Bitcoin |
| --- | --- | --- | --- |
| Address | base58, 32–44 chars | 0x + 40 hex (EIP-55 checksum if mixed case) | descriptor (account) or one address |
| Native coin | SOL (lamports) | ETH, etc. (wei) | BTC (sat) |
| Fee | tiny, in SOL | gas, Standard / Fast | sat/vB: Fast / Normal / Slow / custom |
| Freshness | blockhash, about a minute | nonce + fee | coin list |
| Refresh fixes | blockhash, quote | nonce, fee | coin list |
| Swaps | Jupiter | Uniswap v3 | — |
| Bridges | CCTP, Wormhole, Mayan | CCTP, rollup, Wormhole, Mayan | — |
| Staking | native stake accounts | — | — |
| Multisig | 2/2 hot + signer | none | 2/2 P2WSH |

## B3. Signer shortcuts

| You want | Use |
| --- | --- |
| everything, free | Vault |
| everything, dedicated | Hardware Signer |
| Keystone owners | Keystone for Solana, EVM, Bitcoin (no multisig) |
| Ledger owners | Solana and EVM by USB or Bluetooth |

## B4. Before you sign

{% hint style="success" %}
**Checklist: Eight questions, every time**

1. Is the dot green?
2. Is the network tag right?
3. Is the recipient correct at both ends?
4. Is the amount right (decimal point!)?
5. Is it the right token (not a look-alike)?
6. Does the **signer’s** screen match Details?
7. Is the fee reasonable?
8. Was a small test sent first for anything new?
{% endhint %}

## B5. Keys of the Export / Import file

| Key | Holds |
| --- | --- |
| custom\_solana\_rpc\_url, solana\_explorer | your Solana node and explorer template |
| evm\_networks, last\_evm\_chain, evm\_wallet\_chain | your own EVM networks, last chain, each wallet’s chain |
| btc\_api, btc\_accounts | Bitcoin node API and account data (public) |
| qr\_version, qr\_frame\_interval\_ms | animated QR size and speed |
| qr\_custom\_derivation\_paths, tx\_version | custom paths per address, Solana message format |
| solana\_wallets\_list, last\_solana\_address | the wallet list for every chain, the last wallet |
| wallet\_names, send\_only\_addresses | names, Send-to only contacts |
| keystone\_paired\_wallets | fingerprint, path and kind per paired address |
| multisig\_wallets | multisig tags (public keys only) |
| passcode\_require\_for\_wallet\_switch | the switch-lock option (not the passcode) |
| additional\_spl\_tokens, additional\_evm\_tokens | tokens you added |
| hidden\_tokens, token\_order | hidden and re-ordered tokens |
| ui\_layout, ui\_layout\_locked | the home wall |

Portfolios and the display currency are exported too. Unknown keys make an import refuse the whole file, so a typo cannot silently do the wrong thing.

## B6. Derivation paths

| Chain | Path | Notes |
| --- | --- | --- |
| Solana | m/44'/501'/N'/0' (the default account: m/44'/501'/0') | the Ledger default for the chain |
| EVM | m/44'/60'/0'/0/N | MetaMask layout; Ledger Live uses m/44'/60'/N'/0/0 |
| Bitcoin Native SegWit | m/84'/0'/N' | recommended |
| Bitcoin Taproot | m/86'/0'/N' |  |
| Bitcoin Nested SegWit | m/49'/0'/N' |  |
| Bitcoin Legacy | m/44'/0'/N' |  |
| Bitcoin 2/2 multisig (P2WSH) | m/48'/0'/0'/2' |  |
