# Changelog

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
