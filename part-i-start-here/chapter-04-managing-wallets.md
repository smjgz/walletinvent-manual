# 4. Managing wallets

*Part I · Start here*

{% hint style="info" %}
**At a glance**

- Adding wallets: Solana, EVM, Bitcoin and contacts
- What the address safety check refuses, and why
- Importing many addresses from a Keystone, Ledger, Hardware Signer or Vault
- Renaming, ordering, deleting; what each icon means
{% endhint %}

Managing wallets is mostly **adding the right kind of address in the right way**. The app recognises what you paste or scan (Solana address, EVM address, Bitcoin descriptor…) and runs it through the matching checks before it accepts it. The checks exist because crypto addresses are unforgiving: a single wrong character sends money to nowhere.

![Figure 8. What happens when you add an address.](../images/addrflow.png)

*Figure 8. What happens when you add an address.*

## The details

**First visit (welcome page).** When no wallet is saved yet (a new browser, or after the cache was cleared) the app opens on a welcome page with three buttons: **Bitcoin** (₿), **EVM** (⟠, for Ethereum, Base, Arbitrum, OP, HyperEVM, Avalanche and the other EVM networks) and **Solana** (Ξ). Pick one, paste or scan that kind of address, and the wallet is added through the same checks as below. Or tap **Import from a JSON file** to load a backup made with Settings → Export (§19): your wallets, names, networks and layout come back at once. After a wallet is loaded the app offers an optional **passcode** (§21); **Skip** sets nothing. It then opens your default wallet (the last one you used, otherwise the first). **Skip for now** closes the welcome page and leaves the app empty, as it always was; it comes back the next time you open the app with no wallet. It is never shown for a link that already names an address, nor inside the extension's window.

This app can track several watch-only addresses. Tap the wallet icon to add one (paste or scan a Solana address), switch the active wallet, rename it (✏️, default name is the first 3 and last 2 characters of the address) or delete it (🗑). A wallet that's been paired with a Keystone device (see §15) shows a small **⚿** icon (Keystone) — tap it to see the saved derivation path and device fingerprint for that address.

If you've turned on "Require passcode to switch wallets" in Settings, switching to a different saved wallet will ask for your passcode first.

**Address safety check.** Before an address is added (pasted or scanned), the app checks that it is a valid Solana address and looks it up on-chain. An ordinary wallet is added straight away. Token accounts, stake accounts, program or PDA accounts, and anything else that isn't a wallet are refused, with an explanation of what the address actually is. An address that doesn't exist on-chain yet (it has never received SOL) is added only after you confirm — that is normal for a brand-new wallet, but a mistyped address looks exactly the same, so compare it with the original. If the on-chain check can't complete (for example the RPC node is unreachable), the address is not added.

**What you can add** (paste or scan in the box — the app recognises the kind):

