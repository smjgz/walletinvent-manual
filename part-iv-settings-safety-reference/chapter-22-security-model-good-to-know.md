# 22. Security model — good to know

*Part IV · Settings, safety & reference*

{% hint style="info" %}
**At a glance**

- The security model in ten sentences
- What each component can and cannot see
- Network privacy and how to reduce it
- Where to read more: chapters 28–30
{% endhint %}

This chapter is the short version of how safety works. The long version, with the golden key, the signed site and the command-line checker, is in **chapters 28 to 30**.

## The details

- This app never stores or asks for a private key or seed phrase. The only exception is the optional multisig hot key (§16): derived from a Secret QR you provide, kept in this page's memory only, never saved or exported, and gone when the tab closes or reloads.
- Signing always happens on a separate device, over a QR code — not over the network, not over Bluetooth.
- The Keystone pairing data (master fingerprint, paths, extended public keys) and the Bitcoin descriptors are **public** information, not secrets — but they do reveal all addresses of an account to anyone who gets them, so treat them as private.
- The passcode (§21) protects access to this app on this device/browser only — it is not a vault or encryption of any asset.
- Everything in Settings Export/Import (§19) is non-secret by design — RPC preferences, watch-only addresses, public pairing data — which is why a plain copy-paste JSON file is a reasonable way to back it up.
- **Verify what you sign.** The signer shows the transaction again, decoded from the very bytes it signs (recipient, amount, token, change address, fee). Compare it with the Details block; the wallet could be wrong or tampered with, the signer's own screen is the one to trust.
- **Network privacy.** This wallet talks to your RPC / explorer nodes (Solana, EVM) and to mempool.space or blockstream.info (Bitcoin) with your *public* addresses, so those services can link addresses to your IP address. Use your own node or a VPN if that matters (§18). On a HyperEVM wallet it also asks Hyperliquid's public API (api.hyperliquid.xyz) for the HyperCore balances and perps of that address (§9b).
- **Website requests** (Connector extension, §24) only pass requests; approval happens here and the signature comes from your signer.

---

## The model in ten sentences

1. The app never stores or asks for a private key or seed phrase.
2. Signing happens on a separate device, over a QR code: not over the network, not over Bluetooth (a Ledger’s Bluetooth is its own link).
3. The signer decodes what it signs from the exact bytes; trust *its* screen.
4. The only exception is the optional multisig **hot key**, kept in page memory, never saved or exported.
5. Pairing data and Bitcoin descriptors are public but reveal all addresses of an account: treat them as private.
6. The passcode protects the screen on this device, not funds.
7. Export files are non-secret by design.
8. A signed file list, a pinned signer and a green dot gate every transaction (chapter 23).
9. The command-line checker is the strong check (chapter 29).
10. Website requests through the Connector only pass requests; approval happens in the wallet and the signature comes from your signer.

## Who can see what

| Party | Sees | Can link |
| --- | --- | --- |
| Your RPC / explorer node | your public addresses, from your IP | addresses ↔ IP address |
| mempool.space / blockstream.info | your Bitcoin addresses | addresses ↔ IP address |
| api.hyperliquid.xyz | the public address of a HyperEVM wallet you open | address ↔ IP address |
| Circle, Wormhole, Mayan, Jupiter | the data of the action you start | per action |
| Nobody in this list | any key or seed | — |

{% hint style="success" %}
**Tip: If network privacy matters**

Run your own node (Solana RPC, an Esplora server for Bitcoin) and point the wallet at it in *Settings → Networks*, or use a VPN. A watch-only app cannot hide a public address from the node it asks.
{% endhint %}
