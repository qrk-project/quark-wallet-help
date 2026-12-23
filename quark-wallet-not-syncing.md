![Quark Wallet not syncing fix](assets/quark-wallet-guide-article-banner.png)

# Quark Wallet Not Syncing: How to Fix It

Read the status bar, restore peers, rebuild chain data, and keep wallet.dat.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Start the fix on the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a>; it includes the sync and peer fixes for v0.10.7.5.

If Quark Wallet is not syncing, first check the status bar for the peer count and block height. Install the current release, restart the wallet, and confirm peers. If the height still does not move, rebuild the chain data while keeping wallet.dat. Never delete wallet.dat.

<!-- ARTICLE-BODY-BEGIN -->

## Check the status bar first

The status bar shows peer count, last block time, chain height and a plain-language state: connected, catching up or stalled. A rising height means the sync is working. A stalled state for more than five minutes means the wallet has stopped making progress.

Write down the height and the peer count before you change anything. That record tells you whether a step helped.

A healthy catch-up takes minutes, while a full download takes hours; the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-sync-time.md">first sync guide</a> explains what the download involves.

## Fix 1: install the current release

Download the installer for your system from the download block above and install it over the old app. Leave the data folder in place. The current release carries the peer and superblock fixes for sync stalls.

The installer to run is the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a>. If you are unsure which file matches your computer, the download block above names the Windows, Mac and Linux files.

## Fix 2: check peers and restart

Close Quark Wallet, wait a few seconds, and open it again. Watch the peer count in the status bar. Zero peers points to a connection problem, and the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-no-connections.md">no connections fix</a> covers the peer checks.

If the peer count is healthy but the height is frozen, the error message may say "No block source available". The <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-no-block-source.md">no block source fix</a> explains what that message means.

## Fix 3: rebuild chain data without touching wallet.dat

1. Quit Quark Wallet.
2. Open the data folder for your system.
3. Copy wallet.dat to a separate drive as a backup.
4. Open Quark Wallet and use the one-click chain data rebuild in Settings. It moves blocks and chainstate aside and rebuilds them.
5. Leave the wallet open while the chain data downloads again.

The one-click rebuild keeps wallet.dat untouched, and the checksum of the file stays the same. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md">data folder guide</a> shows where blocks and chainstate sit on each system.

If reindexing keeps starting again after every launch, read the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-reindex-stuck.md">reindex stuck fix</a> for the deeper rebuild.

## FAQ

### Why does my wallet stop syncing after a restart?
The wallet can lose its peers or stall on a chain state from an older build. Install the current release, restart, and rebuild chain data if the height stays frozen.

### Will rebuilding chain data delete my QRK?
No. Rebuilding replaces blocks and chainstate only. Your keys stay in wallet.dat, which the rebuild never changes.

### How long should a healthy sync take after a restart?
A catch-up sync takes minutes when the wallet is close to the tip. A full rebuild takes hours, and you can shorten it with signed snapshot import.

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
- [No connections fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-no-connections.md)
- [Reindex stuck fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-reindex-stuck.md)
- [No block source available fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-no-block-source.md)
- [Quark Wallet data folder guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md)
- [First sync guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-sync-time.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
