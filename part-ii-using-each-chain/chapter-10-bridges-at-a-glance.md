# 10. Bridges at a glance

*Part II · Using each chain*

{% hint style="info" %}
**At a glance**

- Every bridge route in one table
- Why bridges are two steps and what to do after step 1
- Mayan: one signature, no second step
- Resuming a bridge when the pending list is gone
- Guided routes: USDC into HyperCore or out to another chain, on one screen
{% endhint %}

A bridge moves value *between chains*. Bridges that burn on one side and mint on the other (Circle) or lock and release (rollups, Wormhole) have two stages that happen on different chains, so they need two signatures at two moments. The wallet remembers unfinished bridges in the browser that started them and offers **Complete** where it belongs.

![Figure 12. A Circle CCTP bridge has two steps on two chains.](../images/cctp.png)

*Figure 12. A Circle CCTP bridge has two steps on two chains.*

## The details

Every bridge block only appears when the selected asset and network have a real route, and is hidden otherwise. The Circle, Wormhole and rollup-withdrawal routes are two-step: **start** on the source side, then **Complete** (or claim) on the receiving side. Unfinished ones are listed in the same block and survive closing the page.

**What to do after step 1.** When the first transaction succeeds, the *transaction succeeded* window shows a boxed note: **✅ STEP 1 DONE** and **➡️ NEXT, STEP 2** — which wallet to open, which asset to tap, the button to press (**Complete**), how long to wait first and what that wallet needs (a little gas). EVM-to-EVM Circle transfers go on by themselves: after Circle confirms, the same wallet asks you to sign the mint. A rollup withdrawal says how many days to wait before claiming it on the official bridge. The same pending list stays in the Bridge block if you close the window. **Mayan** and the HyperEVM ⇄ HyperCore move are single-transaction: their window says *nothing more to do*.

**▶ START STEP 2 NOW.** Under that note, a Circle (CCTP) or Wormhole bridge whose second step is finished by another wallet also shows a highlighted **▶ START STEP 2 NOW** button. Tap it right away; you don't have to wait. It switches to the wallet that finishes (asking for your passcode if wallet switches are protected), and on an EVM wallet to the destination network. Then it opens that wallet's Bridge block and taps **Complete** on the bridge for you. Complete waits for Circle / the Wormhole guardians on its own (the block shows the seconds), then asks you to sign, with the same checks as always. If the receiving wallet is not in this app, there is no button and a line says so. The old way (switch, tap an asset, Complete) works exactly as before. An EVM-to-EVM Circle transfer already continues on its own while the page stays open. A native ETH withdrawal (claim after about 7 days) has no button.

**Guided bridge routes: USDC into HyperCore, or out to another chain.** Getting USDC from Solana or an EVM chain into **HyperCore** takes several steps (and a brand-new receiver also needs a little HYPE for gas). The guided route puts them all on **one screen of its own**:   
• **Into HyperCore:** open the **USDC** of a Solana wallet or of a Circle (CCTP) chain and tap **🚀 BRIDGE TO HYPERCORE**. Pick the HyperCore account (an EVM wallet of yours that you can open) and the amount; the screen reads that wallet's HYPE first and shows the route: **get HYPE for gas** on HyperEVM (1 USDC through the Mayan add-on, only if it has none), **move some HYPE to HyperCore** (half, at most 0.1; only if HyperCore has none), **bridge the USDC** to HyperEVM with Circle (Standard, free) and **Complete** it, then **move it into HyperCore**. Steps that are not needed are greyed out.   
• **Out of HyperCore:** on the **USDC SPOT** entry of the HyperCore block tap **🚀 BRIDGE TO ANOTHER CHAIN**, pick the chain and a receiving wallet from your list: HyperCore → HyperEVM, then Circle to Solana or the EVM chain, then **Complete** there (the receiver needs a little gas). Before anything is signed it checks that every step can finish (HYPE for gas on HyperCore and HyperEVM, gas on the receiving side) and refuses to start if not.   
• **On the screen** each step is a card: done ✓, the one to do now, or waiting, with who signs it. The step to do now has one button: **▶ SIGN STEP k OF N**, or **🔁 SWITCH TO \<wallet\> ON \<network\>** when another wallet or network signs it (the route stays open and the screen comes back after the switch). It shows the balances it watches and moves on by itself when a step's result arrives (checked every 15 seconds). **LATER** closes the screen and leaves a small **🚀 STEP k OF N** button bottom left; **STOP ROUTE** forgets the route (nothing already sent is undone: a burned bridge can still be finished with Complete in its Bridge block).   
• **The same checks as always:** every step runs the same code and shows the same confirmation as its own single-step block (Bridge USDC, HyperEVM ⇄ HyperCore, Mayan), and each is signed on its own. Signing a step a second time while its result has not arrived asks first. A route is remembered in this browser for 24 hours.

