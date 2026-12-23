![Quark Wallet Mac not opening fix](assets/quark-wallet-guide-article-banner.png)

# Quark Wallet Not Opening on Mac: How to Fix It

Save wallet.dat first, reinstall the macOS app, and clear the launch block.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Use the macOS build from the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a>, which supports macOS 12 or later.

If Quark Wallet does not open on Mac, copy wallet.dat off the Mac before anything else, then reinstall the macOS app from the current release. Open the app from Applications with a right-click and choose Open if macOS blocks it. If the app still closes at once, read debug.log and check the data folder before you reset anything.

<!-- ARTICLE-BODY-BEGIN -->

## Copy wallet.dat off the Mac first

Your keys live in wallet.dat inside ~/Library/Application Support/Quarkcoin. In Finder, choose Go, then Go to Folder, paste the path, and press Return. Copy wallet.dat to a USB drive or another folder you can reach from a second computer.

If the folder appears to have vanished after a crash or a forced restart, check the path again before you conclude it is gone. The crash-safe data folder recovery in the current release keeps the existing folder when an unclean shutdown left it in place. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md">Quark Wallet backup guide</a> shows how to test that the saved copy opens.

## Reinstall the macOS app

1. Drag Quark Wallet from Applications to the Trash.
2. Do not delete ~/Library/Application Support/Quarkcoin.
3. Open the .dmg file you downloaded and drag Quark Wallet to Applications.
4. Right-click Quark Wallet in Applications, choose Open, and confirm the prompt.

Install the app from the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a>, not an older disk image saved on the Mac.

The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-install-macos.md">Mac install guide</a> shows the full disk image steps and the Applications folder drag.

## Clear the launch block

Run System Settings, then Privacy and Security. If macOS reports that Quark Wallet was blocked, click Open Anyway for the app. In Finder, right-click the app, choose Open, and confirm. Then start Quark Wallet from Applications.

If the app opens and then closes while loading the block index, the crash is in the chain data. Read the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-crash-on-startup.md">crash on startup fix</a> for the data folder rebuild steps.

## Check the data folder and log

Open ~/Library/Application Support/Quarkcoin and confirm that wallet.dat is present with that exact name. Open debug.log and read the last few lines before the app closed. If the log names a missing block file, launch the wallet from Finder once more so the current release can rebuild chain data.

The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md">data folder guide</a> lists every file in the folder and the matching paths on Windows and Linux.

## FAQ

### Why did my Quark wallet folder disappear after a Mac crash?
A forced restart can leave the hidden Library folder out of view. Open Finder, choose Go to Folder, and paste ~/Library/Application Support/Quarkcoin. The current release keeps the existing data folder on an unclean shutdown and offers recovery at the next launch.

### Do I need to remove my old wallet before installing the Mac app?
Remove only the app from Applications. Leave the data folder in place so the new app finds wallet.dat.

### Will reinstalling on Mac delete my QRK?
No. Reinstalling replaces the app in Applications. Your keys stay in wallet.dat and your QRK stays on the Quark blockchain.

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
- [Quark Wallet backup guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md)
- [Mac install guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-install-macos.md)
- [Crash on startup fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-crash-on-startup.md)
- [Quark Wallet data folder guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
