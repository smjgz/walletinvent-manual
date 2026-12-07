# 14. Scanning the signed answer back

*Part III · Signing*

{% hint style="info" %}
**At a glance**

- What the wallet accepts back and recognises by itself
- The checks done before anything is broadcast
- Multi-frame answers and photos
- Typical refusal messages and what they mean
{% endhint %}

The signed answer is the second half of the loop. The wallet will not broadcast “whatever came back”: it verifies that the answer belongs to the transaction on the screen and to *this wallet’s* key, and only then sends it.

## The details

Once your device has signed, tap **📷 SCAN SIGNED QR RETURN** to scan its response with your camera, or use **📂 LOAD FROM QR CODE IMAGE** to pick a photo of it instead. The app recognises the answer's UR type by itself and handles each the same way — broadcasting the fully signed transaction to the network and showing a link to view it on the block explorer (Solscan, the EVM network's explorer, or mempool.space). On Solana a *Sending…* box (for a swap: *Swapping with Jupiter…*) shows while the network checks and accepts it, then turns into the result in the same box; if no answer comes in 30 seconds it offers HIDE. A refusal is explained in plain words (what happened, the error code and its name, which program, what to do), with the network's own message below.

**What the app accepts** — it recognises the format by itself:

- the **Vault / Hardware Signer's** answer — an animated QR of type `sol-signature` (Solana and the 64-byte multisig reply), `eth-signature` (EVM: r, s and the recovery id) or `inv-signature` (Bitcoin: the `BTR1` signature bundle). It is one frame whenever it fits;
- a Keystone `sol-signature` (Solana), `eth-signature` (EVM) or `crypto-psbt` (Bitcoin) — an animated QR is fine: keep the camera on the screen until the progress line says it is complete; frames can arrive in any order and repeats are ignored. A single-frame answer can also be read from a photo with **LOAD FROM QR CODE IMAGE**; a multi-frame one needs the camera.

**What the app checks before sending anything:** EVM — the signature is recovered back to an address and must be *this wallet's* address, over exactly the transaction on screen (a signature from another key or another request is refused with an explanation); Bitcoin — every signature is verified against the transaction and the right key before the final transaction is assembled; Solana — the signature is attached and the network verifies it, rejecting a wrong one so nothing is spent. A failed broadcast leaves the dialog open so you can scan again or 🔃 Refresh.

---

## What is checked, per chain

| Chain | Answer type | Check before sending |
| --- | --- | --- |
| Solana | sol-signature (also the 64-byte multisig reply) | signature over the exact message on screen |
| EVM | eth-signature (r, s, recovery id) | recovered back to an address that must equal this wallet’s, over exactly this transaction |
| Bitcoin | inv-signature (BTR1) from the Vault / Hardware Signer, or crypto-psbt from a Keystone | every signature verified against the transaction and the right key before the final transaction is assembled |

{% hint style="info" %}
**Example: A multi-frame answer**

A Keystone’s answer may need several frames. Hold the camera on its screen until the progress line says *complete*. Frames can arrive in any order and repeats are ignored. A single-frame answer can also be read from a photo with **LOAD FROM QR CODE IMAGE**; a multi-frame one needs the live camera.
{% endhint %}

## Refusals you may see

| Message (in short) | What happened | Do |
| --- | --- | --- |
| answers a different request | you scanned the answer to an older QR (for example before Refresh) | show the request on screen to the signer again, sign, scan the new answer |
| signed with a different key | the signer’s seed is not the one behind this address | pair again (chapter 15), compare the master fingerprint |
| Transaction expired | the blockhash is no longer valid; nothing was sent | Refresh, sign again |
| nonce too low / replacement underpriced | another transaction changed the state meanwhile | Refresh, sign again |

{% hint style="success" %}
**Checklist: After a successful broadcast**

- The explorer link opens and shows your transaction.
- After **SYNC** the balance matches what you expect.
- For a bridge: the “Step 1 done / Next” note told you what to do next; follow it.
{% endhint %}
