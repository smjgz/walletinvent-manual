# 18. Settings overview

*Part IV · Settings, safety & reference*

{% hint style="info" %}
**At a glance**

- Every Settings section in one place
- What needs Save & Reload and what does not
- Which settings travel with Export / Import
- Display currency and how rates are fetched
{% endhint %}

Settings is a list of folded sections. They are all closed when Settings opens; tapping a title opens it and closes the one that was open. **Save & Reload**, **Export**, **Import** and **Cancel** stay visible below.

![Figure 17. Settings: folded sections (schematic).](../images/settings.png)

*Figure 17. Settings: folded sections (schematic).*

## The details

Settings (⚙️) is grouped into sections. They are all folded when Settings opens; tap a section's title to open it (only one is open at a time; tapping the open one folds it again). **Save & Reload**, **Export**, **Import** and **Cancel** stay visible below. The sections are:

- **Networks** — *Solana RPC* (a URL, or `chainId|rpc|explorer` to set an explorer too, e.g. `https://…|https://solscan.io/account/[ADDRESS]`; empty = the default node), *EVM network* used by EVM wallets, *Your EVM networks* (§8), *Bitcoin node API* (an Esplora / mempool.space-compatible HTTPS root for mainnet and testnet; blank = mempool.space, then blockstream.info), and **TEST RPCs** to check every endpoint.
- **Display currency** — show token prices and totals in USD (default), BTC, ETH, SOL or a major currency (EUR, GBP, JPY, CNY, HKD, SGD, AUD, CAD, CHF, KRW, INR …); see §18b.
- **Passcode** (§21) — set a passcode, require it to switch wallets, and how long the Connector extension's wallet window stays open (close right away / 5 / 10 / 30 minutes).
- **View** — lock / unlock / reset the home layout (§3).
- **Animated QR** — shared by the Keystone and the Hardware Signer (pairing a Keystone now lives in Manage Stored Addresses, §15); *QR size* (a QR version, 5 to 20, chosen from a list; every animated frame is one QR of that size, filled as full as it fits, so the fewest frames; a bigger version = fewer frames but a denser picture; default version 10; a QR that fits in one frame always uses the smallest version that holds it) and *frame interval* (raise it if your camera cannot keep up; default 150 ms), and a *Custom Derivation Path* for wallets that are not paired with a Keystone (set per address; empty = the Ledger default of that wallet's chain, shown as the grey hint, so switching to a wallet with no custom path rolls back to the chain default; included in the JSON export/import).
- **Transaction format** (Solana only) — v0 (default) or v1 messages. Keep v0 unless you need v1.
- **Multisig (2/2)** (Solana only) — load / unload the hot key, derive a multisig address (§16).
- **Vault** — two sub-blocks. **Fingerprint** (iPhone / iPad only): the fingerprint the Wallet hands to the Vault for the pop-up signer, the help link and the help button (§17). **Preload Secret QR** (all devices, optional): read a **passkey** Secret QR once and tick the saved addresses it signs for; tapping the transaction QR of those addresses then opens the Vault pop-up straight at the passkey prompt and the review page (§17). Memory only, and each Secret QR is wiped automatically after the time you choose (3 / 5 / 10 / 15 / 30 / 60 minutes or Never; 10 by default; changing it wipes them all). A Secret QR handed back by the pop-up's **Load this key for next N min** box is listed here too, with its own time (§17).
- **Chrome extension** — how long the extension's wallet window stays open after a DeFi request.
- **Save & Reload**, **Export**, **Import** (§19). Changes to RPC and network fields apply after Save & Reload.

## 18b. Display currency

Settings → **Display currency** chooses how the wallet shows **token prices** and **total values** (the dashboard, the Portfolio view and the HyperCore block). Pick USD (the default), **BTC / ETH / SOL** as the unit, or one of the major currencies, then **Save & Reload**. The line under the list shows the exchange rate in use and when it was loaded.

- **Symbols.** Each currency has its own symbol so it never looks like USD: `$` USD, `€` EUR, `£` GBP, `¥` JPY, `CN¥` CNY, `HK$` HKD, `S$` SGD, `A$` AUD, `C$` CAD, `₩` KRW, `₹` INR, `₿` BTC, `⟠` ETH, `☰` SOL (a few, such as Swiss francs or Swedish kronor, use their code: `CHF 12.50`).
- **Decimals fit the currency.** Amounts show enough digits to resolve about one US cent: 2 decimals for most currencies, 0 for yen, won, rupiah and dong, and for the crypto units as many as are meaningful (about 7 for BTC, 6 for ETH, 5 for SOL). Token prices keep 6 significant digits, as before.
- **Display only.** Balances stay in the token's own units, and every transaction, swap quote, fee limit and signature works exactly as before. Fee estimates in the Send windows follow the chosen currency too. The Hyperliquid order window keeps showing USD(C), because that is what the exchange quotes.
- **Where the rates come from.** Currencies: open.er-api.com (fallback frankfurter.dev, European Central Bank rates), refreshed about every 6 hours. BTC, ETH and SOL: Hyperliquid's public prices (fallback Coinbase), refreshed about every 5 minutes. They are saved in this browser, so the app opens at once and still works offline.
- **If a rate cannot be loaded** (no internet, a blocked source) the last saved rate is used; if there is none at all, amounts are shown in USD with `$` until one loads, never a USD number under another symbol. Open Settings to see the status.
- The choice is part of **Export / Import** (§19). Rates are not exported; they are fetched again.

---

## Section by section

| Section | What it controls | Applies |
| --- | --- | --- |
| Networks | Solana RPC (a URL, or a chainId-rpc-explorer line), EVM network, your own EVM networks, Bitcoin node API, TEST RPCs | after Save & Reload |
| Display currency | USD (default), BTC / ETH / SOL, or a major currency | after Save & Reload |
| Passcode / passkey | lock, “require to switch wallets”, extension window time | at once |
| View | lock / unlock / reset the home layout | at once |
| Animated QR | QR version (5–20, default 10), frame interval | at once |
| Transaction format | Solana only: v1 (default, up to 4096 bytes) or v0 messages; Seeker, Ledger and Keystone wallets always use v0 | at once |
| Multisig (2/2) | Solana: load / unload the hot key, derive a multisig address | at once |
| Vault \> Fingerprint | iPhone / iPad only: the fingerprint the Wallet hands to the Vault (pop-up signer, help link, help button); see chapter 17 | at once |
| Vault \> Preload Secret QR | optional: a passkey Secret QR kept in memory only for chosen addresses, so the pop-up starts at the passkey prompt; see chapter 17 | at once (memory only, not in Export); the auto-clear time (3 / 5 / 10 / 15 / 30 / 60 min or Never, default 10) is per Secret QR, and changing it wipes them; a Secret QR handed back by the pop-up's "Load this key for next N min" box is listed here with its own time |
| Chrome extension | how long the extension’s wallet window stays open | at once |

{% hint style="info" %}
**Example: A fast, private Solana node**

*Made-up.* You rent a private node at `https://rpc.example.org/YOUR-KEY` and want Solscan links.

1. *Settings → Networks → Solana RPC*: paste `https://rpc.example.org/YOUR-KEY|https://solscan.io/account/[ADDRESS]`.
2. Press **TEST RPCs** to check it answers, then **Save & Reload**.
3. The tiny line at the bottom of the home page now ends with the node’s host, so you can see that your custom node is in use.
{% endhint %}

## Display currency

Choosing a currency changes only how prices and totals are **shown**: balances stay in the token’s own units, and every transaction, quote, fee limit and signature works exactly as before. Each currency has a symbol that cannot be mistaken for USD (€, £, ¥, S$, A$…; a few such as Swiss francs use their code: CHF 12.50). Decimals fit the currency: 2 for most, 0 for yen, won, rupiah and dong, and for the crypto units as many as are meaningful (about 7 for BTC, 6 for ETH, 5 for SOL).

{% hint style="info" %}
**Example: One portfolio in three currencies**

*Made-up: total 9,730.40 USD; 1 USD = 1.34 SGD; 1 BTC = 98,000 USD.* USD → `$ 9,730.40`; SGD → `S$ 13,038.74`; BTC → `₿ 0.0992898` (about seven decimals).
{% endhint %}

Rates come from open.er-api.com (fallback frankfurter.dev, i.e. European Central Bank rates), refreshed about every 6 hours; BTC, ETH and SOL from Hyperliquid’s public prices (fallback Coinbase), about every 5 minutes. They are saved in the browser so the app opens at once, and if none can be loaded the app shows USD with $ until one loads, **never a USD number under another symbol**.