- **Solana address** — base58, 32–44 characters; goes through the address safety check above.
- **EVM address** — `0x` + 40 hex characters. If it mixes upper and lower case the capitals must match the EIP-55 checksum, otherwise it is refused as a probable typo. Works on every network; each EVM wallet remembers its own network (§8).
- **Bitcoin account** — the Vault's watch-only descriptor (`wpkh([fp/84'/0'/0']xpub…)`, `tr(…)`, `sh(wpkh(…))`, `pkh(…)`), or a `ypub` / `zpub`. The wallet is identified by its first receive address. A plain xpub is refused (it does not say which address type to use).
- **Bitcoin address** — a single address, balance only; you cannot spend from it without the account descriptor.
- **QR signing devices** — Manage Stored Addresses → *Import from Other Devices → Pair with QR Signing Devices* adds addresses / accounts from a Keystone's or a Vault's export QR, several at a time (§15).

**Send-to only addresses.** In **Manage Stored Addresses**, tick **📩 Send-to only** before pressing ADD to save an address as a contact (a friend, an exchange deposit address, your cold storage). It shows up only in the **Send to** lists, marked with 📩, and can never be opened as the current wallet, so it has no balances and nothing to sign. It cannot also be a 2/2 multisig wallet. To turn the mark off, delete the address and add it again.

**Manage Stored Addresses has three folding boxes** (only one is open at a time; it opens on *Your Stored Accounts*): **➕ Add New Wallet** (the address field plus the *Send-to only* and *2/2 multisig* check boxes), **📥 Import from Other Devices** and **Your Stored Accounts**. Import from Other Devices holds three entries: **Keystone \[QR\]** (§15), **Ledger devices \[USB\]** and **Wallet Inventario Hardware Signer \[USB\]**.

**Import from Ledger devices \[USB + BLE\].** Unlock the Ledger and open the **Solana** or **Ethereum** app, choose the chain, then tap **🔌 READ VIA USB** (plugged in) or **📶 READ VIA BLUETOOTH** (Nano X, Stax, Flex and other Ledgers with Bluetooth: Bluetooth on, device unlocked). Pick the device in the browser's own list. Tick the addresses you want and tap **ADD SELECTED**. Only public addresses are read, nothing is confirmed on the Ledger. Imported wallets are ordinary wallets with an **Ł** next to them in the list, only a reminder that they came from a Ledger (tap it for a note); they behave exactly like manually added ones. USB needs WebUSB and Bluetooth needs Web Bluetooth (Chrome / Edge on a computer, Chrome on Android); a button the browser cannot do is greyed out with a short note. Bitcoin is not read from a Ledger.

**Import from Wallet Inventario Hardware Signer \[USB\].** Load your Secret QR on the signer (it shows *Scan & Sign*), plug it in and tap **READ ADDRESS**. The Secret QR holds your seed phrase, so you get the signer's standard Solana (m/44'/501'/0') and EVM (m/44'/60'/0'/0/0) addresses to add (no Ł mark); for another path, set it as the address's Custom Derivation Path, and Bitcoin wallets are added with their descriptor (*Add New Wallet*).

**🔀 UTXO wallet (a new address for every payment).** Like a Bitcoin wallet, for Solana: every payer gets a fresh address, so the people you deal with each see one small address instead of your whole wallet. Under the QR pairing, Ledger, Hardware Signer and Vault-on-this-device entries in *Import from Other Devices* there is a **UTXO wallet** check box with a count (20 by default). **Ledger / Hardware Signer:** tick it, open the entry and read: the Wallet reads the next run of addresses from the device itself (and address #0, to know which UTXO wallet it is; these devices give no master fingerprint). **Keystone:** tick it under the QR pairing and scan the Keystone's Solana accounts; its m/44'/501'/i'/0' accounts are used (a Keystone exports a fixed set, so it cannot add more than it lists). **Vault on this device:** tick it and tap the Vault entry; the Wallet tells the pop-up where the run starts (it remembers which addresses it has) and the Vault shows one confirm screen. **Vault QR:** in the Vault open *Export accounts → UTXO addresses*, type the start index the Wallet shows, choose how many and scan its QR in *Pair with QR Signing Devices* (a Vault UTXO QR is recognised even without the box). The addresses are Solana m/44'/501'/i'/0'; one UTXO wallet per Secret QR, shown as the portfolio **UTXO+** plus the first 3 letters of address #0, where empty addresses are hidden. **Used means it has a transaction history**, like a Bitcoin wallet: after an import the addresses are checked in order (*Checking #i … (k of n)*, SKIP leaves it to the page), stopping after 20 unused in a row like a Bitcoin wallet's gap limit (the rest are checked when they come up). **Current and next** follow one rule: the **current** address is the *last used* one (the highest index that ever had a transaction) and the **next** (the receive QR, *Send to*, the change of a spend) is the first unused address *after* it; with a new Secret QR both are #0. When nothing holds funds the page shows the current address (e.g. *Below: #1, the last used address (empty now). Next to receive on: #2*). The UTXO page and the receive QR check the next addresses again before showing one, so an address used elsewhere (the same seed in another app) is skipped; tapping **SYNC** on the UTXO page asks the network again (no 2-minute pause), moves current and next if needed, then refreshes the balances. If the last address imported has been used, you are told to import more. Tap its name for the address to receive on: its QR code, its index (e.g. *Address #5 · 15 unused of 20 imported*), **NEW ADDRESS** (gives the next one; the old one is never offered again but stays watched), **◀ ▶** (browse every imported address, #0 included) and **📌 FIX** (makes the address shown your receive address, also in Send to / Bridge to, until you tap UNFIX or NEW ADDRESS, after which new addresses continue from the next index, since you chose that way; fixing a used one asks first, since its payments can be linked). Deleting the UTXO portfolio forgets the UTXO wallet entirely (nothing hidden is kept): importing it again starts from #0 and checks the history again and **IMPORT MORE** (you are warned when 5 or fewer are left; it uses the device the wallet came from). In *Send to* and *Bridge to* (to Solana) the UTXO wallet is listed as a recipient and fills in its next address. **Send SOL along** (send screen, SPL tokens, every Solana wallet; ticked by default when sending from a UTXO address, unticked otherwise and whenever the receiver already holds enough SOL): a new address that receives tokens holds no SOL, so it could not pass them on. With the box ticked the token transfer carries SOL for the receiver in the same transaction — rent for one token account plus one fee (as the network says now, so it follows the rent cuts), minus any SOL it already has. **Spending a UTXO address** (sending SOL or a token from it): with *Move everything else to my next address* ticked (the default), ONE transaction holds the payment and the change — the rest of the sent token and every ticked token go to your next fresh address, every emptied token account is closed (its rent goes along), and all remaining SOL follows, so the old address ends at 0. It is all or nothing: nothing can go through without the rest. Untick a token to leave it behind (e.g. spam; it stays with no SOL to move it). Frozen tokens and Token-2022 tokens with rules (transfer fees, hooks) are left with the reason. The node simulates the transaction before you sign it, so one that would fail is never signed (its error is explained in plain words). An optional small priority fee (shown in SOL) helps when the network is busy; the wallet reminds you of it when a send fails. This transaction is always v1 (up to 4096 bytes, about 15 to 20 tokens); beyond that it asks you to untick some. Stake accounts are not moved. The addresses are not added to your wallet list; each keeps its path, so the Vault signs it like any other. Honest limits: this is privacy from casual observers, not anonymity — anyone doing chain analysis can still link the addresses (for example through who funded them).

**Import from the Vault \[this device\].** Manage Stored Addresses → *Import from Other Devices* → **🛡️ IMPORT FROM THE VAULT \[THIS DEVICE\]**. The Vault opens in a pop-up on top of the wallet (the same pop-up as signing): scan its Secret QR, enter the passcode, tick the chains to share and tap **Send to the Wallet**. Only the **public** accounts come back (Solana, EVM, Bitcoin: the same list as the Vault's *Export accounts* QR), over https as an address, with no QR to show and no USB; they appear on the same list as a Keystone import, where you tick what to add (marked 🛡️). The seed, the keys and the passcode never leave the pop-up and are wiped. Like signing there, this is hot-wallet mode: this device is online. The pop-up checks its own signature first and will not open a Secret QR unless that check is green.

**Colours on signing screens.** **SCAN SIGNED QR RETURN** is bright yellow on every signing screen so it is not mistaken for the neighbouring buttons.

**Portfolio.** Several addresses and chains on one page: press and hold an address in *Your Stored Accounts* to start one. See [4b Portfolio view](chapter-04-managing-wallets.md#4b-portfolio-view-several-addresses-on-one-page) for the whole story.

Every saved wallet carries a tag in the list: **SOL**, **EVM** or **BTC · type**. Picking a wallet switches the whole app to that chain. Several saved wallets may belong to the same device or seed (for example five EVM addresses of one Keystone); they are separate wallets, each with its own name, network and history. 🔐 marks a Solana multisig wallet, **⚿** a Keystone-paired one, 📩 a Send-to only address. **Delete** only removes the entry from this browser — nothing on-chain or on your signer is affected — and also forgets its Keystone pairing and Bitcoin account data. **Clear all wallets** removes everything in the list.

## 4b. Portfolio view: several addresses on one page

A **portfolio** puts a number of your addresses, on any chain, on one page: the total of everything at the top, and below it one box per address and chain with the same rows (tokens with the stake accounts right under SOL, perps, Bitcoin) that the wallet's own page shows. It is a way of *looking* at your wallets together. It holds no keys and moves no money, and your wallets are never changed by it.

**Make one.** Open **Manage Wallets** and **press and hold** an address in *Your Stored Accounts*: every address gets a check box. Tick a Solana or Bitcoin address; for an EVM address tap its box and tick one or more chains (each chain becomes its own entry). With at least two entries ticked, **Create Portfolio** turns on: give it a name and it appears in the list. Addresses marked *Send to only* cannot be added, since they are not yours to watch.

**Open and switch.** Portfolios are listed first, above your wallets, in the name chooser on the home page and in *Your Stored Accounts*. The app reopens on the portfolio you left it on. Tap the name block at the top to see its details: a list of every entry, each linking to that wallet, and the same chooser to jump to another portfolio or wallet. The **pen** opens **Edit portfolio**: change the name, remove an address or a chain, add one of your saved addresses (an EVM address asks which chain), and drag an entry by its **⋮⋮** block to change the order it is shown in. Nothing changes until you press SAVE; CANCEL leaves it as it was, and a portfolio must keep at least one entry. The bin deletes the portfolio only; the wallets stay.

**Order of the list.** Portfolios are always above the wallets. In *Your Stored Accounts*, each portfolio and each wallet has a **⋮⋮** block on its left: drag it (or focus it and press ↑ ↓) to move that row. Wallets are kept in the order you set, which is also the order they were first imported if you never move them; the order is saved with your other settings and travels with Export / Import (§19).

**Tap a row, get its popup.** A token, a stake account, a perps position or a Bitcoin balance opens the same popup you get on that wallet's own page, right on top of the portfolio. The popup is built from the data the portfolio has already loaded, so it appears at once and the wallet is not opened behind it. Close it and you are back where you were. Under **Native Staking**, **Deactivate** or **Withdraw** on a stake account goes straight to its signing window, and **+ New stake** opens the stake popup for that address. Signing works exactly as in §13: the transaction is built the same way and goes to your signer as a QR.

**What gets refreshed, and when.** Opening and closing a popup reads nothing again. After you send or sign something, only the box that sent it is refreshed, plus any box whose address received it (send from A to B and only A and B update), and once more a few seconds later for the chain to catch up. **SYNC** re-reads every box. A box that failed to load shows a yellow warning: free public nodes slow down when a portfolio is large, so the app waits a moment and tries the failed boxes once more by itself. The **🔃** button next to a warning reads that one box again at any time. If the node itself is limiting requests, you get the "Solana RPC is busy" notice; setting your own RPC in Settings (§18) avoids this.

**Safety shield.** A portfolio popup uses the site-integrity result of the page it was opened from, so the shield turns green once, not for every popup. If the shield is red, transactions are blocked here exactly as they are everywhere else (§23).

**Backups.** Portfolios hold only public data (addresses, chain ids, names) and travel with Settings → Export / Import (`portfolios`, §19). Deleting an address also takes it out of your portfolios (a portfolio left with nothing is deleted), and **Clear All Wallets** deletes the portfolios too.

**Make one straight after an import.** When you import accounts from a device (Settings → *Import from Other Devices*: Ledger, the Hardware Signer, a Keystone or the Vault's export QR) and tap **Add**, a second page opens: **Group them into a portfolio?** It lists what you just imported — each Solana or Bitcoin address as one row, and each EVM address with **every EVM network** as its own row — with a check box on the left. The name is filled in for you: the first 3 characters of the Solana address, an underscore, then the first 4 of the EVM address without `0x` (for example `Gh9_f39F`); change it if you like. **CREATE** is grey until you have ticked at least 2 entries (the same address on two chains, such as Ethereum and Base, counts); **All** / **None** on an address ticks or clears all its chains. **SKIP** closes the page and creates nothing. The page only appears when at least 2 entries could be ticked, so importing a single Solana address skips it. It never changes the wallets themselves, and a portfolio made here is the same as one made in Manage Wallets (you can edit it with the pen).

**Drag a token to send or bridge it.** In a portfolio, **press and hold a token row** (with a mouse: press and move; on a phone: hold for about half a second, then move, so a normal swipe still scrolls) and drop it on **another box**. The row's own popup opens, already aimed at that box, and the receiver is **locked** so it cannot be mistyped. **Same network:** the normal *Transfer* window opens with *Send to* filled in and fixed; the amount starts at 0 and **MAX** works as usual. **Another network:** the bridges that really exist for that token between those two places are looked at; with exactly one, it opens straight away, with several you pick one first (for example ETH to Solana: Wormhole or Mayan). **USDC always uses Circle CCTP** and never asks. With Mayan, the token you receive is left editable and starts as the same token when the other side has it. The official ETH bridge can only deliver to the *same* address, so it is offered only when you drop on another network of the same address. If the target wallet holds none of that network's gas token and the Mayan add-on serves it, Mayan (gas-less) is chosen; otherwise the window warns that the target needs a little gas. If no direct route exists you get a message and nothing opens. When two steps can do it (for example SOL → HyperEVM: swap SOL to USDC on Solana with Jupiter, then bridge the USDC with Circle CCTP) the message lists them, worked out from the swaps and bridges this wallet really has; each step is its own transaction that you start and sign yourself, and the wallet never chains them. Staking accounts and HyperCore positions (perps, lending, vault, staked) cannot be dragged. A drag only fills in and locks the form: the usual confirmations and signing happen exactly as before.

**HyperEVM ⇄ HyperCore by drag.** On a HyperEVM wallet (its own page, or its box in a portfolio) drag a token row onto the **HyperCore** part to move it to HyperCore, or drag a **SPOT** entry of HyperCore onto a token row to move it back (§9b). The form opens already set to that direction and asset, locked, with the amount at 0.

---

## Worked examples

{% hint style="info" %}
**Example: Adding three wallets on the first visit**

*Made-up: Kai starts in a fresh browser.*

1. The **welcome page** offers Bitcoin, EVM and Solana. Kai taps **Solana** and scans the Vault’s address QR. The lookup finds an ordinary wallet and adds it as *Main-Sol* (renamed from its default of first 3 and last 2 characters).
2. Kai taps the wallet icon, opens **➕ Add New Wallet**, pastes `0x3f5a0c9e7d21b84a6f0e13c5d9b2a7468e1f0c2d`. It is all lowercase, so no checksum comparison is needed; had it mixed upper and lower case, the capitals would have to match EIP-55 or it would be refused as a probable typo.
3. The wallet adds it with the tag **EVM** and the network Kai used last (Ethereum). Tapping the network tag at the top switches to Base without leaving the wallet.
4. For Bitcoin Kai pastes the Vault’s descriptor `wpkh([a1b2c3d4/84'/0'/0']xpub…/<0;1>/*)`. A plain xpub would be refused, because it does not say which address type to use.
{% endhint %}

{% hint style="info" %}
**Example: Saving a friend as a contact**

A friend’s deposit address should show in the **Send to** list but never be opened as a wallet. In *Manage Stored Addresses*, tick **📩 Send-to only** *before* pressing ADD. It then appears with the 📩 mark, has no balances and nothing to sign. To turn the mark off later, delete and add it again.
{% endhint %}

{% hint style="warning" %}
**Warning: A new address asks “are you sure?”**

An address that has never received anything looks exactly like a mistyped one. The confirmation is not a formality: compare the address with the original, character by character at least at both ends, before you confirm.
{% endhint %}

## What each mark in the list means

| Mark | Meaning |
| --- | --- |
| SOL / EVM / BTC · type | the chain of that wallet; picking it switches the whole app to that chain |
| ⚿ | paired with a Keystone; tap to see the saved path and fingerprint |
| 🔐 | a Solana multisig (2/2) wallet |
| 📩 | send-to only: a contact, not a wallet |
| Ł | imported from a Ledger; only a reminder, behaves like any wallet |
| ⋮⋮ | drag handle (or focus it and press ↑ ↓) to change the order |

## Importing in bulk

In *Import from Other Devices* you will find Keystone \[QR\], Ledger devices \[USB\], Hardware Signer \[USB\] and **Vault \[this device\]** (the pop-up Vault, no QR or cable); the Vault’s export is read by the same QR screen as the Keystone’s. After you press ADD, a second page offers to **group the new accounts into a portfolio** (section 4b). Each Solana or Bitcoin address becomes one row; each EVM address becomes one row for every EVM network.

{% hint style="success" %}
**Tip: Deleting is local and safe**

Delete removes the entry from *this browser* only: nothing happens on-chain and nothing on your signer. It also forgets that wallet’s Keystone pairing and Bitcoin account data, and removes it from any portfolio (a portfolio left with nothing is deleted too). You can always add the address again.
{% endhint %}
