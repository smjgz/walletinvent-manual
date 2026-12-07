# 25. Troubleshooting & tips

*Part IV · Settings, safety & reference*

{% hint style="info" %}
**At a glance**

- A symptom-first index of problems
- Camera, RPC, Keystone, Bitcoin and EVM errors
- What to try in what order
- When the answer is “start over from a backup”
{% endhint %}

When something does not work, work **from the symptom** and from the cheapest fix to the most drastic. The three most common fixes are: 🔃 Refresh, SYNC, and a better camera angle.

## The details

- **Camera won't scan a QR cleanly:** raise the Animated QR Frame Interval in Settings, or get more light and distance from the screen it's reading.
- **A box on the Portfolio page shows a yellow warning:** the node was busy. The app retries once by itself; tap **🔃** beside the warning to read that box again, or **SYNC** for all (§4b).
- **RPC feels slow or rate-limited:** set a custom RPC URL in Settings (RPC group).
- **Keystone rejects a request as "not belonging to this wallet" / "incongruent":** pair the device for that wallet (§15) so the correct path and fingerprint are used automatically. For EVM and Bitcoin the pairing is required.
- **"Transaction expired" after scanning the signed QR:** the blockhash it was built with is no longer valid, so the network rejected it and nothing was sent. Tap **🔃 Refresh** under the QR code, then sign again. (If an earlier attempt might have gone through, check the wallet on Solscan first.)
- **A swap route looks too complex / the message is too large:** set a lower Max Route Hops before generating the swap (§6).
- **Want to move your setup to a new device or browser:** use Export/Import Settings (§19) for everything except the passcode, which has to be set up again by hand, and any Keystone pairing stays correct because it travels with the export.
- **"The Keystone signed with a different key":** the Keystone holds another seed than the one behind this address, or the address was added without its real path. Pair again from the Keystone's own export (§15) and compare the master fingerprint (shown in the pairing screen and on the Keystone).
- **"This signature answers a different request":** you scanned the answer to an older QR (for example before 🔃 Refresh). Scan the request on screen again on the Keystone, sign, scan the new answer.
- **The Keystone does not offer a Bitcoin account type:** that type is not in your firmware's export; pick another type, or update the Keystone.
- **The pairing scan finds "no usable accounts":** the QR is not an account export (for example a signature or a transaction). On the Keystone choose **Connect Software Wallet** and scan the QR that shows there.
- **Bitcoin balance stays empty or sending fails:** the node may be rate-limiting. Set your own server in Settings → Networks → Bitcoin node API, press **TEST RPCs**. "Missing or spent inputs": 🔃 Refresh and sign again.
- **EVM: "nonce too low" / "replacement underpriced" / fee too low:** another transaction from this address changed the state while you were signing; 🔃 Refresh and sign again.
- **EVM: a site asks for a network the wallet does not have:** add it in Settings → Networks (`chainId|rpc|explorer`) and retry.
- **A site request opens the wrong kind of wallet:** the chooser (§24) lets you pick one of the right kind; if you have none saved, add one first (§4).
- **Camera or Vault buttons do nothing:** the camera and the Vault's crypto need a *secure* page — https or localhost; a plain `http://192.168…` address does not qualify, and the Vault now says so on screen.
- **I lost my pending bridges / the list is empty on another phone:** use **Resume a bridge** on the gas-token page with the hash of the first step (§10).
- **The welcome page shows again:** it appears whenever no wallet is saved. Add a wallet or import your backup (§4); **Skip for now** hides it until the tab is closed.
- **"Import failed" on a JSON file:** it must be a file made by Settings → Export (§19); other JSON, or a file edited by hand with unknown keys, is refused and nothing is changed.
- **A Settings field "disappeared":** Settings sections are folded; tap the section title (Networks, Passcode, View…) to open it. Only one is open at a time.
- **Only one block is open in a token's popup:** that is intended: opening Swap or Bridge folds Transfer; tap the open one to fold everything.
- **The site check is not green:** the wallet refuses to sign until it is (§23); reload, check your connection, or run the command-line check.

**USB / Bluetooth signing problems.** *Button greyed out:* this browser has no WebUSB / Web Bluetooth (iPhone / iPad, Safari, Firefox) or the page is not https — use the QR. *Ledger not in the Bluetooth list:* unlock it, switch its Bluetooth on, close Ledger Live and other apps that hold its connection, and on Android switch Location on; if it was paired before and still fails, remove it from the phone's / computer's Bluetooth settings and try again. *Device not in the list:* use a data cable (not charge-only), unlock a Ledger and open its Solana / Ethereum app, or put the Inventario Hardware Signer on its Scan & Sign page. *Linux:* the system may need a udev rule for the device. *"Does not hold the key of this wallet":* the Ledger is a different seed / account than the wallet. *"Blind signing":* enable it in the Ledger app's settings. *"Signer is busy":* finish or decline what is on its screen first.

---

## Fixing it in order

| Step | Try | Fixes |
| --- | --- | --- |
| 1 | **SYNC** | stale balances, missing tokens |
| 2 | **🔃 Refresh** under the QR, then sign again | expired blockhash, nonce too low, fee too low, “different request” |
| 3 | change camera distance, light, frame interval | QR not scanning |
| 4 | set a custom RPC (*Settings → Networks*) and **TEST RPCs** | slow, rate limited, Bitcoin balance empty |
| 5 | pair the Keystone again (chapter 15) | “not belonging to this wallet”, “incongruent”, wrong key |
| 6 | **CHECK & UPDATE TO LATEST VERIFIED VERSION** | a dot that stays amber or red |
| 7 | Export, clear site data, Import | corrupted local state (keep your Secret QR and phrase safe first) |

{% hint style="info" %}
**Example: “Transaction expired” on a slow signer**

A friend’s Vault phone takes two minutes to wake and scan. Each time, the Solana blockhash has aged out. The fix is not to hurry: unlock the signer first, have it on its scan page, *then* open the wallet’s signing screen and tap **🔃 Refresh** immediately before scanning.
{% endhint %}

{% hint style="success" %}
**Tip: A secure page is required**

The camera and the Vault’s cryptography need a secure page: https or localhost. A plain `http://192.168…` address does not qualify, and the Vault says so on screen.
{% endhint %}
