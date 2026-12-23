![Quark Wallet no connections fix](assets/quark-wallet-guide-article-banner.png)

# Quark Wallet Shows No Connections: How to Fix It

Restore peers, check the network, and read the log when connections stay at zero.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Peer handling comes from the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> for Windows, macOS and Linux.

When Quark Wallet shows no connections, the wallet cannot reach any peer, so it cannot download blocks. Restart the wallet on the current release, check that the computer has internet access, allow Quark Wallet through the firewall, and review peers.dat. If the count stays at zero, read debug.log for the connection error.

<!-- ARTICLE-BODY-BEGIN -->

## What zero connections means

The peer count in the status bar shows how many other computers the wallet is talking to. Zero means no peer answered, so the chain height freezes and the wallet reads "stalled". The cause is usually a local network block, a firewall rule or a stale peer list.

Open the status bar and write down the peer count and the last block time before you change anything. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-chain-still-alive.md">Quark chain status check</a> explains what each reading means.

## Restart on the current release

Close Quark Wallet and open it again. Quit the app fully so no background process keeps the data folder locked. If you run an older build, install the current release from the download block above and try again.

The installer to use is the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a>. It carries the current peer discovery settings.

## Check the network and firewall

1. Confirm that browsing and other online apps work on the same computer.
2. On Windows, allow Quark Wallet through Windows Defender Firewall on private networks.
3. On Mac, allow incoming connections if the firewall asks when the wallet starts.
4. On Linux, check that the desktop firewall allows outgoing connections for quark-qt.
5. Restart the wallet and watch the peer count in the status bar.

If the peer count rises but the height stays still, move to the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-not-syncing.md">not syncing fix</a>.

If peers connect and the wallet then reports an error, read the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-no-block-source.md">no block source fix</a>.

## Inspect peers.dat and debug.log

Both files sit in the data folder: %APPDATA%\Quarkcoin on Windows, ~/Library/Application Support/Quarkcoin on Mac, and ~/.quarkcoin on Linux. Close the wallet, rename peers.dat to peers.dat.old, and start the wallet so it builds a fresh peer list.

Open debug.log and search for connection lines such as "connect" or "socket". The last error line usually names the blocked address or the timeout. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md">data folder guide</a> lists every file in the folder.

## FAQ

### Why does Quark Wallet show zero peers after it worked before?
The peer list can go stale, or a firewall rule can block the app after an update. Restart the wallet, allow it through the firewall, and let it rebuild peers.dat.

### Do I need to open a port on my router?
No. Quark Wallet connects out to peers, so it works without router port forwarding. Allow the app through the local firewall and keep the network online.

<!-- ARTICLE-BODY-END -->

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


## Related guides
- [Not syncing fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-not-syncing.md)
- [No block source available fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-no-block-source.md)
- [Quark Wallet data folder guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md)
- [Quark chain status check](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-chain-still-alive.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
