# 11. Wormhole: ETH ⇄ WETH on Solana

*Part II · Using each chain*

{% hint style="info" %}
**At a glance**

- ETH to WETH on Solana and back, with Wormhole
- Which chains are supported and which are not
- The small signing rounds and the 0.01 SOL budget
- What to do if the guardians’ message stalls
{% endhint %}

Wormhole moves ETH between EVM chains and Solana as *WETH* (a wrapped token on Solana). The “guardians” are Wormhole’s validators: they must sign a message that says the ETH was locked before Solana will mint WETH. That wait is why this route takes about 15–20 minutes.

## The details

**ETH → Solana.** On an EVM wallet with ETH selected on Ethereum, Arbitrum, OP or Base, open *Bridge ETH to Solana*, choose the receiving Solana wallet, enter the amount and sign in the Vault. After the guardians sign (about 15–20 minutes), switch to the Solana wallet, tap the WETH token and press **Complete**. Finishing takes a few small signing rounds (signature checks, then the final step); each is simulated first. Budget about 0.01 SOL for fees and rent.

**Solana → ETH.** Select a *WETH (Wormhole)* token on the Solana wallet, open *Bridge WETH to ETH*, choose the EVM recipient and sign once. A minute or two later, switch to the receiving EVM wallet, tap ETH and press **Complete**: it pays real ETH. That wallet needs a little gas.

- **Only the chain a WETH came from pays out native ETH.** WETH made from Ethereum goes back to Ethereum; Arbitrum / OP / Base-made WETH goes back to its own chain. For another network, bridge to Ethereum, then use the ETH bridge.
- Polygon, BNB Chain, HyperEVM, Avalanche, Monad and Sei have no native-ETH route and are never offered.
- Amounts use 8 decimals; a tiny remainder (under 0.00000001 ETH) stays with you.
- If the Solana token for a chain is not registered, the wallet refuses to send, so nothing can get stuck.
- The guardians' message is fetched from `api.wormholescan.io`. If anything stalls, the official Portal bridge can finish any started transfer.

---

## Worked example, both directions

{% hint style="info" %}
**Example: 0.05 ETH to Solana and back**

**Out.** On an EVM wallet with ETH selected on Ethereum, Arbitrum, OP or Base, open **Bridge ETH to Solana**, choose the receiving Solana wallet, enter 0.05, sign in the Vault. Wait about 15–20 minutes. Switch to the Solana wallet, tap the **WETH** token and press **Complete**. Finishing takes a few small signing rounds (signature checks, then the final step); each is simulated first. Budget about **0.01 SOL** for fees and rent. **Back.** On the Solana wallet select the WETH (Wormhole) token, open **Bridge WETH to ETH**, choose the EVM recipient and sign once. A minute or two later switch to the receiving EVM wallet, tap **ETH** and press **Complete**: it pays real ETH. That wallet needs a little gas.
{% endhint %}

{% hint style="info" %}
**Note: Only the chain it came from pays out**

WETH made from Ethereum goes back to Ethereum; Arbitrum-, OP- or Base-made WETH goes back to its own chain. For another network, bridge to Ethereum first, then use the ETH bridge. Polygon, BNB Chain, HyperEVM, Avalanche, Monad and Sei have no native-ETH route and are never offered. Amounts use 8 decimals; a remainder under 0.00000001 ETH stays with you.
{% endhint %}

{% hint style="success" %}
**Tip: If it stalls**

The message comes from api.wormholescan.io. If a transfer does not finish, the official Portal bridge can complete any started transfer; or use **Resume a bridge** (chapter 10) with the hash of the first step.
{% endhint %}
