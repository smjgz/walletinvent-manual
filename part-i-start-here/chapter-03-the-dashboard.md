# 3. The dashboard

*Part I · Start here*

{% hint style="info" %}
**At a glance**

- The six blocks of the home page and what each does
- Moving and resizing blocks, and locking the layout
- How the page changes for EVM and Bitcoin wallets
- Reading the version line at the bottom
{% endhint %}

The home page is a wall of six blocks on a four-column grid. You can rearrange it, but you can never remove a block, and every block has a smallest and largest size so it always stays readable.

![Figure 6. The app: a portfolio (left) and a HyperEVM wallet with its HyperCore block (right). Sample data.](../images/app-view.png)

*Figure 6. The app: a portfolio (left) and a HyperEVM wallet with its HyperCore block (right). Sample data.*

## The details

The home page is a wall of six blocks on a 4-column grid. **Top block:** the green / amber / red site-integrity dot, the app title and the ℹ️ help button. **Total value:** your staked SOL plus your token balances as one USD figure. **Action block:** **SYNC** (re-fetch balances and stake accounts), **SOLSCAN** (open this wallet on the explorer — Solscan, the EVM network's explorer, or mempool.space for Bitcoin), the wallet icon (manage wallets, see §4) and the ⚙️ gear (Settings, see §18); when the block is made small only the icons show. **Address block:** shows the wallet's name (small) or its address (wide); tap it for a popup with the QR code and the address, and tap either to copy. **Token Assets & Balances:** SOL and every SPL token with a non-zero balance; tap one to transfer or swap it (opens as a popup). **Stake accounts** are asset rows too: each one sits right under SOL as *Staked: n SOL (state)* with its value and the right action button (Deactivate, Cooling Down or Withdraw). There is no separate staking block, so the token block uses all the height down to the action bar. To stake, tap SOL and open **Stake SOL** in its popup.

**Layout.** Settings → Dashboard: **UNLOCK VIEW** lets you drag a block to another place (touch: press and hold) and resize it with the corner handle at its bottom-right; sizes snap to whole tiles. **LOCK VIEW** freezes it (a small lock shows on the gear). **RESET VIEW** returns to the default locked view. Blocks can never be added or removed, and each has a smallest and largest size so it always stays readable: heights snap to 0.5, 1, 2, 3 or 4 tiles (a 0.5 strip, from 3 wide, is for one long line such as the address) and widths to 1–4; top, total, actions and address go from 1×0.5 to 4×2; tokens 4×1 to 4×4; staking 2×1 to 4×4 (they grow to fit up to 6 entries, then scroll inside the block). Text and icons are scaled to fill each block. The view is saved in this browser and is part of Export / Import. On a wide screen the wall stays 4 columns wide in the centre.

The tiny line at the very bottom shows the version of this site, its build time in UTC (`built.utc.YYYYMMDD.HHMMSS`) and, only when you use a custom RPC node, its host (`rpc:api.devnet...`).

**On EVM and Bitcoin wallets** the same blocks adapt: the token block lists the native coin and ERC-20 tokens (EVM) or the account balance, address type and coin count (Bitcoin); Staking and the Jupiter swap are hidden; the 🌐 button reads **EXPLORER** and opens the explorer of that network; the title bar shows a network tag (EVM: tap it to switch network; Bitcoin: *Bitcoin*). The address block shows the wallet's address (Bitcoin: the next unused receive address).

---

## Arranging the wall

![Figure 7. The home wall as a grid of tiles.](../images/grid.png)

*Figure 7. The home wall as a grid of tiles.*

{% hint style="info" %}
**Example: A wider token list, a slimmer address**

You hold many tokens and want to see more of them at once.

1. Open **Settings → View** (the section is called Dashboard in the reference text) and press **UNLOCK VIEW**.
2. Drag the **Token Assets & Balances** block (on a touch screen: press and hold first) to sit directly under the total value.
3. Pull its bottom-right corner handle down until it is 4 tiles high. Sizes snap to whole tiles, so it jumps cleanly.
4. Shrink the **Address** block to a thin 0.5-tile strip, 4 columns wide. That size is made for one long line.
5. Press **LOCK VIEW**. A small lock appears on the gear so nobody changes it by accident. The layout is saved in this browser and is included in Export (chapter 19).
{% endhint %}

## The same blocks on other chains

| Block | Solana wallet | EVM wallet | Bitcoin wallet |
| --- | --- | --- | --- |
| Title bar | tag reads *Solana* | network tag (tap to switch network) | tag reads *Bitcoin* |
| Total value | staked SOL + tokens | native coin + tokens | account balance |
| Actions: explorer | SOLSCAN | EXPLORER (that network) | EXPLORER (mempool.space) |
| Address | the address | the address | next unused receive address |
| Token block | SOL + SPL tokens | native coin + ERC-20 tokens | address type and coin count |
| Staking / Jupiter | shown | hidden | hidden |
| Theme | purple / green | blue / grey | Bitcoin orange accents |

## Questions

### “Why does my layout look different on the wide monitor?”

On a wide screen the wall stays four columns wide in the centre, so the same layout is simply surrounded by blank space. Heights and widths are in tiles, not pixels.

### “What do the little characters on the last line mean?”

The footer line shows the site version, its build time in UTC as `built.utc.YYYYMMDD.HHMMSS`, and, only if you use a custom RPC node, its host. The same stamp is in the Chrome extension’s version, so you can see that the extension and the site are from one build.
