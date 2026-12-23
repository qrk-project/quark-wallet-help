![Quark Wallet reindex stuck fix](assets/quark-wallet-guide-article-banner.png)

# Quark Wallet Reindex Stuck: How to Fix It

Back up wallet.dat, clear chain state, and restart the index safely.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


The safe rebuild steps match the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> for Windows, Mac and Linux.

A reindex walk that never finishes usually means the block index or chain state on disk is damaged. Quit the wallet, back up wallet.dat, move the blocks and chainstate folders aside, and let the wallet rebuild them. If the loop returns, start quark-qt with -reindex and watch the block height in the status bar.

<!-- ARTICLE-BODY-BEGIN -->

## Why reindexing stalls

Quark Wallet reindexes when its block index no longer matches the blocks on disk. On a normal run the walk finishes and the wallet syncs. When the folder is damaged or the disk fills up, the same reindex can start again at every launch.

Write down the status bar reading, the chain height and the last message before you change anything. That helps you see progress after each step.

## Close the wallet and back up wallet.dat

Quit Quark Wallet completely. Open the data folder, copy wallet.dat to a separate drive, and keep the copy. The reindex touches only chain data, and this backup makes the step safe.

The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md">Quark Wallet backup guide</a> shows the File menu route and the manual copy step.

If you want the exact folder path, read the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md">data folder guide</a>.

## Clear the chain state and rebuild

1. Open the data folder: %APPDATA%\Quarkcoin on Windows, ~/Library/Application Support/Quarkcoin on Mac, or ~/.quarkcoin on Linux.
2. Move the blocks and chainstate folders into a folder named old-chain on another drive.
3. Start Quark Wallet. It rebuilds both folders from scratch.
4. Leave the wallet open while the chain downloads and the height climbs.

The one-click chain data rebuild in Settings does the same move for you and keeps wallet.dat untouched. After a rebuild, a signed snapshot import shortens the wait.

## Use -reindex from the command line

If the wallet still loops after a rebuild, start quark-qt with the -reindex flag and keep the window open until the walk finishes. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-command-line-options.md">command line options guide</a> lists the exact flag and the other recovery flags.

If the height starts moving but the wallet then reports a peer error, read the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-not-syncing.md">not syncing fix</a>.

For any remaining issue, get a fresh installer from the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> and install it over the old app.

## FAQ

### Can I delete the blocks folder to fix the reindex loop?
You can move blocks and chainstate aside, and the wallet downloads them again. Never delete wallet.dat, because it holds the keys to your QRK.

### How long does a full reindex take?
A full rebuild takes hours on a typical home connection. The status bar shows the block height and last block time so you can see that it is moving.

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
- [Command line options guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-command-line-options.md)
- [Quark Wallet data folder guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md)
- [Quark Wallet backup guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
