# 26. Glossary

*Part IV · Settings, safety & reference*

{% hint style="info" %}
**At a glance**

- Plain-words definitions of every term used in the book
- Derivation paths and fingerprints explained
- Where each term is used
- A short list of the three chains’ vocabulary
{% endhint %}

This glossary is the app’s own. The book’s **index** at the very end points to every page where a term appears. A few extra terms that the reference text assumes are explained below it.

## The details

- **WebUSB** — the browser feature that lets a web page talk to a USB device after you pick it in the browser's list. Chrome / Edge (computer) and Chrome on Android only; not iPhone / iPad, Safari or Firefox. Used by 🔌 SIGN VIA USB.
- **Web Bluetooth (BLE)** — the browser feature that lets a web page talk to a Bluetooth Low Energy device after you pick it in the browser's list. Same browsers as WebUSB. Used by 📶 SIGN VIA BLUETOOTH and the Ledger import; Ledger devices only.
- **APDU** — the small command/answer message format Ledger devices use, over USB and over Bluetooth. The Hardware Signer speaks the same format over USB, so the wallet uses one code path for all of them.
- **Blind signing** — a Ledger setting that lets it sign transactions it cannot fully decode on its own screen. Needed for some Solana / contract transactions; leave it off unless a transaction needs it.
- **Portfolio** — a saved group of your addresses and chains shown on one page, with a combined total (§4b). Public data only.
- **Watch-only** — knows addresses and public keys, never private keys; it can see and prepare, not spend.
- **Address-centric** — each saved wallet is one address (Bitcoin: one account); several can belong to one device.
- **Derivation path** — where a key sits under the seed, e.g. `m/44'/60'/0'/0/0`; the apostrophe means hardened. Ethereum wallets use `m/44'/60'/…`, Solana `m/44'/501'/…`, Bitcoin `m/84'/0'/…` (and 49', 44', 86').
- **Master fingerprint** — 8 hex characters that identify a seed without revealing it; how a signer recognises that a request is for one of its accounts.
- **xpub / descriptor** — a public key that lets a wallet derive every address of an account; a descriptor adds the address type, fingerprint and path (`wpkh([73c5da0a/84'/0'/0']xpub…)`).
- **PSBT** — a Bitcoin transaction in a standard "to be signed" container; what the Keystone and the Vault sign.
- **UR / animated QR** — the format Keystone uses to carry data too big for one QR: a stream of frames, scanned in any order.
- **Animated QR (BC-UR)** — the open Uniform Resources standard that Keystone also uses: the data is split into frames shown one after another, and the scanner collects them in any order. This suite uses it for everything (requests and answers); a small answer is a single frame.
- **UTXO / coin** — one spendable Bitcoin output; a transaction spends coins and returns the rest as change.
- **sat/vB** — Bitcoin fee rate: satoshi per virtual byte (1 BTC = 100,000,000 satoshi).
- **Nonce** — an EVM account's transaction counter; each transaction uses the next number.
- **Gas / EIP-1559** — the EVM fee: a base fee plus a tip; "Standard" and "Fast" set the tip.
- **Blockhash** — a Solana transaction's validity stamp, good for about a minute (§13).
- **Transaction (message)** — a request to change the chain: send, swap, bridge, approve. This wallet builds it *unsigned* (the "message"), your signer signs it, and the wallet sends it. Nothing moves until the signed answer is scanned back.
- **Signature / signing** — a mathematical proof, made with your private key, that you approve exactly these bytes. It cannot be reused for a different transaction. The key never leaves the signer.
- **Broadcast / send** — handing a signed transaction to the network through an RPC node. After that it is public and cannot be taken back.
- **Confirmation** — a block that includes your transaction (and each block after it). More confirmations = harder to reverse; **finality** is the point of no return.
- **Lamport** — the smallest Solana unit: 1 SOL = 1,000,000,000 lamports. A basic transaction fee is 5,000 lamports (0.000005 SOL) per signature; the wallet's MAX leaves that for the fee.
- **wei / gwei** — EVM units: 1 ETH = 10<sup>18</sup> wei, and 1 gwei = 10<sup>9</sup> wei. Fees are quoted in gwei per unit of gas.
- **Gas limit / gas used** — the most work (gas) a transaction may use, and what it actually used. You pay gas used × the price; a transaction that runs out fails and the gas is still spent.
- **Priority fee (Solana)** — an optional extra fee that gets a transaction included sooner when the network is busy.
- **Versioned transaction (v0 / v1) & lookup table** — Solana transaction formats. v0 can use address lookup tables (shortcuts to many accounts, needed by big swaps); v1 cannot. Settings → Transaction format.
- **EIP-55 checksum** — the capital letters in a mixed-case `0x…` address are a built-in typo check. If they do not match, the wallet refuses the address.
- **Address types (Bitcoin)** — Legacy (`1…`), Nested SegWit (`3…`), Native SegWit (`bc1q…`, cheapest fees) and Taproot (`bc1p…`). They are different addresses for the same seed.
- **Block explorer** — a website that shows an address or transaction on a chain (Etherscan, Solscan, mempool.space…). Useful to check a hash; it never needs your keys.
- **dApp** — a website that uses a chain (Jupiter, Uniswap…). Through the Connector it can ask this wallet for a signature, which you approve and sign on your signer.
- **Secret QR** — the one encrypted QR of the Vault, the Hardware Signer and the offline generator: your **seed phrase** (as entropy) and optional passphrase, opened with its passcode (and the device fingerprint). It holds no chain or derivation path: each transaction brings its own, the way a Keystone works.
- **Keys, phrases & backups**
- **Seed phrase / recovery phrase / mnemonic (BIP-39)** — 12 or 24 ordinary words that encode the master secret of all your wallets. Write it down offline; a Secret QR can be remade from it, but not the other way round.
- **Passphrase (13th / 25th word)** — an optional extra word you add to a seed phrase; a different passphrase gives a completely different set of wallets. Lose it and those wallets are gone.
- **Entropy** — the random 128 / 256 bits a seed phrase is made from. The Vault can create it from camera noise and timing; typing your own is for advanced users only.
- **Word keypad** — the Vault's on-screen keypad for typing a seed phrase without the phone's own keyboard (which could remember it); it only knows the 2048 standard words, so typos cannot happen.
- **Device fingerprint** — a secret value you set once in the Vault (Random makes a 256-bit one). It is mixed into the encryption of every Secret QR, so a stolen QR plus a guessed passcode is still useless without it. Back it up: the same Random value cannot be regenerated. Not to be confused with the **master fingerprint** above, which is public.
- **Passcode (two kinds)** — in the **Vault**, the code that opens a Secret QR; in the **wallet**, an optional numeric lock on opening the app (§21). They are unrelated, and neither is stored in an export.
- **Export file (JSON)** — Settings → Export → TO JSON FILE, named `WalletInvent.ar.io_yyyymmdd_HHMMSS.json`. Public data only (addresses, names, networks, layout, Keystone pairings); never keys or the passcode. Loaded back with Import, or from the welcome page.
- **Signers & QR formats**
- **Vault** — the Wallet Inventario Vault: an offline signer app for a spare phone that is kept in airplane mode. Holds keys only in memory while unlocked.
- **Hardware Signer** — the Wallet Inventario signer built on a small dedicated device; same QR protocol as the Vault.
- **Keystone** — a commercial QR hardware wallet, paired once (§15) so the exact path and fingerprint are known.
- **Watch-only account QR** — the QR the Vault shows after creating a Bitcoin wallet (the descriptor) or an address; scan it in Manage Wallets to add the wallet.
- **Hot key / cold key** — in a 2/2 multisig, the hot half is loaded into the wallet's memory only (never saved); the cold half stays in the signer.
- **2/2 multisig** — a Solana wallet that needs both keys to sign (§16).
- **Static / animated QR** — a transaction that fits is one QR; a larger one is shown as several frames in a loop. Keep the camera on it until the progress line says it is complete; the order does not matter.
- **Review** — the plain-language summary of a transaction (who gets what, which program, the fee, warnings) that the Vault decodes itself from the exact bytes it will sign. Red warnings mean do not sign unless you know why.
- **Offline phone** — a spare phone that runs the Vault and is kept in airplane mode, so a key can never leave it over the network. It talks to this wallet only through QR codes shown and scanned on the screens.
- **Hot wallet / cold wallet** — a hot wallet keeps its key on an internet-connected device; a cold one keeps it on a device that is never online. This wallet is neither: it is watch-only, and signing happens on your cold signer.
- **Self-custody** — you hold the keys, so no company can freeze or move your funds, and nobody can recover them for you. Back up the seed phrase / Secret QR.
- **Chains, accounts & tokens**
- **Watch-only account / address-centric** — see above; the wallet never needs a key to show a balance.
- **HyperCore / HyperEVM** — the two layers of Hyperliquid: *HyperCore* is its trading engine (spot and perpetuals), *HyperEVM* is its EVM chain (chain 999). Both use your same 0x address (§9b).
- **Perp (perpetual future)** — a leveraged position on a price with no expiry. *Size* is how much you hold (negative = short), *notional value* is that size at the current price, *unrealised PnL* is the open profit or loss, and the *liquidation price* is where the exchange would close the position because the margin no longer covers the loss (§9b).
- **HIP-3 / builder dex** — a perpetuals exchange deployed by a third party on Hyperliquid (such as `xyz`: stocks, commodities, FX). Each one keeps its own USDC margin, named `HIP-3:xyz` here; the main crypto perpetuals account is `crypto` (§9b).
- **Margin account** — the USDC balance a perp trade is backed by. *Used* is held by open positions, *free* can back a new order. In a Unified or Portfolio Margin account all of it is one pooled balance (§9b).
- **System address** — a special Hyperliquid address (`0x2222…2222` for HYPE, `0x20…` + index for tokens) that credits whatever it receives to the sender's HyperCore balance (§9b).
- **EVM** — Ethereum Virtual Machine chains that share one address format (`0x…`): Ethereum, Base, Arbitrum, OP, Polygon, BNB Chain, HyperEVM, Avalanche, Monad, Sei, and more you add. One address works on all of them; each wallet remembers its network.
- **Chain ID** — the number that names an EVM network (1 = Ethereum, 8453 = Base, 43114 = Avalanche …); part of every signed transaction so it cannot be replayed on another chain.
- **RPC** — the server the wallet asks for balances and sends transactions through. Public ones are rate-limited; set your own in Settings → Networks if one is slow.
- **Gas token / native coin** — the coin that pays fees on a chain (SOL, ETH, BTC, AVAX, MON, SEI…). The wallet's "gas-token page" is the page of that coin; the **Resume a bridge** block lives there.
- **SPL / ERC-20** — the token standards of Solana and of EVM chains. Unknown tokens are shown in raw units until you add them (§20).
- **Token account (ATA)** — on Solana, the separate account that holds one token for one wallet. Creating one costs a small refundable rent (about 0.002 SOL).
- **Rent** — SOL a Solana account must hold to exist; returned when the account is closed.
- **Staking / validator / stake account** — Solana staking delegates SOL to a validator (a node that helps run the network) to earn rewards. The SOL sits in a separate **stake account** that you control, and activating or releasing it follows Solana's epochs (roughly two days each, §7).
- **Approve / allowance** — on EVM, permission for a contract to move a token. This wallet approves only the exact amount of the action in front of you.
- **Slippage / minimum received** — the worst price you accept in a swap; the transaction fails instead of giving you less.
- **Jupiter / Uniswap** — the Solana and EVM swap routers the wallet prepares swaps for (§6, §9).
- **Mainnet / testnet** — the real network vs. a practice one with worthless coins.
- **Change / dust** — Bitcoin: the part of a spent coin returned to you; dust is an output too small to be worth spending.
- **Bridges**
- **Bridge** — moves value between two chains in two steps: start on the source, then **Complete** on the receiving side with the receiving wallet (which pays that chain's gas).
- **Circle CCTP** — Circle's cross-chain protocol for native USDC: it **burns** USDC on the source chain and **mints** fresh USDC on the destination (no wrapped token).
- **Burn / mint** — destroying the tokens on the source, and creating them on the destination once the message is signed.
- **Attestation (Iris)** — Circle's signed approval that a burn really happened. The wallet polls Circle's Iris service and only mints from a message it has checked against what you asked for.
- **Standard vs Fast** — Circle speeds: Standard waits for chain finality (minutes up to ~20 min from Ethereum, free); Fast takes seconds for a small fee and is available from Ethereum only. From Avalanche, Monad, Sei and HyperEVM only Standard exists.
- **Wormhole / guardians / VAA** — Wormhole's 19 guardians sign a message (the VAA) that something was locked on the source chain; the destination chain checks those signatures before paying out.
- **WETH (Wormhole)** — ETH locked on an EVM chain appears on Solana as this wrapped token; going back pays real ETH, but only on the chain it came from.
- **Pending bridge** — a bridge started but not finished, remembered in this browser and listed in the bridge block. **Resume** rebuilds one from the first step's transaction hash (§10).
- **Burn hash / send hash** — the transaction hash of the first step of a bridge; what Resume asks for. Not the approval, not the mint.
- **Finality** — the point after which a transaction can no longer be reversed; why Standard transfers wait.
- **The site, the extension & the web**
- **Site integrity (green / amber / red)** — the self-check of §23: the publisher's signature over the file list, then every file's hash. The wallet refuses to sign until it is green.
- **SHA256SUMS / signature.txt** — the signed list of every file's hash, and the publisher's signature of it.
- **Arweave / permaweb / ArNS** — the permanent storage this site is published on, and its name system: `walletinvent.ar.io` is an ArNS name pointing at one immutable upload. A new upload means a new address behind the same name.
- **Gateway** — a server that serves Arweave content over ordinary https; the check does not depend on trusting any single one.
- **PWA** — a web app installed to the Home Screen so it opens full screen and keeps an offline copy (§24).
- **Connector (extension)** — the Chrome extension that lets DeFi sites talk to this wallet. It appears to sites as **Inventario-Solana** (Wallet Standard) and **Inventario-EVM** (EIP-6963); signing still happens on your signer.
- **Welcome page** — what the app shows when no wallet is saved yet (§4).
- **Foldable block** — a titled section that slides open when you tap its header. On the token popup (Transfer, Swap, Bridge…) and in Settings only one is open at a time; opening another folds the first, and tapping the open one folds everything.
- **Quick pick** — the list of your other saved wallets that drops down when you tap a recipient field, so you can send between your own wallets without pasting.
- **Spam token** — an unwanted token airdropped to your address. Press and hold it in the token list to hide it; hiding is remembered and included in the export file.
- **Connector window** — the Connector opens this wallet in its own window beside the site, one window for all requests (&sect;24).
- **Inactivity timer** — the Connector's wallet window closes only after the chosen time with no activity (taps, typing, scrolling, or waiting for Circle / Wormhole), not a fixed time after it opened.

---

## Extra terms used in this book

| Term | Plain words |
| --- | --- |
| Epoch | Solana’s accounting period, roughly two to three days; stake changes take effect at its boundaries |
| Lamport | the smallest unit of SOL: 1 SOL = 1,000,000,000 lamports |
| Wei / gwei | the smallest units of ETH: 1 ETH = 10^18 wei; gas prices are quoted in gwei (10^9 wei) |
| Satoshi (sat) | 1 BTC = 100,000,000 sat; fees are quoted in sat per virtual byte (sat/vB) |
| UTXO | an unspent Bitcoin output: a coin you can spend |
| Nonce | the running count of an EVM account’s transactions, so each is valid once and in order |
| Blockhash | a recent block’s fingerprint that a Solana transaction carries to prove it is fresh |
| Slippage | how far the final price may be from the quote before a swap fails |
| Gas | the fee paid in the chain’s native coin to have a transaction included |
| Attestation | Circle’s signature that a burn happened, which lets the mint happen on the other chain |
| Ed25519 | the signature scheme used by Solana keys and by the site signature |
| SHA-256 | a hash function: a fixed-size fingerprint of any file |
| UR / BC-UR | the open format for animated QR codes of binary data |
| PSBT | “partially signed Bitcoin transaction”: the standard container the Keystone uses |
