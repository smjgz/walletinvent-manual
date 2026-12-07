# 15. Keystone: pairing & signing (Solana, EVM, Bitcoin)

*Part III · Signing*

{% hint style="info" %}
**At a glance**

- Pairing a Keystone for Solana, EVM and Bitcoin
- What pairing teaches the wallet and why it matters
- Choosing MetaMask or Ledger Live layouts
- Signing, limits and what a Keystone cannot do here
{% endhint %}

**Pairing** tells the wallet which Keystone (its *master fingerprint*) and which derivation path stand behind each address. Without it the wallet would have to guess, and a guess can produce a request the Keystone refuses as “not belonging to this wallet”. Pairing reads **public keys only**; a QR that contains a private key is refused.

![Figure 14. Pairing a Keystone in three steps.](../images/pair.png)

*Figure 14. Pairing a Keystone in three steps.*

## The details

A Keystone can sign for all three chains here. **Pairing** teaches the wallet which Keystone (its *master fingerprint*) and which *derivation path* stand behind each address, so requests are built correctly instead of guessing; it reads **public keys only** — nothing secret ever leaves the Keystone, and a QR that contains a private key is refused. Use the Animated QR testing page to verify the details.

**How to pair.** Manage Stored Addresses → **📥 Import from Other Devices** → **🔗 PAIR WITH QR SIGNING DEVICES \[QR\]** → **START SCAN** (or paste the QR's `ur:…` text under "No camera?"). On the Keystone open **Connect Software Wallet** and pick the entry you need, one export per chain:

- **Ethereum / EVM** — choose **MetaMask** (the standard layout, the default here): the Keystone exports one account key at `m/44'/60'/0'` and the wallet works out the addresses `/0/0`, `/0/1`, … itself. The first five are listed; **SHOW 5 MORE ADDRESSES** goes on. Or choose **Ledger Live**: ten accounts, one address each at `m/44'/60'/N'/0/0`. A **Ledger Legacy** export (`m/44'/60'/0'/N`) is understood too. All three work on every EVM network.
- **Bitcoin** — choose a Bitcoin wallet entry (for example BlueWallet, Sparrow or Nunchuk). The export holds one account per address type that your Keystone firmware offers: **Native SegWit** (`m/84'`, pre-ticked), Nested SegWit (`m/49'`), Legacy (`m/44'`) and Taproot (`m/86'`). Each ticked account becomes one Bitcoin wallet, stored as a descriptor exactly like the Vault's.
- **Solana** — choose **Solflare** (or any Solana wallet entry). Every account in the export is listed with its path (for example `m/44'/501'/1'/0'`); tick the ones you want.

**From your Vault (one scan).** A Wallet Inventario Vault (or Hardware Signer: double-click on its ready page, or tap “Pair with app”) writes the same kind of export as a Keystone, so the same screen reads it: unlock the Vault, tap **📤 Export accounts to the Wallet (animated QR)**, choose the chains, and scan its animated QR here. One scan lists its Solana accounts (`m/44'/501'/N'` and `m/44'/501'/N'/0'`, five each), its EVM account key plus four Ledger-Live accounts, and its four Bitcoin account types. The usual per-address display in the Vault still works, and so does the USB import from a Hardware Signer. Wallets scanned in from a Vault get the 🛡️ mark (a USB import from the Hardware Signer gets 🔒); they sign with the Vault, which reads the same request QR a Keystone would.

**Several addresses and several paths.** Tick as many entries as you like and press **ADD SELECTED TO MY WALLETS**. Scan another export from the same Keystone (another chain, or the other layout) any time. Every address is its own wallet, tagged with the Keystone's master fingerprint and its own path — several wallets sharing one fingerprint is expected. They get a short default name such as `KS e918 0/3` (rename with ✏️). The list at the bottom of the pairing screen groups the paired wallets by fingerprint; **UNPAIR** forgets a tag but keeps the wallet. For an address you already know the path of, **Add one address by hand** takes the address, its derivation path and the 8-hex master fingerprint (Solana and EVM; Bitcoin accounts come from the scan or from Manage Wallets). Tapping ℹ️ next to a wallet shows its saved path and fingerprint. Pairings are part of Export / Import (§19).

**Signing.** Open a paired wallet's request and the Keystone QR is shown (§13): scan it on the Keystone, check the details on its screen, approve, then scan the animated QR it shows back (§14).

- **EVM**: legacy, EIP-1559 (type 2) transactions, personal messages (`personal_sign`) and EIP-712 typed data are supported (the Keystone does not sign other transaction types). The answer is checked to come from the wallet's own address.
- **Bitcoin**: the Keystone signs the PSBT and returns it; the wallet takes the signatures out, verifies them and builds the final transaction itself.
- **Solana**: as before, including the path and fingerprint of the paired account.

**Limits.** A Keystone cannot co-sign a Solana 2/2 multisig wallet (§16), and an EVM wallet has no multisig (a Bitcoin 2/2 multisig is in §16). If the Keystone refuses a request or its answer is rejected, see §25.

---

## Pairing step by step

{% hint style="info" %}
**Example: Pairing a Keystone for Ethereum and Bitcoin**

1. In the wallet: *Manage Stored Addresses → 📥 Import from Other Devices → 🔗 PAIR WITH QR SIGNING DEVICES → START SCAN* (or paste the `ur:…` text under “No camera?”).
2. On the Keystone open **Connect Software Wallet**. For Ethereum choose **MetaMask** (the standard layout, the default here): the Keystone exports one account key at m/44'/60'/0' and the wallet works out addresses /0/0, /0/1, … itself. The first five are listed; **SHOW 5 MORE ADDRESSES** goes on. (Alternatively **Ledger Live**: ten accounts, one address each at m/44'/60'/N'/0/0.)
3. Scan the animated QR. Tick the addresses you want and press **ADD SELECTED TO MY WALLETS**.
4. Repeat for Bitcoin: choose a Bitcoin wallet entry such as BlueWallet, Sparrow or Nunchuk. The export holds one account per address type your firmware offers: Native SegWit (m/84', pre-ticked), Nested SegWit (m/49'), Legacy (m/44') and Taproot (m/86'). Each ticked account becomes one wallet, stored as a descriptor exactly like the Vault’s.
5. For Solana choose **Solflare** (or any Solana wallet entry). Every account in the export is listed with its path, for example m/44'/501'/1'/0'; tick the ones you want.
{% endhint %}

