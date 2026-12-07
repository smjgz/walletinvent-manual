# 29. The command-line checker, step by step

*Part V · Security in depth*

{% hint style="info" %}
**At a glance**

- Why a page cannot fully vouch for itself
- Running verify.mjs and reading its answers
- What --directory adds and why it is off by default
- A routine for checking before a large transaction
{% endhint %}

The in-app dot is convenient; the **command-line checker** is the strong check. It is a short Node script that has **no dependencies**: it downloads the signature and file list from the site, recomputes every hash on *your* computer, verifies the Ed25519 signature with Node’s own crypto, and compares the signer with the address *you* give it. Because it runs outside the page, a hostile server cannot make it lie.

![Figure 21. The command-line checker runs on your own computer.](../images/verifyflow.png)

*Figure 21. The command-line checker runs on your own computer.*

## Running it

```
node verify.mjs https://walletinvent.ar.io <SIGNER>
node verify.mjs https://vault_walletinvent.ar.io <SIGNER>
```

Replace `<SIGNER>` with the signer address shown in the app’s integrity panel. Requirements: Node 18 or newer. The wallet and the Vault are two separate sites, each with its own signature: run it once for each (`https://walletinvent.ar.io` and `https://vault_walletinvent.ar.io`). Save the script from the Help page (**COPY SCRIPT**) or from the appendix at the end of this book, and read it first: it is about fifty short lines.

{% hint style="danger" %}
**Security: Take the two inputs from somewhere other than the site**

The check is only as strong as its two inputs. If you copy the script *and* the expected address from the same site you are testing, a hostile server controls both. Compare the address with the one printed in this book, with the publisher’s own published sources, with a block explorer, and ideally copy the script from a source you already trust.
{% endhint %}

## What it does, line by line

| Step | What the script does | A failure says |
| --- | --- | --- |
| 1 | downloads `signature.txt` and splits `hash:signer:signature` | HTTP error for the file |
| 2 | downloads `SHA256SUMS.txt`, hashes it, compares with the signed hash | SHA256SUMS.txt does not match the signed hash |
| 3 | builds the public key from the signer’s base58 bytes and verifies the Ed25519 signature over `walletinvent.ar.io site hash v1:` + hash | bad signature |
| 4 | compares the signer with the address you passed | signed by X, not by Y |
| 5 | downloads every listed file with caching off and compares its sha256 | file differs: path |
| 6 | prints `OK: N files match the signed list; signer …` |  |

{% hint style="info" %}
**Example: Reading the answers**

A healthy run (the file count is made up):

```
OK: 214 files match the signed list; signer <SIGNER>
NOTE: the file index was not checked (default; add --directory to check it), so extra unsigned files on the server were NOT ruled out.
```

A tampered file:

```
FAIL: file differs: assets/index.js
```

A release signed by a different key:

```
FAIL: signed by 7Vbm…Qk2p, not by <SIGNER>
```

Any line beginning with FAIL means **do not use that copy of the site**. Do not try to “work around” it.
{% endhint %}

## The extra files question: --directory

The default run checks **every signed file**, but cannot tell whether the host has *added* an unsigned file next to them (for example an `evil.html`). The optional flag asks the host which Arweave path manifest it serves (`x-arns-resolved-id`), reads that manifest from a public gateway, and demands that it list **exactly** the signed files, plus `signature.txt`, `SHA256SUMS.txt` and the folder aliases, and nothing else.

```
node verify.mjs https://walletinvent.ar.io <SIGNER> --directory
```

It is off by default because it depends on the host naming its manifest and on a gateway being reachable. When it cannot read the manifest it says so and fails, rather than pretending; leave the flag out to skip it.

{% hint style="success" %}
**Checklist: A routine before something large**

1. Open the book (or another trusted copy) and note the golden address.
2. Run the checker, once with and once without `--directory`.
3. Open the wallet: the dot must be green, and the shield panel must show the same address.
4. Send a small test transaction first, as always.
5. On the signer, compare the amount, token and recipient before approving: the one check no website can fake.
{% endhint %}
