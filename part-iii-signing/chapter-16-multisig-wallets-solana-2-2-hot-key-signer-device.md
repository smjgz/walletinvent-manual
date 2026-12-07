# 16. Multisig wallets (Solana 2/2: hot key + signer device)

*Part III · Signing*

{% hint style="info" %}
**At a glance**

- What a 2/2 multisig is and why you might want one
- Deriving the multisig address from two public keys
- Loading the hot key safely
- Signing and co-signing, step by step
{% endhint %}

A **2/2 multisig** needs *two keys* to spend: here, a **hot key** loaded into the page and a **cold key** inside your signer. The wallet combines the two halves into one ordinary Solana signature, so on-chain the address looks like any other. The benefit: even if the hot key in the browser were stolen, it cannot spend alone.

![Figure 15. A 2/2 multisig: two keys, one ordinary signature.](../images/multisig.png)

*Figure 15. A 2/2 multisig: two keys, one ordinary signature.*

## The details

A multisig wallet needs **two keys** to spend: a **hot key** loaded into this browser, and a **cold key** that stays inside your signer (the Wallet Inventario Hardware Signer or the Wallet Inventario Vault). Together they produce one ordinary Solana signature, so the wallet looks like any other address on-chain. Day to day it feels like before — you load the hot key once at the start, then sign each transaction on the signer as usual.

**Setting one up**

- Get the public key of your signer device and of the hot key (the hot key's public key is shown when you load it).
- **Settings → Multisig (2/2) → 🧮 DERIVE MULTISIG PUBKEY**: enter the two public keys, then **➕ ADD TO MY WALLETS**. The wallet is added with a 🔐 tag. (Or, in **Manage Wallets**, tick "This is a 2/2 multisig wallet" and either enter the two keys, or leave them empty and just scan/paste the wallet address, which suits a wallet you used before. In that case the app asks for the signer's public key the first time you sign, checks it against the address, and saves it.)
- A brand-new multisig address has never received SOL, so the address check will ask you to confirm it — that is expected. Fund it by sending SOL to that address.

**Loading the hot key** — **Settings → Multisig (2/2) → 🔑 LOAD HOT KEY**: scan (or paste) the encrypted **Secret QR** (made by the Vault, the Hardware Signer or `generate_secretqr.py`), pick the chain (Solana, Bitcoin or Bitcoin testnet), enter its **passcode**, and the **fingerprint** (the device ID of your signer or Vault; required, it is part of the encryption key). The key is derived from the seed phrase at the Ledger-style default (Solana `m/44'/501'/0'`, or a path you type; Bitcoin multisig `m/48'/0'/0'/2'`) — two Secret QRs give a new multisig wallet. The key is decrypted here and kept **in memory only**: never saved, never exported, and gone when the tab is closed or reloaded (switching wallets or Save & Reload also reloads the page, so load it again afterwards). Only one hot key can be loaded; loading another replaces it. If you sign for a multisig wallet and none is loaded, the app asks for it right then. A Secret QR protected by a **passkey** (it starts with **00** = Google or **01** = Apple) hides the passcode row and shows **🔑 UNLOCK WITH PASSKEY** (or press LOAD KEY): the device asks for the passkey. It opens only on the site address where its passkey was made (the Vault's, not the Wallet's), so load such a QR in the Vault.

**Signing** — create a transaction as usual. The QR now carries a 2/2 co-signing request. Scan it with the signer device; the signer replies with a QR. Tap **📷 SCAN SIGNED QR RETURN** and scan that reply (an animated QR). The app adds the hot key's half, checks the combined signature, and broadcasts it. 🔃 Refresh works as usual and creates a new request.

**Good to know**

- This needs the Wallet Inventario Hardware Signer, or the Wallet Inventario Vault (§17); a Keystone cannot co-sign a 2/2 wallet. Normal (non-multisig) wallets work with both, exactly as before.
- If the signer's reply does not belong to the transaction on screen or to this wallet's signer key, it is rejected before anything is sent.
- Multisig tags (public keys only) are part of Export/Import Settings so the wallet keeps its tag on another device. The hot key is never exported — load it there from the Secret QR again.
- The hot key lives in a web page's memory, which is weaker protection than the signer device. Keep the amount you hold in a 2/2 wallet in line with that, and close the tab when you are done.

**Bitcoin 2/2 multisig (P2WSH).** The same idea for Bitcoin, with one hot key and one signer key. Both are keys derived from a Secret QR at the standard multisig path `m/48'/0'/0'/2'` (in the Vault: Show an address → Bitcoin → 2-of-2 multisig key). **1)** Load the hot key: **Settings → Multisig (2/2) → 🔑 LOAD HOT KEY** with its Secret QR and passcode (chain: Bitcoin) (memory only, like the Solana one). **2)** **🧮 DERIVE**, kind **Bitcoin 2-of-2**: tap USE HOT KEY for key 1, paste the signer's public descriptor (the Vault's watch-only account QR text) as key 2, then ➕ ADD TO MY WALLETS. **3)** Send as usual. The wallet signs its half and shows one QR; the signer reviews it as "2/2 MULTISIG CO-SIGN", signs, and you scan its answer back. One round only; neither key alone can spend. The receive addresses start with `bc1q` (a longer address than a normal one). Back up both keys separately: losing either one means the coins cannot be spent.

