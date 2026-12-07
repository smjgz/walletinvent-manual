# Appendix A. Scenarios from start to finish

Longer walk-throughs that combine several chapters. Each starts from a made-up person and ends with a checked result.

## A1. From nothing to the first safe transfer

{% hint style="info" %}
**Story: Mei’s first evening**

Mei has 1.2 SOL on an exchange, a spare phone, and 30 minutes.
{% endhint %}

1. **Signer first (chapter 17).** On the spare phone: open the Vault, install it, then switch on airplane mode. Create a wallet; write the 12 words on paper; create the Secret QR and note its passcode separately.
2. **Show the address.** *Show an address → Solana*: a QR of the public address.
3. **Add it to the wallet (chapter 4).** On the everyday phone: wallet icon → scan. Confirm “new address” only after comparing the first and last characters with the Vault screen.
4. **Fund with a test (chapter 5).** Withdraw 0.05 SOL from the exchange to the new address. Wait for it. **SYNC**.
5. **Send back a little (chapter 13).** Transfer 0.01 SOL to the exchange’s deposit address (saved earlier as a *Send-to only* contact, chapter 4). Sign on the Vault, scan back, open the explorer link.
6. **Back up (chapter 19).** Export a JSON file, store it away from the phone.
7. **Check the site (chapter 23).** The dot is green; once, run the command-line checker (chapter 29).
8. Only now move the rest.

## A2. Bringing USDC from an exchange to Base and swapping to ETH

1. Add the EVM wallet (chapter 4); check the tag says **Base**. Keep a few dollars of ETH for gas: without gas you cannot sign anything on Base.
2. On the exchange withdraw USDC **on the Base network** to the wallet’s 0x address. Use a 1 USDC test first.
3. **SYNC**. The USDC appears (add the token if needed, chapter 20, only after checking the contract on the explorer).
4. **USDC → Uniswap Swap** to ETH (chapter 9): approve round, then swap round; read the minimum received on the signer.
5. Check the new ETH balance after SYNC.

## A3. A monthly housekeeping routine

| Task | Where | Time |
| --- | --- | --- |
| SYNC every wallet; look for tokens you do not recognise; hide spam | home, long-press a token | 3 min |
| Open Pending bridges: anything unfinished? | gas-token page | 1 min |
| Stake accounts: any “Deactivated” waiting for Withdraw? | Stake rows under SOL | 1 min |
| Export settings and store a fresh copy | Settings → Export | 2 min |
| Run the command-line checker | a trusted computer | 2 min |
| Check the signer: battery, offline, locked; the paper backups still readable | physical | 3 min |

## A4. A portfolio from a Keystone and a Vault

{% hint style="info" %}
**Example: One page for everything**

*Made-up: a Keystone holding EVM account 0 and Bitcoin Native SegWit; a Vault holding a Solana account.*

1. Pair the Keystone (chapter 15): tick the EVM account and the Bitcoin account.
2. After ADD, the **Group them into a portfolio?** page opens: it lists each Solana or Bitcoin address as one row and each EVM address on every network as its own row. Untick the networks you do not use. The name is filled in for you; change it to *Main*.
3. Add the Vault’s Solana address from its export QR in the same way.
4. Open the portfolio: the total on top, one box per address and chain. Press and hold a USDC row on the Ethereum box and drop it on the Base box: the Transfer window opens with the receiver locked, or the bridge chooser if several routes exist (USDC always uses Circle).
5. **SYNC** reads every box. A yellow warning on one box means the node was busy: tap its refresh.
{% endhint %}

## A5. A Hyperliquid session on a HyperEVM wallet

1. Pick **HyperEVM** in the network tag. The HyperCore block appears below the token block.
2. Drag a USDC row onto the HyperCore block to move 100 USDC to spot (chapter 9: sign once, or twice if an approve comes first).
3. Press **+ PERP**, choose the instrument, side, LIMIT with **Mid**, a small size in coin units; read the signer’s order lines; approve.
4. Watch the position; later use **CLOSE / CHANGE POSITION** (reduce-only).
5. To bring money back: drag the SPOT USDC entry onto the token list; sign the typed-data message with the Vault.

1. For a second opinion on the idea, tap **AI SUGGEST**, choose the trade duration, and pick an idea (Limit or Market entry); it only fills the form. Later read your results with **∑** and, if you want, copy the JSON or CSV into a chat for analysis.

{% hint style="warning" %}
**Warning: Perps money is not spot**

A perp trade uses the USDC of its own account (`crypto`, or `HIP-3:xyz` for a builder dex). Move it with **Move USDC** in the order window (a typed-data signature, Vault); a Unified or Portfolio Margin account needs no move.
{% endhint %}

## A6. A Bitcoin deposit and spend

1. In the Vault: *Create wallet → Bitcoin → Native SegWit*. *Show an address* gives the watch-only descriptor.
2. Add it in the wallet (scan or paste; a plain xpub is refused). The wallet shows the **next unused receive address**.
3. Send a small test from an exchange to that address. Wait for confirmations on mempool.space.
4. Spend: choose Normal fee, read the change line on the signer (“back to you”), approve, scan back.
5. After confirmation the change coin appears as a new coin on a fresh change address of the same account.

## A7. Replacing a lost phone

See chapter 27 for the table. The short version: seed phrase on paper → new Vault → import phrase → new Secret QR; wallet → Import the last JSON → compare addresses with the signer → tiny test transaction.
