# 27. Lost something? Recovery cheat sheet

*Part IV · Settings, safety & reference*

{% hint style="info" %}
**At a glance**

- A decision tree for “I lost something”
- What can and cannot be recovered
- The recovery drill you should do once, calmly
- What to write down today
{% endhint %}

Because the wallet holds no keys, **most losses are about the signer’s secrets, not the wallet**. The wallet itself is always rebuildable from public addresses and an Export file. The only things that cannot be rebuilt are the seed phrase and, for a Vault or Hardware Signer, the Secret QR with its passcode.

## The details

- **Browser data cleared / new browser or phone:** the wallet only held public information. Open the app, use **Import from a JSON file** on the welcome page (or Settings → Import → FROM JSON FILE) with your last export. No file? Re-add the addresses (§4); the Vault shows each wallet's address or watch-only descriptor again when you unlock it.
- **Save a backup now:** Settings → Export → **TO JSON FILE**. It is named `WalletInvent.ar.io_yyyymmdd_HHMMSS.json`. It holds no keys and no passcode, but it lists your addresses and names, so keep it private.
- **Lost the Vault phone:** your coins are safe as long as you have the seed phrase (written down offline) or a **Secret QR** together with its passcode *and* the Vault's device fingerprint. Install the Vault on another spare phone, set the same fingerprint, and Import (§17).
- **Forgot the Vault passcode or fingerprint:** they cannot be recovered; restore from the written seed phrase and make a new Secret QR.
- **Forgot the wallet's own passcode (§21):** it only guards opening this app. Clear the site data for the wallet and import your JSON file again; no funds are affected.
- **Bridge started but not finished:** everything is on-chain. Use **Complete** in the receiving wallet, or **Resume a bridge** with the first-step hash (§10), or finish with the official Circle / Portal tools.
- **Sent to the wrong kind of address:** nothing in this app can reverse a transaction. Always use the small test amount first.

---

## What can be recovered from what

| You lost | You still have | Recovery |
| --- | --- | --- |
| this phone / browser (wallet) | an Export file | install, Import, set the passcode again; or re-add addresses from the signer |
| this phone / browser | no Export file | scan the signer’s address QR again; re-add wallets; layout and names are lost |
| the Vault phone | seed phrase on paper | create a new Vault, import the phrase, create a new Secret QR |
| the Vault phone | Secret QR printed **and** its passcode | import the Secret QR into a new Vault or a Hardware Signer |
| the passcode of the Secret QR | the seed phrase | re-create a Secret QR with a new passcode from the phrase |
| the seed phrase **and** the Secret QR / passcode | nothing | funds are unrecoverable: no one, including the publisher, can help |
| the pending bridge list | the hash of step 1 | **Resume a bridge** (chapter 10) |
| a hot key of a multisig | its Secret QR and passcode | load again; the multisig tag is in Export |

{% hint style="info" %}
**Example: A calm recovery drill (do it once, with a tiny balance)**

1. Create a throw-away wallet in the Vault with 12 words; write them on paper. Receive 0.01 SOL.
2. Wipe the Vault’s site data (or use a second phone). Restore from the paper words. Check that the **same address** appears.
3. Do the same with the wallet: Export, clear site data, Import; confirm names and layout return.
4. Only now trust the setup with real value. Update your notes with where each piece is stored.
{% endhint %}

{% hint style="success" %}
**Checklist: Write these down today, on paper, in separate places**

- Seed phrase (12 / 24 words), never as a photo.
- The Secret QR (printed) and, separately, its passcode and the device fingerprint.
- Which signer holds which wallet.
- The golden key address and the site address (chapter 28).
- Where the latest Export file is.
{% endhint %}

{% hint style="danger" %}
**Security: Do not “recover” through strangers**

Anyone offering to recover funds in exchange for your seed phrase, a Secret QR, or a screenshot is a thief. The publisher and the app will never ask for them.
{% endhint %}