**Mayan (swap & bridge between Solana and EVM chains).** One signature, no second step: Mayan delivers on the other chain by itself, usually in a few minutes, and can swap on the way (you choose the token you receive). Every EVM chain of the wallet that Mayan supports is offered as a destination and its **gas token is always in the list** (ETH, BNB, POL, AVAX, **HYPE** on HyperEVM, **MON** on Monad): that is how a new wallet gets its first gas. Sei is not on Mayan's list, so it is not offered. **Funding a new, empty wallet with gas** (HYPE on HyperEVM, MON on Monad, BNB on BNB Chain...): from a **Solana** wallet (SOL, USDC...) or from **another EVM** wallet (e.g. ETH on Base, Ethereum or Arbitrum → HYPE on HyperEVM) open Mayan, pick the destination chain, leave the receive token on its **gas token**, pick the new wallet as recipient and send a small amount first. From an EVM wallet the destination list shows Solana first, then every other chain Mayan serves (never the chain you are on). The source chain needs its own gas (ETH on Base), and a token other than the coin needs an exact-amount approval first (&ldquo;step 1 of 2&rdquo;). Dragging USDC onto an empty wallet proposes the USDC route (Circle), so for the first gas drag the coin (ETH/SOL) or use the Mayan form and choose the gas token as the receive token; once the wallet has gas, USDC can go by Circle. A HYPE balance already on HyperCore can be moved to HyperEVM with the HyperCore transfer button. Always check the recipient address before signing: the Vault shows the order's contract and amount but cannot read the destination. **Privacy:** a bridge does not unlink wallets. Mayan&rsquo;s public explorer shows the source transaction together with the transaction that delivered the funds, and it can be searched by transaction or by wallet address, so anyone can connect the sending wallet to the new one. Progress is under *Recent Mayan transfers* in its block (Track / Status). It is offered for any token with a route, except USDC, which uses Circle CCTP.

- **USDC (Circle CCTP)**: Solana &harr; Ethereum, Base, Arbitrum, OP, Polygon, HyperEVM, Avalanche, Monad, Sei. Burn here, mint there. Standard is free (from Ethereum about 15–19 min); Fast (Ethereum only as a source) costs a small Circle fee (seconds). From Avalanche, Monad, Sei and HyperEVM only Standard exists, and Circle attests it quickly.
- **ETH Ethereum &harr; Base / OP / Arbitrum**: each rollup's own canonical bridge, you pay only gas. Deposits arrive in minutes; withdrawals to Ethereum take about 7 days, then are claimed on the official bridge site.
- **WETH Solana &harr; ETH (Wormhole)**: see the next section.
- **HYPE / USDC / linked tokens HyperEVM &harr; HyperCore**: on a HyperEVM wallet only, see §9b. Moves spot balances between Hyperliquid's two layers at the same address.
- **USDC Solana / an EVM chain &harr; HyperCore, guided**: the guided bridge routes above (Circle through HyperEVM, every step on one screen).
- Anything else (e.g. Polygon or BNB ETH, L2 → L2) has no native route here: go through Ethereum.

**Resume a bridge from a transaction hash.** Unfinished bridges are remembered in the browser that started them. If you lost that list (new browser, other phone, cleared cache), open the page of the chain's own coin (ETH, SOL, BTC… i.e. the gas token) in either wallet type and open **Resume a bridge**. Paste the hash of the **first step on the source chain**:

