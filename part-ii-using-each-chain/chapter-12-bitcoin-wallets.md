# 12. Bitcoin wallets

*Part II · Using each chain*

{% hint style="info" %}
**At a glance**

- Setting up a Bitcoin account from a Vault or Keystone
- Address types and which to choose
- How a Bitcoin transaction is built from coins, with a worked example
- Fees in sat/vB, change, and verifying the change address
{% endhint %}

Bitcoin works differently from Solana and Ethereum. There is no balance stored under an address. Instead there are **coins** (UTXOs, “unspent transaction outputs”): each is a piece of value locked to one of your addresses. A payment *consumes* some coins and *creates* new ones: one for the recipient and, usually, one **change** coin back to you.

![Figure 13. A Bitcoin payment spends coins and creates new ones, including change back to you.](../images/btc.png)

*Figure 13. A Bitcoin payment spends coins and creates new ones, including change back to you.*

## The details

- **Create the account in the Vault** (Create wallet → Bitcoin). Types follow Ledger: **Native SegWit** `bc1q` (m/84', recommended), **Taproot** `bc1p` (m/86'), **Nested SegWit** `3…` (m/49'), **Legacy** `1…` (m/44'). Coin 0' is mainnet, 1' testnet; a custom account path is allowed.
- **Add it here** with the Vault's watch-only descriptor (scan the QR or paste it, e.g. `wpkh([fp/84'/0'/0']xpub…/<0;1>/*)`). It holds no secret. A bare xpub is refused because it does not say which address type to use; ypub/zpub work as watch-only.
- **Balance & receiving:** the balance adds up every used address (gap limit 20). The wallet shows the next unused receive address, so each deposit goes to a fresh one.
- **Sending:** pick Fast / Normal / Slow or a custom sat/vB. The signer shows every recipient, the *change back to you* address (only if it is verified as yours), the fee and the fee rate, and warns about unusually high fees, dust, no change or foreign inputs. Sign in the Vault and scan the reply back to broadcast.
- **Privacy:** your addresses are sent to mempool.space (blockstream.info as fallback) to read balances and broadcast. You can point to your own Esplora / mempool.space-compatible server in Settings → Networks → *Bitcoin node API* (HTTPS; blank = the default; it also exports as `btc_api`) — **TEST RPCs** checks it.

- **Several accounts.** Each account (type + path) is its own wallet — add the Native SegWit and the Taproot account of the same seed as two wallets. From a Keystone, tick the account types you want in the pairing screen (§15) and they are added in one go.
- **Address types** (like Ledger): Native SegWit `bc1q` m/84'/0'/N' (lowest fees, recommended) · Taproot `bc1p` m/86' (send a small amount first: Taproot signing is checked against this suite's own code and test vectors) · Nested SegWit `3…` m/49' · Legacy `1…` m/44' (a Legacy input needs the previous transaction, which the wallet fetches for you). Testnet accounts use coin 1'.
- **Coins and change.** The wallet lists your coins (UTXOs) and picks which to spend; whatever is left comes back to a **fresh change address** of the same account. The signer can verify that this change address is yours (the descriptor's fingerprint and path travel with the request) and says so — an output going anywhere else is shown as an external payment.
- **Fees.** Fast / Normal / Slow come from the node's fee estimate; or type your own value (1–5000 sat/vB). Transactions signal **replace-by-fee** (there is no fee-bump button in this wallet yet; a very low fee can leave a transaction waiting). **MAX** sends everything minus the fee.
- **After signing.** Scan the answer back (§14): the wallet checks *every signature against the transaction* before broadcasting, then shows the transaction on mempool.space (testnet: its testnet pages).
- **Signers.** Vault and Hardware Signer exchange the wallet's own `BTC1` / `BTR1` envelopes (a PSBT inside); a Keystone gets a standard **crypto-psbt** animated QR and answers with the PSBT it signed.

---

## Which address type?

| Type | Starts with | Path | Notes |
| --- | --- | --- | --- |
| Native SegWit | bc1q | m/84'/0'/N' | lowest fees, recommended |
| Taproot | bc1p | m/86'/0'/N' | send a small amount first: checked against this suite’s own code and test vectors |
| Nested SegWit | 3… | m/49'/0'/N' | compatible with older services |
| Legacy | 1… | m/44'/0'/N' | needs the previous transaction, which the wallet fetches for you |

Testnet accounts use coin 1' instead of 0'. Each account is its own wallet: add the Native SegWit and Taproot accounts of the same seed as two wallets.

{% hint style="info" %}
**Example: Sending 0.05 BTC**

*Made-up: the account holds coins of 0.0420, 0.0150 and 0.0090 BTC. Fee choice Normal: 12 sat/vB.*

1. Tap **Send**, paste the recipient address, type 0.05. Choose **Fast / Normal / Slow** (from the node’s estimate) or type your own value (1–5000 sat/vB).
2. The wallet picks coins: 0.0420 + 0.0150 = 0.0570. A typical transaction of this size is about 140 virtual bytes, so at 12 sat/vB the fee is about 1,680 sat = 0.0000168 BTC.
3. Outputs: recipient 0.0500; change back to a **fresh address of the same account** 0.0069832; the rest is the fee.
4. On the signer you see every recipient, the change line with “change back to you” (only if the descriptor’s fingerprint and path prove the address is yours), the fee and the fee rate. It warns about unusually high fees, dust, no change or foreign inputs.
5. Sign, scan back. The wallet checks **every signature** against the transaction, builds the final transaction, broadcasts it and links to mempool.space.
{% endhint %}

{% hint style="warning" %}
**Warning: No fee-bump button yet**

Transactions signal replace-by-fee, but this wallet has no fee-bump button. A very low fee can leave a transaction waiting. If in doubt, choose Normal rather than Slow for payments that matter, and use **MAX** only when you really want to empty the account (it sends everything minus the fee).
{% endhint %}

{% hint style="danger" %}
**Security: Privacy of Bitcoin lookups**

Your addresses are sent to mempool.space (blockstream.info as fallback) to read balances and broadcast. You can point the wallet to **your own** Esplora / mempool.space-compatible server in *Settings → Networks → Bitcoin node API* (HTTPS) and press **TEST RPCs**.
{% endhint %}
