# 13. Signing a transaction

*Part III · Signing*

{% hint style="info" %}
**At a glance**

- The signing screen piece by piece
- Animated QR, frame size and speed
- What 🔃 Refresh does and why it matters
- Signing by USB or Bluetooth instead of a QR
{% endhint %}

Every action in the app ends on the same screen: a QR code for your signer, a folded **Details** summary and a button to scan the answer. Learn this screen once and you know them all. The QR is an *animated* QR in the open BC-UR standard (the same family Keystone uses): large requests are cut into several frames that cycle on the screen.

## The details

Every send, swap, stake, bridge or website request ends in the same signing screen: a **QR code** for your signer, a folded **Details** summary, and a button to scan the answer. The QR is always an **animated QR** in the open BC-UR (Keystone) standard:

- **Wallet Inventario Vault / Hardware Signer** — Keystone's `sol-sign-request` container, used for Solana, EVM and Bitcoin alike: it carries the transaction *and* the derivation path (the Ledger default for the chain, or the Custom Derivation Path of the address, Settings → Dashboard). The signer derives the key for that one request from its Secret QR, so the same Secret QR serves every chain and path. Small requests are a single frame.
- **Keystone QR** — Keystone's own animated UR format: `sol-sign-request` for Solana, `eth-sign-request` for EVM (legacy, EIP-1559, personal messages, typed data) and `crypto-psbt` for Bitcoin. For a **paired** wallet (§15) it carries the exact derivation path and the Keystone's master fingerprint, which is what lets the device recognise the request as its own. **Paired EVM and Bitcoin wallets open on the Keystone QR automatically**; a Keystone wallet is signed with the Keystone QR only.

Animated QRs cycle through frames; the frame size and speed are in Settings → Animated QR (§18). Small requests are a single frame that simply repeats.

The **Details** block (tap to open) is a plain-language summary of what you are about to sign — recipient, amounts, token, network, fee, nonce / validator / swap route, Bitcoin change address — above the raw payload. Always compare it with what the signer shows.

**🔃 Refresh** (right of the Details button) rebuilds the same request with fresh data: a new blockhash on Solana (valid only about a minute; a swap also gets a fresh quote), a new nonce and fee on EVM, a fresh coin list on Bitcoin. Same recipient, amount and settings as before. Anything you already signed for the old request no longer applies — the app refuses a Keystone answer that belongs to an earlier request — so sign the refreshed QR instead.

**🔌 Sign via USB or 📶 Bluetooth (instead of the QR).** Under the QR, the signing dialog has two buttons side by side: **SIGN VIA USB** and **SIGN VIA BLUETOOTH**. **USB:** plug in your **Inventario Hardware Signer** (§17) or a **Ledger** and tap the button — there is nothing to choose: the wallet uses whichever is plugged in (for Bitcoin and multisig only the Hardware Signer can sign). **Bluetooth is for Ledger devices only** (Nano X, Stax, Flex and other Ledgers with Bluetooth; the Inventario Hardware Signer stays USB-only): unlock the Ledger, switch its Bluetooth on, tap the button and choose the Ledger in the browser's Bluetooth list. Both links use Ledger's standard protocol, so the same Ledger apps, the same checks and the same on-device confirmation apply. The first time, your browser shows its own device list. Then confirm on the device. The answer comes back by itself and is submitted exactly as if you had scanned its QR; there is nothing to scan. Tap the button again (it reads **CANCEL USB** / **CANCEL BLUETOOTH** while it waits) to stop.

**📱 Sign via Seeker Vault (Solana Seeker phone).** Solana wallets imported with **Manage Stored Addresses → Import from Seeker Vault** (they carry a **📱** mark) get a purple **SIGN VIA SEEKER VAULT** button in its own row above SCAN SIGNED QR RETURN; other wallets do not show it. Open the wallet in Chrome on the Seeker and tap it: your wallet app opens through the standard **Mobile Wallet Adapter** (Seed Vault Wallet, or Phantom, Solflare …). If several wallet apps can answer, Android lets you choose; after one has worked it is opened directly every time (*choose another* in the import screen resets this). Approve in the wallet app and the answer comes back by itself. The wallet app only **signs** (it never sends): the wallet uses its answer only when it is for this address, the transaction is byte-for-byte the one on this screen, and the signature checks out; otherwise it shows why and sends nothing. Solana only, v0 transactions (the default); 2/2 multisig, EVM and Bitcoin use the other signers. **Which wallet app:** the add-on only accepts a wallet app that signs the transaction exactly as built. **Backpack** does, and works. **Phantom** adds its own priority-fee instructions before signing, so its answer is refused (nothing is sent). **Seed Vault Wallet** currently blocks this site with its own site check (review requested). If a wallet app is refused, pick another one in Android's list (or clear the "Always" default under that app in Android Settings → Apps → Open by default). The 📱 mark never limits who may sign: the QR, Vault, Hardware Signer and Ledger still work for the same address.

