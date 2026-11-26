OmniFranc
=========================================

What is the Omni Layer
----------------------

The Omni Layer is a communications protocol that uses the USFranc block chain to enable Smart Properties (tokens), Managed Tokens, Crowdsales, Non-Fungible Tokens (NFTs), and a Decentralized Exchange. A common analogy that is used to describe the relation of the Omni Layer to USFranc is that of HTTP to TCP/IP: HTTP, like the Omni Layer, is the application layer to the more fundamental transport and internet layer of TCP/IP, like USFranc.

What is OmniFranc
-----------------

OmniFranc is a fast, portable Omni Layer implementation built on the USFranc blockchain (Scrypt PoW, 2.5-minute block target, 90,000,000,000 USFF issued at Block 1, 0 ongoing block subsidy from Block 2 onward with a consensus-enforced 60% Block Miner / 40% Block 1 Main Wallet (`USFRANCMAINWALLET`) transaction fee split). It requires no external dependencies extraneous to USFranc Core, and is native to the USFranc network (`U...` Legacy addresses, `M...` P2SH SegWit addresses, and `usff1q...` Bech32 SegWit addresses) on default P2P port `19777` and RPC port `9332`. It supports full wallet and node modes across Windows, Linux, and macOS, with all Omni Layer features active from Block 1.

### USFranc Core & OmniFranc Specifications

* **Ticker Symbol:** `USFF`
* **Consensus Algorithm:** Proof-of-Work (Scrypt: $N=1024, r=1, p=1$)
* **Target Block Time:** 150 seconds (2.5 minutes)
* **Difficulty Retargeting:** Every 2,016 blocks (302,400 seconds / 3.5 days)
* **Maximum Supply:** 90,000,000,000 USFF (100% issued at Block 1; 0 ongoing block subsidy)
* **Transaction Fee Split (Block 2+):** 60% to the Block Miner | 40% to the Block 1 Main Wallet (`USFRANCMAINWALLET`), enforced at the consensus level
* **Decimal Precision:** 8 decimal places (`1 USFF = 100,000,000` base units)
* **Default Ports (Mainnet):** P2P `19777` | RPC `9332` | Tor `9333`
* **Address Formats (Mainnet):**
  * Legacy P2PKH: starts with `U` (prefix `68`)
  * SegWit P2SH: starts with `M` (prefix `50`) / Legacy P2SH `3` (prefix `5`)
  * Native SegWit Bech32: starts with `usff1q` (HRP `usff`)
* **Omni Layer Activation:** All Omni Layer features (Smart Properties, Crowdsales, Managed Tokens, MetaDEX, Non-Fungible Tokens) active from Block 1

For more information, see [https://usfranc.com](https://usfranc.com).

Current feature set:
--------------------

* Broadcasting of simple send (tx 0) [doc](src/omnicore/doc/rpc-api.md#omni_send), and send to owners (tx 3) [doc](src/omnicore/doc/rpc-api.md#omni_sendsto)

* Obtaining an Omni Layer balance [doc](src/omnicore/doc/rpc-api.md#omni_getbalance)

* Obtaining all balances (including smart property) for an address [doc](src/omnicore/doc/rpc-api.md#omni_getallbalancesforaddress)

* Obtaining all balances associated with a specific smart property [doc](src/omnicore/doc/rpc-api.md#omni_getallbalancesforid)

* Retrieving information about any Omni Layer transaction [doc](src/omnicore/doc/rpc-api.md#omni_gettransaction)

* Listing historical transactions of addresses in the wallet [doc](src/omnicore/doc/rpc-api.md#omni_listtransactions)

* Retrieving detailed information about a smart property [doc](src/omnicore/doc/rpc-api.md#omni_getproperty)

* Retrieving active and expired crowdsale information [doc](src/omnicore/doc/rpc-api.md#omni_getcrowdsale)

* Non-Fungible Tokens (NFTs) creation, minting, transfer, and range metadata management

* Sending a specific USFF amount to a receiver with referenceamount in `omni_send`

* Creating and broadcasting transactions based on raw Omni Layer transactions with `omni_sendrawtx`

* Functional UI for balances, sending and historical transactions (`omnifranc-qt`)

* Creating any supported transaction type via RPC interface (`omnifrancd` / `omnifranc-cli`)

* Support for class B (multisig) and class C (op-return) encoded transactions

* Support of unconfirmed transactions

* Creation of raw transactions with non-wallet inputs
