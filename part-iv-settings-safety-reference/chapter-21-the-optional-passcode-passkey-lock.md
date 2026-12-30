# 21. The optional passcode / passkey lock

*Part IV · Settings, safety & reference*

{% hint style="info" %}
**At a glance**

- Passcode or passkey: choosing and setting one
- What it protects and what it does not
- The lock screen and require-to-switch
- Setting it up again on a new device
{% endhint %}

The lock is a **convenience lock for this screen**. It decides who can open the app on this device. It does not encrypt funds, because the app never holds a key (chapter 1); what it keeps private is your view of your addresses and balances.

![Figure 18. The lock screen with a passcode, and with a passkey.](../images/lock.png)

*Figure 18. The lock screen with a passcode, and with a passkey.*

## The details

**Passcode or passkey.** In **Settings → Passcode / passkey lock** choose **PASSCODE** (numeric keypad) or **PASSKEY** (Face ID, Touch ID, fingerprint, Windows Hello or the screen lock; Apple, Google or Microsoft passkeys). They are alternatives: setting one replaces the other, and everything that asks for the passcode (opening the app, Export/Import, changing the lock, switching wallets) asks for the passkey instead when that is your lock. A passkey works offline; the device checks you and the app verifies the answer locally. Like the passcode it guards this screen only (the app holds no keys). **Auto-lock after inactivity** (Settings, default 5 minutes, or Never) shows the lock screen again after that long without use. Moving to another device or browser means setting the lock up again.

Set one in **Settings → Passcode**. It's a numeric code (4+ digits), entered with an on-screen keypad. Once set, the app shows a lock screen on every fresh page load or reload — but **not** when you just switch back to an already-open tab, since that isn't a fresh load.

**Wrong passcodes slow down.** After five wrong entries the lock screen asks you to wait 30 seconds; each further wrong entry doubles the wait, up to 15 minutes. The right passcode clears the count. A longer passcode, or a passkey, is still the better protection.

**Require passcode to switch wallets** (also in Settings) additionally asks for the passcode whenever you switch to a different saved wallet, not just on page load.

The passcode is stored encrypted and tied to this specific browser — it cannot be unlocked from a copy of the data on another device, and it is deliberately **never** included in Export/Import Settings, so it has to be set up again on each device on purpose.

**The lock screen.** With a passkey, the lock screen is just the logo and one **🔑 UNLOCK** button, and your device's passkey prompt opens by itself on load. If you dismiss it or it fails, the screen says so; tap **UNLOCK** to ask again. With a passcode it shows the keypad under "Enter Passcode". The same lock, with the same wording, is available in the Vault (Settings → App lock; the Vault locks after 2 minutes of inactivity by default and wipes the key after 5 — see the Vault's own help).

This is a convenience lock for this screen, not encryption of any funds — remember that this app never holds a private key in the first place (§1), so there's nothing for the passcode to protect beyond who can open the app on this device.

---

## Choosing

|  | Passcode | Passkey |
| --- | --- | --- |
| What you use | numeric code (4+ digits), on-screen keypad | Face ID, Touch ID, fingerprint, Windows Hello or screen lock |
| Lock screen | keypad under “Enter Passcode” | logo and one 🔑 UNLOCK button |
| Alternatives | setting one **replaces** the other |  |
| Stored | encrypted, tied to this browser | tied to this browser and device |

{% hint style="info" %}
**Example: Turn it on**

1. *Settings → Passcode / passkey lock → PASSCODE*. Enter a code of 4+ digits twice.
2. Tick **Require passcode to switch wallets** if other people use your phone.
3. Reload. The lock screen shows on every fresh load (not when you merely switch back to an open tab). Export, Import and changing the lock ask for the code too.
4. Set the extension window time (*close right away / 5 / 10 / 30 minutes*): after a request the wallet window stays open that long so you are not asked again straight away.
{% endhint %}

{% hint style="info" %}
**Note: It never travels**

The passcode is deliberately not part of Export / Import. Set it up again on each device. The Vault has its own lock (*Settings → App lock*) with the same wording.
{% endhint %}
