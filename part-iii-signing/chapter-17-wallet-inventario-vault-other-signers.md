# 17. Wallet Inventario Vault & other signers

*Part III · Signing*

{% hint style="info" %}
**At a glance**

- The Vault: an offline signer on a spare phone
- Creating or importing a wallet and the Secret QR
- The Hardware Signer and signing over USB
- Rules that keep a phone-based signer safe
{% endhint %}

The **Wallet Inventario Vault** is the software twin of the hardware signer: same Secret QR, same passcode and device fingerprint, same QR-in / QR-out flow. It signs **Solana, EVM and Bitcoin**, and co-signs 2/2 multisig. It installs as its own app and, after the first load, works completely offline.

![Figure 16. Who knows what.](../images/trust.png)

*Figure 16. Who knows what.*

## The details

No hardware signer? **Wallet Inventario** (this wallet) and **Wallet Inventario Vault** are two halves of one suite: this wallet is **watch-only** and builds the transaction; the Vault holds the key and signs it. The Vault is the software twin of the hardware signer — same Secret QR, same passcode and device fingerprint, same QR-in / QR-out flow, same 2/2 multisig co-signing — so you can use a **spare phone that stays offline** instead of dedicated hardware.

[🔐 Open the Vault (new tab)](https://vault_walletinvent.ar.io/)

Open it at [vault\_walletinvent.ar.io](https://vault_walletinvent.ar.io/). It installs as its own app (**Add to Home Screen** / **Install app**), separately from this wallet, and after the first load it works completely offline — turn on airplane mode and keep it that way.

- Use this wallet on your everyday phone or computer; use the Vault on the spare, offline phone. They normally only exchange QR codes — never a network connection (the one exception is the emergency same-device mode described below, which is a hot-wallet mode).
- The Vault can import a seed phrase or create a brand-new wallet; it gives you one encrypted Secret QR (seed phrase + passphrase) that this wallet's Multisig helper and the hardware signer understand too. The chain and derivation path are not chosen there: they come with each transaction.
- **Typing without the keyboard.** In the Vault, the *Enter your entropy* box and the *xyz() formula tester* have a thin bar along their bottom edge: **Input Text By QR Scan 📷**. It reads a QR with the camera and inserts the text **at the cursor** (it never replaces what is there), so the phone's keyboard, with its suggestions and history, never sees what you enter.
- A phone is not a hardware wallet: keep the Vault phone offline, screen-locked, and without cloud backups of screenshots.

- **One suite, three chains.** The Vault signs Solana, EVM and Bitcoin. Create a wallet or import a 12 / 24-word phrase (typed with the Vault's own on-screen word keypad, so the phone's keyboard never sees it), choose the chain, and show the wallet its address (Solana / EVM) or its watch-only descriptor (Bitcoin) as a QR.
- **Wallet Inventario Hardware Signer** (dedicated signer hardware, touch and non-touch builds): the same flows on dedicated hardware — Solana, EVM and Bitcoin, the same Secret QR, passcode and device fingerprint.
- **Keystone** is a third option for all three chains (§15), and can sit next to the Vault: different wallets, different signers.

- **Hardware Signer over USB.** On its **Scan & Sign** page (key already loaded; loading the Secret QR is still by QR) the signer also listens on its USB-C cable. Plug it into the computer or Android phone, tap **SIGN VIA USB** in the wallet, and the transaction appears on the signer for review exactly as after a QR scan; press Sign on the device and the answer returns by itself. It speaks **Ledger's USB packet format**: with a Solana key it answers the Ledger Solana app's commands, with an EVM key the Ledger Ethereum app's, and for everything else (Bitcoin, multisig) one extra command of its own carrying the same sign-request as the animated QR. It identifies itself with Espressif's USB id, *not* Ledger's, so apps that only list real Ledgers will not offer it.
- **Flashing note.** The firmware's USB stack takes over the board's native USB port. To flash again, put the board in download mode (hold BOOT while pressing reset / plugging in) if the automatic reset no longer works. The USB link is only active on the Scan & Sign page; with no key loaded the signer answers "locked" and refuses requests.

**📲 iPhone / iPad: the Vault's fingerprint.** iOS forgets the storage of a Vault page opened from the Wallet, so the Vault could not keep its own fingerprint there. On an iPhone or iPad the **Wallet** keeps it instead: set it once in **Settings → Vault fingerprint**. The pop-up signer, the **Open the Vault** link and the help button all use that one fingerprint, and it cannot be changed inside the Vault. If it is not set, the Wallet asks for it before it opens the Vault. On the way it is encrypted (an extra layer on top of https): it is never in the clear in an address or history, and a copied link stops working after two minutes or on another site. The Vault is always **vault\_walletinvent.ar.io**, on every device. A Vault app on the Home Screen keeps its own fingerprint.

**Emergency mode: sign with the Vault on this same device.** In the signing window, **tap the QR card** (its bottom bar says *Tap to sign with Vault on this device*; the pop-up's header carries a yellow caution that this turns your wallet into a HOT wallet) to sign with the Vault on this device: the Vault opens as a pop-up on top of the wallet, like another app. It receives that one transaction, asks for your **Secret QR and passcode every time**, shows the plain-language review, and signs. The signature goes straight back and the wallet broadcasts it — no second device and no reply QR to scan.

**Load this key for next N min (optional, pop-up only).** On the pop-up's first page, under **Type / paste** and **From image**, there is a box **Load this key for next** with a time (3 / 5 / 10 / 15 / 30 / 60 minutes; 10 by default). Unticked (the default), nothing changes. Ticked, and the Secret QR you unlock with is a **passkey** Secret QR: after the transaction is signed, the pop-up also hands that Secret QR back to the wallet, which keeps it exactly like **Settings → Vault → Preload Secret QR** (encrypted, in memory only, never saved, not in Export) for **this address only**, and wipes it when the chosen time is up or the app closes or reloads. The next transaction of that address then goes straight to the passkey prompt and the review page. It is listed in Settings → Vault → Preload Secret QR, where **Remove** forgets it earlier. A passcode Secret QR is never handed back. Ticking the box shows its warning, ⚠ Convenience for lower security: the encrypted Secret QR stays in the wallet's memory for that time. The Vault app opened on its own never shows this box.

The pop-up has the same safety checks as the Vault app: the **fingerprint chip** and the **Verify** chip (it checks the Vault's own files), and **only a verified Vault can be used** (green goes on, amber waits, red refuses). If a newer Vault release is found, the same **Update / Ignore** popup appears: Update reloads the pop-up and keeps your transaction; Ignore goes on signing with the current version. After **Paste from clipboard** for the fingerprint, the clipboard is wiped.

**⚠ This is a HOT-WALLET mode — emergencies only.** The device is online, and your key is unlocked in the memory of a web page, in the same browser that runs this wallet and everything else you have open. Malware, a malicious browser extension, a compromised browser or a screen-sharing session can reach what a separate offline signer never exposes. Use it only when you have no other signer at hand, only for amounts you could accept losing, and never on a shared, borrowed or public computer. If you have any doubt about the device afterwards, move the funds with your offline Vault.

**ONCE HOT, FOREVER HOT.** A key that has been unlocked on an online device must be treated as exposed for good, even if nothing seemed to go wrong. If you ever sign this way, regard that wallet as a hot wallet from then on: keep only small amounts in it, and move the rest to a new wallet made on a truly offline signer.

- **Set up the Vault first.** On Android and PC the first time, the pop-up asks for the Vault's **fingerprint** (the device ID your Secret QR was made with; paste it, or scan its QR) and keeps it in its own copy. There is no Random there: a new fingerprint could never open your existing Secret QR. On an iPhone or iPad the Wallet gives it to the Vault instead: set it in **Settings → Vault fingerprint**, which has the same editor as the Vault (eye, check code, Random, Paste, Scan QR, Load QR, Save & lock); the Wallet asks for it before opening the Vault if it is not set.
- **Two apps, one address book.** The wallet and the Vault only swap web addresses over https: the transaction goes in as the pop-up's address fragment (never sent to any server) and the answer comes back the same way. There is no shared memory and no hidden channel, and the Vault does not accept a return address from the wallet. When it has signed (or you cancel), it wipes every key it holds and the pop-up is destroyed.
- **Same version, automatically.** Whenever the Wallet opens the Vault (this pop-up, the import pop-up, the Vault links in this Help) it tells the Vault its **build number** (the *built.utc…* stamp at the bottom of the page) and nothing else. Before the Vault shows anything it compares that number with its own. **Same:** nothing happens. **The Vault is older:** it updates **itself** first, with its own signed update (every file checked), up to **3 automatic tries**, and the pop-up keeps your transaction through the reload; nothing is signed until the two match. If it still cannot (offline, release not published yet) it shows a warning with **RETRY** (3 more tries) and **IGNORE** (go on with this Vault). **The Vault is newer:** the warning shows at once, because only the Wallet can fix that (it updates itself). A Vault opened on its own, from its own icon, is not affected. The Wallet and the Vault stay two separate apps: the number is the only thing that is passed, and the update is done by the Vault alone.
- **Honest limit.** The Vault is its own site (**vault\_walletinvent.ar.io**) on every device, so the browser keeps its storage and code apart from the Wallet's. But both run in the same online browser on this device, so this is still a hot wallet: the browser separates the two sites, it does not make the device offline.
- Hardware signers and the Keystone are not used in this mode (a Keystone-paired wallet uses its own QR); the pop-up needs the camera (or the load-from-image buttons) for your Secret QR. If the camera is blocked in the pop-up, allow the camera for the Wallet's site in the browser's site settings.

---

## A day with the Vault

{% hint style="info" %}
**Example: Creating the signer**

1. On a spare phone open the Vault at `vault_walletinvent.ar.io`, **Add to Home Screen**, then switch on **airplane mode** and keep it on.
2. Create a wallet (or import a 12 / 24-word phrase typed with the Vault’s own on-screen word keypad, so the phone’s keyboard never sees it).
3. The Vault gives you **one encrypted Secret QR** (seed phrase plus passphrase). Store a printed copy and the passcode separately. Chain and derivation path are not chosen here: they come with each transaction.

Instead of a passcode you can protect it with a **passkey** (button *Use a passkey instead*, under *Scan passcode QR*): Face ID, fingerprint or screen lock through your Apple or Google account, so all devices on that account open it (same device fingerprint). A passkey Secret QR starts with **00** (it only says "a passkey protects this"; the QR does not record whether it is an Apple, Google or other passkey, so remember where you made it; on a device that does not hold it, choose *use a phone or tablet* in the prompt); at Unlock the passkey prompt appears by itself, with an *Unlock with passkey* button to retry. After the first successful unlock the device remembers which passkey it was (its public id only), so the next unlocks go straight to the face / fingerprint prompt without a list; if that passkey fails twice or does not open the QR, the browser's list is shown so you can pick another. It opens only on the site address where the passkey was made, and the ESP32 signer cannot open it.

1. Choose **Show an address** to display a Solana or EVM address, or a Bitcoin watch-only descriptor, as a QR for the wallet to scan.
2. To enter text without the keyboard, use the thin **Input Text By QR Scan 📷** bar at the bottom of the *entropy* box and the xyz() formula tester: it reads a QR and inserts the text at the cursor, never replacing what is there.
{% endhint %}

{% hint style="danger" %}
**Security: A phone is not a hardware wallet**

Keep the Vault phone offline, screen-locked, and without cloud backups of screenshots. Never photograph the seed words. A hardware signer or a Keystone offers stronger isolation; the Vault is the free, good-enough start.
{% endhint %}

## The Hardware Signer over USB

On its **Scan & Sign** page (key already loaded; loading the Secret QR is still by QR) the signer also listens on its USB-C cable. Plug it into the computer or Android phone, tap **SIGN VIA USB** in the wallet, and the transaction appears on the signer for review exactly as after a QR scan; press **Sign** on the device and the answer returns by itself. With no key loaded the signer answers “locked” and refuses requests. The USB link is active only on the Scan & Sign page.

{% hint style="success" %}
**Tip: Flashing**

The firmware’s USB stack takes over the board’s native USB port. To flash again, put the board in download mode (hold BOOT while pressing reset or plugging in) if the automatic reset no longer works.
{% endhint %}

## Comparing the signers

|  | Vault | Hardware Signer | Keystone | Ledger |
| --- | --- | --- | --- | --- |
| Form | app on a spare phone | dedicated ESP32 device | commercial hardware | commercial hardware |
| Link | QR | QR and USB | QR | USB and Bluetooth |
| Solana, EVM, Bitcoin | yes | yes | yes | Solana and EVM |
| 2/2 multisig | yes | yes | no | no |
| Hyperliquid orders | yes | newest firmware | no | no |
| Typed data (EIP-712) | yes | no | yes | no |

## iPhone and iPad: the pop-up Vault

iOS keeps a **separate private storage** for Safari and for every app added to the Home Screen, and it forgets the storage of a page embedded from another site, so the Vault cannot keep its own fingerprint when it opens from the Wallet. On an iPhone or iPad the **Wallet** keeps the Vault's fingerprint instead: set it once in **Settings → Vault fingerprint**. The pop-up signer, the *Open the Vault* link and the help button all use that one fingerprint, and it cannot be changed inside the Vault (the Vault shows it as *Set by the Wallet*). If it is not set, the Wallet asks for it before it opens the Vault. A Vault app on the Home Screen keeps its own fingerprint. The Vault is always vault\_walletinvent.ar.io; there is no second copy.

**Same checks as the app.** The pop-up shows the fingerprint chip and the Verify chip and checks the Vault's own files first: only a verified Vault can be used (green goes on, amber waits, red refuses). When a newer release exists, the same Update / Ignore popup appears: Update reloads the pop-up and keeps your transaction, Ignore goes on signing with the current version. After *Paste from clipboard* the fingerprint is wiped from the clipboard. If the camera is blocked in the pop-up, allow the camera for the Wallet's site in the browser's site settings.

Avoid adding the Vault to the Home Screen more than once.

## Emergency mode: signing with the Vault on the same device

Normally the Vault lives on a spare, offline phone and the two apps only exchange QR codes. For emergencies there is a second way: in the Wallet's signing window, **tap the QR card** (its bottom bar says *Tap to sign with Vault on this device*). The Vault opens as a pop-up on top of the Wallet, like another app laid over it. It receives that one transaction, asks for your **Secret QR and passcode every single time**, shows the plain-language review, and signs. The signature goes straight back to the Wallet, which broadcasts it. There is no signature QR to scan back.

{% hint style="warning" %}
**Warning: This is a hot-wallet mode**

The device is online, and your key is unlocked in the memory of a web page, in the same browser that runs the Wallet and everything else you have open. Malware, a malicious extension, a compromised browser or a screen-sharing session can reach what a separate offline signer never exposes. Use it only when you have no other signer at hand, only for amounts you could accept losing, and never on a shared, borrowed or public computer. If you have any doubt about the device afterwards, move the funds with your offline Vault.
{% endhint %}

{% hint style="warning" %}
**Warning: ONCE HOT, FOREVER HOT**

A key that has been unlocked on an online device must be treated as exposed for good, even if nothing seemed to go wrong. If you ever sign this way, regard that wallet as a hot wallet from then on: keep only small amounts in it, and move the rest to a new wallet made on a truly offline signer.
{% endhint %}

**First use:** on Android and PC the pop-up asks once for the Vault's **fingerprint** (the device ID your Secret QR was made with; paste it, or scan its QR) and keeps it in its own copy. There is no Random there: a new fingerprint could never open your existing Secret QR. On an iPhone or iPad set it in the Wallet instead (Settings → Vault fingerprint): it is the same editor as in the Vault (the eye, a check code, Random, Paste, Scan QR, Load QR, Save & lock, then Copy, Show QR and Unlock to change).

**Same version, automatically.** Whenever the Wallet opens the Vault (this pop-up, the import pop-up, the Vault links in Help) it tells the Vault its **build number** (the *built.utc…* stamp at the bottom of the page) and nothing else. Before the Vault shows anything it compares that number with its own. If they are the same, nothing happens. If the Vault is **older**, it updates **itself** first, with its own signed update (every file checked), up to **3 automatic tries**, and the pop-up keeps your transaction through the reload; nothing is signed until the two match. If it still cannot (offline, release not published yet), a warning offers **RETRY** (3 more tries) or **IGNORE** (go on with this Vault). If the Vault is **newer**, the warning shows at once, because only the Wallet can fix that. A Vault opened on its own, from its own icon, is not affected, and the two stay separate apps: only the number is passed.

**Preload Secret QR (optional, faster signing).** In **Settings \> Vault \> Preload Secret QR** you can read a **passkey** Secret QR once (camera, picture or paste) and tick which of your saved addresses it signs for; you can load several, one after another. When you then tap the transaction QR of such an address, the Wallet hands the Secret QR to the pop-up together with the request, and the pop-up goes **straight to the passkey prompt and the review page**: no Secret QR scan. Only a **passkey** Secret QR is accepted; a passcode Secret QR is refused (it is not safe enough to keep ready). Everything else stays as it was: an address with nothing preloaded, or a preloaded QR you cancel the passkey for, simply uses the normal scan page.

How it is kept: **in memory only**. It is never written to storage, is not part of **Export**, and is gone when the Wallet app is closed or reloaded. In memory it is encrypted with a key that exists only for that page load, and decrypted only at the moment you tap; on its way to the pop-up it is sealed like the fingerprint (valid for 2 minutes) and removed from the pop-up's address at once. **Remove** or **Clear all** forget it earlier. Every preloaded Secret QR also has its **own auto-clear timer**, counted from the moment it was loaded: **3, 5, 10 (the default), 15, 30 or 60 minutes, or Never** (Settings \> Vault \> Preload Secret QR \> Auto-clear after). Changing this time wipes everything preloaded. Whatever the setting, everything is gone when the Wallet app closes or reloads. Switching to another wallet reloads the app, so it wipes every preloaded Secret QR too (security comes first); in the **portfolio** view, which needs no reload, several Secret QRs can be used together.

**Load this key for next N min (optional, pop-up only).** The pop-up's first page has a box under **Type / paste** and **From image**: **Load this key for next** with a time (3, 5, 10, 15, 30 or 60 minutes; 10 by default). Unticked (the default), nothing changes. Ticked, and the Secret QR you unlock with is a **passkey** Secret QR: after the transaction is signed, the pop-up also hands that Secret QR back to the Wallet, sealed the same way as on the way in. The Wallet keeps it exactly like a Preload Secret QR (encrypted, in memory only), for **this address only**, until the chosen time is up or the app closes or reloads; the next transaction of that address goes straight to the passkey prompt. It is listed in Settings \> Vault \> Preload Secret QR, where **Remove** forgets it earlier. A passcode Secret QR is never handed back. Ticking the box shows its warning, ⚠ Convenience for lower security: the encrypted Secret QR stays in the Wallet's memory for that time. The Vault app opened on its own never shows this box.

{% hint style="warning" %}
**Warning: CONVENIENCE FOR LOWER SECURITY**

Normally you must hold the printed Secret QR and scan it every time. With a preloaded QR the encrypted text and the fingerprint wait in the Wallet's memory, so whoever can use your unlocked phone and pass your face or fingerprint can reach the review page, and a malicious script or browser extension running in the Wallet page could copy the encrypted QR (it still cannot open it without your passkey). The passkey prompt and the review page are the safety left: read the amount and the address every time, never approve by reflex. If the QR is tied to a wrong address, the pop-up refuses for Solana and EVM (the key does not match the request); for Bitcoin check the address yourself. Use it only on a phone you control, and press **Clear all** when you are done (or let the auto-clear timer do it).
{% endhint %}

**How the fingerprint travels (iPhone / iPad).** It is never put in an address in the clear: the Wallet seals it for the trip, the sealed text is different every time, and a copied link stops working after two minutes or on another site. This is an extra layer on top of https, not protection from someone who controls your device. The Wallet's own saved copy is sealed the same way, so nothing on the phone (display zoom, a software update) can make it unreadable.

{% hint style="info" %}
**Example: A hurried payment, step by step**

You are away from home, your offline phone is not with you, and a rent payment of 0.4 SOL is due. 1) In the Wallet you prepare the transfer and the signing window shows the animated QR. 2) The line under it reads "scan it with your signer, or TAP QR CODE to sign with the Vault on this device."; you tap the QR. The pop-up's header then carries a yellow caution: "this turns your wallet into a HOT wallet". 3) The Vault slides up over the Wallet. You scan your Secret QR (or load its picture) and type the passcode. 4) The review lists "Transfer 0.4 SOL to ..." and the fee; you check the address and press Sign. 5) The pop-up closes by itself, the Wallet broadcasts, and the explorer link appears. Afterwards the Vault has wiped every key it held.
{% endhint %}

**How the two apps are kept apart.** The Wallet and the Vault only swap web addresses over https. The transaction goes in as the pop-up's address fragment (the part after the hash sign, which is never sent to a server); the answer comes back the same way, as an address the Vault opens in its own frame. No shared memory, no hidden channel, no storage is used between them, and the Vault does not accept a return address from the Wallet: its way back is fixed. When it has signed, or you cancel, it wipes every key and the Wallet destroys the pop-up before using the signature.

{% hint style="danger" %}
**Security: An honest limit**

The Vault is its own site (vault\_walletinvent.ar.io) on every device, so the browser keeps its storage and code apart from the Wallet's. Both run in the same online browser, so treat this mode as what it is: convenient, and weaker than a second device.
{% endhint %}

**Import from the Vault \[this device\].** The same pop-up can also share your accounts. In *Import from Other Devices* tap **🛡️ IMPORT FROM THE VAULT \[THIS DEVICE\]**: scan the Secret QR, enter the passcode, tick the chains and press *Send to the Wallet*. Only the public accounts come back, over https the same way as a signature, and appear in the Keystone pairing list (marked 🛡️). No animated QR and no USB are needed. This is hot-wallet mode too, and it needs a green check.

**🔀 UTXO wallet.** Tick **UTXO wallet** (count 20 by default) under the Vault entry before tapping it: the Wallet tells the pop-up where the next run of addresses starts, the Vault shows one confirm screen (*Share UTXO addresses #20 to #39*), and the addresses go straight into the UTXO wallet: a new Solana address (m/44'/501'/i'/0') for every payment, shown as the portfolio *UTXO+xxx* with empty addresses hidden. Like a Bitcoin wallet, an address counts as used once it has any transaction: each import checks the history (with progress). The **current** address is the last used one and the **next** (the receive address) is the first unused one after it; with a new Secret QR both are #0. When nothing holds funds the page shows the current one and names the next (*Below: #1, the last used address (empty now). Next to receive on: #2*); **SYNC** on the UTXO page checks the addresses again before it refreshes the balances. Tap its name for the next address (QR code, index, **NEW ADDRESS**, **IMPORT MORE**; **◀ ▶** browse back to any address and **📌 FIX** makes it the receive address until you unfix it); *Send to* and *Bridge to* offer its next address as a recipient. The same box sits under the Ledger and Hardware Signer entries (they are read for the next run directly) and under the QR pairing (Vault UTXO QR, or a Keystone's Solana accounts). Spending a UTXO address is one all-or-nothing transaction: the payment, and everything else (the rest of the token, the other ticked tokens, the emptied token accounts' rent and all remaining SOL) moved to your next fresh address. Untick spam tokens to leave them behind. **Send SOL along** (send screen, any SPL token, every Solana wallet) adds the SOL a new receiver needs to pass the token on (rent for one token account plus one fee) to the same transaction; it is ticked by default from a UTXO address and unticked when the receiver already holds enough SOL. Privacy from casual observers, not anonymity.
