# 6. Solana: swapping with Jupiter

*Part II · Using each chain*

{% hint style="info" %}
**At a glance**

- Swapping on Solana with Jupiter, and how a route looks
- Execution Speed Mode: ECO, Standard, Fast
- Why Max Route Hops exists and when to lower it
- Reading the Details block of a swap
{% endhint %}

A swap exchanges one token for another through a *route*. Jupiter aggregates many pools and finds the path with the best price; a route can use several “hops” (X → A → B → Y has three). More hops can mean a better price but a bigger transaction.

## The details

Inside the swap block: pick a destination token (the token box lists SOL, USDC, USDT and cbBTC first, then the rest alphabetically; type to filter it, e.g. *sol*, or paste any mint address), an amount, an **Execution Speed Mode** (ECO/Standard/Fast — this sets both the priority fee and the slippage tolerance: ECO is 0.05% slippage, Standard is 0.1%, Fast is 0.5%), and optionally a **Max Route Hops** limit.

**Max Route Hops** caps how many sequential swap legs a route may use (X→A→B→Y is 3 hops) — a lower limit means a shorter transaction and a cleaner path, sometimes at a slightly worse price. It defaults to **Unlimited** every time the app loads and is **not saved** between sessions — if you want a limit, you pick it again each time.

**GENERATE SWAP MESSAGE** fetches a quote from Jupiter, builds the swap transaction, and opens the signing dialog with a folded **Details** block showing the route (which pools it uses and the amount at each hop), the effective rate, the projected output amount, the transaction fee, and the slippage tolerance. While it works a *Preparing swap with Jupiter…* box shows. **MAX** on SOL keeps a little SOL back (about 0.004): a swap from SOL opens a temporary wrapped-SOL account and, the first time, an account for the token you get, and both need their rent for a moment; without it the swap fails with *not enough SOL*. If the network refuses a swap, the message explains the code in plain words: what happened, the code (hex and decimal, e.g. *0x1771 (6001) SlippageToleranceExceeded, from Jupiter*) and what to do (here: refresh the quote or allow more slippage).

---

## Choosing a speed mode

| Mode | Slippage tolerance | Priority fee | Good for |
| --- | --- | --- | --- |
| ECO | 0.05 % | lowest | calm markets, liquid pairs, no hurry |
| Standard | 0.1 % | normal | most swaps |
| Fast | 0.5 % | highest | volatile markets, a swap that must land now |

*Slippage* is how far from the quote the final price is allowed to drift before the transaction fails. A very low tolerance (ECO) protects you from a bad price but may fail on a fast-moving token; a higher one lands more reliably but accepts a worse price.

{% hint style="info" %}
**Example: SOL to USDC**

*Made-up numbers: 1 SOL = 143.00 USDC.*

1. Tap **SOL → Swap** (Jupiter), type *usd* in the token box and pick **USDC** (SOL, USDC, USDT and cbBTC are listed first), type 2 SOL, pick **Standard**.
2. **GENERATE SWAP MESSAGE** fetches a quote. The Details block shows the route (which pools, the amount at each hop), the effective rate, the projected output (about 286.0 USDC), the fee and the slippage (0.1 %).
3. With 0.1 % tolerance the minimum you will accept is about 285.7 USDC. If the price moves worse than that before the transaction lands, the swap simply fails and nothing is spent but the fee.
4. The signer shows the instruction summary. Sign and scan back: a *Swapping with Jupiter…* box shows while the network accepts it, then turns into *Swap sent*. Look at the new USDC balance after **SYNC**.
{% endhint %}

{% hint style="success" %}
**Tip: The message is too large**

If the signer or wallet complains that the transaction is too large, set **Max Route Hops** to a lower number (it defaults to Unlimited every time the app loads and is not saved) and generate again. A shorter route is sometimes a slightly worse price but always a smaller transaction.
{% endhint %}

## Questions

### “Why does the quote change when I refresh?”

Because markets move. 🔃 Refresh rebuilds the swap with a new blockhash *and* a new quote. Anything you signed for the old request no longer applies.

### “The swap failed with a code like 0x1771. What does it mean?”

The wallet explains it in the message: what happened, the code (hex and decimal) with its name and the program it came from, and what to do. 0x1771 (6001) *SlippageToleranceExceeded* from Jupiter means the price moved more than your slippage allows, so the swap was stopped to protect you: refresh the quote, or choose a higher slippage or **Fast**. *Custom program error 0x1* from the System program means not enough SOL for a new token account.

### “Why does MAX leave some SOL when I swap from SOL?”

A swap from SOL opens a temporary wrapped-SOL account and, the first time, an account for the token you receive. Both need their rent (about 0.002 SOL each) for a moment, so **MAX** keeps about 0.004 SOL back; the wrapped-SOL rent comes back in the same transaction.

### “Does a Ledger work?”

With a limit: token and DeFi instructions need **Blind signing** switched on in the Ledger’s Solana settings. See the footnote \[2\] of the signer table (chapter 2).