**Only MuSig.** Every multisig key is simply a key from a Secret QR (entropy + passphrase), so any two Secret QRs make a new MuSig wallet.

---

## Setting up a Solana 2/2

{% hint style="info" %}
**Example: A multisig with a Vault and a hot key**

1. Get the signer’s **public key** from the Vault, and load the hot key (its public key is shown when you load it).
2. *Settings → Multisig (2/2) → 🧮 DERIVE MULTISIG PUBKEY*: enter both public keys, then **➕ ADD TO MY WALLETS**. The wallet appears with a 🔐 tag. (Alternatively in Manage Wallets tick *This is a 2/2 multisig wallet* and either enter the keys or leave them empty and scan or paste the wallet address, which suits a wallet you used before.)
3. A brand-new multisig address has never received SOL, so the address check asks you to confirm: expected. Fund it by sending SOL to that address; start with a small amount.
4. *Settings → Multisig (2/2) → 🔑 LOAD HOT KEY*: scan or paste the encrypted Secret QR, pick the chain, enter its passcode and the fingerprint (the device ID of your signer or Vault; required, it is part of the encryption key).
5. Create a transaction as usual. The QR now carries a **2/2 co-signing request**. Scan it with the signer, then press **📷 SCAN SIGNED QR RETURN** and scan the signer’s reply. The wallet adds the hot key’s half, checks the combined signature and broadcasts.
{% endhint %}

{% hint style="danger" %}
**Security: The hot key is the weak link**

The hot key lives in a web page’s memory, which is weaker protection than a signer device. Keep the amount in a 2/2 wallet in line with that, and close the tab when you are done. The hot key is **never exported**: load it again from its Secret QR on another device. Multisig *tags* (public keys only) are part of Export / Import.
{% endhint %}

## Bitcoin 2/2 (P2WSH)

The same idea with one hot key and one signer key, both derived from a Secret QR at the standard multisig path **m/48'/0'/0'/2'**. In the Vault: *Show an address → Bitcoin → 2-of-2 multisig key*. Load the hot key (*chain: Bitcoin*), derive the multisig address from the two public keys, add it, and sign as for any Bitcoin transaction: the signer co-signs, the wallet adds the second signature and verifies both before broadcasting.

{% hint style="info" %}
**Note: Only MuSig, in effect**

Every multisig key is simply a key from a Secret QR (entropy plus passphrase), so *any two Secret QRs* make a new two-of-two wallet.
{% endhint %}

## If something is rejected

If the signer’s reply does not belong to the transaction on screen, or to this wallet’s signer key, it is rejected before anything is sent. Refresh creates a new request, and the old answer is then obsolete.