- **Circle USDC:** the transaction that **burned** the USDC (called *depositForBurn* on an explorer). Not the approval before it, and not the mint after it.
- **Wormhole ETH / WETH:** the transaction that **sent** it (*wrapAndTransferETH* on an EVM chain, or the *transfer* on Solana).
- A bare hash (`0x` + 64 characters, or a long Solana signature) or a whole explorer link both work. The wallet asks Circle and reads Wormhole's message out of the transaction, shows you the amount, the two chains and the recipient, and adds the bridge back to the Pending list. Nothing is signed or sent at that step. Then open the receiving wallet and tap **Complete** as usual.
- If it says *Not found*, check it is the first step and wait a few minutes (Circle needs to see the burn). If it says the recipient does not belong to any of your Solana wallets, add the receiving wallet first (§4) and try again.

---

## Route chooser

| You hold | You want | Route here | Time |
| --- | --- | --- | --- |
| USDC on Solana | USDC on Base / Ethereum / Arbitrum / OP / Polygon / HyperEVM / Avalanche / Monad / Sei | Circle CCTP | Standard: free, Ethereum about 15–19 min |
| USDC on Ethereum | USDC on Solana | Circle CCTP (Fast costs a small fee) | seconds with Fast |
| ETH on Ethereum | ETH on Base / OP / Arbitrum | the rollup’s own bridge | minutes in; about 7 days out |
| ETH on Ethereum | WETH on Solana | Wormhole | about 15–20 min |
| a token with a route | the same on the other side, swapped on the way | Mayan | usually a few minutes |
| HYPE / USDC on HyperEVM | the same on HyperCore | direct, same address | seconds |
| USDC on Solana / an EVM chain | USDC on HyperCore | guided route (Circle via HyperEVM, one screen) | Standard: minutes, then seconds |
| USDC on HyperCore | USDC on Solana / an EVM chain | guided route (HyperEVM, then Circle) | Standard: minutes |
| anything else | anything else | none: go via Ethereum |  |

{% hint style="info" %}
**Example: 200 USDC from Solana to Base, with Circle**

*Made-up: Main-Sol holds 200 USDC and 0.5 SOL. The destination is the Base wallet* `0x3f5a…0c2d`*, which holds a little ETH for gas.*

1. Open the Solana wallet’s **USDC → Bridge USDC**, choose destination **Base** and the receiving wallet, amount 200.
2. Sign. The success window shows a boxed note: **✅ STEP 1 DONE** and **➡️ NEXT, STEP 2**: which wallet to open, which asset to tap, the button to press (Complete), how long to wait, and what that wallet needs (a little gas).
3. Circle attests the burn. Open the *Base* wallet, tap **USDC**, find the pending transfer and press **Complete**. Sign the mint.
4. After **SYNC**, 200 USDC (minus any Circle fee, none for Standard) is on Base.

For EVM-to-EVM Circle transfers the second step is offered automatically: after Circle confirms, the same wallet asks you to sign the mint.
{% endhint %}

{% hint style="info" %}
**Example: Resume after a phone swap**

You started a bridge on an old phone and the Pending list is empty on the new one. Open the page of the chain’s own coin (ETH, SOL…) in either wallet type and press **Resume a bridge**. Paste the hash of **step 1**:

- Circle USDC: the transaction that **burned** the USDC (*depositForBurn* on an explorer), not the approval before it and not the mint after it.
- Wormhole: the transaction that sent it (*wrapAndTransferETH* on EVM, or the transfer on Solana).

A bare hash or a whole explorer link both work. The wallet asks Circle, reads Wormhole’s message out of the transaction, shows the amount, the two chains and the recipient, and adds it back to Pending. Nothing is signed at this step.
{% endhint %}

## Guided routes into and out of HyperCore

USDC into **HyperCore** needs up to four steps on up to two wallets, and the receiving wallet may first need HYPE for gas. The guided route keeps them on **one screen of its own**, one card per step; the card of the step to do now has the only button, **▶ SIGN STEP k OF N** or **🔁 SWITCH TO** the wallet and network that signs it. Every step runs the same code and shows the same confirmation as its single-step block, and is signed on its own.

{% hint style="info" %}
**Example: 50 USDC from Solana into a new HyperCore account**

*Made-up: Main-Sol holds 60 USDC and some SOL. The EVM wallet* `0x3f5a…0c2d` *is brand new: no HYPE anywhere.*

