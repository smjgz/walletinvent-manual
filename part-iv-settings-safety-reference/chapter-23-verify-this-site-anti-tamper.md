# 23. Verify this site (anti-tamper)

*Part IV · Settings, safety & reference*

{% hint style="info" %}
**At a glance**

- What the dot checks and when it runs
- Updating safely and ignoring updates
- The golden key pinned on first use
- Where the command-line checker fits
{% endhint %}

The reference text below is the working summary shown in the app. For the *why* behind it (what is signed, how the pin works, what the checker proves and what it cannot), read **chapters 28 to 30**: they are the heart of the security story.

## The details

Every file of this site, wallet and Vault, is listed in [SHA256SUMS.txt](https://walletinvent.ar.io/SHA256SUMS.txt) and signed with the publisher's key; the signature is in [signature.txt](https://walletinvent.ar.io/signature.txt) (format `hash:signer:signature``, all base58). The coloured dot left of the title shows the result: ``red`` = not verified, ``amber`` = checking, ``green`` = every file matches the signature of the expected signer. ``No transaction can be generated, shown or broadcast unless the dot is green.`` The check runs from the saved copy, so it works offline; ``CHECK & UPDATE TO LATEST VERIFIED VERSION`` re-downloads everything from the server, and replaces the saved copy only if the new download is fully verified. A hard refresh or cleared browser data also makes the next load download and verify afresh.`

**New versions.** Each time the app is freshly opened it quietly asks the site which release is current (a tiny `version.json`). If it is newer than the one you run, the wallet downloads it in the background and runs the same checks as **CHECK & UPDATE TO LATEST VERIFIED VERSION** (signature, pinned signer, every file). Nothing changes on screen while that happens, and the version you are running is not touched. If the new release fails the checks, a small notice at the bottom says it was skipped. If it passes, a popup offers **UPDATE** or **IGNORE**. IGNORE alone asks again at the next fresh opening; tick *Ignore updates from now on* to stop the reminders until you tap **CHECK & UPDATE TO LATEST VERIFIED VERSION**. The popup waits while another window (for example a transaction) is open. The Vault is a separate site with its own check and update (its shield chip).

**The golden key is pinned on first use.** The first time this app runs in a browser (and, separately, the Vault in its own) it remembers the signer address in the browser's own storage, and every later check and update is compared with that remembered address, never with an address inside a newer package. A release built for another signer is refused, and an installed copy is only replaced by a download that passes the check. The remembered address stays until the site data is cleared on purpose. Honest limits: the very first run trusts what it sees (compare the address in the shield panel with the one on the app’s Help page, or verify the first install with the command-line check); a site that is already malicious can rewrite its own storage; and a hostile host could still ship a hostile service worker file, which no page can prevent.

**What neither check covers by default.** The green button and the command-line script below check the signed files only: every listed file must match its hash. They do *not* read the host's own file index, so an extra unsigned file next to the signed ones (for example an added `evil.html`) would *not* turn them red. Add `--directory` to the script to also read that index (the Arweave manifest named by the `x-arns-resolved-id` header, fetched from public gateways) and require it to list *exactly* the signed files plus `signature.txt` and `SHA256SUMS.txt` and the folder aliases. That step needs a gateway that serves the manifest, which is not always available.

Expected signer:

**Check it yourself (command line).** A page cannot fully vouch for itself: a hostile server could change this page too. So from a computer you trust, with Node 18 or newer, save the script below as `verify.mjs`` and run ``node verify.mjs https://walletinvent.ar.io <expected signer>``. The wallet and the Vault are two separate sites with their own signature: run it once for ``https://walletinvent.ar.io`` and once for ``https://vault_walletinvent.ar.io``. Get the signer address, and ideally the script itself, from a source you trust other than this page. It downloads the site, checks the signature, and compares every file.`

---

## The three ways to check, side by side

| Check | Where it runs | Strength | Use it |
| --- | --- | --- | --- |
| The dot | in the page, offline from the saved copy | catches corruption and partial replacement; cannot beat a fully hostile server | always on |
| CHECK & UPDATE TO LATEST VERIFIED VERSION | in the page, re-downloads everything | same checks on a fresh download; replaces the saved copy only if fully verified | when you want the newest release |
| Command-line verify.mjs | on **your** computer | the strong check: independent of the page | first install, now and then, before large moves |

{% hint style="info" %}
**Example: Reading the shield panel**

Open **OPEN THE INTEGRITY CHECK**. You should see: the expected signer address (the golden key), a green result, the number of files checked, and the release stamp `built.utc…`. If the pinned address ever differs from the expected one, treat the site as untrusted until you understand why (chapter 30).
{% endhint %}
