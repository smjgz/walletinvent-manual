# 8. EVM wallets, networks & sending

*Part II · Using each chain*

{% hint style="info" %}
**At a glance**

- EVM wallets, networks and the network tag
- Adding your own networks as chainId|rpc|explorer
- Sending the native coin and ERC-20 tokens
- Fees, nonces and why Refresh matters
{% endhint %}

“EVM” means the family of chains that share Ethereum’s design: Ethereum, Base, Arbitrum, OP, Polygon, Avalanche, HyperEVM and many more. **One 0x address works on all of them**, but a balance exists on one chain at a time: USDC on Base is not USDC on Ethereum. That is why each EVM wallet remembers a *network*, and why the network tag at the top is the most important label on the screen.

## The details

Paste an `0x…` address in the wallet manager to watch an EVM account. The title bar then shows a **network tag** (Ethereum, Base, Arbitrum…): **tap it** to jump to another network, the same choice as in Settings \> Networks. On a Solana wallet the tag simply reads **Solana**.

- Each EVM wallet remembers the network it used last. Add your own chains as `chainId|rpc|explorer` lines in Settings \> Networks; they export and import with the other settings.
- EVM mode hides Stake SOL and Jupiter, and turns the theme blue. Send, token list, swaps and bridges are the EVM versions.
- The **fee picker** (Standard / Fast) appears before every EVM signature. Signing always happens on your signer — the Wallet Inventario Vault, the Hardware Signer or a paired Keystone (§15) — which reads the exact bytes and shows what they do.

**Sending.** Tap the native coin or an ERC-20 token, then **Transfer**: recipient, amount (or `MAX`), fee speed. Before anything is built the recipient is checked: an invalid address (wrong length or a checksum that does not match) is refused; sending to the same wallet, to the burn address `0x000…000` or to a **smart contract** (when sending plain coins) asks you to confirm first. The signing screen's Details block lists recipient, amount, network, fee and nonce, and the signer shows them again from the signed bytes.

**Tokens.** Each network has a built-in token list; tokens you hold are also found automatically through the network's explorer index. To add one that is missing use `additional_evm_tokens` (§20). Long-press a token to hide spam, drag to reorder (both are saved and exported).

**Your own networks.** Settings → Networks → *Your EVM networks*, one per line: `chainId|rpc|explorer` (explorer like `https://basescan.org/address/[address]`). A line with an existing chain id replaces the built-in entry. Ethereum, Base, Arbitrum, Optimism and Polygon are read through the wallet's default node provider; if it does not answer, the public node takes over at once, so balances keep loading. On those networks the wallet also finds tokens that are not on your list (every balance is still read from the chain). Websites you connect are only ever given the public nodes. **TEST RPCs** checks every node. An **unknown network** asked for by a website is refused until you add it here.

**Transaction types.** The wallet builds legacy (EIP-155) or EIP-1559 (type 2) transactions; the chain id is signed in, so a signature cannot be replayed on another chain. The nonce and fee are read when the request is built — if signing takes a long time, tap **🔃 Refresh** (§13).

**The details.** Networks are lines of `chainId|rpc|explorer` in Settings \> Networks (presets plus your own; they export / import with the other settings). You can send the native coin and ERC-20 tokens; your signer (the Vault, the Hardware Signer or a paired Keystone) holds the key and shows what it signs.   
**Theme.** Solana wallets keep the purple/green look; EVM wallets turn blue/grey, and Solana-only items carry a *Solana only* tag. **Network fee.** EVM sends, swaps and bridges offer **Standard** (average speed) or **Fast** (a higher tip, market level, not aggressive) and show the cost in coin and USD. **Swap.** Open an asset \> *Uniswap Swap* (Uniswap v3 on the current network; tokens you sell are approved for exactly the amount first). **Bridge.** Open USDC \> *Bridge USDC* (Circle CCTP): burn here, mint on the other chain (needs a little gas there); unfinished bridges can be completed later from the list. **Lost the list?** (new browser, other device, cleared cache) On the page of the chain's own coin (ETH, SOL…) open *Resume a bridge* and paste the hash of the FIRST step: the transaction that burned the USDC (Circle) or sent the ETH / WETH (Wormhole), not the approval and not the mint. The wallet reads the details from the chain, Circle and Wormhole, shows them, and adds the bridge back to the Pending list; nothing is signed. **Solana ⇄ EVM.** USDC on a Solana wallet has the same *Bridge USDC* block (pick an EVM chain and one of your EVM wallets or any address), and an EVM USDC bridge can target a Solana wallet. A bridge has two halves: you burn on the source chain, then the *receiving* wallet finishes it with **Complete** (switch to it; any asset opens the block while a bridge is pending, and it needs a little gas: SOL or the EVM coin). Settings \> Networks has a **TEST RPCs** button (it also checks your Bitcoin node API, if you set one). EVM multisig is not available yet.

---

## Worked example: ERC-20 transfer on Base

{% hint style="info" %}
**Example: Sending 40 USDC on Base**

*Made-up: wallet* `0x3f5a0c9e7d21b84a6f0e13c5d9b2a7468e1f0c2d`*, network Base, to* `0x9b2e41d7c0a85f36e1d94b7a20c3f58d6e7a1b04`*.*

1. Check the tag says **Base**. If not, tap it and choose Base.
2. Tap **USDC → Transfer**, paste the recipient, type 40.
3. The wallet refuses an address with a wrong length or checksum; it asks you to confirm if the recipient is yourself, the burn address `0x000…000`, or (for plain coins) a smart contract.
4. Pick the fee: **Standard** (average speed) or **Fast** (a higher tip). The cost shows in coin and in your display currency.
5. **Details** lists recipient, amount, network, fee **and nonce**. The signer shows them again decoded from the signed bytes.
{% endhint %}

## Nonces without the mystery

Every EVM account counts its transactions: the first is nonce 0, then 1, 2… A transaction is only valid at its turn. If you build a request, wait for an hour and in between send something else from the same address, the nonce on your old request is stale. You will see “nonce too low” or “replacement underpriced”. The fix is always the same: **🔃 Refresh**, which reads the nonce and fee again, then sign the new QR.

## Your own network

```
8453|https://mainnet.base.org|https://basescan.org/address/[address]
```

One line per network: chain id, RPC URL, explorer link template. The node must be an **https** address (plain http only for a node on your own computer, such as `http://localhost:8545`) and the explorer https. A line with an existing chain id replaces the built-in entry. **TEST RPCs** checks every node. A website that asks for a network you do not have is refused until you add it here.

{% hint style="danger" %}
**Security: Spam tokens and look-alikes**

Anyone can create a token with the symbol “USDC” and airdrop it to you. Long-press a token to hide it (saved and exported). Before adding a token yourself (chapter 20), check the contract address on the network’s explorer; a lookalike with the same symbol is a common scam.
{% endhint %}
