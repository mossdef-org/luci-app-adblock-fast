# luci-app-adblock-fast

[![OpenWrt](https://img.shields.io/badge/OpenWrt-Compatible-blueviolet)](https://openwrt.org)
[![Web UI](https://img.shields.io/badge/Web_UI-Available-blue)](https://docs.mossdef.org/adblock-fast/)
[![Lightweight](https://img.shields.io/badge/Size-Lightweight-brightgreen)](https://openwrt.org/packages/pkgdata/adblock-fast)
[![License](https://img.shields.io/badge/License-AGPL--3.0--or--later-lightgrey)](https://github.com/mossdef-org/luci-app-adblock-fast/blob/main/LICENSE)

A WebUI for fast, lightweight DNS-based ad-blocker for OpenWrt that works with dnsmasq, smartdns, or unbound.  
It runs once to process and install blocklists, then exits — keeping memory usage low.

## Branches

This branch only holds this page. The package source is in the per-release branches:

| Branch | Purpose |
| --- | --- |
| [`1.2.4`](https://github.com/mossdef-org/luci-app-adblock-fast/tree/1.2.4) | Stable: the version in the official OpenWrt feeds, fixes only |
| [`1.2.5`](https://github.com/mossdef-org/luci-app-adblock-fast/tree/1.2.5) | Development: new features and fixes, please open pull requests against this branch |

## Features of principal package

- Minimal runtime memory use
- Parallel blocklist download and processing
- Persistent cache support
- Optional Web UI for custom block/allow lists
- Reverts if DNS resolution fails after restart

📚 **Full documentation:**  
[https://docs.mossdef.org/adblock-fast/](https://docs.mossdef.org/adblock-fast/)
