# 7. Solana: staking SOL

*Part II · Using each chain*

{% hint style="info" %}
**At a glance**

- What staking is and what you can lose
- Choosing a validator and reading commission
- The life cycle of a stake account
- Deactivating and withdrawing, step by step
{% endhint %}

Native staking **delegates** SOL to a validator: you keep ownership, the validator’s vote earns rewards for you, and the SOL sits in a separate *stake account* that belongs to your wallet. You do not hand the coins over; a stake account has your wallet as its authority.

![Figure 10. The life of a stake account.](../images/stake.png)

*Figure 10. The life of a stake account.*

## The details

Tap the **SOL** row: its popup holds **Transfer Asset**, **Stake SOL** and the **Jupiter swap**, each a fold (all folded when it opens; one open at a time). Open **Stake SOL** (Delegate Stake), choose a validator from the list (or paste/scan a validator vote account address manually) and an amount, then **GENERATE STAKING MESSAGE**.

**Trade options on SolanaInvent.ar.io** (the last entry of the **SOL** popup) opens the options page inside the wallet and connects the address you are looking at. You approve every transaction here, as with any other site. In dev mode it uses devnet test money. While options are open on devnet only, the page offers to switch: the wallet asks *Turn on dev mode and use devnet?* and changes nothing unless you say yes. Not shown for a 2/2 multisig wallet.

**Finding a validator.** The dropdown has a few well-known validators. For anything else choose **More…** (just below *Manual Input*): the wallet asks your Solana RPC node for every active validator (`getVoteAccounts`, the chain's own data, no third-party service) and shows them in a scrollable popup, **largest stake first**, with each one's stake and commission. Tap one and you are back on the stake dialog with its vote-account address filled in. The list has no names, so check any validator you do not know. It needs an RPC that allows this call; the free public node is rate-limited and may refuse it, in which case set your own RPC in Settings. Any validator that is not one of the listed ones gets a yellow warning, and the app asks once more before it builds the transaction, because a wrong or inactive vote account can earn nothing and lock your SOL while it is un-staked. Compare the address with the validator's own website or a block explorer first.

**Orca: stake ORCA, unstake xORCA, claim.** **ORCA** and **xORCA** (Orca's staked ORCA) are ordinary token rows. The **ORCA** popup has an extra **Stake ORCA** fold and the **xORCA** popup an extra **Unstake xORCA** fold, so you never need Orca's website. Both show your balance, the live exchange rate, what you receive (≈) and, for unstaking, the cooldown (7 days) and the date it can be claimed. xORCA's value in ORCA grows as rewards accrue. **Unstaking** burns the xORCA at once and fixes the ORCA you will get; no rewards accrue while waiting. That ORCA shows as its own row under xORCA, like staked SOL: *ORCA (cooling down - claim in N hours)*, valued at the ORCA you will receive and **counted in the total**. When the time is up it reads *ORCA (ready to claim)* and its button becomes **Claim**; tap it, sign, and the ORCA arrives in your wallet. Up to 64 unstakes can wait at the same time. The same cooldown rows (and the Claim button) also appear in the **Portfolio** page, counted in each box's total. Before every action the wallet re-reads Orca's program accounts from your node and checks them (right program, right token mints, your own token accounts, enough balance, a free slot); if anything looks unexpected it shows an error and **nothing is sent to the signer**. The transaction uses Orca's open-source xORCA staking program (`StaKE6XN…ZetLT`) and only its three documented actions (Stake, Unstake, Withdraw). A hardware wallet shows the program's data as raw bytes, while the Vault decodes it in words. It is built with the same safety gate as every other transaction.

Each stake account is a row under SOL (*Staked: n SOL (state)*, with its USD value and a button). A stake account moves through states: **Activating** → **Active** → (after you deactivate it) **Deactivating**, shown as "Cooling Down" with no action available — then once the epoch turns over, **Deactivated**, which is when **Withdraw** becomes available and your SOL (plus the rent reserve) returns to your wallet.

---

## Worked example: stake, then cash out

{% hint style="info" %}
**Example: Staking 3 SOL**

1. Tap the **SOL** row and open **Stake SOL** (a fold between Transfer Asset and the Jupiter swap). Pick a validator from the short list, or choose **More…** to see every active validator, largest stake first, with stake and commission.
2. Type 3 SOL. The wallet reminds you that a small amount stays in the stake account for *rent* and that you need a little free SOL for the fee.
3. **GENERATE STAKING MESSAGE**, sign, scan back. A new stake account appears as a row right under SOL (*Staked: 3 SOL (Activating)*).
4. After the next epoch change it turns *Active* and starts earning.

To stop: tap **Deactivate** on the stake row (it goes straight to the signing window). It shows *Cooling Down* with no action available. When the epoch turns over it becomes *Deactivated*; now **Withdraw** is offered and the SOL, plus the rent reserve, returns to your wallet.
{% endhint %}

## Worked example: stake ORCA, unstake xORCA, claim

{% hint style="info" %}
**Example: Staking 100 ORCA with Orca's xORCA, then cashing out**

1. Tap the **ORCA** row and open **Stake ORCA**. Type 100 (or **MAX**). The block shows your balance, the exchange rate and *You receive ≈* in xORCA.
2. **GENERATE STAKING MESSAGE**, sign, scan back. xORCA appears as its own token row; its value grows as Orca's rewards accrue.
3. To leave, tap the **xORCA** row and open **Unstake xORCA**. It shows the 7-day cooldown and the date the ORCA can be claimed. **GENERATE UNSTAKE MESSAGE**, sign, scan back. The xORCA is burned now and the ORCA amount is fixed; it earns nothing while waiting.
4. A new row appears under xORCA: *ORCA (cooling down - claim in N hours)*, valued at the ORCA you will receive and **counted in your total value**.
5. When the time is up the row reads *ORCA (ready to claim)* and its button becomes **Claim**. Tap it, sign, scan back: the ORCA is in your wallet again.

The same rows, with the same Claim button, are shown in a **Portfolio** box and counted in its total.
{% endhint %}

{% hint style="info" %}
**Note: What the wallet checks first**

Before each of these actions the wallet re-reads Orca's program accounts from your node (right program, right token mints, your own token accounts, enough balance, a free withdraw slot, cooldown over). If anything is unexpected it shows an error and nothing is sent to the signer. Up to 64 unstakes can wait at once. A hardware wallet shows this program's data as raw bytes; the Vault describes it in words.
{% endhint %}

{% hint style="info" %}
**Note: Commission and names**

The validator list shows each validator’s commission (the share of rewards it keeps) but **no names**: the list comes straight from the chain. Check any validator you do not know before delegating, for example on a validator explorer.
{% endhint %}

{% hint style="warning" %}
**Warning: Plan for the waiting**

Stake you deactivate is not available at once. Between deactivating and withdrawing at least one epoch passes (roughly two to three days). Do not stake money you may need this week.
{% endhint %}

## Checklist for a healthy stake

- The stake shows **Active** (not stuck in Activating after more than an epoch).
- You have a little unstaked SOL for fees.
- You know the validator’s commission and have not picked one only because it is first in a list.
- You tried Deactivate and Withdraw once with a small stake before staking something large.
