# 24. Installing the apps (PWA) & the Connector extension

*Part IV · Settings, safety & reference*

{% hint style="info" %}
**At a glance**

- Installing the Wallet and the Vault as apps
- The Connector extension for DeFi sites
- Inventario-Solana and Inventario-EVM names
- The wallet window, the chooser and the window time
{% endhint %}

The **Connector** is a Chrome extension that lets DeFi websites (Jupiter, Uniswap and others) talk to your watch-only wallet as if it were a browser wallet. It only *passes requests*: approval happens in the wallet window and the signature comes from your signer.

## The details

- **Wallet** and **Vault** install separately (Add to Home Screen / Install app). On Android they open full screen; after an update, reinstall once to pick up manifest changes.
- The **Wallet Inventario Connector** extension lets Jupiter and EVM dApps talk to this wallet. Its version in chrome://extensions is the build stamp (`built.utc…`), the same as the site's.
- **Developer mode (Solana devnet).** For testing your own site on Solana devnet: *Settings → Networks*, tick the small **dev mode** box beside the Solana RPC box. Solana then uses api.devnet.solana.com (your own RPC comes back when you turn it off), an orange **DEV MODE · DEVNET** frame is shown while a Solana wallet is on screen, and the Connector offers solana:devnet only. Requests are signed exactly as the site sent them; a site asking for the other network, or a node whose network cannot be confirmed, is refused. EVM and Bitcoin are not affected. It stays on until you turn it off. Needs the Connector from this release or later (an older one stays mainnet-only).
- **Names you will see.** The Connector presents itself to websites as **Inventario-Solana** (in Solana wallet lists) and **Inventario-EVM** (in the EVM browser-wallet chooser), so you can tell at a glance which kind of wallet a site is connecting to. A site that remembered the old name may ask you to pick it again.
- **Using it.** On a DeFi site choose **Connect wallet → Inventario-Solana** or the **Inventario-EVM** entry. The wallet opens in its own window along the right edge of your browser (as tall as the browser window, so it sits beside the site; you can move or resize it) and asks you to approve; the next requests reuse that window and it closes itself after the time you set; signing still goes through your signer's QR. The first button of this help page has the install steps and the download.
- **Safe by design.** If a site's tab closes, its waiting requests are cancelled; a wallet window that does not answer is re-opened; asking for an EVM account while a Solana wallet is open (or the reverse) opens a **chooser** with your saved wallets of the right kind. Sites can switch network, but unknown networks must first be added in Settings → Networks.
- **Window time.** The time set in Settings → Chrome extension counts from your *last activity* in the wallet window (taps, typing, scrolling, and the wait for Circle or Wormhole), not from when it opened, so a window you are using is never closed under you. After a request it stays open that long so the passcode is not asked for every request; closing it locks the wallet again.

---

## Using a DeFi site with the Connector

{% hint style="info" %}
**Example: A swap on a DeFi website**

1. Install the extension (see the Help page button *Install as a Chrome extension*; it is a zip that you load in developer mode, and its version in chrome://extensions is the build stamp `built.utc…`).
2. On the site choose **Connect wallet → Inventario-Solana** (or **Inventario-EVM** in the EVM chooser).
3. The wallet opens in its own window along the right edge of the browser and asks you to approve the connection.
4. On the site start a swap. The request arrives in the wallet window as a normal signing screen: QR, Details, scan back.
5. After the request the wallet window stays open for the time you set (*Settings → Chrome extension*), counted from your last activity.
{% endhint %}

{% hint style="info" %}
**Note: Safe by design**

If a site’s tab closes, its waiting requests are cancelled. A wallet window that does not answer is re-opened. Asking for an EVM account while a Solana wallet is open (or the reverse) opens a **chooser** with your saved wallets of the right kind. Sites can switch network, but unknown networks must first be added in Settings → Networks.
{% endhint %}

## Developer mode: Solana devnet

For developers testing their own site on Solana **devnet**. It is off unless you turn it on, and it changes nothing else.

{% hint style="info" %}
**Example: Testing a devnet site**

1. *Settings → Networks*: tick the small **dev mode** box beside the Solana RPC box and confirm (*For testing with devnet funds only*). The page reloads.
2. Solana now uses **api.devnet.solana.com**. Your own Solana RPC stays saved and comes back when you turn it off.
3. While a Solana wallet is on screen, an orange frame with **DEV MODE · DEVNET** is shown round every screen, and the tab title starts with \[DEV\].
4. On your test site the Connector now offers **solana:devnet** only. Its requests show **DEVNET** in the review and next to the signing QR, and are signed exactly as the site sent them: only your signature is added.
5. Untick **dev mode** to turn it off. Everything is back to mainnet.
{% endhint %}

{% hint style="info" %}
**Note: Safe by design**

The network is read from the node itself (its genesis hash), never from its address, and checked again before every request. A site asking for the other network, or not saying which, is refused, and so is every request when the node’s network cannot be confirmed. EVM and Bitcoin wallets are not affected, and nothing ever falls back to mainnet. The Vault and the Hardware Signer cannot see the network: read **DEVNET** on the wallet’s screen.
{% endhint %}

## Options on SolanaInvent.ar.io

**Trade options on SolanaInvent.ar.io** is the last entry of the **SOL** popup of a Solana wallet (not shown for a 2/2 multisig wallet). It opens the options page inside the wallet and connects the address you are looking at. You approve every transaction here, as with any other site. In dev mode it uses devnet test money.

{% hint style="info" %}
**Note: What the wallet checks**

Every transaction is read in full before anything else happens: one that does something the options page never needs (a token transfer, an approval, a change of owner, another program, a second signer, a high fee) is refused before any review or signer. The rest goes through the same review and the same signers as a site request from the Connector, and is signed exactly as the page sent it; the page sends it to the network itself. Its contract is on devnet until it has been audited, so on mainnet the page offers to switch: the wallet asks *Turn on dev mode and use devnet?*, and only on yes turns on dev mode (as in Settings) and starts again on devnet, with the page reconnecting to the same address. On no, nothing changes. Buying and selling options goes through a second contract, the order book: placing, filling or cancelling an order is read the same way, a fill shows the worst price you accept (it fills at that price or better), and a site fee above 1% is refused. Tokens of the newer kind (Token-2022, such as tokenised stocks) work too; the approval then shows a warning, because their issuer may be able to stop transfers or take tokens back. If someone's usual token account is broken, the page may ask you to pay for a new one (at most 0.003 SOL), and the approval names who it is for. Orders work on devnet; on a network where the wallet knows no order book (mainnet, for now), orders are refused with a plain message and everything else works. The phone's back button or ✕ closes the page.
{% endhint %}

## Installing the apps

Wallet and Vault install separately (*Add to Home Screen* / *Install app*). On Android they open full screen; after an update, reinstall once to pick up manifest changes. The Vault works fully offline after its first load.
