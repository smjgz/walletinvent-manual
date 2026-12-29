# 5. Solana: transferring SOL & tokens

*Part II · Using each chain*

{% hint style="info" %}
**At a glance**

- Sending SOL and SPL tokens step by step
- What the recipient checks do for you
- Fees on Solana and why the blockhash expires
- What to do when a send does not arrive
{% endhint %}

A Solana transfer is the simplest action in the app and a good place to learn the whole loop. You choose the asset, type or scan the recipient, type an amount (or tap **MAX**) and press **GENERATE TRANSACTION MESSAGE**. The signing dialog opens; everything after that is chapter 13 and 14.

## The details

Open **Transfer Asset** from the dashboard, enter or scan a recipient address, and an amount (or tap `MAX`). **GENERATE TRANSACTION MESSAGE** builds the unsigned transaction and opens the signing dialog — see §13.

The recipient gets the same **address safety check** described in §4, before anything is built: an invalid address, a token/stake/program account, or an address that can't be a wallet is blocked with an explanation, and a brand-new address asks you to confirm first. If the on-chain check can't complete, no transaction is generated.

The blocks on this page (Transfer Asset, Swap, Bridge…) are foldable and all start folded — tap a header to open it; only one is open at a time, and tapping the open one folds everything.

---

## Worked example: a token transfer

![Figure 9. Left: a transfer form. Right: the signing screen (schematic, made-up data; the QR is an illustration, not a real code).](../images/send.png)

*Figure 9. Left: a transfer form. Right: the signing screen (schematic, made-up data; the QR is an illustration, not a real code).*

{% hint style="info" %}
**Example: Sending 25 USDC**

*Made-up: Main-Sol holds 12.5 SOL and 480 USDC. The recipient is* `5cNyAq2fHs8wTe7LuJrVz3GkPb4mXd1RtYo6QhWi9Ejk`*.*

1. Tap **USDC** in the token list, then **Transfer**.
2. Paste the recipient. The wallet checks it before building anything: it must be an ordinary wallet, not a token account, stake account or program. If the recipient has never held USDC the transaction also has to create its token account, which is why a first USDC transfer to a brand-new wallet costs slightly more.
3. Type 25 and press **GENERATE TRANSACTION MESSAGE**. Open **Details** and read: asset, amount, recipient, fee.
4. Sign on the signer. Compare **its** screen with Details: amount, token, recipient start and end.
5. Scan the signed QR back. The explorer link appears. Open it once to see the **Finalized** status.
{% endhint %}

{% hint style="info" %}
**Example: “Send everything”**

**MAX** for SOL does not send the entire balance: the fee, and for staking the rent reserve, must remain. After MAX the amount field shows what is actually left to send. A token’s MAX sends the whole token balance; the fee is still paid in SOL, so keep a little SOL.
{% endhint %}

## Fees, in plain words

Every Solana transaction pays a small fee in SOL (a base fee of 5,000 lamports per signature, i.e. 0.000005 SOL, plus an optional priority fee when you use swaps). The price in US dollars is a fraction of a cent. What can bite is *having no SOL at all*: a wallet with USDC but 0 SOL cannot pay for anything.

{% hint style="warning" %}
**Warning: “Transaction expired”**

A Solana transaction carries a recent **blockhash** that is valid only for about a minute or so. If signing takes longer, the network rejects it and **nothing is sent**. Tap **🔃 Refresh** under the QR, sign the new QR, scan the new answer. If an earlier attempt might have gone through, look at the wallet on Solscan first.
{% endhint %}

## If the money did not arrive

1. Open the explorer link. *Not found* usually means it was never broadcast (expired, or you did not scan the answer back).
2. *Failed*: the explorer shows the reason; no funds moved except the fee.
3. *Finalized, but the recipient says no*: check the exact recipient address and the token (USDC on Solana is not USDC on Ethereum).
4. Press **SYNC** in the wallet; the list can lag a few seconds behind the chain.
