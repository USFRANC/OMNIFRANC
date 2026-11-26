OmniFranc (USFranc Omni Layer) integration/staging tree
=======================================================

What is the Omni Layer
----------------------
The Omni Layer is a communications protocol that uses the USFranc blockchain (`USFF`) to enable features such as smart properties, managed tokens, crowdsales, Non-Fungible Tokens (NFTs), and decentralized peer-to-peer exchanges. A common analogy that is used to describe the relation of the Omni Layer to USFranc is that of HTTP to TCP/IP: HTTP, like the Omni Layer, is the application layer to the more fundamental transport and internet layer of TCP/IP, like USFranc.

https://usfranc.com

What is OmniFranc
-----------------

OmniFranc is a fast, portable Omni Layer implementation built on the USFranc Core codebase (Scrypt PoW, 150s block target, 90,000,000,000 USFF issued at Block 1, and a consensus-enforced 60% Block Miner / 40% Block 1 Main Wallet (`USFRANCMAINWALLET`) transaction fee split from Block 2+). This implementation requires no external dependencies extraneous to USFranc Core, and is native to the USFranc network (`U...` Legacy addresses, `M...` SegWit P2SH addresses, and `usff1q...` Native SegWit Bech32 addresses) on default P2P port `19777` and RPC port `9332`. It supports full wallet and node modes across Windows, Linux, and macOS. Omni Layer extensions are exposed via the UI (`omnifranc-qt`) and the JSON-RPC interface (`omnifrancd` / `omnifranc-cli`).

Disclaimer, warning
-------------------
By default this software will use your USFranc wallet, including spending USFF contained therein (for example for transaction fees or trading).
This software is provided open-source under the MIT license. You are responsible for knowing the law in your country and determining if your use of this software contravenes any local laws.

Support
-------

* Visit [https://usfranc.com](https://usfranc.com) or open a [GitHub issue](https://github.com/usfranc-project/omnifranc/issues) to file a bug submission.
