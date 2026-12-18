# 2. Quick start: which signer for which chain

*Part I · Start here*

{% hint style="info" %}
**At a glance**

- Which signer for which chain, in one table
- A first setup from zero to first transaction
- How to choose between Vault, Hardware Signer, Keystone and Ledger
- What to test with a tiny amount first
{% endhint %}

This chapter is the fast path. If you read nothing else, read this one and the signing chapter (13). The table in section 2b is the honest map of what works with what; footnotes explain the limits. Where a cell says “works with a limit”, the footnote is part of the answer.

## The details

1. **Add a wallet** (§4): paste or scan a Solana address, an EVM `0x…` address, or a Bitcoin account descriptor from the Vault — or pair a Keystone (§15) and add addresses straight from its export.
2. **Choose what to do**: tap a token to send or swap it (§5–§11), or use Bitcoin's send (§12). The app builds the unsigned transaction.
3. **Sign** (§13): scan the QR on screen with your signer (or plug the signer in and tap **🔌 SIGN VIA USB**; a Ledger can also be used over **📶 SIGN VIA BLUETOOTH**), check the amounts on the signer's own screen, approve.
4. **Scan the answer back** (§14): **📷 SCAN SIGNED QR RETURN**. The app checks the answer, broadcasts and shows an explorer link.

- **Solana** — Vault · Hardware Signer · Keystone (animated QR) · 2/2 multisig (Vault or Hardware Signer + a hot key). USB: Hardware Signer; Ledger over USB or Bluetooth (§13).
- **EVM (Ethereum & co.)** — Vault · Hardware Signer · Keystone. Native coin, ERC-20 tokens, Uniswap swaps, bridges, dApps through the Connector extension. USB: Hardware Signer; Ledger over USB or Bluetooth (§13). No multisig yet.
- **Bitcoin** — Vault · Hardware Signer · Keystone. Native SegWit, Taproot, Nested SegWit and Legacy accounts, plus a 2/2 multisig (P2WSH) with a hot key and a signer key (§16). USB: Hardware Signer (§13); a Ledger (USB or Bluetooth) does not sign Bitcoin here.

## 2b. Which signer can do what

✅ works · ⚠️ works with a limit (see the note) · ❌ not available · ➖ not applicable. The key always stays in the signer: the Vault on an offline phone, the Hardware Signer or a Keystone / Ledger device. Pick one signer per wallet; the same wallet address can also be kept in two signers if both hold the same seed.

| What you want to do | Vault<br>(QR) | Hardware Signer<br>(QR) | Hardware Signer<br>(USB) | Keystone<br>(QR) | Ledger<br>(USB / Bluetooth) |
| --- | --- | --- | --- | --- | --- |
| **Setting up** |  |  |  |  |  |
| Add a wallet (public address, watch-only) | ✅ address QR | ✅ address QR | ➖ by QR | ✅ pair by QR | ⚠️ read by USB or Bluetooth, Solana & EVM only \[1\] |
| **Solana** |  |  |  |  |  |
| Send SOL / SPL tokens | ✅ | ✅ | ✅ | ✅ | ⚠️ \[2\] |
| Jupiter swap · staking · Solana side of CCTP / Wormhole bridges | ✅ | ✅ | ✅ | ✅ | ⚠️ \[2\] |
| Website request: transaction (Connector) | ✅ | ✅ | ✅ | ✅ | ⚠️ \[2\] |
| Website request: sign a message | ✅ | ✅ | ✅ | ⚠️ \[3\] | ❌ \[3\] |
| 2/2 multisig co-signing (§16) | ✅ | ✅ | ✅ | ❌ | ❌ |
| **EVM (Ethereum, Base, Arbitrum, Polygon, HyperEVM, …)** |  |  |  |  |  |
| Send coin / ERC-20 · approvals | ✅ | ✅ | ✅ | ✅ | ✅ |
| Uniswap swaps · CCTP / rollup / Wormhole bridges (EVM side) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Website request: transaction · personal\_sign | ✅ | ✅ | ✅ | ✅ | ✅ |
| Website request: EIP-712 typed data (permits, orders) | ✅ | ❌ \[4\] | ❌ \[4\] | ✅ | ❌ \[4\] |
| **Hyperliquid (HyperEVM wallets)** |  |  |  |  |  |
| HyperEVM → HyperCore (spot): a normal transaction | ✅ | ✅ | ✅ | ✅ | ✅ |
| HyperCore → HyperEVM (spot): signed message \[5\] | ✅ | ❌ \[4\] | ❌ \[4\] | ⚠️ \[5\] | ❌ \[4\] |
| HyperCore trading: orders, cancel, leverage (§9b) | ✅ shows the order | ✅ shows the order \[6\] | ✅ shows the order \[6\] | ❌ \[7\] | ❌ \[7\] |
| Move USDC between Spot and Perps \[5\] | ✅ | ❌ \[4\] | ❌ \[4\] | ⚠️ \[5\] | ❌ \[4\] |
| **Bitcoin** |  |  |  |  |  |
| Send (Native SegWit, Taproot, Nested SegWit, Legacy) | ✅ | ✅ | ✅ | ✅ | ❌ \[8\] |
| 2/2 multisig (P2WSH) (§16) | ✅ | ✅ | ✅ | ❌ | ❌ |