Every address becomes **its own wallet**, tagged with the Keystone’s master fingerprint and its own path: several wallets sharing one fingerprint is expected.

## Signing with a paired wallet

Open a paired wallet’s request and the **Keystone QR** is shown automatically (EVM and Bitcoin wallets open on it; a Keystone wallet is signed with the Keystone QR only). Scan it on the Keystone, check the details on *its* screen, approve, then scan the animated QR it shows back.

| Chain | Request type | Notes |
| --- | --- | --- |
| Solana | sol-sign-request | carries path and fingerprint of the paired account |
| EVM | eth-sign-request | legacy and EIP-1559 transactions, personal\_sign and EIP-712 typed data; no other transaction types |
| Bitcoin | crypto-psbt | the wallet takes the signatures out, verifies them and builds the final transaction itself |

{% hint style="warning" %}
**Warning: Limits**

A Keystone cannot co-sign a Solana or Bitcoin 2/2 multisig (chapter 16), and an EVM wallet has no multisig. Hyperliquid orders are not a request type these devices are given here; use the Vault or Hardware Signer for trading.
{% endhint %}

{% hint style="success" %}
**Tip: Your Vault can export too**

A Vault (or Hardware Signer: double-click on its ready page, or tap *Pair with app*) writes the same kind of export. Unlock it, tap **📤 Export accounts to the Wallet**, choose the chains and scan its animated QR in the same pairing screen: one scan lists its Solana accounts, EVM addresses and Bitcoin accounts. On the same device, **🛡️ Import from the Vault \[this device\]** does it through the pop-up with no QR (chapter 17). For the **UTXO wallet** (a new address for every payment) use the Vault's *Export accounts → UTXO addresses* with the start index the Wallet shows; that QR is filed into the UTXO wallet by itself.
{% endhint %}
