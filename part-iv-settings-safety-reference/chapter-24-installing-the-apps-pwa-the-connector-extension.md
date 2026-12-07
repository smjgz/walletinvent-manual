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

## Installing the apps

Wallet and Vault install separately (*Add to Home Screen* / *Install app*). On Android they open full screen; after an update, reinstall once to pick up manifest changes. The Vault works fully offline after its first load.