1. Open Main-Sol's **USDC**, tap **🚀 BRIDGE TO HYPERCORE**, pick `0x3f5a…0c2d`, amount **50**. The screen shows four steps, because the receiver has no HYPE.
2. **Step 1** (Main-Sol): 1 USDC → HYPE on HyperEVM through Mayan. When the HYPE arrives the card turns ✓.
3. **Step 2** is signed by `0x3f5a…0c2d` on HyperEVM: tap **SWITCH**, then sign the move of some HYPE to HyperCore (half, at most 0.1).
4. **Step 3**: back on Main-Sol, sign the Circle burn of 50 USDC (Standard). Then the card asks for **Complete** on HyperEVM: switch and sign the mint when Circle confirms.
5. **Step 4**: sign the move of the USDC into HyperCore. The screen shows **✅ ALL 4 STEPS DONE**.

A receiver that already has HYPE on both layers skips steps 1 and 2.
{% endhint %}

The way out is the same in reverse: **🚀 BRIDGE TO ANOTHER CHAIN** on the HyperCore **USDC SPOT** entry. It refuses to start unless every step can finish (HYPE for gas on HyperCore and HyperEVM, a little gas for the receiver).

## Funding a new, empty wallet with gas

A wallet with no gas cannot sign anything, so the first gas has to arrive from somewhere else. Mayan does this in one signature from the source chain and the receiving wallet needs nothing.

| You hold | New wallet is on | Receive token | Way |
| --- | --- | --- | --- |
| SOL / USDC on Solana | any chain Mayan serves | the destination’s gas token (ETH, BNB, POL, AVAX, **HYPE**, **MON**) | Mayan from the Solana wallet |
| ETH on Base / Ethereum / Arbitrum / OP … | HyperEVM, Monad, BNB Chain … | HYPE, MON, BNB … | Mayan from the EVM wallet |
| HYPE on HyperCore (same address) | HyperEVM | HYPE | HyperCore transfer button, seconds |
| anything | Sei | none | Mayan does not serve Sei: go via Ethereum or an exchange |

{% hint style="info" %}
**Note: Funding a new wallet this way does not unlink it from the old one**

Mayan’s public explorer shows the source transaction together with the transaction that delivered the funds, and it can be searched by transaction or by wallet address, so anyone can connect the two wallets.
{% endhint %}

{% hint style="info" %}
**Example: first HYPE for a new HyperEVM wallet, from Base**

*Made-up: Main-Base holds 0.05 ETH. New-HL is an empty HyperEVM wallet.*

1. Open the Base wallet’s **ETH → 🌉 Mayan Bridge (gas-less)**. Choose destination **HyperEVM**; the receive token already says **HYPE (gas token)**.
2. Choose **New-HL** as recipient, enter a small amount (for example 0.002 ETH) and wait for the quote. Check the estimate, then send.
3. Sign once. Mayan delivers HYPE on HyperEVM in a few minutes (progress under *Recent Mayan transfers*).
4. Now New-HL has gas: bigger amounts, and USDC by Circle, work normally.
{% endhint %}

Suggestions:

- **Send a small amount first** and check the recipient address: the Vault shows the contract and the amount of the order but cannot read the destination.
- **Gas first, USDC later.** Dragging USDC onto an empty wallet proposes the USDC route (Circle), which needs gas on the receiving side for its second step. Drag the coin (ETH, SOL) instead, or use the Mayan form and pick the gas token as the receive token.
- A token that is not the coin (USDC, say) on an EVM chain first needs an exact-amount approval (“step 1 of 2”); the coin goes in one step.
- The source chain needs its own gas as well (a little ETH on Base).
- From an EVM wallet the destination list shows Solana first, then every other Mayan chain, never the chain you are on.

## Troubleshooting a bridge

| Message | Meaning | Do |
| --- | --- | --- |
| Not found | the first step is not visible yet, or you pasted another transaction | wait a few minutes (Circle needs to see the burn); check it is step 1 |
| recipient does not belong to any of your Solana wallets | the receiving wallet is not saved | add it (chapter 4), try again |
| step 2 needs gas | the receiving wallet has none of the native coin | send it a little first |
