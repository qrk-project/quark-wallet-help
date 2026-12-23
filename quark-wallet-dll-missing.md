![Quark Wallet DLL missing fix](assets/quark-wallet-guide-article-banner.png)

# Quark Wallet DLL Missing on Windows: How to Fix It

Reinstall the self-contained Windows build and leave System32 alone.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Install the Windows build from the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> to get every library the app needs.

A missing DLL error on Windows means the app could not load a library it needs to start. The current Windows installer bundles its runtime libraries, so the fix is to back up wallet.dat and install quark-wallet-v0.10.7.5-win.exe again. Do not copy DLL files into System32.

<!-- ARTICLE-BODY-BEGIN -->

## What the DLL error means

Windows reports a file such as libgcc_s_dw2-1.dll as missing when the app folder does not contain the library or when another program replaced it. Copying random DLLs from a forum into System32 does not fix a packaging problem and changes the whole system.

Write down the exact file name in the error message. It helps you confirm the error clears after the fresh install.

## Back up wallet.dat before you reinstall

Open %APPDATA%\Quarkcoin and copy wallet.dat to a separate drive. If the app will not start at all, copy the file with File Explorer using the Windows + R shortcut.

The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md">Quark Wallet backup guide</a> explains the File menu backup for a wallet that still starts and the manual copy for one that does not.

## Install the current Windows release

1. Open Settings, then Apps, and uninstall Quark Wallet.
2. Keep %APPDATA%\Quarkcoin in place.
3. Run the installer from the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a>.
4. If SmartScreen appears, choose More info, then Run anyway.
5. Start Quark Wallet from the Start menu and let it sync.

The Windows installer includes the runtime libraries, so the app starts without a manual DLL step. For the full screens, read the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-install-windows.md">Windows install guide</a>.

## If the error returns

A file in the install folder may be locked by an old background process. Restart Windows, then run the installer again. If the message names a different module, read the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-crash-on-startup.md">crash on startup fix</a> for the log and data folder checks.

To see where wallet.dat sits after the reinstall, open the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md">data folder guide</a> for the Windows path.

## FAQ

### Can I copy the missing DLL into System32?
No. Copying DLL files into System32 changes the whole system and does not fix the app. Install the current release instead.

### Which file do I download for Windows?
Download quark-wallet-v0.10.7.5-win.exe from the download block above. Run it and finish the setup steps.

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
- [Windows install guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-install-windows.md)
- [Crash on startup fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-crash-on-startup.md)
- [Quark Wallet backup guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md)
- [Quark Wallet data folder guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
