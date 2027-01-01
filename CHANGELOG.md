# Changelog

## Version 1.14 · 1 January 2027

- Options page (chapter 24): Token-2022 tokens, with a warning on the approval; paying for a new token account when someone's usual one is broken.
- PDF rebuilt from the same source.

## Version 1.13 · 31 December 2026

- Options page (chapter 24): filling an order shows the worst price you accept.
- PDF rebuilt from the same source.

## Version 1.12 · 31 December 2026

- Options page (chapter 24): orders through the order book now work on devnet; mainnet still refuses them.
- PDF rebuilt from the same source.

## Version 1.11 · 31 December 2026

- Options page (chapter 24): the order book for buying and selling options; a site fee above 1% is refused, and orders are refused until the wallet knows the book's address.
- PDF rebuilt from the same source.

## Version 1.10 · 31 December 2026

- Options page (chapters 7 and 24): on mainnet the page offers to switch to devnet; the wallet asks first and changes nothing without a yes.
- PDF rebuilt from the same source.

## Version 1.9 · 31 December 2026

- SOL popup (chapters 7 and 24): new entry **Trade options on SolanaInvent.ar.io**, the options page inside the wallet; what the wallet checks before anything is signed.
- PDF rebuilt from the same source.

## Version 1.8 · 31 December 2026

- Connector (chapter 24): Developer mode is now a small **dev mode** checkbox beside the Solana RPC box.
- PDF rebuilt from the same source.

## Version 1.7 · 30 December 2026

- Connector (chapter 24): new section *Developer mode: Solana devnet*: the small **dev** button beside the Solana RPC box, the DEV MODE · DEVNET frame, what the Connector offers, what is refused.
- PDF rebuilt from the same source.

## Version 1.6 · 30 December 2026

- Security self-review (chapter 31): a second review of the whole code; fourteen new findings, all fixed, each with its own regression test; finding 4 (imported settings) closed; the recommendations updated (a longer passcode or a passkey).
- Lock (chapter 21): wrong passcodes now slow down (a wait after five wrong entries, growing up to 15 minutes), on the wallet and on the Vault.
- EVM networks (chapter 8): nodes must be https (plain http only for a node on your own computer), explorers https.
- PDF rebuilt from the same source.

## Version 1.5 · 29 December 2026

- Hyperliquid (chapter 9): **trailing stops** (perpetuals; in + PERP and Add SL/TP), **isolated margin** add / remove on an isolated position, **Send on Hyperliquid** to another address picked from your address list (contracts, vaults, sub-accounts, API wallets and system addresses are refused; a never-used address gets a warning), and **HYPE staking** (stake to a validator, unstake back to Spot after 7 days), with a worked trailing-stop example.
- Bridges (chapter 10): **guided routes** on a screen of their own: USDC from Solana or an EVM chain into HyperCore (adding HYPE for gas when the receiver has none), or from HyperCore out to Solana or an EVM chain; route chooser rows and a worked example added.
- Token popups (chapters 5 and 7): every block starts folded when the popup opens.
- PDF rebuilt from the same source.

## Version 1.4 · 19 December 2026

- App picture (chapter 3): the wallet's title bar now shows the new **walletinvent.ar.io** wordmark title with the fixed network box.
- EVM (chapter 9): the approvals button is now named **🛡 CHECK TOKEN APPROVALS**.
- Hyperliquid (chapter 9): TWAP and Scale descriptions made exact (slices, catch-up, randomize; equal-size scale orders); Unified Account and Portfolio Margin balance lines explained (USDC balance, held, available).
- PDF rebuilt from the same source.

## Version 1.3 · 18 December 2026

- Hyperliquid (chapter 9): new folded **TWAP / Scale order** option in + PERP (TWAP over 5 to 1440 minutes with a stop button for running ones; scale = 2 to 10 limit orders over a price range, one signature).
- Hyperliquid (chapter 9): **HLP vault** deposit and withdraw beside USDC lending (profit and loss shared, 4-day lock-up, HLP only).
- EVM (chapter 9): **Token approvals** (🛡 TOKEN APPROVALS in the wallet’s QR popup): quick check, full scan, revoke; an approve whose next step did not happen is offered for revoke, also after a restart (the chain is checked first).
- Hardware Signer (chapter 2 table): the newest firmware signs every Hyperliquid action the Vault signs.
- Bridges (chapter 10): **▶ START STEP 2 NOW** under the step-1 note of a Circle or Wormhole bridge: switches to the wallet that finishes, opens its Bridge block and starts Complete, which waits by itself.
- PDF rebuilt from the same source.

## Version 1.2 · 16 December 2026

- Hyperliquid (chapter 9): an unfilled entry is grouped with the stop loss and / or take profit placed with it; ✎ EDIT re-opens it in + PERP, then cancels the old order and places the new one (two signatures). A partly filled entry can only be cancelled.
- Vault pop-up (chapter 17): the "Load this key" warning appears once the box is ticked.
- PDF rebuilt from the same source.

## Version 1.1 · 16 December 2026

- Hyperliquid (chapter 9): Add SL/TP takes a take profit, a stop loss or both; one take profit or stop loss (a partial one, or one of a pair) can be changed by itself from the Orders list (the new order is placed first, then the old one is cancelled).
- Vault pop-up (chapter 17): new optional box "Load this key for next N min" (3 to 60 minutes, unticked by default, passkey Secret QR only), with its warning; Settings overview (chapter 18) updated to match.
- PDF rebuilt from the same source.

## Version 1 · 7 December 2026

- First public edition on GitHub and GitBook: Markdown chapters (5 parts, 31 chapters, 4 appendices), figures and the PDF.
- Matches the manual the app builds for its current release, including AI Suggest (market read, idea lists at 1.5R or better, sentiment scores), several partial take profits / stop losses, and the Add SL/TP window with folds.
- Chapter 3 now shows a picture of the real app (a portfolio and a HyperEVM wallet, sample data) instead of a schematic.
- Security sections describe properties, not internals. The release signer address is not printed in this public edition (check it in the app's integrity panel).
