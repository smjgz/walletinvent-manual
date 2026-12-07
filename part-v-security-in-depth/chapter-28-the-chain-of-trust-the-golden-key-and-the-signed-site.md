# 28. The chain of trust: the golden key and the signed site

*Part V · Security in depth*

{% hint style="info" %}
**At a glance**

- Who the “golden key” is and what it can and cannot do
- How every file of the site is covered by one signature
- What the green dot really proves, and what it cannot
- How updates are accepted: pinned on first use
{% endhint %}

Everything in this book rests on one question: **is the code running in front of me the code the publisher released?** A watch-only wallet is only safe if the thing that builds your transactions has not been swapped for a look-alike that builds *different* ones (say, with your recipient replaced by an attacker). The signer’s own screen is your last line of defence (chapter 13), but the site also protects itself, with a chain of trust that begins with a single key: the **golden key**.

{% hint style="info" %}
**Story: The golden key**

The publisher owns one ordinary Solana key pair. Its **public** half is a plain address, shown in the app’s integrity panel and compared by every copy of the app. Its **secret** half never appears in the site, the wallet, the Vault or any file you download. It lives with the publisher, and it is used for exactly one job: signing the list of file hashes of each release. It does not hold funds for you, it cannot sign your transactions, and nothing in the app can ask it to.
{% endhint %}

## Four ingredients

![Figure 19. The chain of trust.](../images/chain.png)

*Figure 19. The chain of trust.*

| Piece | What it is | Why it exists |
| --- | --- | --- |
| **SHA256SUMS.txt** | one line per file: `<sha256 hex>  <path>`, for **every** file of the wallet *and* the Vault, sorted by path | a fingerprint of the whole site; also works with the standard `sha256sum -c` |
| **signature.txt** | `{hash}:{signer}:{signature}`, each part in base58 | proves the publisher’s key approved exactly that list |
| **The golden key** | the publisher’s Solana address (Ed25519 public key) | the identity every check compares against |
| **The pinned copy** | the address your browser remembered on first use | stops a newer release from quietly naming a different signer |

## What exactly is signed

The signature is not made over the files themselves but over the **hash of SHA256SUMS.txt**, with a fixed prefix in front:

```
message   = "walletinvent.ar.io site hash v1:" + sha256(SHA256SUMS.txt)
signature = Ed25519( golden key, message )
```

The prefix is a *domain separator*: a signature made for the site can never be replayed as a Solana transaction signature, and a Solana transaction signature can never pass as a site signature. Changing one byte of any file changes its hash, which changes SHA256SUMS.txt, which changes the signed hash, which makes the signature fail. One 64-byte signature therefore vouches for hundreds of files.

{% hint style="info" %}
**Example: A tampering attempt, step by step**

*Made-up scenario.* A hostile host serves the wallet with one changed file, `assets/index.js`, that swaps the recipient of every transfer.

1. If the attacker leaves SHA256SUMS.txt alone, the changed file no longer hashes to its listed value → the check fails on that file.
2. If the attacker edits SHA256SUMS.txt to match the changed file, its hash no longer equals the hash inside signature.txt → fails.
3. If the attacker also replaces the hash inside signature.txt, the Ed25519 signature over the new hash is invalid, because it cannot be made without the golden *secret* key → fails.
4. If the attacker signs with **their own** key, the signature is valid, but the signer is not the golden key → fails: “this release belongs to another signer”.

Every route ends at the same wall: only the holder of the secret half can produce a signature that the golden address accepts.
{% endhint %}

## The green, amber and red dot

![Figure 20. The integrity dot and the signed file list.](../images/verify.png)

*Figure 20. The integrity dot and the signed file list.*

The dot left of the title shows the result of this check, run **from the saved copy, so it works offline**:

1. `sha256(SHA256SUMS.txt)` equals the signed hash.
2. The Ed25519 signature verifies.
3. The signer equals the golden address (the pinned one, see below).
4. Every listed file, fetched again, hashes to its listed value.

**No transaction can be generated, shown or broadcast unless the dot is green.** That is a deliberate brake: a site that cannot prove itself cannot help you spend.

{% hint style="warning" %}
**Warning: The honest limit**

The check is *code from the site, checking the site*. A server that is fully malicious can serve a forged site **and** a forged copy of the check. The dot catches corruption, partial or inconsistent replacement, and honest mistakes, and it makes tampering visible to anyone who compares the signer. It cannot, by itself, defeat a completely hostile server. For that there is the command-line checker of chapter 29, run from a machine and a source you trust.
{% endhint %}
