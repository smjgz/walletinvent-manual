# 31. Security self-review: audit report

*Part V · Security in depth*

{% hint style="info" %}
**At a glance**

- What was examined, how, and what was out of scope
- What was found, what was fixed, what remains open
- Why this is not a substitute for an external audit
- What you can do to check the work yourself
{% endhint %}

This chapter is a **self-review**, written by the people who build the software, with the limited resources of a small project. It is **not** an independent audit and carries none of the assurance of one. An external, licensed security firm remains the right next step for anything that holds real value; this chapter exists so that readers can see honestly what has been examined so far, what was found, and what is still open.

{% hint style="warning" %}
**Warning: Read this as a progress report, not a certificate**

“No findings” would mean nothing from the author’s own desk, and this chapter does not claim it. It lists what a focused review turned up and fixed. Absence of a listed problem is **not** proof that none exists.
{% endhint %}

## Scope and method

The review was targeted at the places where a wallet most often fails:

| Area | What was examined |
| --- | --- |
| Untrusted text | everything that arrives from outside (saved lists, imported settings, token names, QR contents, website requests) and how it is drawn on screen |
| Settings import / export | which keys are accepted, what is checked before it is stored, whether a crafted file can change behaviour |
| Signing path | how a request is built, shown, encoded into QR frames and decoded again, and whether what you review is what is signed |
| Same-device Vault mode | the hand-over between Wallet and Vault, and what an observer or a hostile page can learn or do |
| Locks and unlock | the passcode and passkey screens, remembered choices, failure paths |
| Release and update chain | the signed file list, the pinned signer, refusal of changed or unsigned files |

Method: reading the code of those areas; feeding **hostile inputs** (crafted lists, markup in names, malformed QR and settings data) and checking what the page does with them; and the project’s automated test suites, more than a hundred files covering the wallet, the Vault, the signing flows and the document you are reading. Where a problem was confirmed with a working hostile input, the same input became a permanent regression test.

## What was not covered

- **No external or licensed audit.** Nothing here was reviewed by anyone independent of the project.
- **No review of third-party libraries’ internals**, or of the supply chain beyond keeping dependencies fixed and builds repeatable.
- **No real-device matrix.** Passkey and fingerprint behaviour across phones, browsers and operating-system versions was simulated, not exercised on every real device.
- **No firmware review** of any hardware signer, and no live penetration test of the hosting and gateways.
- **Not a formal proof** of anything. Cryptographic choices follow current practice; they were not independently analysed.

## Findings

Severity is the author’s own judgement of impact if exploited, not an industry score.

| # | Finding | Severity | Status |
| --- | --- | --- | --- |
| 1 | Text from a saved wallet list or token data could be drawn as page markup, so a crafted entry (for example one planted through an imported settings file) could run script inside the wallet page. Confirmed with a working hostile input. | High | **Fixed** |
| 2 | The settings import checked most fields but trusted the saved wallet list. | Medium | **Fixed** (only real addresses are kept) |
| 3 | The wallet page has no browser-level content policy of its own (the Vault has one). Findings like #1 are therefore not contained by a second layer. | Medium | Open: recommended |
| 4 | A few imported settings (a custom network address, the list of paired devices) are accepted with lighter checks than the rest. What is drawn from them is shown as text, but the values themselves deserve stricter checks. | Low | Open: recommended |
| 5 | Same-device Vault mode keeps a key unlocked in an online browser. This is by design and documented as “once hot, forever hot”. | Accepted risk | Documented (chapters 17 and 30) |
| 6 | Passkey and fingerprint flows were tested in simulation; real-device behaviour can differ. | Low | Open: needs real-device testing |

### Fixed

Findings 1 and 2: every place that draws such text now draws it as plain text, numbers are forced to be numbers, and the import keeps only well-formed addresses. A regression test feeds hostile entries and checks that nothing runs and nothing hostile is stored.

### Recommended next

1. **Add a content policy to the wallet page** that limits what the page may load and where it may connect, after testing it in real browsers (it can break features if it is too tight).
2. **Validate the remaining imported values** the way the saved wallet list is now validated.
3. **Test passkeys and the iPhone / iPad Vault flow on real devices** and keep a small matrix of what was tried.
4. **Commission an external review** before the wallet is used for large sums, and publish its report next to this one.
5. **Keep the habits in chapter 30** (read the signer’s own screen, run the command-line checker, treat the same-device mode as an emergency tool).

## Checking the work yourself

- The release is signed, and every file is covered by that signature; the command-line checker (chapter 29) shows you whether the site you run is exactly the signed one.
- The project’s test suites ship with the source. Running them is the quickest way to see what is, and is not, covered.
- Found something? Please report it privately to the publisher before talking about it in public, and give the steps to reproduce it. Responsible reports make the next version of this chapter better.

## Why the details are kept short

A security report helps readers most when it says **what kind** of problem was found and **that it was fixed**. It does not need to hand a would-be attacker a map of how the defences are built. Layers that exist only to make casual attacks harder are, by design, not described step by step here, and nothing in this book should be read as promising more from them than that. The strong guarantees of the system are the ones named in chapters 28 to 30: an offline signer that shows you what it signs, and a signed, pinned release.
