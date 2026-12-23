![Quark Wallet crash on startup fix](assets/quark-wallet-guide-article-banner.png)

# Quark Wallet Crashes on Startup: How to Fix It

Back up the wallet file, read the log, and repair the app or chain data.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Run the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> on Windows, macOS or Linux before you chase a startup crash.

If Quark Wallet crashes on startup, back up wallet.dat first, then open debug.log in the data folder and read the last lines before the crash. A damaged chain state can cause the crash, and the one-click chain data rebuild clears it. If the app still closes, install the current release over the old one.

<!-- ARTICLE-BODY-BEGIN -->

## Back up wallet.dat before anything else

Open the data folder and copy wallet.dat to a separate drive. On Windows the folder is %APPDATA%\Quarkcoin, on Mac it is ~/Library/Application Support/Quarkcoin, and on Linux it is ~/.quarkcoin.

Keep that copy safe while you repair the app. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md">Quark Wallet backup guide</a> shows how to confirm the copy opens once the app starts again.

## Read debug.log for the failing step

Open debug.log in the data folder and scroll to the last lines before the crash. A line about the block index or chainstate points to chain data. A line about a missing library or a window error points to the app install.

If the message mentions a missing DLL on Windows, read the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-dll-missing.md">DLL missing fix</a>.

On Mac, the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-mac-not-opening.md">Mac launch fix</a> covers the Gatekeeper and data folder steps.

## Fix a Windows C++ runtime error when sending

A runtime error that appears when you confirm a send usually comes from an older Windows build. Close the error, install the current release from the download block above, and try the send again after the wallet syncs.

If the send stays pending after that, read the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-send-qrk.md">QRK send guide</a> for the confirmation states.

## Rebuild chain data or reinstall the app

1. Quit Quark Wallet.
2. Start it again and use the one-click chain data rebuild in Settings if the log pointed to chain data.
3. If the app still closes, uninstall the application only and keep the data folder.
4. Install the app from the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a>.
5. Open the wallet and let it sync.

The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-reinstall.md">reinstall guide</a> shows each uninstall step for Windows, Mac and Linux.

## FAQ

### Why does Quark Wallet close right after it opens?
Most startup crashes come from damaged chain data or an old build. Back up wallet.dat, read debug.log, rebuild chain data, and install the current release.

### Will a startup crash damage my keys?
No. Your keys stay in wallet.dat on disk. Copy that file to a separate drive before you repair the app or the chain data.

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
- [Mac launch fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-mac-not-opening.md)
- [DLL missing fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-dll-missing.md)
- [Quark Wallet backup guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md)
- [Reinstall guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-reinstall.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