- **Which devices / chains.** The Inventario Hardware Signer does everything the QR does over USB: Solana, EVM, Bitcoin and 2/2 multisig. A Ledger (over USB or Bluetooth) signs Solana and EVM (transactions and personal messages) for an ordinary wallet; it does not take Bitcoin, multisig co-signing or EVM typed data here — use the QR (or the Inventario Hardware Signer) for those. Open the right app on the Ledger first (Solana or Ethereum) and, for Solana transactions with token/DeFi instructions, switch **Blind signing** on in that app's settings.
- **Checks.** With a Ledger the wallet first asks it for its address and refuses unless it is **this wallet's** key; the signature is checked again before anything is sent. The screen of the device (Ledger or Hardware Signer) shows what you sign — read it there.
- **Which browsers.** USB signing uses **WebUSB** and Bluetooth signing uses **Web Bluetooth**: both work in Chrome and Edge on a computer and in Chrome on Android (USB needs a USB-C cable / OTG adapter; Bluetooth needs Bluetooth, and on Android Location, switched on). **iPhone / iPad (every browser), Safari and Firefox support neither**, so both buttons are shown greyed out with a small note — use the QR code there. The page must be opened over https. A Ledger talks to one app at a time over Bluetooth: close Ledger Live or any other app connected to it first.
- **Privacy.** Only the unsigned request and the signature cross the cable, the same data as the two QR codes. The wallet still never sees a key.

---

## Anatomy of the signing screen

| Part | What it is | What you do |
| --- | --- | --- |
| QR code | the unsigned request, animated if large | point the signer’s camera at it; keep it steady until the signer says it has it all |
| Details | plain-language summary above the raw payload | compare with the signer’s own screen |
| 🔃 Refresh | rebuilds the same request with fresh data | use when signing took long, or after an error that says so |
| 🔌 SIGN VIA USB | sends the request over the cable | plug the Hardware Signer or Ledger in first |
| 📶 SIGN VIA BLUETOOTH | Ledger only | unlock the Ledger, Bluetooth on |
| 📱 SIGN VIA SEEKER VAULT | Seeker-imported Solana wallets only (📱 mark) | open the wallet in Chrome on the Seeker, approve in the wallet app |
| 📷 SCAN SIGNED QR RETURN | reads the signer’s answer | the yellow button, on every signing screen |
| 📂 LOAD FROM QR CODE IMAGE | read a photo of a single-frame answer | when the camera is not available |

## What Refresh rebuilds

| Chain | Fresh item after Refresh |
| --- | --- |
| Solana | new blockhash (valid about a minute); a swap also gets a new quote |
| EVM | new nonce and fee |
| Bitcoin | a fresh coin list |

Recipient, amount and settings stay the same. Anything you already signed for the *old* request no longer applies, and the app refuses a Keystone answer that belongs to an earlier request.

{% hint style="info" %}
**Example: Reading a signer’s screen correctly**

You asked to send 25 USDC to `5cNy…9Ejk`. The signer shows:

```
Send token  USDC
Amount      25.00
To          5cNyAq2f…QhWi9Ejk
Fee         0.000005 SOL
```

Check four things: the **token** (USDC, not a look-alike), the **amount** (25, not 250), the **start and end** of the address, and that no extra line appears that you did not expect. If the signer shows something the Details block does not, **do not sign**: the wallet could be wrong or tampered with; the signer’s own screen is the one to trust.
{% endhint %}

## Frames, speed and size

Settings → Animated QR sets the QR version (5 to 20, default 10) and the frame interval. A bigger version means fewer frames but a denser picture; a QR that fits in one frame simply repeats. If the camera will not scan cleanly, increase the interval, add light, or move back a little.

{% hint style="success" %}
**Tip: Which wallet app for SIGN VIA SEEKER VAULT**

Only a wallet app that signs the transaction exactly as built is accepted. Backpack works. Phantom adds its own priority-fee instructions, so its answer is refused and nothing is sent. Seed Vault Wallet currently blocks this site with its own site check (review requested). Pick another wallet app in Android's list, or clear an "Always" default in Android Settings → Apps → Open by default.
{% endhint %}

{% hint style="success" %}
**Tip: Which browsers can do USB and Bluetooth**

USB uses WebUSB and Bluetooth uses Web Bluetooth: Chrome and Edge on a computer, and Chrome on Android (USB needs a USB-C cable or OTG adapter; on Android, Bluetooth also needs Location on). iPhone and iPad (every browser), Safari and Firefox support neither, so the buttons show greyed out with a note. QR signing works everywhere with a camera.
{% endhint %}
