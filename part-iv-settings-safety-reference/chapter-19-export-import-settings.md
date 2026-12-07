# 19. Export & import settings

*Part IV · Settings, safety & reference*

{% hint style="info" %}
**At a glance**

- Backing up and moving your setup in one JSON block
- Which keys exist and what each stores
- Partial import: only keys you paste change
- What is deliberately never exported
{% endhint %}

Export and Import are how you move to a new phone or browser, and how you keep a backup. Everything in the file is **non-secret by design**: preferences, watch-only addresses, public pairing data. A plain copy-paste JSON file is therefore a reasonable backup, as long as you remember that it tells whoever reads it which addresses are yours.

## The details

From Settings, **⬆️ EXPORT** shows all of your settings as one JSON block you can copy, or save with **TO JSON FILE** (the file is named `WalletInvent.ar.io_yyyymmdd_HHMMSS.json`, with the date and time); **⬇️ IMPORT** lets you paste a JSON block back in, or load a saved file with **FROM JSON FILE** (it fills the box so you can look at it; nothing changes until **SAVE & RELOAD**). On a brand-new browser the welcome page offers the same import. The passcode is not part of the file. It covers everything that is not secret: your Solana RPC, EVM networks and wallet networks, the Bitcoin node API, animated-QR tuning, saved wallets (Solana, EVM and Bitcoin), their names, Keystone pairings (fingerprint, path, kind), Bitcoin account descriptors (`btc_accounts`, public data only), which wallets are tagged multisig (public keys only — never the hot key, §16), the wallet-switch passcode preference, your own SPL / ERC-20 tokens (§20), hidden / ordered tokens and the home layout — but never the passcode itself (§21), which always has to be set up by hand on each device. An example:

```
{
  "custom_solana_rpc_url": "",
  "qr_version": "10",
  "qr_frame_interval_ms": "150",
  "solana_wallets_list": [
    "7xKqM3vP9tRd2sWb8nLh4cYf6gJe1aUo5zQiN2mXm9Pd"
  ],
  "last_solana_address": "7xKqM3vP9tRd2sWb8nLh4cYf6gJe1aUo5zQiN2mXm9Pd",
  "keystone_paired_wallets": {
    "7xKqM3vP9tRd2sWb8nLh4cYf6gJe1aUo5zQiN2mXm9Pd": {
      "fingerprintHex": "1a2b3c4d",
      "path": "m/44'/501'/0'",
      "kind": "sol"
    },
    "0x3f5a0c9e7d21b84a6f0e13c5d9b2a7468e1f0c2d": {
      "fingerprintHex": "1a2b3c4d",
      "path": "m/44'/60'/0'/0/0",
      "kind": "evm"
    }
  },
  "btc_api": { "main": "https://mempool.space/api" },
  "passcode_require_for_wallet_switch": "false",
  "additional_spl_tokens": {
    "57Q2HhPawWgj1UQz4oz7o6gg1RHNFZPmGjfoAt2s7AKq": {
      "name": "My Example Token",
      "symbol": "MYT",
      "decimals": 6
    }
  }
}
```

Importing only changes the keys present in the pasted JSON — anything you leave out is left exactly as it was.

All keys that can appear: `custom_solana_rpc_url`, `solana_explorer`, `evm_networks`, `last_evm_chain`, `evm_wallet_chain`, `btc_api`, `btc_accounts`, `qr_version`, `qr_frame_interval_ms`, `qr_custom_derivation_paths`, `tx_version`, `solana_wallets_list` (the list for every chain), `last_solana_address`, `wallet_names`, `send_only_addresses` (addresses marked Send-to only), `keystone_paired_wallets`, `multisig_wallets`, `passcode_require_for_wallet_switch`, `additional_spl_tokens`, `additional_evm_tokens`, `hidden_tokens`, `token_order`, `ui_layout`, `ui_layout_locked`. A key you do not have is simply absent. Unknown keys make an import refuse the whole file, so a typo cannot silently do the wrong thing.

---

## Moving to a new phone

{% hint style="info" %}
**Example: A five-minute migration**

1. On the old phone: *Settings → ⬆️ EXPORT → TO JSON FILE*. The file is named like `WalletInvent.ar.io_20261118_104500.json`.
2. Send it to the new phone by a private route (a cable, an encrypted chat to yourself).
3. On the new phone open the wallet; on the welcome page tap **Import from a JSON file** (or *Settings → ⬇️ IMPORT → FROM JSON FILE*). The box fills in so you can look; nothing changes until **SAVE & RELOAD**.
4. Set the passcode again (it is never exported), and **load the multisig hot key again** from its Secret QR if you use one.
5. Open a wallet, press **SYNC**, and confirm balances match. Delete the exported file from the transit route.
{% endhint %}

## Not exported, on purpose

| Item | Why |
| --- | --- |
| passcode / passkey | tied to this browser; set up again on each device on purpose |
| multisig hot key | a secret; load again from the Secret QR |
| exchange rates | fetched again |
| the built-in token list | only tokens *you* added are exported |

{% hint style="success" %}
**Tip: Import changes only what it contains**

If you paste a block with only `"qr_version": "12"`, only that setting changes; everything you leave out stays as it was. An unknown key, or JSON not made by Export, is refused and nothing changes (“Import failed”).
{% endhint %}

{% hint style="danger" %}
**Security: Treat the file as private**

It contains no secrets, but it lists your addresses, names, networks and pairing fingerprints. Store it as you would a bank statement.
{% endhint %}
