# 30. Threat model: what is protected, and what is not

*Part V · Security in depth*

{% hint style="info" %}
**At a glance**

- An attacker-by-attacker table of defences and residual risks
- Pinned on first use: strengths and limits
- How updates are accepted or refused
- Habits that close the remaining gaps
{% endhint %}

No security design is complete without its **limits written down**. This chapter lists, in plain words, what the app protects you from, what it only makes visible, and what is left to you.

## Pinned on first use

The first time the wallet or the Vault runs in a browser it remembers the signer address in the browser’s own storage (IndexedDB **and** Cache Storage; the wallet and the Vault are two sites, so each remembers it on its own first use). Every later check and update is compared with **that** remembered address, *never* with an address inside a newer package. A release whose own built-in address differs from the pinned one is refused: “this release belongs to another signer”. If the two stored copies disagree or one is missing, the check **fails closed** or repairs from the other; it never silently adopts a new value. To start over on purpose (if the key were genuinely rotated) clear the site data of the app.

{% hint style="warning" %}
**Warning: Trust on first use**

The very first run has nothing to compare with. That is why the shield panel shows the address, and why you should compare it with the one in this book *the first time*, or run the command-line checker (chapter 29) on the first install.
{% endhint %}

## How an update is accepted

![Figure 22. How an update is accepted.](../images/update.png)

*Figure 22. How an update is accepted.*

1. Each time the app is freshly opened it quietly asks the site for a tiny `version.json`.
2. If the release is newer, the wallet downloads it in the background and runs the same checks as **CHECK & UPDATE TO LATEST VERIFIED VERSION**: signature, pinned signer, every file. Nothing changes on screen, and the version you run is not touched.
3. If it fails, a small notice at the bottom says it was skipped. If it passes, a popup offers **UPDATE** or **IGNORE**. IGNORE asks again at the next fresh opening; tick *Ignore updates from now on* to stop reminders until you tap CHECK & UPDATE.
4. The saved copy is replaced only if the new download is **fully verified**. The Vault is a separate site with its own check and update (its shield chip).

## Attacker by attacker

| Attacker | Defence | What remains |
| --- | --- | --- |
| Steals the *wallet’s* browser data | the wallet holds no keys, only public data | your balances and addresses become known (treat Export files as private) |
| Steals the *Vault phone* | the Secret QR is encrypted; the Vault keeps no cloud copies | a weak passcode; keep the phone locked and offline |
| Hostile website tries to move funds | requests pass through the wallet and need approval **and** your signer | approve only what the signer’s screen shows |
| Hostile or hacked host serves a changed site | hashes + signature + pinned signer + dot | a fully malicious host can fake the in-page check: use the command-line checker |
| Man in the middle on the network | HTTPS, plus signed hashes of every file | a compromised device itself |
| Malware on the everyday phone alters the Details block | the signer decodes the bytes itself | you must actually read the signer’s screen |
| Look-alike token or address | address safety checks, spam hiding, contract checks | your own comparison of addresses |
| Someone gets your Export file | it holds no secrets | it reveals your addresses |
| Someone copies the passcode lock data | it is tied to this browser and not exported | the lock is convenience, not encryption of funds |

{% hint style="danger" %}
**Security: What the golden key can never do**

It cannot sign your transactions, because the app never asks it to and your funds are not held by it. It cannot silently replace your pinned copy, because the pin lives in *your* browser. It *can* sign a release; that is why the command-line check and the pin exist: so that a release **not** signed by it is refused, and so that you can see when the signer is not who you expect.
{% endhint %}

## The same-device Vault mode is a hot wallet

Chapter 17 describes an emergency mode in which the Vault opens as a pop-up over the Wallet and signs on the very device you are using. It is deliberately outside the threat model's strong promises (on iPhone and iPad its pop-up copy even shares the Wallet's site address):

{% hint style="warning" %}
**Warning: Security is lower here, by design**

ONCE HOT, FOREVER HOT: a key unlocked on an online device must be treated as exposed for good. After using this mode, keep only small amounts in that wallet and move the rest to a new wallet made on a truly offline signer. The key is unlocked in an online browser, next to everything else running there. Anything that can read that browser's memory or screen (malware, a hostile extension, a compromised browser, a remote-control session) can take what the offline signer keeps out of reach. The Secret QR and passcode are still needed every time, and every key is wiped when the pop-up ends, but none of that helps against an attacker who is already inside the device. Use it for emergencies and for sums you could accept losing.
{% endhint %}

## Habits that close the gaps

- Keep the signer offline and read **its** screen every time.
- **Once hot, forever hot.** If you ever sign with the same-device mode, treat that key as exposed and move the funds to a fresh wallet whose seed has only lived on an offline signer.
- Compare the golden address once, in a source other than the website.
- Run the command-line checker now and then, and before a large move.
- Treat Export files and pairing data as private (addresses are public data, but they link your wallets together).
- Never type a seed phrase into any page that is not the Vault on a phone you keep offline.
- **Once hot, forever hot.** A key unlocked on an online device is exposed for good: after signing that way, treat the wallet as hot and keep only small amounts in it.
- Treat the same-device Vault pop-up as an emergency tool: small amounts, a device you trust, never a shared or public computer.
