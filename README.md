![Quark Wallet help and troubleshooting fixes](assets/quark-wallet-setup-install-guides-hub-banner.png)

# Quark Wallet Help: Fixes for Sync, Connections and Errors

Problem-first fixes for Quark Wallet on Windows, macOS and Linux.

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


> Start every fix the same way: install the current Quark Wallet release from the block above. Your wallet.dat stays where it is.

## What this help set covers

Quark Wallet is the official desktop wallet for the original Quark (QRK) network. It runs as a full node, keeps keys in wallet.dat on your computer, encrypts them with a passphrase, and swaps QRK to USDT in the wallet. Because the wallet downloads and checks the whole blockchain, most problems show up as one of four readings: the height stops moving, the connection count drops to zero, a block source error appears, or a transaction stays pending.

This hub is written for one reader: someone whose wallet worked yesterday and now shows the wrong thing. You do not need to understand the code to follow a page. Each page starts with a short answer, then lists the checks in order of how often they solve the problem, then says what to do next if the reading stays the same. Nothing on these pages asks you to type a passphrase or a private key on a website, because no support channel needs it. These 12 guides take each symptom in turn. Each page names the cause in plain words, gives the checks in the order that fixes the most cases first, and ends with what to do if the problem continues. The first fix on every page is the same: download and run the current release, which carries the latest network and stability fixes. Read the status bar before you change anything, because its reading tells you whether a step helped. Every step protects wallet.dat, so your keys and QRK stay safe while you work.

## How to read the status bar before you change anything

The status bar is the first place to look, because it tells you what the wallet is doing without opening a single menu. It shows the peer count, the last block time and the chain height, plus a plain-language state: connected, catching up or stalled. Copy those three readings into a note before you try a step so you can tell whether the step helped.

A height that rises with recent block timestamps means the chain is moving and the wallet is fine. A height that rises slowly means the wallet is catching up after a restart, so leave it open and watch the progress. A height that stays frozen while peers stay connected means the wallet has stalled on chain data, which the not syncing and reindex pages cover. A peer count of zero means the node cannot reach other peers, so start with the no connections page. The in-wallet network check compares your local height with seed nodes and reports whether the chain is advancing, which separates a slow sync from a stalled one.

## Fixes by symptom

### Sync and connection problems

The [Quark Wallet not syncing fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-not-syncing.md) walks through the status bar, the chain data rebuild and the rescan. When the connection count sits at zero, the [no connections fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-no-connections.md) covers the firewall, the peer list and the debug log.

If you see the message "no block source available", the [no block source fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-no-block-source.md) explains what it means and how to clear it. When the reindex progress bar seems frozen, the [reindex stuck fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-reindex-stuck.md) shows how to tell a slow rebuild from a stalled one.

### Crashes and start-up errors

On Mac, the [Mac not opening fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-mac-not-opening.md) covers the Applications folder, the first-launch step and the data folder check. On Windows, the [missing DLL fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-dll-missing.md) shows how a fresh install of the current release restores the bundled libraries, and the [crash on startup fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-crash-on-startup.md) covers a wallet that closes before the window stays open.

### Transactions and balances

When a payment stays pending, the [stuck transaction fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-transaction-stuck.md) checks the transaction ID and explains the next safe step. If the wallet reports "transaction too large", the [transaction too large fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-transaction-too-large.md) shows how the send wizard splits a large amount into parts.

A balance that reads zero after a restore is usually a file name or rescan issue; the [balance zero fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-balance-zero.md) lists the checks in order. For mining, the [missing pool payout fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-pool-payout-missing.md) explains how to confirm the payout address and the pool's payment threshold.

### Advanced connection tools

The [Quark Wallet RPC guide](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-rpc-port.md) shows how to enable the local RPC interface on port 8372 and where the configuration file sits on each system.

## Common questions

### Why does the status bar show zero connections?
A firewall, a stale peer list or a missing network route can block peer connections. The [no connections fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-no-connections.md) works through the checks in order.

### Is my QRK lost when the wallet stops syncing?
No. Your keys stay in wallet.dat and your QRK stays on the chain. The [not syncing fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-not-syncing.md) restores the display of the balance.

## How to install Quark Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe">quark-wallet-v0.10.7.5-win.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `a880a84c6b0c4c0a0aeeca9c0475aa3cfa7699999cc45eacff90b393ac714dfa`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg">quark-wallet-v0.10.7.5-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `ecf6d8bb8cc666110f1c34ed128225b21ef6cd1766907901442a368265fbf585`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip && unzip -o app.zip && chmod +x quark-qt && ./quark-qt
```

Manual install:
1. Download <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip">quark-wallet-v0.10.7.5-linux.zip</a>.
2. Extract the archive.
3. Run `quark-qt`.

Check the download: run the command below and compare the result with `0089b8a1bf14832963c4c376e8ebdf1e3cd22e7d10a4090bab223f936240e739`.

```bash
sha256sum app.zip
```


## About and license

These help guides describe Quark Wallet, the official desktop wallet for the original Quark (QRK) network, published by the Quark Project under the MIT license. For backups before a repair, see the [Quark Wallet backup guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md).