- **\[1\] Ledger import** reads public addresses only and has no Bitcoin; Hardware Signer addresses are shown as a QR on its screen.
- **\[2\] Ledger and Solana:** open the Solana app first; token and DeFi instructions (swaps, staking) need **Blind signing** switched on in the Ledger's Solana settings.
- **\[3\] Solana messages:** sites ask for a signature over free text (log-in). The Vault and the Hardware Signer show it as a message; a Keystone and a Ledger are built for transactions, so a message may be refused by the device. I could not try this on a real Keystone or Ledger.
- **\[4\] Typed data** (EIP-712) is not supported by the Hardware Signer (QR or USB) or with a Ledger (USB or Bluetooth). This also covers HyperCore → HyperEVM and Spot ⇄ Perps moves, which Hyperliquid asks to be signed that way. Use the Vault (or a Keystone).
- **\[5\] Keystone and typed data:** the Keystone supports it in general, but the Hyperliquid messages have not been tried on a real Keystone. It shows the data's own hash-style summary, so compare carefully.
- **\[6\] Hardware Signer and trading:** needs the newest firmware, which understands every Hyperliquid action the Vault signs (orders with or without TP / SL, a single TP or SL, pairs, scale orders, cancels, order changes, leverage, TWAP, USDC lending, HLP) and shows side, size, instrument number, price, time in force, reduce only and a short check code. Older firmware refuses what it does not know.
- **\[7\] Keystone / Ledger and trading:** Hyperliquid orders are not a request type these devices are given here, so trading uses the Vault or the Hardware Signer. A Keystone-paired wallet shows the Vault-style QR for orders instead.
- **\[8\] Ledger and Bitcoin:** not supported here (see §13); use the Vault, the Hardware Signer or a Keystone.

This table follows what the wallet's code does. The flows were tested against emulated devices; not every cell has been tried on the real device, so treat a ✅ on hardware you have not used before as "should work" and send a small amount first.

Whichever signer you use, the wallet itself only ever sees public data. A page that is not green in the integrity check (§23) refuses to sign anything.

---

## Choosing a signer

| If you… | …then start with |
| --- | --- |
| have a spare Android or iPhone and want to start today, for free | **Vault** (chapter 17) |
| want dedicated hardware without a screen full of apps | **Hardware Signer** (chapter 17) |
| already own a Keystone | **Keystone** (chapter 15): pair it once, then sign by QR |
| already own a Ledger | **Ledger** over USB or Bluetooth for Solana and EVM; not Bitcoin here |
| want Hyperliquid trading orders signed | **Vault** or **Hardware Signer** (newest firmware) |
| want a Solana 2/2 multisig or a Bitcoin 2/2 multisig | **Vault** or **Hardware Signer** (a Keystone and a Ledger cannot co-sign) |
| need EIP-712 typed data (permits, some DEX orders) | **Vault** or **Keystone**; the Hardware Signer and Ledger cannot |

{% hint style="info" %}
**Example: First day with the Vault on a spare phone**

*Made-up person: Mei, with 1.2 SOL and 300 USDC on an exchange.*

1. On the spare phone she opens the Vault page, installs it, then switches on airplane mode and keeps it on.
2. In the Vault she creates a new wallet, writes the 12 words on paper (never a screenshot), and creates the encrypted Secret QR with a passcode she will remember.
3. She chooses **Show an address → Solana**. The Vault shows a QR of the public address only.
4. On her everyday phone she opens the wallet, taps the wallet icon and scans that QR. The address safety check passes (a brand-new address asks her to confirm: she does, because she compared the first and last characters with the Vault screen).
5. From the exchange she withdraws **0.05 SOL** to the new address as a test. In the wallet she taps **SYNC** and sees 0.05 SOL.
6. She sends 0.01 SOL back out using the loop of chapter 13. Only after this round trip works does she move the real amount.
{% endhint %}

## The “small amount first” habit

Every new combination of signer, chain and action deserves one tiny transaction before the real one. The table of chapter 2 was verified against emulated devices; a ✅ on hardware you have never used before should be read as “should work”.

{% hint style="success" %}
**Checklist: Before you move real money with a new setup**

- The address on the signer’s screen equals the address in the wallet (first 4 and last 4 characters at least).
- A test amount arrived and shows in the wallet after **SYNC**.
- You sent a small amount back out, signed on the signer, and saw the explorer link.
- You can restore the setup: seed phrase written on paper, Secret QR stored, passcode remembered (chapter 27).
- The integrity dot (top left) is green (chapter 23).
{% endhint %}

## Reading the table of section 2b

The columns are *how the signature is made*: the Vault and the Hardware Signer by QR, the Hardware Signer also by USB cable, a Keystone by QR, a Ledger by USB or Bluetooth. The rows are *what you want to do*. Four symbols: a tick (works), a warning (works with a limit: see the footnote), a cross (not available), a dash (does not apply). If your planned action has a cross for your signer, the fix is nearly always “use another signer for that wallet”: the same address can be kept in two signers if both hold the same seed.
