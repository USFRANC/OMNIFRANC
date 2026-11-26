OmniFranc v0.18.2 (USFranc Omni Layer)
======================================

OmniFranc v0.18.2 is the official Omni Layer implementation built natively on the USFranc (`USFF`) Layer-1 blockchain. All Omni Layer features — including Smart Properties, Crowdsales, Managed Tokens, Send-to-Owners (`STO`), MetaDEX, Non-Fungible Tokens (`NFTs`), and arbitrary data anchoring (`omni_sendanydata`) — are active from Block 1.

Please report bugs using the issue tracker on GitHub:

  https://github.com/usfranc-project/omnifranc/issues


Table of contents
=================

- [USFranc & OmniFranc Consensus Highlights](#usfranc--omnifranc-consensus-highlights)
- [Running and Upgrading](#running-and-upgrading)
  - [How to upgrade](#how-to-upgrade)
  - [Compatibility with USFranc Core](#compatibility-with-usfranc-core)
- [Features](#features)
  - [Segregated Witness and USFranc Address Formats](#segregated-witness-and-usfranc-address-formats)
  - [Transactions to anchor arbitrary data](#transactions-to-anchor-arbitrary-data)
  - [Querying USFranc address balances](#querying-usfranc-address-balances)


USFranc & OmniFranc Consensus Highlights
========================================

- **Base Currency:** Universal Standard Franc (`USFF`)
- **Consensus Algorithm:** Scrypt Proof-of-Work ($N=1024, r=1, p=1$)
- **Target Block Time:** 150 seconds (2.5 minutes)
- **Maximum Supply (`MAX_MONEY`):** 90,000,000,000 USFF (100% issued at Block 1; 0 ongoing block subsidy from Block 2+)
- **Transaction Fee Split (Block 2+):** 60% to the Block Miner | 40% to the Block 1 Main Wallet (`USFRANCMAINWALLET`), enforced at the consensus level (`bad-cb-mainwallet-fee`)
- **Mainnet Ports:** P2P `19777` | RPC `9332` | Tor `9333`


Running and Upgrading
=====================

How to upgrade
--------------

If you are running USFranc Core or an older version of OmniFranc, shut it down. Wait until it has completely shut down, then copy the new version of `omnifrancd`, `omnifranc-cli`, and `omnifranc-qt`. On Microsoft Windows the installer can be used to automate these steps.

Compatibility with USFranc Core
-------------------------------

OmniFranc shares the exact USFranc Layer-1 consensus rules (`USFrancCore`) and can be used alongside or as an Omni-enabled node on the USFranc network.


Features
========

Segregated Witness and USFranc Address Formats
----------------------------------------------

OmniFranc supports all native USFranc mainnet address formats:
- Legacy P2PKH starting with `U` (prefix `68`)
- SegWit P2SH starting with `M` (prefix `50`) / `3` (prefix `5`)
- Native SegWit Bech32 starting with `usff1q` (HRP `usff`)


Transactions to anchor arbitrary data
-------------------------------------

Two transaction types are available to anchor arbitrary data on-chain (`omni_sendanydata` and `omni_createpayload_anydata`). This allows the creation of overlay protocols on top of the OmniFranc protocol, or storing arbitrary payload data in the USFranc blockchain.

**Example of sending and pulling data**

Sending the hex-encoded data `497420776f726b7321`:

```bash
$ omnifranc-cli "omni_sendanydata" "U..." "497420776f726b7321"
```

After a confirmation:

```bash
$ omnifranc-cli "omni_gettransaction" "<txid>"
```

For more details, please see the descriptions of the RPCs in [rpc-api.md](rpc-api.md):

- [`omni_sendanydata`](rpc-api.md#omni_sendanydata)
- [`omni_createpayload_anydata`](rpc-api.md#omni_createpayload_anydata)


Querying USFranc address balances
---------------------------------

An optional address index database allows querying any USFranc (`USFF`) balance or listing transactions of any address:

- [`getaddresstxids`](rpc-api.md#getaddresstxids)
- [`getaddressdeltas`](rpc-api.md#getaddressdeltas)
- [`getaddressbalance`](rpc-api.md#getaddressbalance)
- [`getaddressutxos`](rpc-api.md#getaddressutxos)
- [`getaddressmempool`](rpc-api.md#getaddressmempool)
- [`getblockhashes`](rpc-api.md#getblockhashes)
- [`getspentinfo`](rpc-api.md#getspentinfo)
