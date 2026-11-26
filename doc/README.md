OmniFranc Core (USFranc Omni Layer)
===================================

Setup
---------------------
OmniFranc (`omnifrancd` / `omnifranc-qt`) is the Omni Layer client built on the USFranc blockchain and forms the token and smart-property layer of the USFranc network. It downloads and, by default, stores the entire history of USFranc and OmniFranc transactions. Depending on the speed of your computer and network connection, the synchronization process can take anywhere from a few minutes to several hours.

To download USFranc Core and OmniFranc, visit [usfranc.com](https://usfranc.com/).

Running
---------------------
The following are some helpful notes on how to run OmniFranc on your native platform.

### Unix

Unpack the files into a directory and run:

- `bin/omnifranc-qt` (GUI) or
- `bin/omnifrancd` (headless)

### Windows

Unpack the files into a directory, and then run `omnifranc-qt.exe`.

### macOS

Drag OmniFranc to your applications folder, and then run OmniFranc.

### Need Help?

* Visit [https://usfranc.com](https://usfranc.com/) for documentation, help, and network information.

Building
---------------------
The following are developer notes on how to build OmniFranc on your native platform. They are not complete guides, but include notes on the necessary libraries, compile flags, etc.

- [Dependencies](dependencies.md)
- [macOS Build Notes](build-osx.md)
- [Unix Build Notes](build-unix.md)
- [Windows Build Notes](build-windows.md)
- [FreeBSD Build Notes](build-freebsd.md)
- [OpenBSD Build Notes](build-openbsd.md)
- [NetBSD Build Notes](build-netbsd.md)
- [Gitian Building Guide](gitian-building.md)

Development
---------------------
The OmniFranc repo's [root README](/README.md) contains relevant information on the development process and automated testing.

- [Developer Notes](developer-notes.md)
- [Productivity Notes](productivity.md)
- [Release Notes](release-notes.md)
- [Release Process](release-process.md)
- [Translation Process](translation_process.md)
- [Translation Strings Policy](translation_strings_policy.md)
- [JSON-RPC Interface](JSON-RPC-interface.md)
- [Unauthenticated REST Interface](REST-interface.md)
- [Shared Libraries](shared-libraries.md)
- [BIPS](bips.md)
- [Dnsseed Policy](dnsseed-policy.md)
- [Benchmarking](benchmarking.md)

### Miscellaneous
- [Assets Attribution](assets-attribution.md)
- [usfranc.conf Configuration File](litecoin-conf.md)
- [Files](files.md)
- [Fuzz-testing](fuzzing.md)
- [Reduce Traffic](reduce-traffic.md)
- [Tor Support](tor.md)
- [Init Scripts (systemd/upstart/openrc)](init.md)
- [ZMQ](zmq.md)
- [PSBT support](psbt.md)

License
---------------------
Distributed under the [MIT software license](/COPYING).
